# 扩展调优与登录失败排查调研报告

调研日期：2026-12-15

## 1. 覆盖范围

调研问题分两块：扩展调优（四个方向）和登录失败的故障定位。通过三票交叉验证的 25 条结论只覆盖了其中一部分。

| 问题 | 方向 | 是否有已验证结论 |
|---|---|---|
| 调优 | 扩展性能与稳定性（service worker 生命周期、持久化、定时器节流） | 有 |
| 调优 | Hub 与多窗口（service worker 与本地 WebSocket 的保活） | 部分 |
| 调优 | CDP 输入方案（attach/detach、提示条、后台标签页输入可靠性、Firefox 替代） | 无 |
| 调优 | 调度与选择器健壮性（选择器失效、重试退避、跨天重置） | 无 |
| 登录失败 | 扩展导致登录失败的机制与排查步骤 | 无 |

标记为“无”的部分，本报告不作结论。

## 2. 已验证的结论

来源均为 Chrome for Developers 官方文档，仅适用于 Chrome MV3，不适用于 Firefox MV2 后台页。

### 2.1 service worker 的终止条件（置信度：高）

- 终止条件有三个：空闲 30 秒；单个请求（事件或 API 调用）处理超过 5 分钟；`fetch()` 响应超过 30 秒未到达。
- 事件和扩展 API 调用会重置空闲计时器。
- Chrome 110 起取消了 5 分钟硬性最长存活上限，30 秒是空闲计时而非硬上限。
- Chrome 114 起仅打开端口不再重置计时器，必须在长连接上实际发消息。

来源：
- https://developer.chrome.com/docs/extensions/develop/concepts/service-workers/lifecycle
- https://developer.chrome.com/blog/longer-esw-lifetimes
- https://developer.chrome.com/docs/extensions/develop/concepts/real-time

### 2.2 状态必须持久化（置信度：高）

- service worker 终止后全局变量丢失，任务队列、当日进度等状态要以存储 API 为事实来源。
- 首选 `chrome.storage`，`storage.session`、IndexedDB、CacheStorage 也可用；Web Storage 在扩展 service worker 中不可用。
- 即使做了保活，也要按随时可能被意外终止来设计。

来源：
- https://developer.chrome.com/docs/extensions/develop/concepts/service-workers/lifecycle
- https://developer.chrome.com/docs/extensions/develop/migrate/to-service-workers
- https://developer.chrome.com/blog/longer-esw-lifetimes

### 2.3 worker 内的定时器（置信度：高）

- `setTimeout`/`setInterval` 会在 worker 终止时被取消，延时或周期任务应改用 Alarms API，监听器在脚本顶层注册。
- alarms 有最小周期限制（Chrome 120 起为 30 秒），短于该间隔的定时不能等价替换。

来源：
- https://developer.chrome.com/docs/extensions/develop/migrate/to-service-workers

### 2.4 WebSocket 保活（置信度：高）

- Chrome 116 起，WebSocket 上的消息收发会重置空闲计时器；仅保持连接打开不够，30 秒窗口内必须有消息往来。
- 消息可由 Hub 或扩展任一方发出。官方示例是连接打开后每 20 秒发一条 keepalive，并在 manifest 中设 `minimum_chrome_version` 为 116。
- Chrome 116 之前，即使连接打开，30 秒内无其他扩展事件，worker 也会被终止并断开连接。
- 心跳只影响空闲计时，5 分钟单请求与 30 秒 fetch 的终止条件仍然适用。

来源：
- https://developer.chrome.com/docs/extensions/how-to/web-platform/websockets
- https://developer.chrome.com/docs/extensions/develop/concepts/service-workers/lifecycle
- https://developer.chrome.com/docs/extensions/develop/concepts/real-time
- https://developer.chrome.com/docs/extensions/develop/migrate/known-issues

### 2.5 Hub 无法唤醒已终止的 worker（置信度：高）

- Chrome 不能因扩展之外发起的 WebSocket 连接唤醒扩展，重连必须由扩展侧发起。
- 用 alarms 或内容脚本的 runtime 消息作为唤醒途径是验证过程中的补充说明，未单独验证。

来源：
- https://developer.chrome.com/docs/extensions/develop/concepts/real-time

### 2.6 debugger 会话保活（置信度：高）

- Chrome 118 起，通过 debugger API 创建的活动调试会话会让 service worker 保持存活。
- detach 或用户取消提示条后保活消失，这一点是依据“活动会话”一词作出的推论，未找到官方直接说明。

来源：
- https://developer.chrome.com/docs/extensions/develop/concepts/service-workers/lifecycle
- https://developer.chrome.com/docs/extensions/develop/migrate/known-issues

### 2.7 官方对保活的态度（置信度：高）

- Chrome 不计划支持常驻 service worker，也不支持一般扩展无限期保活；靠周期性调用扩展 API 的持续保活只对企业/教育受管设备明确允许。
- 因业务需要维持有消息往来的 WebSocket 属于官方文档描述的正常机制。这一区分是对两页措辞差异的解读，未查到实际执法案例。

来源：
- https://developer.chrome.com/docs/extensions/develop/migrate/to-service-workers
- https://developer.chrome.com/docs/extensions/develop/migrate/known-issues
- https://developer.chrome.com/docs/extensions/develop/concepts/service-workers/lifecycle

### 2.8 隐藏标签页的定时器节流（置信度：中）

- 隐藏标签页中，常规节流下每秒检查一次定时器。
- 页面隐藏超过 5 分钟、定时器链计数达到 5、页面静音至少 30 秒、未使用 WebRTC 四个条件同时成立时进入强力节流，每分钟只检查一次。
- 另有 Chrome 57 起的预算制节流：页面进入后台 10 秒后受 CPU 时间预算限制。

置信度为中的原因：
- 四条件一条的投票为 2 比 1，其余为 3 比 0。
- 文章分别写于 2017 和 2021 年，当前阈值可能已变（验证时有人指出宽限期可能已缩短，但未能核实）。
- 原文未直接提及内容脚本，推到内容脚本属于合理延伸。

来源：
- https://developer.chrome.com/blog/timer-throttling-in-chrome-88
- https://developer.chrome.com/blog/background_tabs

## 3. 对照代码的调优点

以下为走查代码得出的判断，不是调研结论，未实测。按影响从大到小排列。

### 3.1 后台窗口可能误触发超时熔断

- 位置：`packages/extension/lib/controller.ts:600`，配合 `:263` 的 350 毫秒防抖和 `:278` 的 2 秒轮询。
- 现状：熔断条件是 `now - autoLastStepAt > stepTimeoutSec`，默认 45 秒（`packages/shared/src/presets.ts:28`）。`tick` 完全由页面定时器驱动。
- 影响：标签页进入强力节流后定时器每分钟才触发一次，两次 `tick` 的间隔本身就超过 45 秒，自动流程会报“超过 45 秒未推进”并暂停。
- 前提：2.8 的节流条件在当前 Chrome 版本上仍然成立，且游戏页面被隐藏或最小化超过 5 分钟。
- 方向：熔断按“实际执行过的 tick 次数”或“扣除节流间隔后的时间”判断；或在 `document.visibilityState` 为 `hidden` 时放宽阈值。

### 3.2 Hub 离线时退避不生效

- 位置：`packages/extension/entrypoints/background.ts:45`、`:181`。
- 现状：`scheduleReconnect` 做了指数退避，但每次 `PUSH_REPORT`（内容脚本至少每 5 秒一次，`controller.ts:376`）都会直接调用 `ensureWebSocket`，连接为空时立刻新建。
- 影响：Hub 没启动时，每个窗口约每 5 秒重连一次并再发一次 HTTP 上报，退避形同虚设。
- 方向：`ensureWebSocket` 在退避期内直接返回。

### 3.3 所有游戏页被节流时 Hub 连接会抖动

- 位置：`packages/extension/entrypoints/background.ts:139`。
- 现状：前台有游戏页时，5 秒一次的上报既是 runtime 消息又是 WebSocket 消息，worker 不会空闲，相当于已有心跳。
- 影响：只有当所有游戏页都被节流到每分钟一次时，worker 才会在两次上报之间被回收，连接断开后靠 1 分钟 alarm 重连，工作台上表现为在线状态抖动、Hub 下发的命令最长延迟约 1 分钟。
- 方向：在 worker 内对已打开的连接加 20 秒心跳。

### 3.4 未声明最低 Chrome 版本

- 位置：`packages/extension/wxt.config.ts`。
- 现状：没有 `minimum_chrome_version`。
- 影响：WebSocket 保活需要 116，debugger 保活需要 118，低版本上行为不同。
- 方向：声明为 118。

### 3.5 走查后排除的问题

- CDP 的 `canceledByUser` 只存在内存里：内容脚本侧收到 fatal 错误后本次运行已整体回退 DOM 模拟（`packages/extension/lib/inputDriver.ts:167`、`:205`），点「开始」本来就会重置，worker 重启丢失该集合没有实际影响。
- `lastKnownReport` 只存在内存里：有 `loadLastReport` 从存储兜底（`background.ts:144`）。
- 运行状态：每次变更都写 `chrome.storage.local`（`packages/extension/lib/storage.ts`），符合 2.2。

## 4. 登录失败

调研没有给出可用结论。走查代码能确定的事实：

- 扩展只申请了 `storage`、`alarms`、`notifications`、`debugger`，没有 `webRequest` 或 `declarativeNetRequest`，改不了登录请求的请求头或 Cookie。
- 内容脚本匹配 `https://pokeafk.io/*` 全站，登录页也会被注入悬浮窗、DOM 监听，并每 5 秒向 Hub 上报一次页面快照。
- 「进页自动开始」默认关闭（`packages/shared/src/presets.ts:21`）。未运行时扩展在登录页不派发任何点击或按键。
- 自动模式运行中若检测不到训练师名称且地图未打开，会报“未检测到登录态”并暂停，同时断开调试器（`packages/extension/lib/controller.ts:765`、`:344`）。
- 调试器空闲 3 分钟才自动断开（`packages/extension/lib/cdpInput.ts:16`）。如果运行中途掉线并跳到登录页，且上一条不成立（例如处于任务或捕捉模式），登录时调试器可能仍处于附加状态。这对站点登录是否有影响，没有依据，未验证。

判断办法：在 `chrome://extensions` 停用本扩展后再登录一次。

1. 停用后能登录：问题在扩展，结合站点返回的错误信息和插件设置页「⑦ 调试日志」定位。
2. 停用后仍然失败：属于站点对账号或环境的限制，不是扩展的 bug，走站点的申诉或客服渠道。

## 5. 未覆盖的问题

以下问题没有通过验证的结论，需要另行调研：

- `chrome.debugger` 的 attach/detach 生命周期、多标签页并发限制、提示条取消后的处理。
- 后台或被节流标签页中 CDP Input 事件是否可靠。
- Firefox 上没有 `chrome.debugger` 时的替代方案。
- 第三方 SPA 页面的选择器失效检测与降级、状态机重试退避与幂等、跨天重置与中断恢复。
- 内容脚本轮询与 MutationObserver 的开销对比、内存与 CPU 排查方法。
- 从 service worker、内容脚本还是 offscreen document 发起 Hub 连接的取舍，多客户端状态聚合的一致性。
- 已安装扩展导致网站登录请求失败的机制与系统排查步骤。
