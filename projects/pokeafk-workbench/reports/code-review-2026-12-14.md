# Code Review 报告：自动对战五阶段状态机与本地调试诊断

## 1. 评审概览

| 项目 | 信息 |
| --- | --- |
| **评审日期** | 2026-12-14 |
| **基线提交** | `6e34408` (`feat: initial pokeafk workbench, extension, options center and interactive demos`) |
| **变更内容** | 新增 4 项对战 DOM 选择器（共 26 项）、重构 `auto` 自动模式为五阶段状态机、新增本地调试日志与页面现场探针、设置中心增加「⑦ 调试日志」面板 |

### 变更范围

| 状态 | 文件 / 目录路径 | 说明 |
| --- | --- | --- |
| 修改 | `packages/shared/src/types.ts` | `SelectorConfig` 新增 `arenaRoot`、`challengeFightButton`、`challengeDismissButton`、`battleResultButton` |
| 修改 | `packages/shared/src/selectors.ts` | 补充上述 4 项默认选择器与中文标签 `SELECTOR_LABELS` |
| 修改 | `packages/extension/lib/collector.ts` | `battleActive` 兼容 `.in-arena` 检测；新增 `queryVisible` 辅助函数 |
| 修改 | `packages/extension/lib/controller.ts` | `auto` 模式重构为 `idle → teleport → talk → battle → verify` 五阶段状态机；`ensureAccountConsistency` 忽略空训练师名；接入调试探针埋点 |
| 修改 | `packages/extension/entrypoints/options/App.vue` | 侧边栏更新为 26 项选择器；新增「⑦ 调试日志」展示、导出 JSON 与清空功能 |
| 新增 | `packages/extension/lib/debug.ts` | 本地调试事件缓冲落盘、`probePage` 页面现场采集、游戏前端 bundle 版本变化检测 |
| 未追踪 | `.pnpm-store/` | 本地 pnpm 包缓存目录（尚未纳入 `.gitignore`） |

### 自动化检查结果

- `pnpm test`：**通过**（`@pokeafk/shared` 5/5 单测全部通过）
- `pnpm typecheck`：**通过**（`@pokeafk/shared`、`@pokeafk/hub`、`@pokeafk/extension` 类型检查全部通过）

### 问题总览表

| 编号 | 优先级 | 涉及文件与行号 | 问题摘要 | 建议修复方向 |
| --- | --- | --- | --- | --- |
| #1 | **P0** | `packages/extension/lib/collector.ts` L213-217 | `queryVisible` 仅检查首个匹配节点，前方有隐藏节点时会漏掉真实可见元素 | 改为遍历 `safeQueryAll`，返回第一个可见元素 |
| #2 | **P0** | `packages/extension/lib/controller.ts` L407-409, L434, L498, L502-516 | `verify` 阶段计时起点过早，退场与打开列表耗时挤占核对窗口，易误判战败 | 引入 `verifyReadyAt`，在 `ensureNpcListOpen` 首次就绪后再起算 `VERIFY_WAIT_MS` |
| #3 | **P0** | `packages/extension/lib/debug.ts` L6-48 | 调试日志无 `storage.local` 配额保护，且 2s 异步缓冲导致异常/卸载前关键日志可能丢失 | `flush()` 增加异常兜底与裁剪，新增 `flushDebugNow()` 立即落盘 |
| #4 | **P1** | `packages/extension/lib/controller.ts` L289-293, L417-422, L461, L495-500 | `clearPendingBattle()` 状态清理不全；`battle` 阶段存在点击未生效不重试与 12s 内速胜空等问题 | 补齐状态重置字段，区分弹窗未关闭与对战已结束的分支 |
| #5 | **P1** | `packages/shared/src/selectors.ts` L27; `packages/extension/lib/controller.ts` L423-428 | `:has()` 选择器在旧内核指纹浏览器抛错导致整条失效；残留挑战关闭硬编码且未判空先打日志 | 拆分选择器或用 JS 判断兄弟节点；残留弹窗先判空再记录/点击 |
| #6 | **P1** | `packages/extension/lib/controller.ts` L199-220, L251-257, L505-509 | `scanNow()` 与 `settleBattle()` 对同一场胜利重复结算，在 `RETRY_PASS` 末尾会污染尝试次数 | 在 `auto` 结算窗口跳过重复结算，或保证 `recordWin` 幂等 |
| #7 | **P2** | `.gitignore` / 根目录 `.pnpm-store/` | 本地依赖缓存目录 `.pnpm-store/` 未被忽略 | 清理目录或将 `.pnpm-store/` 加入 `.gitignore` |
| #8 | **P2** | `packages/extension/entrypoints/options/App.vue` L248-286, L492, L507-520 | 设置页标题仍写「22 项」；切入「⑦ 调试日志」标签未自动刷新数据 | 标题同步为 26 项，切换至 `debug` 标签时自动调用 `refreshDebug()` |
| #9 | **P2** | `packages/extension/lib/debug.ts` L81-99 | 页面极早期 `readGameBuild()` 返回空数组 `[]` 会覆盖历史版本记录并导致下次误报 | 仅在 `gameBuild.length > 0` 时比较并写入存储 |
| #10 | **P2** | `packages/extension/lib/controller.ts` L352 | `RETRY_PASS` 阶段失败重试日志仍打印 `mainRetriesUsed / maxRetries` | 按当前阶段或 `retryPassRetriesUsed` 区分输出字段 |

---

## 2. 详细问题清单

### P0 · 高优先级

#### #1 `queryVisible` 仅检查首个匹配 DOM 节点，前方有隐藏节点时会返回 `null`

- **位置**：`packages/extension/lib/collector.ts` L213-217
- **问题根因**：
  `queryVisible` 内部调用的是 `querySelectorSafe(selector)`（即 `document.querySelector`），只取文档中第一个匹配节点再判断其是否可见。而函数注释明确说明目的是「避免点到游戏留在 DOM 里的隐藏节点」——当页面上存在多个同选择器节点、且排在前面的是游戏保留的隐藏弹窗/按钮时，`queryVisible` 会判定第一个不可见并直接返回 `null`，完全忽略了后面真正处于显示状态的节点。（对比之下，`packages/extension/lib/debug.ts` L124 已正确使用了 `Array.from(document.querySelectorAll('.modal')).find(isVisible)`。）
- **复现路径**：
  1. 游戏保留了一个已关闭但未从 DOM 移除的 `.modal`（位于 DOM 靠前位置，内部含 `.modal [data-ok]` 或 `.modal [data-fight]`）。
  2. 新弹出的提示框在 DOM 中位于其后方且当前可见。
  3. `runAutoStep()` 调用 `queryVisible(selectors.challengeFightButton)` 或 `queryVisible(selectors.challengeDismissButton)` 时始终返回 `null`，状态机卡死直到触发超时熔断。
- **修复建议**：
  改为使用 `safeQueryAll` 遍历全部匹配元素并返回首个可见的 `HTMLElement`；同时建议评估 `ensureNpcListOpen`（`controller.ts` L317-326）和 `npcCardActionButton`（`controller.ts` L555）是否也切换为修复后的 `queryVisible`。

  ```ts
  export function queryVisible(selector: string): HTMLElement | null {
    for (const el of safeQueryAll(document, selector)) {
      if (el instanceof HTMLElement && isElementVisible(el) && el.getClientRects().length > 0) {
        return el;
      }
    }
    return null;
  }
  ```

---

#### #2 `verify` 阶段计时起点过早，退场与打开列表耗时易挤占核对窗口导致误判战败

- **位置**：`packages/extension/lib/controller.ts` L407-409、L434、L498、L502-516
- **问题根因**：
  在点击结算面板「继续」（L408）、关闭被拒提示（L434）或从 `battle` 等待超时跳转（L498）时，代码立即执行 `this.setAutoStage('verify', now)`，将 `this.stageAt` 设为点击当时的时间戳。但进入 `verify` 阶段后（L502-516），状态机还要依次完成：
  1. 等待退场动画结束、地图按钮重新出现（L503）；
  2. 点击打开地图 → 点击 NPC 标签 → 点击 XP 排序（L504 调用 `ensureNpcListOpen`，每次点击受 `actionCooldownMs` 默认 900ms 节流，且 `ensureNpcListOpen` 只刷新 `lastActionAt` / `autoLastStepAt`，**不刷新 `stageAt`**）。

  若退场动画 + 3 次点击共耗时超过或接近 `VERIFY_WAIT_MS`（8000ms），列表刚刚渲染出来但目标行尚未同步 `.beaten`（或列表还在加载）时，L511 的 `now - this.stageAt < VERIFY_WAIT_MS` 已不再成立，代码会直接进入 L515 误判为「战斗未胜利」或「核对时列表中找不到该 NPC」。
- **复现路径**：
  1. 玩家将 `actionCooldownMs` 调大（如 1500~2000ms），或网络/动画退场耗时 3~4 秒。
  2. 点击结算「继续」进入 `verify`，退场 + 重开地图 + 切 NPC + 点 XP 排序累计耗时超过 8 秒。
  3. 列表打开第一帧尚未拿到最新状态时，`verify` 直接按失败结算并递增重试计数甚至错误跳过。
- **修复建议**：
  引入独立字段（如 `private verifyReadyAt = 0`，在 `setAutoStage` 切换阶段或 `clearPendingBattle` 时归零）。在 `verify` 阶段当 `this.ensureNpcListOpen(snap, now)` 首次返回 `true` 时再赋值 `this.verifyReadyAt = now`，然后以 `now - this.verifyReadyAt < VERIFY_WAIT_MS` 作为核对等待窗口。

---

#### #3 `debug.ts` 持久化缺少 `storage.local` 配额保护，且异步落盘可能导致关键现场丢失

- **位置**：`packages/extension/lib/debug.ts` L6-48；`packages/extension/lib/controller.ts` L142-149、L228-235
- **问题根因**：
  1. **配额打满风险**：`MAX_ENTRIES` 设为 3000，而每次异常/告警/版本变更都会写入包含 26 项选择器命中数与最多 3 段 1500 字符 HTML 片段的 `probe` 记录（单条可达 5~6 KB）。扩展 `wxt.config.ts` 未声明 `unlimitedStorage`（Chrome MV3 上限约 10MB，Firefox/旧内核 MV2 约 5MB），长期挂机积累大量 `probe` 后极易触发 `QuotaExceededError`。同时 `flush()`（L32-40）没有任何 `try/catch` 保护，写入失败不仅产生未捕获异常，还可能因为共享 `browser.storage.local` 导致 `saveSettings` / `saveRunState` 连带写入失败。
  2. **关键日志丢失风险**：`debugLog()` 使用 2000ms 防抖定时器批量落盘。在 `triggerAlert()` 触发停机、用户刷新或关闭标签页时，内存 `buffer` 中最后几条（含失败原因与 `probe` 现场）尚未到达 2000ms 就随页面销毁而丢失。
- **复现路径**：
  - 场景 A：页面出现反复重试异常，高频写入 `probe` 记录，数小时后达到 `storage.local` 配额上限，`flush()` 抛出异常并影响正常状态持久化。
  - 场景 B：`triggerAlert()` 触发告警后用户在 2 秒内刷新页面尝试恢复，导出调试日志时发现缺失最后一次 `alert` 与 `probe` 记录。
- **修复建议**：
  1. 对 `probe` 事件单独限制保留上限（例如最多保留最近 50 条带 HTML 片段的 `probe`），或在 `flush()` 中用 `try/catch` 包裹 `browser.storage.local.set`，一旦捕获配额错误则先剔除旧的 `probe` / 将队列减半截断后重试一次。
  2. 导出 `flushDebugNow()` 方法，在 `triggerAlert()` 结尾及 `controller.destroy()` / `pagehide` 事件时主动立即落盘。

---

### P1 · 中优先级

#### #4 `battle` 阶段边界处理与 `clearPendingBattle()` 状态清理不完整

- **位置**：`packages/extension/lib/controller.ts` L289-293、L417-422、L461、L495-500
- **问题根因**：
  1. **状态清理残留**：`clearPendingBattle()` 只重置了 `pendingBattleNpcId`、`autoStage`、`talkAttempts`，未重置 `battleSeen = false`、`battleStartedAt = 0`、`mapClosedAt = 0`。如果在对战期间暂停或重置任务，重新启动时可能读到上一次对战遗留的 `battleStartedAt` 或 `mapClosedAt`。
  2. **开战按钮点击未生效时无重试**：L419 点击「开战」按钮后立即执行 `this.setAutoStage('battle', now)`；若该次点击因动画遮挡/网络抖动未能关闭挑战弹窗，下一轮检查 L418 条件 `fightBtn && targetId && this.autoStage === 'talk'` 已为 `false`，不会补点开战，只能干等 `ARENA_ENTER_MS`（12 秒）切到 `verify`，接着被依然挡在面前的弹窗卡死直至超时熔断。
  3. **12 秒内速胜且无结算面板时多等空窗期**：若某场对战在 `ARENA_ENTER_MS`（12 秒）内快速结束并自动退出，且游戏未弹出 `.ah-result-ok` 结算面板，L461 会在进入第 495 行之前先把 `this.battleSeen = false` 清掉，导致 `this.autoStage === 'battle'` 分支无法区分「尚未进场」与「已经打完退场」，只能硬等满 12 秒才进入 `verify`。
- **复现路径**：
  - 暂停正在战斗中的任务再点「开始」，`battleStartedAt` 仍保留旧值；
  - 对战秒杀且直接返回地图无结算弹窗，状态机停留在 `battle` 阶段空等至 12 秒才打开地图核对。
- **修复建议**：
  1. 在 `clearPendingBattle()` 中同步归零 `this.battleSeen = false`、`this.battleStartedAt = 0`、`this.mapClosedAt = 0`。
  2. 在 `autoStage === 'battle'` 且 `!this.battleSeen` 时，如果 `challengeFightButton` 依然可见且距离上次点击已过节流时间，允许再次尝试点击开战（可限制最多重试 2 次），而非直接干等 12 秒。
  3. 增加布尔标记（如 `private battleEntered = false`，在进入 `battle` 阶段时置 `false`，观察到 `snap.battleActive === true` 时置 `true`），这样当 `snap.battleActive` 变为 `false` 且 `battleEntered === true` 时即可立即转入 `verify`，无需再等 `ARENA_ENTER_MS`。

---

#### #5 `:has()` 选择器在旧内核指纹浏览器下引发整条失效 & 残留弹窗关闭硬编码

- **位置**：`packages/shared/src/selectors.ts` L27；`packages/extension/lib/controller.ts` L423-428
- **问题根因**：
  1. **`:has()` 兼容性问题**：`DEFAULT_SELECTORS.challengeDismissButton` 定义为 `'.modal [data-ok], .modal [data-nofight]:has(+ [data-swapteam])'`。项目明确面向各类指纹浏览器（AdsPower、比特浏览器等），部分旧 Chromium 内核（< 105）不支持 CSS `:has()` 伪类。在浏览器中，同一逗号选择器列表里只要有一段语法不被支持，`document.querySelectorAll` 会整句抛出 `SyntaxError`，被 `safeQuery` / `safeQueryAll` 吞掉后导致前面的 `.modal [data-ok]` 也一并失效。
  2. **残留弹窗处理硬编码**：`controller.ts` L423-428 在无 `targetId` 时遇到可见的 `fightBtn`，直接写死了 `fightBtn.parentElement?.querySelector<HTMLElement>('[data-nofight]')?.click()`，且未判断该 `[data-nofight]` 按钮是否真实存在就先记录了 `this.dbg('click', { what: '拒绝残留挑战' })`。一旦游戏调整按钮父子层级或属性名，该逻辑会静默点击失败并循环触发直至超时熔断。
- **复现路径**：
  在基于 Chromium < 105 的指纹浏览器中遇到「今日已打过 / 队伍冲突」弹窗，`safeQueryAll(document, selectors.challengeDismissButton)` 捕获 `SyntaxError` 后返回空列表，无法关闭弹窗。
- **修复建议**：
  1. 将 `challengeDismissButton` 保持为全浏览器兼容的基础选择器（例如 `'.modal [data-ok], .modal [data-nofight]'`），在代码中通过 `el.matches('[data-ok]') || Boolean(el.parentElement?.querySelector('[data-swapteam]'))`（或检查兄弟节点）来过滤需要关闭的 `[data-nofight]`；或者拆成配置项，避免把 `:has()` 放进默认逗号选择器中。
  2. L424-426 应先查找 `[data-nofight]` 按钮并确认存在再记录调试日志并执行点击；找不到时抛出明确错误或记录告警现场，避免静默空转。

---

#### #6 `verify` 获胜与 `scanNow()` 中的 `syncNpcList` 存在重复结算风险

- **位置**：`packages/extension/lib/controller.ts` L199-220、L251-257、L505-509
- **问题根因**：
  `tick()` 的执行顺序是先调用 `await this.scanNow(false)`（L253），再调用 `await this.runAutoStep()`（L256）。当 `auto` 模式打赢后回到地图并打开 XP 列表时：
  1. `scanNow()` 检测到 `snap.mapOpen && snap.npcTabActive && snap.xpSortActive && snap.npcs.length > 0`，立即调用 `DailyNpcScheduler.syncNpcList` 将目标 NPC 状态从 `PENDING`/`SKIPPED` 更新为 `BEATEN`，并写入一条「同步到新击败 NPC」日志；如果这是 `RETRY_PASS` 的最后一个跳过项，`syncNpcList` 还会顺带把 `this.runState.phase` 推进到 `COMPLETED`。
  2. 紧接着同一轮 `tick()` 执行 `runAutoStep()`，在 `verify` 分支（L505-508）看到 `targetInSnap?.beaten === true`，又调用一次 `settleBattle(targetId, true, '')`，内部再次调用 `DailyNpcScheduler.recordWin(this.runState, targetId)` 并写入第二条「击败 NPC ...」日志。
  3. 在 `RETRY_PASS` 最后一战获胜的场景下，由于第一步 `syncNpcList` 已经把该 NPC 状态改为 `BEATEN`、阶段改为 `COMPLETED`，第二步 `recordWin` 无法再命中 `phase === 'RETRY_PASS' || item.status === 'SKIPPED'`（`scheduler.ts` L390），反而会把这次胜利错误累加到 `item.mainAttempts += 1` 上。
- **复现路径**：
  在 `auto` 模式下进入 `RETRY_PASS` 击败最后一个跳过项并回到地图打开 NPC 列表，观察运行日志会发现同一 NPC 出现两条击败记录，且该 NPC 队列项的 `mainAttempts` 被额外加 1。
- **修复建议**：
  推荐二选一（或同时加固）：
  - 在 `controller.ts` 中，当 `this.settings.mode === 'auto' && this.pendingBattleNpcId` 时，`scanNow()` 不对正在等待结算的 `pendingBattleNpcId` 提前抢跑结算（或先不于 `scanNow` 中直接标 `BEATEN` 跳过 `settleBattle`），统一交由 `settleBattle` 收口；
  - 同时在 `DailyNpcScheduler.recordWin`（`packages/shared/src/scheduler.ts` L386-399）中对 `item.status === 'BEATEN'` 的重复调用做幂等处理，避免重复累加 `mainAttempts` / `retryPassAttempts`。

---

### P2 · 低优先级与工程卫生

#### #7 未追踪目录 `.pnpm-store/` 未列入 `.gitignore`

- **位置**：仓库根目录 `.pnpm-store/`、`.gitignore`
- **问题说明**：`git status -sb` 显示工作区存在未追踪的 `.pnpm-store/` 目录，而 `.gitignore`（共 7 行）未包含该目录。直接 `git add .` 时极易把本地包缓存误提交进仓库。
- **修复建议**：将 `.pnpm-store/` 加入 `.gitignore` 或在提交前移除该目录。

#### #8 设置页两处 UI 同步细节

- **位置**：`packages/extension/entrypoints/options/App.vue` L248-286、L492、L507-520
- **问题说明**：
  1. 侧边栏导航已更新为 `⑤ 26 项 DOM 选择器`（L283），但对应内容区标题仍显示 `<h3>22 项 DOM 选择器覆盖</h3>`（L492）。
  2. 调试日志列表仅在点击「刷新」按钮时加载，首次切入「⑦ 调试日志」标签时 `debugCount` 为 `0`、`debugTail` 为空，容易误以为没有日志。
- **修复建议**：将 L492 标题同步修改为「26 项 DOM 选择器覆盖」；在点击切换至 `'debug'` 导航或通过 `watch(activeSection)` 自动调用一次 `refreshDebug()`。

#### #9 `debugLogEnv` 在页面极早期读取为空时不应覆盖版本记录

- **位置**：`packages/extension/lib/debug.ts` L81-99
- **问题说明**：若 `init()` 触发较早或游戏资源尚未进入 `performance.getEntriesByType('resource')` 导致 `readGameBuild()` 返回 `[]`，当前实现仍会将 `DEBUG_GAME_BUILD_KEY` 覆盖为 `[]`，导致下一次打开页面时误触发 `game-build-changed` 并额外采集一次 `probe`。
- **修复建议**：增加 `if (gameBuild.length === 0) return;` 守卫（或至少不覆盖已有的非空 `previous`）。

#### #10 补打阶段失败重试日志字段打印有误

- **位置**：`packages/extension/lib/controller.ts` L352
- **问题说明**：`settleBattle` 中失败重试日志写死为 `${updated?.mainRetriesUsed ?? 0}/${this.runState.config.maxRetries}`，当处于 `RETRY_PASS` 补打阶段时显示的仍是主循环重试次数。
- **修复建议**：根据 `this.runState.phase === 'RETRY_PASS'` 动态切换显示 `retryPassRetriesUsed / retryPassMaxRetries` 与 `mainRetriesUsed / maxRetries`。

---

## 3. 正向亮点总结

- **五阶段状态机拆解合理**：将原先点击挑战按钮后立刻判胜负的单一等待逻辑拆分为 `teleport → talk → battle → verify`，辅以 `TELEPORT_SETTLE_MS` 与 `TALK_WAIT_MS` 缓冲，从根源上消除了 DOM 异步渲染引起的 350ms 竞态误判。
- **账号识别防抖动准确**：`ensureAccountConsistency` 在 `snap.trainerName` 为空时提前返回（`controller.ts` L176-177），有效避免了传送/对战期间 HUD 隐藏导致向 Hub 上报幽灵 `anon__` 账号的问题。
- **熔断防护语义清晰**：结算面板重复点击时故意仅更新 `lastActionAt` 而不刷新 `autoLastStepAt`（`controller.ts` L410-411），确保点不掉结算框时仍能按预期触发超时熔断。
- **排障可观测性强**：`debug.ts` 的 `probePage` 与 `readGameBuild()` 能够记录选择器命中数/可见数、弹窗 HTML 片段以及游戏前端 bundle 哈希变化，大幅降低了定位 `pokeafk.io` 改版或弹窗结构变化时的排查成本。

---

## 4. 建议修复顺序与验证清单

### 修复优先级顺序

1. **第一批（阻断与核心准确性，P0）**
   - [ ] 修复 `collector.ts` 中 `queryVisible` 为遍历 `safeQueryAll` 返回首个可见元素（#1）
   - [ ] 修复 `controller.ts` 中 `verify` 阶段起算时机，改在 `ensureNpcListOpen` 首次就绪后起算 `VERIFY_WAIT_MS`（#2）
   - [ ] 为 `debug.ts` 增加 `storage.local` 配额异常兜底、旧 `probe` 数量限制与 `flushDebugNow()` 立即落盘（#3）
2. **第二批（状态机鲁棒性与兼容性，P1）**
   - [ ] 补全 `clearPendingBattle()` 状态字段重置，完善 `battle` 阶段二次开战重试与速胜退出检测（#4）
   - [ ] 移除 `selectors.ts` 默认配置中的 `:has()` 语法或拆分为兼容逻辑，修复残留弹窗点击判空（#5）
   - [ ] 消除 `scanNow()` 与 `settleBattle()` 在获胜时的重复结算与日志（#6）
3. **第三批（工程卫生与文案，P2）**
   - [ ] 处理 `.pnpm-store/`（清理或更新 `.gitignore`）（#7）
   - [ ] 修正 `options/App.vue` 选择器标题文案与调试标签自动刷新（#8）
   - [ ] 为 `debugLogEnv` 增加空构建列表守卫（#9）
   - [ ] 修复 `controller.ts` 补打阶段失败重试日志字段（#10）

### 修复后验证清单

- [ ] 运行 `pnpm test`：确认 `@pokeafk/shared` 全部单元测试通过（建议针对 `recordWin` 幂等性补充单测）。
- [ ] 运行 `pnpm typecheck` 与 `pnpm build`：确认三包类型检查及 Chrome MV3 构建无报错。
- [ ] 在测试页面验证：存在隐藏 `.modal` 节点时 `queryVisible` 能准确命中后方可见弹窗；正常击败与战败场景下 `verify` 阶段不会因打开列表耗时误判；触发告警后立即导出调试日志可完整看到最后一条 `alert` 与 `probe`。
