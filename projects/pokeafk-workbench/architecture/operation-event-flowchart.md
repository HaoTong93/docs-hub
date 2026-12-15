# PokeAFK 工作台与浏览器插件 · 操作事件流程图（全量细致版）

本文档严格基于当前仓库实现梳理，涵盖跨端通信时序、主循环调度、CDP/DOM 输入派发管线、四大运行模式（`assist` / `auto` / `quest` / `capture`）细粒度状态流转、道馆重赛与多地区切换、以及全量指令与时间阈值对照。

---

## 1. 系统全局事件入口与双向通信时序

> 对应源码：`packages/extension/entrypoints/content.ts`、`packages/extension/lib/controller.ts`、`packages/extension/entrypoints/background.ts`、`packages/hub/server/index.ts`、`packages/hub/web/App.vue`

```mermaid
sequenceDiagram
    autonumber
    participant UI as "扩展 UI (HUD / Popup / Options)"
    participant CS as "Content Script (PokeAfkController)"
    participant IN as "InputDriver (内容脚本侧)"
    participant BG as "Background SW (background.ts + cdpInput.ts)"
    participant HUB as "本地 Hub (HTTP + WS :18765)"
    participant WB as "多账号工作台 Web UI"

    Note over CS,BG: 页面加载与初始化
    CS->>CS: "init(): 读取 settings 与 logs, 首次采集 snap"
    CS->>CS: "buildAccountKey() 并加载当日 DailyRunState"
    CS->>CS: "debugLogEnv() 记录扩展版本与游戏前端 JS 哈希"
    CS->>BG: "onSettingsChanged 监听 storage.local 变化"
    CS->>CS: "startObservers(): MutationObserver(350ms 防抖) + setInterval(2000ms)"
    alt "autoStartOnLoad 且未全部完成"
        CS->>CS: "running = true, DailyNpcScheduler.startRun()"
    end
    CS->>BG: "PUSH_REPORT(force=true)"

    Note over BG,HUB: 后台长连接与降级兜底
    BG->>HUB: "ensureWebSocket(): 连接 /ws?role=extension&accountKey=..."
    alt "WS 连接成功"
        HUB-->>BG: "立即下发暂存的离线 COMMAND"
        BG->>HUB: "上报 lastKnownReport (REPORT)"
        loop "每 20000ms 心跳 (小于 SW 30s 回收窗口)"
            BG->>BG: "hasGameTab() 检查是否仍有游戏标签页"
            alt "游戏页全部关闭"
                BG->>HUB: "closeSocketWithoutReconnect() 主动断开"
            else "仍有游戏页"
                BG->>HUB: "发送 PING 保活"
            end
        end
    else "WS 未连接或处于退避期 (1.5s ~ 30s 指数退避)"
        BG->>HUB: "POST /api/accounts/:key/report 降级上报"
        HUB-->>BG: "返回并清空待执行 commands[]"
    end

    Note over BG,HUB: alarms 兜底保活 (periodInMinutes = 1)
    BG->>HUB: "alarm 触发且存在游戏页时尝试重连 WS 并 HTTP 上报"

    Note over UI,CS: 本地操作与配置热更新
    UI->>CS: "HUD 按钮点击 -> controller.handleCommand() / setMode()"
    UI->>BG: "Popup / Options 保存 storage.local"
    BG-->>CS: "storage.onChanged -> reloadSettings() 热更新参数与输入方式"

    Note over WB,CS: 工作台远程控制与实时同步
    HUB-->>WB: "状态变化或每 10000ms 广播 STATE_SYNC"
    WB->>HUB: "POST /api/commands (单账号或 * 广播)"
    alt "扩展 WS 在线"
        HUB-->>BG: "WS 推送 COMMAND"
        BG->>CS: "tabs.sendMessage(HUB_COMMAND) 转发到 pokeafk.io 标签页"
    else "扩展 WS 离线"
        HUB->>HUB: "queueCommand() 暂存队列 (最多 50 条)"
    end

    Note over CS,BG: 输入注入与告警通知
    CS->>IN: "自动点击 / 按键"
    IN->>BG: "sendMessage(CDP_INPUT)"
    BG-->>IN: "返回 { ok, fatal, error }"
    CS->>BG: "triggerAlert / finishAll -> sendMessage(NOTIFY_ALERT)"
    BG->>BG: "browser.notifications.create() 弹出桌面通知"
```

---

## 2. 主调度循环 `tick()` 与四大模式分流总览

> 对应源码：`packages/extension/lib/controller.ts`（`startObservers`、`tick`、`scanNow`、`ensureAccountConsistency`）

```mermaid
flowchart TD
    T1["MutationObserver 触发 (350ms 防抖)"] --> TICK["进入 tick()"]
    T2["setInterval 定时触发 (每 2000ms)"] --> TICK

    TICK --> CHK_INIT{"this.settings 已初始化?"}
    CHK_INIT -- "否" --> END_TICK["直接返回"]
    CHK_INIT -- "是" --> STALL["计算距上次 tick 间隔: stalledMs = tickAt - prevTickAt - 5000ms"]

    STALL --> STALL_POS{"stalledMs > 0? (后台标签页被节流)"}
    STALL_POS -- "是" --> COMP["补偿 autoLastStepAt, 停摆时长不计入超时熔断"]
    STALL_POS -- "否" --> SCAN["调用 scanNow(false)"]
    COMP --> SCAN

    SCAN --> SNAP["collectPageSnapshot(): 采集训练师/地图/NPC/任务/对战/CF框/26+选择器健康度"]
    SNAP --> ACC_CHK{"snap.trainerName 非空?"}
    ACC_CHK -- "否 (战斗或切图 HUD 隐藏)" --> CAP_CHK
    ACC_CHK -- "是" --> KEY_CMP{"accountKey 是否变化?"}
    KEY_CMP -- "是" --> LOAD_ACC["切换 accountKey 并加载对应 DailyRunState"]
    KEY_CMP -- "否" --> CAP_CHK
    LOAD_ACC --> CAP_CHK

    CAP_CHK{"检测到 Cloudflare 验证框且 pauseOnCaptcha 且未处于告警暂停?"}
    CAP_CHK -- "是" --> ALERT_CF["triggerAlert(): 停机 + 清现场 + 断 CDP + 记探针 + 桌面告警"]
    ALERT_CF --> END_TICK

    CAP_CHK -- "否" --> LIST_RDY{"地图已开 && NPC 标签激活 && XP 排序激活 && npcs 非空?"}
    LIST_RDY -- "是" --> SYNC["DailyNpcScheduler.syncNpcList(): 按地区目标/黑白名单/道馆重赛优先同步队列"]
    SYNC --> SAVE_RUN["saveRunState() 落盘并在新增击败或目标变化时记日志"]
    SAVE_RUN --> HL
    LIST_RDY -- "否" --> HL["highlightTargetNpc(): 高亮当前目标行并 emit()"]

    HL --> PUSH_OPT["pushReport(false): 若距上次上报 >= 1200ms 则上报 Hub"]
    PUSH_OPT --> RUN_CHK{"this.running === true?"}
    RUN_CHK -- "否 (已暂停 / assist 仅采集)" --> HB
    RUN_CHK -- "是" --> MODE_SW{"判断 settings.mode"}

    MODE_SW -- "assist (辅助采集)" --> HB
    MODE_SW -- "auto (自动打 NPC)" --> AUTO["执行 runAutoStep()"]
    MODE_SW -- "quest (任务追踪)" --> QUEST["执行 runQuestStep()"]
    MODE_SW -- "capture (挂机捕捉)" --> CAPTURE["执行 runCaptureStep()"]

    AUTO --> HB
    QUEST --> HB
    CAPTURE --> HB

    HB{"距上次上报 >= 5000ms?"}
    HB -- "是" --> PUSH_HB["pushReport(false) 心跳上报并执行返回的离线指令"]
    HB -- "否" --> END_TICK
    PUSH_HB --> END_TICK
```

---

## 3. 输入派发管线（CDP 真实输入 vs DOM 模拟回退）

> 对应源码：`packages/extension/lib/inputDriver.ts`、`packages/extension/lib/cdpInput.ts`、`packages/shared/src/input.ts`、`packages/extension/entrypoints/background.ts`

```mermaid
flowchart TD
    subgraph CLICK_FLOW["元素点击管线 InputDriver.click(el, configured)"]
        C_START["收到点击请求"] --> C_CFG{"configured === 'dom' 或 !cdpAvailable?"}
        C_CFG -- "是" --> C_DOM1["直接 el.click(), 返回 via='dom'"]
        C_CFG -- "否" --> C_RECT["获取 el.getBoundingClientRect()"]
        C_RECT --> C_ZERO{"width <= 0 或 height <= 0?"}
        C_ZERO -- "是" --> C_DOM2["el.click(), 返回 via='dom', fallbackReason='zero-rect'"]
        C_ZERO -- "否" --> C_VIEW{"元素部分或全部在视口外?"}
        C_VIEW -- "是" --> C_SCR1["scrollIntoView(center, instant)"]
        C_VIEW -- "否" --> C_HUD_OFF
        C_SCR1 --> C_HUD_OFF["将宿主 pokeafk-workbench-hud 设为 pointer-events: none"]

        C_HUD_OFF --> C_HIT1["buildClickCandidates() 生成 6 个候选点并 elementFromPoint 命中测试"]
        C_HIT1 --> C_FOUND1{"命中目标元素或子元素?"}
        C_FOUND1 -- "否" --> C_SCR2["二次 scrollIntoView 后重新命中测试"]
        C_SCR2 --> C_FOUND2{"命中?"}
        C_FOUND2 -- "否" --> C_DOM3["被游戏浮层遮挡: el.click(), fallbackReason='occluded'"]
        C_FOUND1 -- "是" --> C_SEND
        C_FOUND2 -- "是" --> C_SEND["向后台发送 CDP_INPUT (action='click', x, y)"]

        C_SEND --> BG_QUEUE["后台 cdpInput.ts: 按 tabId 串行排队执行"]
        BG_QUEUE --> BG_ATT["ensureAttached(): 检查 chrome.debugger / canceledByUser / DevTools 占用"]
        BG_ATT -- "正常附加" --> BG_MOUSE["Input.dispatchMouseEvent: mouseMoved -> 15~40ms -> mousePressed -> 60~120ms -> mouseReleased"]
        BG_MOUSE --> BG_IDLE["刷新 3 分钟空闲计时器 IDLE_DETACH_MS, 返回 ok=true"]
        BG_ATT -- "异常" --> BG_ERR["返回 ok=false, 标记是否 fatal (不支持 / 用户取消 / DevTools 冲突)"]

        BG_IDLE --> C_RES_OK["cdpAttached = true, 返回 via='cdp'"]
        BG_ERR --> C_FATAL{"resp.fatal === true?"}
        C_FATAL -- "是" --> C_FALLBACK["cdpAvailable = false, 触发 handleCdpFallback() 日志, 本次运行全局回退 DOM"]
        C_FATAL -- "否" --> C_SINGLE["仅本次单次降级"]
        C_FALLBACK --> C_DOM4["el.click(), 返回 via='dom'"]
        C_SINGLE --> C_DOM4

        C_DOM3 --> C_FIN["finally: 恢复 pokeafk-workbench-hud 的 pointer-events"]
        C_RES_OK --> C_FIN
        C_DOM4 --> C_FIN
    end

    subgraph KEY_FLOW["键盘按键管线 InputDriver.pressKey(rawKey, configured)"]
        K_START["收到按键请求 (如 Z / E / Space)"] --> K_BLUR{"当前焦点在 input / textarea / select / contentEditable?"}
        K_BLUR -- "是" --> K_DO_BLUR["active.blur() 避免按键被输入框吃掉"]
        K_BLUR -- "否" --> K_DESC
        K_DO_BLUR --> K_DESC["describeKey() 映射 key / code / keyCode / text"]
        K_DESC --> K_CFG{"configured === 'cdp' 且 cdpAvailable?"}
        K_CFG -- "是" --> K_SEND["发送 CDP_INPUT(action='key'): keyDown/rawKeyDown -> 60~120ms -> keyUp"]
        K_SEND --> K_OK{"ok?"}
        K_OK -- "是" --> K_RET1["返回 via='cdp'"]
        K_OK -- "否" --> K_FAT{"fatal?"}
        K_FAT -- "是" --> K_MARK["markFatalFallback() 全局回退 DOM"]
        K_FAT -- "否" --> K_DOM
        K_MARK --> K_DOM
        K_CFG -- "否" --> K_DOM["document.body 派发 KeyboardEvent(keydown) -> 100ms -> keyup"]
        K_DOM --> K_RET2["返回 via='dom'"]
    end

    subgraph CDP_LIFE["CDP 调试器附加与断开生命周期"]
        L_RST["START 指令或设置切回 cdp -> reset(): 清空 canceledByUser 并恢复 cdpAvailable=true"]
        L_DET["PAUSE / RESET_DAILY / triggerAlert / finishAll / 切 assist / 空闲满 3 分钟 -> detachTab() 移除顶部调试条"]
        L_TAB["tabs.onRemoved 彻底清理状态; tabs.onUpdated(loading) 清除 canceledByUser 以便刷新后重试"]
        L_USR["用户在提示条点取消 -> onDetach(canceled_by_user) -> 加入 canceledByUser 集合本次不再打扰"]
    end
```

---

## 4. 自动打 NPC 模式（`auto`）细粒度事件流程图

> 对应源码：`packages/extension/lib/controller.ts`（`runAutoStep`、`ensureNpcListOpen`、`settleBattle`、`skipUnreachable`）

```mermaid
flowchart TD
    A_START["进入 runAutoStep()"] --> A_GUARD{"autoBusy 或 !snapshot 或 未过冷却 actionCooldownMs(900ms)?"}
    A_GUARD -- "是" --> A_RET["直接返回"]
    A_GUARD -- "否" --> A_TO{"now - autoLastStepAt > stepTimeoutSec(45s)?"}
    A_TO -- "是" --> A_TO_ALT["triggerAlert('自动流程超时熔断暂停')"] --> A_RET
    A_TO -- "否" --> A_LOCK["autoBusy = true, 检查验证码"]

    A_LOCK --> A_CF{"captchaDetected && pauseOnCaptcha?"}
    A_CF -- "是" --> A_CF_ALT["triggerAlert('检测到验证框，已暂停')"] --> A_FIN
    A_CF -- "否" --> A_RES{"1. 结算继续按钮 battleResultButton (.ah-result-ok) 可见?"}

    A_RES -- "是" --> A_RES_CLK["点击结算继续"]
    A_RES_CLK --> A_RES_STG{"有 targetId 且 autoStage !== 'verify'?"}
    A_RES_STG -- "是" --> A_SET_V1["setAutoStage('verify', actedAt)"] --> A_FIN
    A_RES_STG -- "否" --> A_KEEP_T["仅更新 lastActionAt, 不刷新熔断计时"] --> A_FIN

    A_RES -- "否" --> A_FIG{"2. 开战按钮 challengeFightButton 可见?"}
    A_FIG -- "有且有 targetId 且 stage==='talk'" --> A_FIG_CLK["点击开战 -> setAutoStage('battle')"] --> A_FIN
    A_FIG -- "有但无 targetId (残留挑战弹窗)" --> A_NOFIG["查找同级 [data-nofight] 并点击拒绝残留挑战"] --> A_FIN
    A_FIG -- "否或未命中上述分支" --> A_DIS{"有 targetId 且 stage==='talk' 且 challengeDismissButton 可见?"}

    A_DIS -- "是 (今日已打过或队伍不符)" --> A_DIS_CLK["点击关闭被拒提示 -> 记 warn 日志 -> setAutoStage('verify')"] --> A_FIN
    A_DIS -- "否" --> A_BAT{"3. 对战中 snap.battleActive (.battle-overlay 或 .in-arena)?"}

    A_BAT -- "是" --> A_BAT_SEEN{"!battleSeen?"}
    A_BAT_SEEN -- "是" --> A_BAT_INIT["battleSeen = true, battleStartedAt = now, 刷新 autoLastStepAt"] --> A_BAT_STAGE
    A_BAT_SEEN -- "否" --> A_BAT_STAGE{"有 targetId 且处于 teleport 或 talk?"}
    A_BAT_STAGE -- "是" --> A_BAT_UP["setAutoStage('battle', now)"] --> A_BAT_30
    A_BAT_STAGE -- "否" --> A_BAT_30{"对战已超过 30000ms 且 battleCloseButton 可见?"}
    A_BAT_30 -- "是" --> A_BAT_CLS["点击关闭战斗回放"] --> A_BAT_LIFE
    A_BAT_30 -- "否" --> A_BAT_LIFE{"对战时长 < BATTLE_MAX_MS(5min)?"}
    A_BAT_LIFE -- "是" --> A_BAT_KEEP["续命刷新 autoLastStepAt"] --> A_FIN
    A_BAT_LIFE -- "否" --> A_FIN

    A_BAT -- "否" --> A_CLR_BAT["battleSeen = false"]
    A_CLR_BAT --> A_HAS_T{"当前是否持有 targetId = pendingBattleNpcId?"}

    %% 分支 A：持有目标时的四阶段流转
    A_HAS_T -- "是" --> STG_SW{"判断 autoStage"}

    STG_SW -- "teleport" --> TP_MAP{"snap.mapOpen 地图仍打开?"}
    TP_MAP -- "是" --> TP_UNR{"已关闭过地图(mapClosedAt) 或 出现新卡片错误(npcCardError)?"}
    TP_UNR -- "是" --> TP_SKIP["skipUnreachable(): 不重试直接标为 SKIPPED 待补打"] --> A_FIN
    TP_UNR -- "否" --> TP_MAX{"停留 > TELEPORT_MAX_MS(15s)?"}
    TP_MAX -- "是" --> TP_LOSS["settleBattle(won=false, '传送未生效')"] --> A_FIN
    TP_MAX -- "否" --> A_FIN
    TP_MAP -- "否 (地图已关闭)" --> TP_SET{"已过 TELEPORT_SETTLE_MS(3s) 落地缓冲?"}
    TP_SET -- "否" --> A_FIN
    TP_SET -- "是" --> TP_TO_TALK["talkAttempts = 0, setAutoStage('talk', now)"] --> A_FIN

    STG_SW -- "talk" --> TK_MAP{"snap.mapOpen 地图意外重开?"}
    TK_MAP -- "是" --> TK_SKIP["skipUnreachable('传送后回到地图')"] --> A_FIN
    TK_MAP -- "否" --> TK_CNT{"talkAttempts >= TALK_MAX_ATTEMPTS(3)?"}
    TK_CNT -- "是" --> TK_WAIT{"已等满 TALK_WAIT_MS(4s)?"}
    TK_WAIT -- "否" --> A_FIN
    TK_WAIT -- "是" --> TK_LOSS["settleBattle(won=false, '传送后按 Z 未出现挑战弹窗')"] --> A_FIN
    TK_CNT -- "否" --> TK_PERF{"游戏性能档位是 normal 或 optimized?"}
    TK_PERF -- "否" --> TK_ALT1["triggerAlert('当前性能档位不响应键盘')"] --> A_FIN
    TK_PERF -- "是" --> TK_KEY{"readTalkKey() 获取对话键 (默认 Z / 别名 E) 是否存在?"}
    TK_KEY -- "否" --> TK_ALT2["triggerAlert('游戏对话键未绑定按键')"] --> A_FIN
    TK_KEY -- "是" --> TK_PRESS["talkAttempts++, pressInteractKey(talkKey), setAutoStage('talk')"] --> A_FIN

    STG_SW -- "battle" --> BT_WAIT{"等待入场 < ARENA_ENTER_MS(12s)?"}
    BT_WAIT -- "是" --> A_FIN
    BT_WAIT -- "否" --> BT_V["setAutoStage('verify', now)"] --> A_FIN

    STG_SW -- "verify" --> VF_EXIT{"地图已开 或 地图按钮可见?"}
    VF_EXIT -- "否 (仍在退场画面)" --> A_FIN
    VF_EXIT -- "是" --> VF_LIST["ensureNpcListOpen(): 依次打开地图 -> NPC标签 -> XP排序"]
    VF_LIST -- "执行了点击" --> A_FIN
    VF_LIST -- "列表已就绪" --> VF_FIND{"目标 NPC 在 snap.npcs 中且 beaten === true?"}
    VF_FIND -- "是" --> VF_WIN["settleBattle(won=true): 记胜并推送报告"] --> A_FIN
    VF_FIND -- "否" --> VF_WAIT{"核对等待 < VERIFY_WAIT_MS(8s)?"}
    VF_WAIT -- "是" --> VF_KEEP["刷新 autoLastStepAt 继续等刷新"] --> A_FIN
    VF_WAIT -- "否" --> VF_LOSS["settleBattle(won=false, '战斗未胜利' 或 '找不到该 NPC')"] --> A_FIN

    %% 分支 B：无目标时准备下一个 NPC
    A_HAS_T -- "否 (idle 选下一个目标)" --> IDLE_LOGIN{"trainerName 为空 且 地图未开?"}
    IDLE_LOGIN -- "是" --> IDLE_ALT["triggerAlert('未检测到登录态')"] --> A_FIN
    IDLE_LOGIN -- "否" --> IDLE_DONE{"未配置多地区 且 phase === 'COMPLETED'?"}
    IDLE_DONE -- "是" --> IDLE_STOP["running = false"] --> A_FIN
    IDLE_DONE -- "否" --> IDLE_GYM{"开启 gymRematchFirst 且 今日未扫道馆?"}
    IDLE_GYM -- "是" --> CALL_GYM["执行 runGymScan() 扫描今日可重赛馆主"] --> A_FIN
    IDLE_GYM -- "否" --> IDLE_OPEN["ensureNpcListOpen(): 打开地图 -> NPC标签 -> XP排序"]
    IDLE_OPEN -- "执行了点击" --> A_FIN
    IDLE_OPEN -- "列表已就绪" --> IDLE_REG{"配置了 regionTargets?"}
    IDLE_REG -- "是" --> CALL_REG["advanceRegion(): 检查当前地区完成态或切换下一地区"]
    CALL_REG -- "未就绪 / 已切区 / 全部完成" --> A_FIN
    CALL_REG -- "当前地区可打" --> PICK_NEXT
    IDLE_REG -- "否" --> PICK_NEXT["getNextTarget(runState)"]

    PICK_NEXT -- "无可用目标" --> NO_NEXT["running = false, 尝试 startRun 推进阶段"] --> A_FIN
    PICK_NEXT -- "找到目标 next" --> FIND_ROW["查找 NPC 行 button.mx-row.npc[data-npc=...]"]
    FIND_ROW -- "未找到" --> THROW_ERR["抛出异常: 计数 autoErrorCount++, 写 dbgProbe, 满阈值触发告警"] --> A_FIN
    FIND_ROW -- "找到但未选中 (.sel)" --> SEL_ROW["scrollIntoView + clickEl('选中 NPC 行')"] --> A_FIN
    FIND_ROW -- "已选中" --> FIND_ACT["查找卡片传送按钮 npcCardActionButton"]
    FIND_ACT -- "不可用" --> ACT_ERR["autoErrorCount++, 满 maxConsecutiveErrors 触发告警"] --> A_FIN
    FIND_ACT -- "可用" --> DO_TP["记录 cardErrorBeforeTeleport, pendingBattleNpcId = next.id, 点击传送 -> setAutoStage('teleport')"] --> A_FIN

    A_FIN["finally: autoBusy = false"]
```

---

## 5. 每日道馆重赛扫描、多地区切换与调度状态机

### 5.1 道馆重赛扫描 `runGymScan` 与多地区推进 `advanceRegion`

> 对应源码：`packages/extension/lib/controller.ts`（`runGymScan`、`advanceRegion`）、`packages/extension/lib/gameUi.ts`

```mermaid
flowchart TD
    subgraph GYM_SCAN["每日道馆重赛扫描 runGymScan()"]
        G1["检查道馆地区标签或馆主卡片是否已打开"] --> G_OPEN{"道馆窗口已打开?"}
        G_OPEN -- "否" --> G_MAP{"地图弹窗是否遮挡打开着?"}
        G_MAP -- "是" --> G_CLS_MAP["点击 mapCloseButton 关闭地图"]
        G_MAP -- "否" --> G_OPN_BTN["点击 gymOpenButton 打开道馆窗口"]
        G_OPEN -- "是" --> G_CUR["读取当前激活地区标签 activeId 与 readGymCards()"]
        G_CUR --> G_SEEN{"activeId 尚未记录?"}
        G_SEEN -- "是" --> G_REC["筛选 state === 'rematch' 的馆主名加入 progress.leaders, 标记 seen"]
        G_SEEN -- "否" --> G_NEXT
        G_REC --> G_NEXT{"存在尚未遍历的地区标签 nextTab?"}
        G_NEXT -- "是" --> G_TRY{"该标签点击次数 > GYM_TAB_MAX_ATTEMPTS(3)?"}
        G_TRY -- "是" --> G_SKIP_TAB["标记 seen 跳过该地区并记 warn 日志"]
        G_TRY -- "否" --> G_CLK_TAB["点击切换道馆地区标签"]
        G_NEXT -- "否 (全部地区扫完)" --> G_SAVE["写入 gymScan = { dateKey, leaders }, 清理进度, 点击 modalCloseButton 关闭道馆窗"]
    end

    subgraph ADV_REGION["多地区目标推进 advanceRegion()"]
        R1["计算作用域 scope = dateKey + regionTargets"] --> R_CHG{"scope 是否变化?"}
        R_CHG -- "是" --> R_RST["清空 regionsDone 与 regionSwitch"]
        R_CHG -- "否" --> R_CUR
        R_RST --> R_CUR{"当前地图地区是否在 targets 且未完成?"}
        R_CUR -- "是" --> R_SYNC{"runState.region 是否已同步到 current?"}
        R_SYNC -- "否" --> R_WAIT{"npcs 非空 或 等待 < REGION_LIST_WAIT_MS(6s)?"}
        R_WAIT -- "是" --> R_RET_F["返回 false 等待下一次采集"]
        R_WAIT -- "否 (空列表超时)" --> R_ADD_DONE1["加入 regionsDone 跳过该空地区"]
        R_SYNC -- "是" --> R_HAS{"phase !== 'COMPLETED' 且存在 getNextTarget?"}
        R_HAS -- "是" --> R_RET_T["返回 true: 放行当前地区继续选 NPC"]
        R_HAS -- "否" --> R_ADD_DONE2["当前地区已完成 -> 加入 regionsDone 并写统计日志"]
        R_CUR -- "否" --> R_PICK
        R_ADD_DONE1 --> R_PICK
        R_ADD_DONE2 --> R_PICK["寻找下一个未在 regionsDone 的目标地区 next"]
        R_PICK -- "全部目标地区已完成" --> R_ALL["finishAll() 停机并推报告, 返回 false"]
        R_PICK -- "找到 next" --> R_TAB{"检查地图地区标签 .mx-tabs [data-region=next]"}
        R_TAB -- "不存在 / locked / 点击 >= 3 次仍未切过" --> R_SKIP_REG["加入 regionsDone 跳过该地区并记录 probe, 返回 false"]
        R_TAB -- "可点击" --> R_CLK["记录尝试次数并点击地区标签, 返回 false"]
    end
```

### 5.2 调度状态机 `DailyRunState.phase` 与单项 `NpcItemStatus`

> 对应源码：`packages/shared/src/scheduler.ts`

```mermaid
stateDiagram-v2
    [*] --> IDLE: "createInitialRunState() 或跨本地自然日自动重置"
    IDLE --> MAIN_PASS: "startRun() / 首次记录胜负"
    MAIN_PASS --> RETRY_PASS: "所有 PENDING 清空且存在 SKIPPED / 或手动 RETRY_SKIPPED_NOW"
    MAIN_PASS --> COMPLETED: "所有 PENDING 清空且无 SKIPPED"
    RETRY_PASS --> COMPLETED: "所有 SKIPPED 处理完毕且无 PENDING"
    RETRY_PASS --> MAIN_PASS: "新列表同步出新的 PENDING"
    COMPLETED --> MAIN_PASS: "新列表同步出新的 PENDING"
    MAIN_PASS --> PAUSED: "PAUSE 指令"
    RETRY_PASS --> PAUSED: "PAUSE 指令"
    PAUSED --> MAIN_PASS: "START 指令 (有 PENDING)"
    PAUSED --> RETRY_PASS: "START 指令 (仅剩 SKIPPED)"
    MAIN_PASS --> PAUSED_ALERT: "triggerAlert() 熔断或验证码告警"
    RETRY_PASS --> PAUSED_ALERT: "triggerAlert() 熔断或验证码告警"
    IDLE --> PAUSED_ALERT: "triggerAlert() 验证码告警"
    PAUSED_ALERT --> MAIN_PASS: "人工处理后发送 START 清除告警"

    state "单个 NPC 队列项流转 (NpcItemStatus)" as NPC_ITEM {
        [*] --> LOCKED: "处于 BLOQUEADOS 章节"
        [*] --> BEATEN: "已击败 (.beaten / .is-done / VENCIDOS)"
        [*] --> PENDING: "未击败且已解锁"
        LOCKED --> PENDING: "后续解锁"
        PENDING --> BEATEN: "recordWin() 或 DOM 同步已击败"
        PENDING --> SKIPPED: "recordLoss() 累计重试 >= maxRetries(默认3次,共4败) 或 skipCurrent / 场景不可到达"
        SKIPPED --> BEATEN: "补打阶段 recordWin() 或 DOM 同步已击败"
        SKIPPED --> FAILED_FINAL: "补打阶段 recordLoss() 重试 >= retryPassMaxRetries(默认3次) 或 补打阶段手动跳过"
    }
```

---

## 6. 任务追踪模式（`quest`）细粒度事件流程图

> 对应源码：`packages/extension/lib/controller.ts`（`runQuestStep`）、`packages/extension/lib/gameUi.ts`（`collectQuestSnapshot`）

```mermaid
flowchart TD
    Q_START["进入 runQuestStep()"] --> Q_GUARD{"autoBusy 或 !snapshot 或 未过冷却 actionCooldownMs?"}
    Q_GUARD -- "是" --> Q_RET["直接返回"]
    Q_GUARD -- "否" --> Q_TO{"now - autoLastStepAt > stepTimeoutSec(45s)?"}
    Q_TO -- "是" --> Q_TO_ALT["triggerAlert('任务追踪超时熔断暂停')"] --> Q_RET
    Q_TO -- "否" --> Q_LOCK["autoBusy = true"]

    Q_LOCK --> Q_CF{"captchaDetected && pauseOnCaptcha?"}
    Q_CF -- "是" --> Q_CF_ALT["triggerAlert('检测到验证框')"] --> Q_FIN
    Q_CF -- "否" --> Q_RES{"1. 结算继续按钮 battleResultButton 可见?"}

    Q_RES -- "是" --> Q_RES_ACT["act('result'): 连续同签名 > 6 次告警, 否则点击并刷新计时"] --> Q_FIN
    Q_RES -- "否" --> Q_FIG{"2. 开战按钮 challengeFightButton 可见?"}

    Q_FIG -- "是" --> Q_FIG_ACT["act('fight'): 点击开战"] --> Q_FIN
    Q_FIG -- "否" --> Q_BAT{"3. 对战中 snap.battleActive?"}

    Q_BAT -- "是" --> Q_BAT_WAIT["首次记 battleStartedAt; < BATTLE_MAX_MS(5min) 时持续刷新 autoLastStepAt"] --> Q_FIN
    Q_BAT -- "否" --> Q_CLR_BAT["battleSeen = false"]

    Q_CLR_BAT --> Q_TRIP{"4. 远途出行选择框 questTripDialog 可见?"}
    Q_TRIP -- "是" --> Q_TRIP_BTN{"按 questTravel ('travel' 或 'walk') 查找可用选项"}
    Q_TRIP_BTN -- "未找到可用按钮" --> Q_TRIP_ALT["triggerAlert('出行选择框没有可用方式')"] --> Q_FIN
    Q_TRIP_BTN -- "找到" --> Q_TRIP_ACT["act('trip|...'): 点击传送或步行"] --> Q_FIN

    Q_TRIP -- "否" --> Q_DLG{"5. 任务对话框 questDialog 可见?"}
    Q_DLG -- "是" --> Q_DLG_BTN{"查找未禁用的 [data-quest-action], 优先 .quest-primary"}
    Q_DLG_BTN -- "无主按钮" --> Q_DLG_CLS{"存在 [data-quest-close]?"}
    Q_DLG_CLS -- "否" --> Q_DLG_ALT1["triggerAlert('对话框没有可点击按钮')"] --> Q_FIN
    Q_DLG_CLS -- "是" --> Q_DLG_ACT1["act('dialog-close'): 关闭任务对话框"] --> Q_FIN
    Q_DLG_BTN -- "找到主按钮" --> Q_DLG_IRREV{"按钮文案匹配 /definitiv/i (不可撤销确认)?"}
    Q_DLG_IRREV -- "是" --> Q_DLG_ALT2["triggerAlert('需要确认不可撤销的操作，请人工处理')"] --> Q_FIN
    Q_DLG_IRREV -- "否" --> Q_DLG_ACT2["act('dialog|...'): 点击主按钮"] --> Q_FIN

    Q_DLG -- "否" --> Q_TRK{"6. snap.quest 面板可见?"}
    Q_TRK -- "否" --> Q_TRK_ALT["triggerAlert('未找到任务追踪面板')"] --> Q_FIN
    Q_TRK -- "是" --> Q_FOL{"quest.following === true (已有追踪中任务)?"}
    Q_FOL -- "否" --> Q_FOL_ALT["triggerAlert('当前没有追踪中的任务 (SEGUIR)')"] --> Q_FIN
    Q_FOL -- "是" --> Q_WLK{"quest.walking === true (角色自动行走中)?"}

    Q_WLK -- "是" --> Q_WLK_WAIT["记录 walkStartedAt; < QUEST_WALK_MAX_MS(5min) 时持续刷新 autoLastStepAt"] --> Q_FIN
    Q_WLK -- "否" --> Q_WLK_RST["walkStartedAt = 0"]

    Q_WLK_RST --> Q_GO{"前往/对话按钮 questGoButton 可见且 quest.goEnabled?"}
    Q_GO -- "是" --> Q_GO_ACT["act('go|title|step|goLabel'): 点击前往或对话"] --> Q_FIN
    Q_GO -- "否" --> Q_CALC{"状态或提示匹配 /Calculando/i (游戏算路中)?"}
    Q_CALC -- "是" --> Q_FIN
    Q_CALC -- "否" --> Q_MAN_ALT["triggerAlert('当前目标需要人工完成: 拼接 step/counts/hint')"] --> Q_FIN

    Q_FIN["异常捕获达 maxConsecutiveErrors 触发告警; finally: autoBusy = false"]
```

---

## 7. 挂机捕捉模式（`capture`）细粒度事件流程图

> 对应源码：`packages/extension/lib/controller.ts`（`runCaptureStep`）、`packages/extension/lib/gameUi.ts`（`readCaptureUi`）、`packages/shared/src/capture.ts`（`decideCapture`、`recordCapture`）

```mermaid
flowchart TD
    P_START["进入 runCaptureStep()"] --> P_GUARD{"autoBusy 或 !snapshot 或 未过冷却 actionCooldownMs?"}
    P_GUARD -- "是" --> P_RET["直接返回"]
    P_GUARD -- "否" --> P_TO{"now - autoLastStepAt > stepTimeoutSec(45s)?"}
    P_TO -- "是" --> P_TO_ALT["triggerAlert('挂机捕捉超时熔断暂停')"] --> P_RET
    P_TO -- "否" --> P_LOCK["autoBusy = true, 检查验证码与捕捉规则"]

    P_LOCK --> P_CF{"captchaDetected && pauseOnCaptcha?"}
    P_CF -- "是" --> P_CF_ALT["triggerAlert('检测到验证框')"] --> P_FIN
    P_CF -- "否" --> P_RULE{"capture.rules 规则列表为空?"}
    P_RULE -- "是" --> P_RULE_ALT["triggerAlert('还没有配置捕捉规则')"] --> P_FIN
    P_RULE -- "否" --> P_UI["readCaptureUi(): 读取捕捉栏/面板/目标/球数/提示; 找不到抛异常"]

    P_UI --> P_PEND{"1. 存在已投出待结算球 st.pending?"}

    %% 分支 1：已投球等待结果
    P_PEND -- "是" --> P_THROWING{"ui.throwing (按钮仍显示 LANÇANDO 投掷中)?"}
    P_THROWING -- "是" --> P_WAIT1{"等待 < CAPTURE_RESULT_MAX_MS(15s)?"}
    P_WAIT1 -- "是" --> P_KEEP1["刷新 autoLastStepAt 继续等"] --> P_FIN
    P_WAIT1 -- "否" --> P_FIN
    P_THROWING -- "否" --> P_RES_TXT{"ui.note 匹配 /Capturado/i 或 /falhou/i?"}
    P_RES_TXT -- "是" --> P_REC["清空 pending -> recordCapture() 更新并持久化当日统计 -> 记日志并 pushReport(true)"] --> P_FIN
    P_RES_TXT -- "否" --> P_NOTE{"ui.note 非空 (其他游戏拒绝提示)?"}
    P_NOTE -- "是" --> P_NOTE_ALT["清空 pending -> triggerAlert('游戏拒绝捕捉: ui.note')"] --> P_FIN
    P_NOTE -- "否" --> P_WAIT2{"等待 < 15s?"}
    P_WAIT2 -- "是" --> P_KEEP2["刷新 autoLastStepAt 继续等"] --> P_FIN
    P_WAIT2 -- "否 (15s 无结果)" --> P_NO_RES["清空 pending -> 目标加入 st.skip -> 录 capture-no-result 探针并记 warn"] --> P_FIN

    %% 分支 2：面板收起状态
    P_PEND -- "否" --> P_OPEN{"2. 捕捉面板是否展开 ui.panelOpen?"}
    P_OPEN -- "否 (面板收起)" --> P_HUNT{"存在开始狩猎按钮 ui.huntButton (当前未在狩猎)?"}
    P_HUNT -- "是" --> P_AUTOH{"config.autoHunt === true?"}
    P_AUTOH -- "否" --> P_HUNT_ALT["triggerAlert('当前没有在狩猎')"] --> P_FIN
    P_AUTOH -- "是" --> P_HUNT_DIS{"huntButton.disabled?"}
    P_HUNT_DIS -- "是" --> P_FIN
    P_HUNT_DIS -- "否" --> P_HUNT_CLK["act('hunt'): 点击开始狩猎"] --> P_FIN

    P_HUNT -- "否 (正在狩猎)" --> P_CNT{"count > 0 且 满足重检条件 (非插件收起 / 数量变化 / 满 30s)?"}
    P_CNT -- "是" --> P_OPN_CLK["act('open|count'): 点击 captureOpenButton 展开面板"] --> P_FIN
    P_CNT -- "否" --> P_IDLE_KEEP["刷新 autoLastStepAt 待机等待"] --> P_FIN

    %% 分支 3：面板展开挑目标投球
    P_OPEN -- "是 (面板展开)" --> P_CLEAN["清理已离开面板的 st.skip 与 st.tries"]
    P_CLEAN --> P_DEC["decideCapture(): 按 skip / 团战 / 等级范围过滤 -> 匹配首条规则 -> 校验日上限与球保留数"]
    P_DEC --> P_DEC_SW{"decision.type"}

    P_DEC_SW -- "none (无符合目标)" --> P_CHK30{"距上次确认狩猎 >= CAPTURE_HUNT_CHECK_MS(30s)?"}
    P_CHK30 -- "是" --> P_COL_CLK["点击 captureCollapseButton 收起面板检查狩猎状态, 记录 collapsedCount"] --> P_FIN
    P_CHK30 -- "否" --> P_NONE_KEEP["刷新 autoLastStepAt"] --> P_FIN

    P_DEC_SW -- "no-ball (球不足)" --> P_NOBALL_ALT["triggerAlert('球不够用/低于保留数量')"] --> P_FIN

    P_DEC_SW -- "throw (准备投球)" --> P_WARN{"ui.warning 非空 (游戏此刻不允许捕捉, 如对战中)?"}
    P_WARN -- "是" --> P_WARN_TM{"warning 持续 < BATTLE_MAX_MS(5min)?"}
    P_WARN_TM -- "是" --> P_WARN_KEEP["刷新 autoLastStepAt 等待恢复"] --> P_FIN
    P_WARN_TM -- "否" --> P_FIN
    P_WARN -- "否" --> P_TGT_DIS{"目标按钮 disabled 或 目标/球消失?"}
    P_TGT_DIS -- "是" --> P_FIN
    P_TGT_DIS -- "否" --> P_SEL_B{"目标尚未选中?"}
    P_SEL_B -- "是" --> P_CLK_B["act('body|id'): 点击选中目标"] --> P_FIN
    P_SEL_B -- "否" --> P_SEL_BALL{"对应球尚未选中?"}
    P_SEL_BALL -- "是" --> P_CLK_BALL["act('ball|id|ball'): 点击选中球种"] --> P_FIN
    P_SEL_BALL -- "否" --> P_TH_BTN{"投掷按钮 captureThrowButton 可用?"}
    P_TH_BTN -- "不可用/disabled" --> P_FIN
    P_TH_BTN -- "可用" --> P_TRIES{"该目标点击投掷次数 > CAPTURE_THROW_MAX_TRIES(2)?"}
    P_TRIES -- "是" --> P_SKIP_TGT["加入 st.skip, 录 capture-throw-stuck 探针并记 warn"] --> P_FIN
    P_TRIES -- "否" --> P_CLK_TH["act('throw|id'): 点击投掷"]
    P_CLK_TH --> P_V_TH["立即读取 + 延迟 50ms 复查 ui.throwing 是否进入投掷中"]
    P_V_TH -- "是" --> P_SET_PEND["写入 st.pending = { body, rule, ball, at }"] --> P_FIN
    P_V_TH -- "否" --> P_FIN

    P_FIN["连续异常达 maxConsecutiveErrors 触发告警; finally: autoBusy = false"]
```

---

## 8. 指令入口矩阵与关键时间阈值速查

### 8.1 `HubCommand` 与用户操作入口矩阵

| 指令类型 (`HubCommand`) | 触发入口 | 核心处理动作 (`controller.ts`) | 附加状态与网络副作用 |
| --- | --- | --- | --- |
| `SCAN_NOW` | HUD 按钮 / 工作台单卡与全局按钮 | 调用 `scanNow(true)` 采集页面并高亮当前目标滚动到视野 | 若已开地图+NPC+XP排序则同步队列并 `pushReport(false)` |
| `START` | HUD / 工作台单卡与全局按钮 | 若 `cdp` 且非 `assist` 调 `input.reset()`；清空 `regionsDone`、`gymScan`、`questLast`、`capture`；`running = true`；`DailyNpcScheduler.startRun()` | `saveRunState` + 蓝框高亮 + `pushReport(true)` |
| `PAUSE` | HUD / 工作台单卡与全局按钮 | `running = false`、`clearPendingBattle()`、`input.detach()`、`DailyNpcScheduler.pauseRun()` | `saveRunState` + `pushReport(true)` |
| `SET_MODE` | HUD 分段器（及 Options/Popup 通过 `storage.onChanged` 同步） | 保存 `mode`（`assist` / `auto` / `quest` / `capture`）；切离 `auto` 清 `pendingBattle`；切 `assist` 断开 CDP | 记录日志 + `pushReport(true)` |
| `MARK_WIN` | HUD / 工作台抽屉 | 对指定或当前 `currentNpcId` 执行 `DailyNpcScheduler.recordWin()` | `saveRunState` + 高亮下一目标 + `pushReport(true)` |
| `MARK_LOSS` | HUD / 工作台抽屉 | 对指定或当前 `currentNpcId` 执行 `DailyNpcScheduler.recordLoss()`（超 `maxRetries` 标 `SKIPPED`） | `saveRunState` + 高亮下一目标 + `pushReport(true)` |
| `SKIP_CURRENT` | HUD / 工作台抽屉 | 执行 `DailyNpcScheduler.skipCurrent()`（主轮标 `SKIPPED`，补打标 `FAILED_FINAL`） | `saveRunState` + 高亮下一目标 + `pushReport(true)` |
| `RETRY_SKIPPED_NOW` | 工作台抽屉 | `DailyNpcScheduler.enterRetryPass()` 强制切入 `RETRY_PASS` 补打阶段 | `saveRunState` + 高亮目标 + `pushReport(true)` |
| `RESET_DAILY` | 工作台抽屉 | 清 `regionsDone`、`running = false`、`clearPendingBattle()`、`input.detach()`、重置当日队列 | `saveRunState` + 立即 `scanNow(false)` + `pushReport(true)` |
| `UPDATE_SELECTORS` | HUD 诊断页 / 工作台抽屉 | 合并保存 45 项选择器配置并立即 `scanNow(false)` 重测命中率 | 记录日志 + `pushReport(true)` |
| `UPDATE_CONFIG` | Popup / Options（本地保存）或远程指令 | 更新 `scheduleConfig` 并通过 `DailyNpcScheduler.updateConfig()` 重算当前阶段与目标 | `saveRunState` + `pushReport(true)` |
| `UPDATE_FULL_SETTINGS` | 工作台参数配置面板 | 批量更新分组、队列参数、筛选、安全熔断与 `inputMethod`（变化时 `detach` 或 `reset` CDP） | 若含 `scheduleConfig` 更新状态并 `scanNow(false)` + `pushReport(true)` |

### 8.2 关键定时与阈值常数速查表

| 常数 / 配置项 | 默认值 | 所属文件 | 作用说明 |
| --- | --- | --- | --- |
| `MutationObserver` 防抖 | `350 ms` | `controller.ts` | DOM 变化后合并触发 `tick()` 的防抖延迟 |
| `pollTimer` 轮询周期 | `2000 ms` | `controller.ts` | 兜底定时触发 `tick()` 的周期 |
| `TICK_STALL_MS` | `5000 ms` | `controller.ts` | 两次 `tick` 间隔超出此值判定后台标签页被节流，自动补偿 `autoLastStepAt` |
| `pushReport` 节流 / 心跳 | `1200 ms` / `5000 ms` | `controller.ts` | 非强制上报最短间隔 1.2s；运行期间最迟每 5s 向后台发一次心跳 |
| `actionCooldownMs` | `900 ms`（下限 200ms） | `presets.ts` / `storage.ts` | 自动模式下两次操作之间的最小冷却间隔 |
| `stepTimeoutSec` | `45 s`（下限 10s） | `presets.ts` / `storage.ts` | 自动步骤超过该时长未推进即触发超时熔断告警 `PAUSED_ALERT` |
| `maxConsecutiveErrors` | `5 次`（下限 1 次） | `presets.ts` / `storage.ts` | 连续异常达到该次数时触发告警暂停 |
| `TELEPORT_MAX_MS` | `15000 ms` | `controller.ts` | 点击传送后地图一直未关闭，判定传送未生效 |
| `TELEPORT_SETTLE_MS` | `3000 ms` | `controller.ts` | 传送导致地图关闭后等待角色落地稳定的缓冲时间 |
| `TALK_MAX_ATTEMPTS` / `TALK_WAIT_MS` | `3 次` / `4000 ms` | `controller.ts` | 落地后最多按对话键 3 次，最后一次按完等挑战弹窗 4s |
| `ARENA_ENTER_MS` | `12000 ms` | `controller.ts` | 点击开战后等待进入对战画面的缓冲时间 |
| `BATTLE_MAX_MS` | `300000 ms (5 min)` | `controller.ts` | 单场对战/等待对战结束的最长允许时长 |
| `VERIFY_WAIT_MS` | `8000 ms` | `controller.ts` | 回到地图 NPC 列表后等待 `.beaten` 状态刷新的最长等待时间 |
| `REGION_SWITCH_MAX_ATTEMPTS` / `REGION_LIST_WAIT_MS` | `3 次` / `6000 ms` | `controller.ts` | 多地区切换标签重试上限及新地区列表加载等待时长 |
| `GYM_TAB_MAX_ATTEMPTS` | `3 次` | `controller.ts` | 道馆窗口单地区标签点击重试上限 |
| `QUEST_WALK_MAX_MS` / `QUEST_REPEAT_MAX` | `300000 ms (5 min)` / `6 次` | `controller.ts` | 任务追踪自动行走最长等待时间；同按钮签名连续点击防死循环上限 |
| `CAPTURE_RESULT_MAX_MS` / `CAPTURE_HUNT_CHECK_MS` / `CAPTURE_THROW_MAX_TRIES` | `15000 ms` / `30000 ms` / `2 次` | `controller.ts` | 挂机捕捉等球结果上限、无目标收起复查狩猎间隔、单目标投球卡死跳过上限 |
| `IDLE_DETACH_MS` | `180000 ms (3 min)` | `cdpInput.ts` | CDP 无输入派发后自动断开 `chrome.debugger` 附加的时间 |
| `HEARTBEAT_MS` / `onlineTtlMs` | `20000 ms` / `35000 ms` | `background.ts` / `store.ts` | SW 20s 发 `PING` 保活（避开 30s 回收）；Hub 判离线超时阈值 35s |
| `DEBUG_LOG FLUSH_INTERVAL_MS` / `MAX_ENTRIES` | `2000 ms` / `3000 条` | `debug.ts` | 调试事件缓冲批量落盘间隔及本地最大保留条数 |
