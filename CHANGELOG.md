## 0.5.79 — 2026-11-30

适配基线 0.13.2 → 0.14.1

- 对账结果：路由集合 26 条完全相同（无新增/删除）、`/api/state` 的返回对象逐字节相同、`toPublicSession` 相同、`agentMessage` 处理未改、runtime 动作与 SSE 帧集合未变。
- 0.14.1 新增的 `type` 取值（`assistant`/`part`/`snapshot`/`call`/`result`）都来自 provider 适配层，不经过手机消费的 `/api/sessions/:id/stream`。

## 0.5.78 — 2026-11-23

思考条目：流式中铺内容，结束后收成头部

- `ThinkingCard` 在 `streaming` 时直接渲染思考正文（`maxLines = 8`），本次思考结束落回单行头部预览；组外「思考过程」卡不受影响。

## 0.5.77 — 2026-11-23

运行中过程组的思考归位：

- 流式中「正在生成的这段思考」作为组的最后一步，正文仍在组外；之前的实现里它只活在 live 行，于是运行中组里只剩工具，跑完才补齐。

## 0.5.76 — 2026-11-23

过程组里的思考行默认露出内容开头（与网页版一致）：

- 组内每条思考显示 `🧠 1/4 · 第一行内容…`（单行省略），不再只有计数；点开仍是浮窗全文。

## 0.5.75 — 2026-11-23

适配桌面端 0.13.2（0.13.0 → 0.13.2 对账）：

- 修订：过程组组头计数对齐网页版——只有思考、没有正文的条目也算一段「中间回复」（💬），工具只显示主类别图标加总数，不再按类别拆成多枚 chip。
- 路由：新增 `GET /api/ping`（`{name,version,host,os}`）；无删除、无改名。
- `/api/state` 新增 lite 客户端分支：只对 `User-Agent: Go-http-client/*` 返回精简快照，其余 UA 直接 `return false` 落到原实现；手机端 okhttp 不受影响。
- `toPublicSession`、`getState()`、`createSessionDraft` 逐字节相同；runtime 动作集合无新增；SSE 帧类型相同。
- `resolveSendAgentMessage` 仍是「无 remoteExtensions 就原样使用 agentMessage」——本机会话走这条，计划/目标模式不受影响。
- `HostCompat.BASELINE` 升到 `0.13.2`，低于它的宿主会提示升级。
## 0.5.74 — 2026-11-21

工作区面板可以左右滑动换页：

- 四个分页（待办 / 改动 / 文件 / 子任务）放进 `HorizontalPager`，跟手滑动、带速度惯性，页间 12dp 间隔。
- 换页时旧页淡出、新页淡入并放大到 100%（偏移 1 格时 alpha 0.45、scale 0.95），滑到一半是两页各半透明。
- 顶部的液态玻璃胶囊跟手移动（拖动中读 `currentPageOffsetFraction`，不打动画），松手后由弹簧接上；点胶囊则内容页 `animateScrollToPage` 过去。
- `isScrollInProgress` 守卫双向联动，避免「pager 改 tab、tab 又命令 pager」的自激抖动。
- 修订（第三版）：点击改为「设目标 + 在独立 scope 里滚动」，滚动中不回写 `tab`（回写用 `pager.settledPage`）；隔项点选不会再因为中途 `currentPage` 变化取消动画而卡在两项之间；位移动画去掉 overshoot（`FastOutSlowInEasing`）。
- 修订（第二版）：胶囊位置改为只由 pager 的连续位置驱动（`currentPage + currentPageOffsetFraction`），去掉自带的 Animatable 追格逻辑，拖动与点按都连续移动；拉伸由「离最近一格的距离」决定，不再 `snapTo(1f)` 硬撑。
- 修订：拖动时把胶囊的动画值直接钉到实时位置，松手那一帧不再「跳回旧格再滑过去」；水滴拉伸只在点按跳格时触发，拖动收尾不撑开。
## 0.5.73 — 2026-11-21

工作区面板的分段条改成液态玻璃：

- 选中项是一枚磨砂玻璃胶囊（半透明主色渐变 + 1dp 高光边 + 外投影），不是纯色块。
- 切换时胶囊先横向撑开到 114%，再沿水平方向流到新格，最后用 `EaseOutBack` 过冲回弹；全程 340ms，没有硬切与闪烁。
- 文字画在胶囊之上、不参与任何透明度变化，选中用 `onSurface` + SemiBold，未选中 `onSurfaceVariant`。
- 动画值只在 `drawBehind` 里读（绘制阶段重绘），布局与文字不随之重组；点按仍是 `indication = null`，不会先闪一层灰。
- 说明：Compose 没有 backdrop blur，`Modifier.blur` 只会糊掉自身内容，所以玻璃是渐变+高光模拟出来的。
## 0.5.71 — 2026-11-21

四条「数据看起来丢了」的修复（架构复检的中等项里挑的）：

- **消息列表不再「发出去又消失」**：重拉历史原本整页替换，会把还没落盘的本地气泡一并抹掉；现在按文本尾巴对账，已落盘的交给真实记录，其余继续留着等落盘。
- **插队发送被拒会把气泡撤掉**：宿主不在跑 / 不支持 steer 时，本地气泡原本留在列表里、用户以为已发出；现在撤掉并显示原因。
- **单条坏消息不再让整页变空**：`messages/page` 原本整页严格解码，一条字段漂移就整页失败、界面显示成「连不上宿主」；改成逐条解码（失败的那条跳过）。
- **设备清单解析失败不再被覆盖成空表**：原来解码失败返回空列表，之后任何改名 / 配对 / touch 都会拿空表回写；现在返回 null、调用方不回写。
- **搜索不再停在旧结果**：提示词搜索原本「正在加载就直接 return」，清空关键字 / 换分类时列表不动；改成序号守卫，新请求顶掉旧请求。
- **文件 diff 不串内容**：快速点两个文件时只允许最后一次落地（原本会「标题是 B、内容是 A」）。
- **提问通知与完成通知分开 id**：静音「回复完成」的人不会再把「它在等你回答」一起顶掉。
- **看护服务启动失败不再静默**：Android 12+ 后台限制导致的失败会记一行 Log。
- **退后台不再每 5 秒打一次 `/api/state`**：回前台先补一次再续轮询。
- **结算完才放开「发送」**：原来 `sending` 在收尾第一行就置 false，连发两条时 `resetTurnClock` 会把上一轮还没结算的秒表清零（统计行串台）。
- **后台暂停不再把半轮计成结束**：`onAppBackground` cancel 协程后宿主那轮还在跑，现在跳过结算（回前台重拉）。
- **状态缓存与统计存储加了锁**：`StateCache` 的读写和 `TurnStatsStore` 的内存表都可能被 IO 侧协程碰到（裸 `mutableMapOf` 并发写会偶发丢会话）；`TurnStatsStore` 的「是否读过盘」改用独立标志，不再用「内存非空」判断（空盘时每次重读、升级后旧统计丢失）。
- **本机模板与本地气泡的 key 不再撞**：提示词模板 id 改用 uuid 尾段，本地气泡 key 加自增序号（同一毫秒连发两条会触发 `Key was already used`）。
- **删光快捷消息后种子会复活**：`read()` 用 `items.ifEmpty { SEED }`，「没存过」与「存了空」分不开；现在只有从没存过才给种子清单。
- **文件树 / 改动列表的 key 加分隔符**：`"ab"+"c"` 与 `"a"+"bc"` 原来会撞成同一个 key。
- **模型清单拉失败不再静默**：不影响新建会话（不带模型＝跟随电脑端默认），但会提示一句原因。
- **缓存命中率拉不到会提示**：仍不挡住上下文用量（显示 `—`），但会弹一句原因，不再让人以为这台机器没有缓存。
- **粘贴图片改到 IO 线程解码**：几 MB 的图原来在主线程解，粘贴时会卡住输入框。
- **流式统计从每秒一次降到 2 秒**：宿主只在落一步时结算 perf，1 秒一次纯属白打。
- **设置页不再静默显示别的设备**：传入的 deviceId 找不到时置空（显示「未选择设备」），原来会回退到第一台，地址、用量、会话数全是别人的。
- **`DiffController` 的行为测试**（3 条，含「快速点两个文件只保留最后一个」）：拆分出来的 controller 之前只有纯函数测试。

单测 454 条全绿。
## 0.5.70 — 2026-11-20

聊天页开始瘦身（第一步，行为不变）。

- **浮层开关收进一个容器**：`ui/chat/ChatScreen.kt` 里 18 个散落的
  `var showXxx by remember { mutableStateOf(false) }`（提示词面板、附件、模型、思考档位、
  历史、更多菜单、权限、安全等级、上下文、导出预览、消息动作、详情浮窗、自由复制、跳转/闪烁高亮……）
  收进 `private class ChatOverlays`，主函数只留一行
  `val overlays = remember { ChatOverlays() }`。
- 为什么不做成 ViewModel 状态：这些开关描述的是「这一屏上开着什么」，
  换会话、转屏重建时本来就该重来一次；放进 ViewModel 会让「切走再切回仍然开着」变成新语义。
- 下一步是把 14 个 sheet 的挂载也搬出主函数（`ChatScreen` 目前单函数仍有 900+ 行），
  再拆 `ChatViewModel` 的工作区 / 提示词 / 翻译三块。

`ChatViewModel` 与 `ChatScreen` 的结构拆分：浮层开关集中到 `ChatOverlays`、8 个浮层挂载搬进 `ChatOverlayHost`、差异/工作区/本机模板/提示词库各拆成独立 controller。


## 0.5.69 — 2026-11-19

计划 / 目标模式不再污染聊天记录，提示词面板接上电脑上的模板。

- **`agentMessage` 通道**：桌面端 0.13.0 起 `/api/sessions/:id/prompt` 与 `/api/chat` 都认
  `agentMessage`（上限 64 KB）。计划 / 目标模式改成 `message` = 你打的那句话、
  `agentMessage` = 标记 + 指令，落盘的消息里不再有 `__PI_DECK_PLAN_MODE__`。
  老宿主会忽略这个字段（退化成一条普通消息），0.5.68 及更早落盘的老消息仍由
  `ComposerModePayloads.displayText` 剥标记。宿主还有个守卫：会话没注入
  `pi-deck-plan-mode.ts` / `pi-deck-goal-mode.ts` 时会丢掉标记并回退成 `message`，不会报错。
  `/` 开头的斜杠命令不套模式（和桌面端一样）。
- **桌面端提示词模板**：提示词面板加第三段「桌面端模板」，读 `GET /api/prompt-templates`
  （pi 的 `~/.pi/agent/prompts` 与项目内 `.pi/prompts`，桌面端 0.13.0 起）。点一条先展开正文
  再插入；老宿主没有这条路由时给一句「宿主 0.13.0 起才有」，不当成「没有模板」。
- **适配基线升到 0.13.0**：0.11.3 → 0.13.0 的差异都对过账（新增 `/api/agents`、
  `/api/prompt-templates`，`/api/state` 多 `sessionAgentBindings`，runtime 动作 12 → 21），
  会话投影 / 消息分页 / SSE 帧 / 建会话参数都没变。

## 0.5.68 — 2026-11-19

输入框能切「正常 / 计划 / 目标」了。

- 输入区左下角加了模式胶囊（只在聊天页）：正常、计划、目标，占位提示跟着换。
- 计划模式：先只读分析，要求 agent 输出以 `Plan:` 开头的编号计划；出来后输入框上方出现
  「计划已生成，确认后执行」和「执行计划」按钮，点了切回正常模式再发一轮。
- 目标模式：围绕一条目标自动连续推进（桌面端的 `GOAL` 轮次横幅本来就认得）。
- **限制**：宿主的 Web 接口没有 `agentMessage` 通道（那是桌面端的隐藏载荷），所以这两个模式
  的指令是拼进用户消息里发出去的 —— 落盘的消息会带 `__PI_DECK_PLAN_MODE__` 那一段，
  手机气泡里已经剥掉，只见你打的那句话；在桌面端打开同一会话仍能看到完整指令。

## 0.5.67 — 2026-11-16

新建会话能选安全等级了。

- 首页新会话面板加「安全 X」胶囊（只对 pi 后端显示）：选项来自宿主的 `/api/state` 的
  `security.levels`（实测本机三档：关闭 / 标准 / 严格），带每档的说明；第一项是「跟随电脑端默认」，
  副标题写明电脑端当前是哪一档。
- 宿主没有「创建时带等级」的参数（`POST /api/sessions` 只吃 projectId / backend / acpToolId /
  model / thinkingLevel），所以选中的等级在会话建好之后调
  `POST /api/sessions/:id/security-level` 落下去；设失败不挡住建会话，只提示一句。
- 与 DSH 的权限预设是两套机制（`privilegeControlFor`）：dsh 走 `permissionPreset`，acp 没有这一层。

## 0.5.66 — 2026-11-16

流式显示从「纯文本渐显」升级成「边来边排版」，并补上后台省电。

- **增量修复渲染**（`data/StreamingMarkdown.kt`）：未闭合的 ``` 代码块、奇数个行内反引号 / `**`、
  「表头 + 第一行数据但缺分隔行」的表格，先补成能解析的样子再交给 `MarkdownCache`；解析在
  `Dispatchers.Default` 上做，只在「新增 ≥80 字」或「距上次 ≥400ms」时触发，失败退回纯文本。
  流式期间代码块/表格/加粗**当场生效**，不再等一句说完。
- **只解析写完的段落**（`stablePrefixLength`）：正在长的那一段按纯文本逐帧画，写完的段落才
  交给解析器。第一版把「可见文本」整段拿去解析、解析结果当画面，于是文字只在每次解析时前进一次
  —— 用户看到的是「一大块一大块出现」，这一版修掉。
- **32ms 合帧**：`LIVE_PUBLISH_INTERVAL_MS` 16 → 32，重组次数减半；平滑交给逐帧渐显（60 字/秒）。
- **▍ 光标**：流式期间跟在已露出的文字后面，收尾消失。
- **链接能点了**：行内 `[文字](https://…)`、`<https://…>`、裸 `https://…` 走系统浏览器；
  `file://` / 本地路径 / 相对路径在手机上打不开，点一下是把目标复制到剪贴板（`LinkAnnotation.Clickable`）。
- **后台省电**：退到后台 30 秒仍挂着这一轮，就停收实时帧（省电，也避开系统掐断后半路卡住）；
  回前台自动补拉历史并续订阅，提示「进度已同步」。

## 0.5.65 — 2026-11-16

- 过程组里的文字前缀换成图标：思考用「脑」、中间回复用「对话」，`3/7` 这类计数留在图标右边。
- 工具图标不再自己猜：`data/ToolCategory.kt` 逐条照搬桌面端的 `EXACT_CATEGORY` / `PREFIX_CATEGORY`（`*_inspect` 算检索、`terminal_` 算命令、`subagent_` 算子代理），图标按桌面端 `CATEGORY_ICONS` 一一对到 Material（读文件 `Description`、读图 `Image`、搜索 `Search`、写文件 `NoteAdd`、编辑 `Edit`、命令 `Terminal`、代码 `Code`、联网 `Language`、子代理 `AccountTree`、计划 `Checklist`、提问 `Forum`、其它 `Build`）。
- **流式更顺**：流式期间 `MarkdownText` 只做纯文本布局（不解析 Markdown）。实测宿主一条 `text-delta` 只有 3~4 个字（127 条 / 454 字，p50 间隔 **0ms**、p90 87ms），直接铺屏就是「一字一字蹦」；现在由 `data/StreamReveal.kt` 的 `nextReveal()` 按 60 字/秒匀速放出、积压超 160 字自动快放到 900 字/秒，收尾那一刻再整段换成排好版的 Markdown。
- 组头也不再写「执行过程 🔧13 💭11 💬10」：结束态改成「工具类别图标 ×次数 · 🧠思考数 · 💬中间回复数」，按次数倒序取前三类；运行中保留「正在运行命令 + 参数摘要」（那时候要看的是它在干什么）。
- 顺手把中间回复那行的 emoji「💬」也换成图标，字号统一 14dp。

## 0.5.64 — 2026-11-16

- 修：长任务跑着跑着冒出「已停止接收这一轮」。静默看护原来 3 分钟没帧就 `cancel` 接收协程，而工具执行期间宿主本来就不产出增量。现在超时后先查一次 `runtime/state`：那一轮还在跑就重置计时继续等（并在输入区上方提示「宿主还在跑这一步」），只有宿主确实不在跑了才收摊；问不到运行态（网络抖）给两次机会再判。

## 0.5.63 — 2026-11-15

- 修：再问一次之后，上一轮的回答会被折叠进这一轮的过程组。根因是 `buildChatRows` 把整个会话当成一轮来算「最后一段正文」；现在只在**最后一条用户消息之后**找最终回答，之前的每一轮各自保留自己的正文。
- （0.5.62 已发布的内容不变：一轮一个过程组 + 中间回复 💬N、未闭合 `<thinking>` 归思考、流式时只有 live 那条算正文。）

## 0.5.62 — 2026-11-16

**宿主塞给模型的内部注入，手机上不再当聊天内容画出来。**

宿主把 pi 的 `custom_message` / `custom` 条目投影成 `role="system"` 的消息，`meta.type="customMessage"`
带一个 `meta.display`：`display:false` 是「给模型看的内部上下文，别画」。桌面端按这个字段过滤，
手机端从来没看它 —— 于是目标模式的 `Continue the current goal. Rounds used: 0/32`、
guard-replay 包着的上一轮思考（`<think-replay>…</think-replay>`）整段铺在聊天流里，一次几百行。

- `data/Timeline.kt` 新增 `ChatMessage.isInternalOnlyMessage()`：`customMessage` 只在
  `meta.display == true` 时才画；`customEntry` 按桌面端同一条规则 —— 内部前缀
  （`subagents:` / `pi-deck-` / `codemode-`）和没有 `customType` 的一律不画，其余扩展输出照常显示。
- 普通的 `system` 消息（宿主自己写的「重启了运行时」这类）不受影响。
- 收尾那条回答如果也带思考，这段思考并进紧邻的过程组（`ui/chat/ChatRows.kt` 的 `buildChatRows`）：
  桌面端同一个回合的思考全算在组里（组头「思考 ×4」），手机上最后一段以前掉到组外，
  变成组下面一张孤零零的「思考过程」卡。组内条目的 key 用 `<msgKey>-think`，不会和原消息撞。
- 运行中那张「思考（进行中）」不再把整个回合的思考拼在一起：`ReplySnapshot.latestReasoning` 只取最近一段
  （`data/ReplyMerger.kt`，`Timeline.kt` 的 live 行用它）。前面几段在过程组里已经各有一张卡。
- 内部标签改成**按词根**判（PR #1）：`INTERNAL_TAG_ROOTS = ["think", "guard", "internal", "pi-deck"]`，
  `VISIBLE_THINK_TAGS = {"thinking", "think"}`；`<think-replay>` / `<think-frag>` / `<guard-note>` 整段丢，
  不再靠一张名单追宿主的新名字。`isInternalOnlyMessage()` 先看 `meta.display == false`。
- 思考字段统一过 `thinkingFieldText()`：剥标签壳、内部整段丢弃，纯文本原样保留
  （不能只用 `splitThinking().second`，没有标签时那项是 null）。
- 修 `splitThinking` 的游标 bug：上一条 `<thinking>` 还没闭合又来了新的开标签时，旧实现把**标签本身**
  抄进正文、还把同一段内容重复一遍（真实样本：一条消息 12 个开标签、4 个闭标签，正文里因此露出
  `<thinking>` 标签头）。现在 `cursor` 始终停在标签外侧，正文里不会再出现任何内部标签。
- 未闭合的 `<thinking>` 改成**按桌面端口径留在正文**（桌面只删成对的整块，落单的由 markdown 吃掉标签、
  内容照显示）：这样正文看起来和 Web 端一致，思考卡里只留真正成对的思考。内部词根
  （`think-replay` / `think-frag` / `guard-*`）落单仍然整段丢。
- 单测 400 → 409（`TimelineTest` 9 条 + `ChatRowsTest` 2 条）。
- **0.5.61 的「一个节点只留一张卡」撤回了**：把思考折进正文卡头在实际会话里更难读（用户反馈「非常糟糕」），
  恢复成「思考卡 + 正文」两块，`ThinkingCard` 的点击仍然开浮窗。
- 0.5.60 的 `<think-replay>` 拆分仍然保留：别的后端把思考拼进正文时还是要收进思考块。
- 中间回复（过程里说过、又被后面正文顶掉的段落）按成对 `<thinking>` 的边界切开：最后一段当最终回答，前面的收进过程组，组头摘要多一项「中间回复 ×N」，组内是 💬 行（点开看全文）。


## 0.5.61 — 2026-11-15

**一个节点只留一张卡：思考收进卡头，正文就是卡的主体。**

- 之前同一条回复被劈成「思考卡」和正文两块，读起来像两条消息；现在合成一张
  （`ui/chat/ChatScreen.kt` 的 `AssistantBlock` + 新 `ThinkingHeader`）：卡头一行「思考 · 123 字 ▸」，
  点开在**卡内**展开（高度封 260dp，内部滚动），右边那个按钮仍然打开浮窗（翻译/复制全文在那里）。
- 没有思考的节点不加卡壳（纯正文照旧铺开），工具卡仍各自独立。
- 单测仍是 393 条（纯界面改动，逻辑没动）。

## 0.5.60 — 2026-11-15

**目标模式（goal mode）在手机上不再把「记账行」和「重放的思考」当正文铺开。**

- 正文里的 `<think-replay>…</think-replay>`（宿主把上一轮思考回灌时用的包装，之前只在
  `<thinking>` 上做过拆分）现在会被收进思考块：折叠时它跟着过程组一起收起，不再顶着标签糊在回复里。
  孤立的 `</think-replay>` 只去掉标签、内容留在正文 —— 否则会把用户真正要看的那段吞进思考。
  顺带认 `<think>…</think>`（DSH 一类后端）。
- 目标模式每轮注入的 `Continue the current goal.` / `Rounds used: 0/32` /
  `If done, write GOAL_COMPLETE.` / `[GOAL MODE ACTIVE] Round: 1/32` 收成**一条小横条**
  （`data/GoalMarker.kt` + `GoalModeBanner`）：单行、淡底、左边一个点，超长省略。
  只在整行命中时才摘，正文里顺口提到 "Round:" 的句子不动。
- 单测 387 → 393（`GoalMarkerTest` 6 条 + `TimelineTest` 4 条）。

## 0.5.59 — 2026-11-12

**工程收尾：取消语义、重连外壳、匿名运行时台账、草稿键。**

- `data/Cancellation.kt` 的 `attempt { }` 取代 `runCatching { }`（36 个文件、120 处）：
  协程被 cancel 时不再被吞成「静默失败」，`catch (e: Exception/Throwable)` 的 44 处也先放行
  `CancellationException`。之前的表现是「点了停止还在跑」「退出页面后又弹一条错误」。
- `data/Reconnect.kt`：聊天页看护流与会话列表 `/api/events` 两份一模一样的重连循环合成一份
  （`reconnectDelay` / `nextBackoff` 有单测）；服务端正常收尾也算一轮失败，不会退化成 1.5 秒一次的忙循环。
- `data/EphemeralRuntimes.kt`：并行问询与浮窗翻译的匿名运行时（`noSession`，不落盘）收成一本台账，
  卸运行时统一走 `stopScope` 而不是 `viewModelScope`（`onCleared` 里用 viewModelScope 发的请求一条都发不出去）。
- `data/SessionKey.kt` + 草稿箱：草稿的键从 `sessionId` 变成「设备 + 会话」，换一台电脑配对后不会串台。
- CI 的 `actions/*` 从 v4 升到 v5（runner 已经在 Node 24 上跑 v4 了，只是告警）。
- Robolectric / Compose UI 测试**没做**：本机 Gradle 缓存里没有 `org.robolectric`（离线构建拉不到），
  要先联网 `./gradlew :app:dependencies` 下一次依赖才谈得上，写在 README 的「还没做」里。
- 单测 383 条（新增 16：取消语义 4、重连 8、草稿键 4）。

## 0.5.58 — 2026-11-12

**工作区「子任务」页补上耗时。**

- 子代理行展开后多一段：跑着的显示「已跑 30 秒」，完成的显示「耗时 1 分 5 秒」，按宿主给的
  `startedAt` / `completedAt` 算；两个时间戳都缺就整段不写（不写「0 秒」占位）。
- 这版一度想再加一个「子代理」独立面板，复查发现右侧工作区面板的「子任务」页早就是这份数据，
  已撤掉那个重复入口 —— 入口还是原来那个（右上角菜单 → 工作区 → 子任务）。
- 单测 372 条（新增 6 条：耗时文案的完成 / 跑着 / 超一分钟 / 缺时间戳 / 时钟回拨）。

## 0.5.57 — 2026-11-12

**架构检查里剩下的「轻」4 条。**

- 提示词模板 / 快捷消息改成 JSON 存：以前把换行折成字面 `\n` 再读回来，
  模板里写 JSON、正则、C 转义示例时会被改成真换行（而且改不回去）。老数据仍能读，下次保存换新格式。
- AI 提问卡上勾的选项与多选状态改成 `rememberSaveable`（带 saver）：转屏 / 进程被系统回收后不再只剩草稿。
- 通知权限只在第一次启动问一次，不再每次冷启动都走一遍请求；通知被系统关掉时，设置页「通知」那一节会
  直接显示一行红字 + 「去打开」按钮（跳到本应用的通知设置页）。
- 抽屉「活动」段那 5 秒轮询跟生命周期走（`repeatOnLifecycle(RESUMED)`）：App 退到后台不再空打宿主。
- 单测 366 条（新增 4 条：字面 `\n` 往返、老格式迁移）。

## 0.5.56 — 2026-11-11

**架构检查里剩下的「中」13 条，逐条修掉（没有新功能）。**

- 会话流断线退避真的生效了：以前正常关流（404 / 服务端收尾）会把退避归零，实际是恒定 1.5s 一次的重连；
  现在 1.5s → 15s 封顶，连续 3 次失败写一句「正在重连」。
- 重新配对（换主机 / 换令牌）之后，会话流、列表页推流都会自己重取连接：以前那条协程一直拿着启动时的旧令牌打 401。
- 重连重放从 `tool-output` 那一段开始时，工具卡不再永远停在「正在执行」（缺 input 也把结果建出来）。
- SSE 三条通道（`/api/chat`、`/api/sessions/:id/stream`、`/api/events`）带上 HTTP 状态码，401/403 能走授权失效提示，
  不再统一降级成「未知错误」。
- `pendingUiRequests[].options` 改吃 `JsonElement`：宿主对单题也给 `{label,value}` 时，不会整份 `/api/state` 解码失败。
- `UpdateCenter` 的状态只在主线程写、并发闸门换成 `AtomicBoolean`：设置页不会再卡在「正在检查…」。
- 设备清单的「读-改-写」收进同一个事务（并发改名/新增不再互相覆盖）；配对成无鉴权时会把旧令牌清掉。
- 看护通知的会话标题按 `deviceId|sessionId` 存（两台设备不再串台）；拉取失败的轮次不再被当成「空闲」，
  也不会再报一句假的「回复完成」。
- 会话状态灯按设备分开记：两台设备上同一个 `sessionId` 不再互相覆盖。
- 列表页推流断了会自己重连（以前只 catch 一句注释，注释里说的「轮询兜底」并不存在）。
- 首页回到前台会刷新（20 秒内不重复拉）：从聊天页返回不再看到进 App 那一刻的快照。
- snackbar 改成一次性事件流：提示显示期间再出现的同一条失败不会再被丢掉。
- `MarkdownCache` 解析挪到锁外、容量 32 → 8：长消息首次渲染不再把同一帧里其它消息一起堵住。
- 单测 362 条（新增：两台设备同 id 不串台、缺 input 的 output 帧仍建卡）。

## 0.5.55 — 2026-11-11

**一轮架构检查里挑出的七处「偶发」，逐条修掉。**

- 翻页与整页重拉共用一个序号闸门（`loadOlder()` 以前自己不看序号）：交错时同一条消息会进两段，
  撞上 LazyColumn 的 key 直接闪退。
- 「按停止后的补拉」真的会执行了：`send()` 的收尾在 `NonCancellable` 里调的是
  `viewModelScope.launch` 版本，而那时 scope 早就取消了。抽成 `refreshHistoryNow(seq)` 直接调。
- 切走会话 / 关页面时，两个匿名运行时（并行问询、翻译）都会卸掉：以前停止请求走已取消的 scope、
  且 `askTarget` 依赖宿主回传 `agentId`（不回就整段跳过），翻译那个干脆没有清理点。
  收尾改用独立的 `cleanupScope`，会话一建出来就先登记目标。
- 全屏看大图不再糊、也不再 OOM：以前缩略图与 1600px 大图共用同一个缓存键
  （先滚列表点开永远是 512px 的放大图；先点全屏则 1600px 写进按「24 条」算容量的缓存，约 180MB）。
  现在大图单独一份按字节计容量的缓存。
- 选图解码挪到 IO：主线程解 4 张原图就是几百毫秒到数秒，低端机直接 ANR。
- `/api/state` 轮询失败不再静默：401/403 走授权失效提示，连续 3 次失败才写一次红字
  （以前提问卡永不出现、授权失效也无提示，还每 5 秒打一次注定失败的请求）。
- 单测 360 条（本轮为纯修复，没有新增用例）。

## 0.5.54 — 2026-11-10

**长按自己发的那句 → 「编辑并重发」。**

- 走宿主已有的 pi fork 协议：`runtime/activate`（运行时没起来时）→ `runtime/get-fork-messages`
  → `runtime/fork {entryId, mutationFork: true}` → 照常 `prompt` 发新文本。
- 宿主回包里的 `get_fork_messages` 只有 `{entryId, text}`，消息本身没带 entryId，所以按正文反查；
  同一句说过两次时取**最后一条**（`data/ForkEdit.kt`，纯函数，8 条单测）。
- fork 会另起一个 pi 会话文件，旧分支留在磁盘上 —— 对话框里写明了这一点。
- 只对 pi 后端出现：dsh / acp 的宿主没有 fork 动作；判定在 `ChatViewModel.openEditMessage`，
  界面不自己猜。
- **同版第二稿**：0.11.x 的 `get-fork-messages` 回包是三层嵌套（`result.value.value[]`），
  第一版只认平铺形状，真机上永远报「宿主没给 fork 入口」；改成递归找「装着 entryId 的数组」。
- 单测 351 → 360。

## 0.5.53 — 2026-11-10

**运行态改走宿主的推流（`/api/events`），不再只靠 5 秒轮询。**

- `GET /api/events` 是宿主自己的 SSE：`event: state` 的 `data` 就是整份 `/api/state` 载荷，
  宿主做了 400ms 去抖 + 5s 兜底 tick，内容没变不推，15s 一个 `: ping` 心跳。
- 会话列表页（含侧栏「活动」段）进页面就把这条流挂上：运行态、问答卡、会话改名/删除都实时到。
  流里来的更新会把本地 ETag 作废，否则下一次 `refresh()` 拿着旧 ETag 会换回 304。
- 推流断了不重连、不打扰用户：原来的 `/api/state`（进页面 / 回前台）与抽屉里
  `/api/sessions/runtimes` 轮询都留着兜底。

## 0.5.52 — 2026-11-10

**手机上能新建工作区了。**

- 首页那颗工作区胶囊的下拉顶部多了「新建工作区…」：手输桌面端那台机器上的目录绝对路径 →
  `POST /api/projects {path}` → 建完直接选中（清掉 ETag 逼一次全量，否则新项目会被 304 挡在门外）。
- 宿主只校验「路径非空」，写错也会建出一个空项目，所以对话框里写明了这一点；失败原因走 `describeConnectionError`。
- 一个工作区都没有时胶囊也可点了（此前是灰的，等于没入口）。
- 单测维持 351。

## 0.5.51 — 2026-11-10

**工具结果里的图片现在能看到缩略图了（桌面端 0.11.x 新增的那一路），适配基线升到 0.11.0。**

- 桌面端 0.11.1 起，`role:"tool"` 的消息会带 `images: [{type, data, mimeType}]`（裸 base64）：
  生图类扩展把生成的图放进工具结果，桌面端工具卡折叠态就显示缩略图。手机此前把它整段丢掉，
  用户只看到一句保存路径 —— 现在 `data/Timeline.kt` 的 `ToolView.images` 会带上它，
  `ToolCard` 折叠态就渲染缩略图，点开仍是全屏预览 / 保存（复用 `MessageImages`）。
  流式那一帧里宿主没给图片，所以刚跑完要看图会等补拉一次历史（每轮结束都会补）。
- `data/HostCompat.kt` 的 `BASELINE` 从 `0.10.0` 升到 `0.11.0`：0.11.0–0.11.3 与 0.10.0 的路由集合（33 条）、
  `toPublicSession` 字段、`/api/state` 键、流帧类型全部一致，唯一新增就是上面这条 tool `images`。
  低于 0.11.0 的宿主仍能用，只是设置页会照旧提示「没对过账」。
- 单测 349 → 351（工具消息带图的映射 + 历史 JSON 解码）。

## 0.5.49 — 2026-11-10

**设置里能「检查更新」了；贴底时往上顶一下不再冒出「回到底部」按钮。**

- 设置 → 更新：「检查更新」按钮 + 「启动时自动检查」开关（`data/UpdateCheck.kt` / `data/UpdateCenter.kt`）。
  更新源是 GitHub Releases 的 `/releases/latest`：按 tag 逐段比版本（`0.5.100 > 0.5.99`，不走
  `versionCode` 那套公式，避免 patch 跨 99 时撞车），查到新版给出「看这一版改了什么」「直接下 APK」两个出口。
  这里是本 App 唯一一处对外网络请求；关掉开关就只有手点按钮才会发。
- 查到新版时首页顶上横一条提醒（点开是 Release 页）。
- 这一版本地包号仍是 **0.5.49 / 549**，GitHub Release 打成 **0.5.50** —— 装上本地包就能验证「有新版 0.5.50」。

- 判据从「一开始拖就把 `atBottom` 打掉」改成「正在滚动 **且** 还能往下滚」才算离开底部
  （`ChatScreen.kt` 里的 `snapshotFlow { isScrollInProgress to canScrollForward }`）。
  以前贴底时手指往上带一下（到底后的回弹）也会掉标记，明明就在底部却冒出按钮；
  现在只有真的翻进历史才出现，滚回去立刻收掉。
  顺带把没用了的 `collectIsDraggedAsState` 依赖去掉。

## 0.5.50 — 2026-11-10

**给 0.5.49 的「检查更新」当一次靶子。** 代码与 0.5.49 完全一致，只是 versionCode 550 / 0.5.50：
装上 8080 那份 0.5.49 之后，设置 → 更新应该报「有新版 0.5.50」。

## 0.5.48 — 2026-11-09

**思考浮窗里多了「翻译」。**

- 浮窗底部多一颗「翻译」：点一下把这段思考交给宿主上的 agent 翻一遍，译文就地出现在原文下面
  （可拖选、可「复制译文」）。翻完再点就是「改译成中文 / 改译成英文」来回切。
- 方向自动判断（`data/Translation.kt` 的 `defaultTranslateTarget`）：正文里汉字占非空白字符 15% 以上
  当成中文 → 译成英文，否则译成中文。英文段落里夹几个汉字仍算英文。
- 走的是现成的那条路：匿名会话（`noSession`，不落盘）→ `prompt` → 读回复流 → 收尾 `runtime/stop`，
  与聊天页「并行发送」同一套机器（`ChatViewModel.translate`）。指令里明确「只输出译文、不要使用任何工具」。
- 为什么不在手机上本地翻：ML Kit 要额外下模型与 AAR，桌面端那套划词翻译走的是
  `agent-profiles:invoke`（Electron IPC），HTTP 侧拿不到 —— 手机能用的只有宿主自己的 agent。

## 0.5.47 — 2026-11-09

**思考卡与工具卡不再就地撑开，改成「自由复制」那块浮窗。**

- 点思考卡 / 工具卡 → 打开与「复制全文 / 自由复制」同一套外壳的浮窗：标题 + 一行提示 +
  可滚动的系统选区 + 底部字数与「复制全文」/「关闭」（`ui/chat/FreeCopyDialog.kt` 抽出
  `DetailDialog` / `DetailContent`，`FreeCopyDialog` 变成它的一层薄包装）。
- 思考卡正文是纯文本；工具卡的入参 / 结果 / 错误在里面等宽显示、可拖选、可整段复制
  （`toolDetailOf`）。卡片本身只留一行：标题 + 字数 + 一个「展开」图标。
- 好处是长思考、长命令输出不再把对话推走，也不再在消息里塞一个不能滚动的 320dp 框。

## 0.5.46 — 2026-11-09

**统计行那颗彗星改成顺时针跑。**

- 沿边框的彗星原来沿路径正方向走，看起来是逆时针；现在头沿路径倒退、尾巴朝正方向拖
  （`drawComet(tailForwards = true)` + `headFraction = 1f - phase`），视觉上顺时针。
  颜色、尾长（24% 周长）、光晕与亮头都没动。

## 0.5.45 — 2026-11-09

**过程组对齐桌面端：手动展开优先、组头带实时命令、大组有挂载预算、竖线缩进，并补上那两个开关。**

- **手动展开优先**（`ui/chat/ChatScreen.kt` 的 `ProcessGroupBlock`）：以前 `LaunchedEffect(autoOpen)`
  会把展开状态直接覆盖掉 —— 你手动点开一组，这轮一收尾就被自动收起。现在按桌面端
  `manualGroupIds` 的语义：点过就以你为准，跑完不会把你刚展开的组收回去。
- **组头显示实时命令片段**：折叠时组头右侧补上最后一条工具的参数摘要（`ProcessActivity.detailFromArgs`：
  命令 > 路径 > 检索词 > 描述，压成一行、等宽字体、尾截断），不再只有一句「正在执行命令」。
- **组内挂载预算**（`visibleMemberCount` / `data/ProcessActivity.kt`）：与桌面端
  `PROCESS_GROUP_MEMBER_LIMIT = 32` 同口径，超过 32 条只挂后 32 条，顶部给「显示更早的 N 条步骤」，
  每点一次多放 32 条。
- **组体改成竖线缩进**：去掉原来那张圆角浅色卡片，改成桌面端 `.ml-5 border-l-2 pl-3` 的样子
  （缩进 20dp + 2dp 竖线 + 12dp 内边距），展开带淡入。
- **设置页补上两个开关**（设置 → 过程组，`data/Prefs.kt` 的 `processGroupDisplay` / `expandInterimStream`）：
  「合并成过程组 / 全部平铺」对应桌面端 `settings.processGroupDisplay`（关掉就是每条内容各自平铺）；
  「流式输出时自动展开 / 保持折叠」对应 `settings.expandInterimDuringStream`。
- **组内思考回到真实时序**（同版修订）：0.5.43 把思考统一挪到了组体底部，一圈 39 段思考会全堆在
  83 张工具卡下面，看不出「先想了什么再跑什么」。现在逐条 step 先放思考、再放它的工具调用，
  与桌面端 `buildTurnDisplay` 入列顺序一致；组头摘要压成单行（去掉与摘要重复的「· N 次调用」，
  那截会掉到第二行）。
- **跑完重新展开时从第一条开始**：流式时组体被钉在底部，收尾后位置会停在最后一条，展开第一眼看到的是
  「结尾那串思考」，很容易被当成「思考全堆在底部」。现在跑完再展开会回到顶部。
- 单测 326 → 335（`buildChatRows(groupProcess = false)` 全平铺、`ProcessActivityTest` 8 条：
  参数摘要的字段优先级 / 多行压一行 / 超长截断 / 坏 JSON / 挂载预算）。

## 0.5.44 — 2026-11-09

**后台在等你回答时也会提醒了；过程分组里的思考从「置顶」改到「置底」。**

- **问答卡现在会弹通知**（`watch/RunWatchService.kt` + `watch/Notifications.kt`）：
  看护以前只盯 `/api/sessions/runtimes` 的 running→idle，而提问卡不在那条接口里 —— 于是 App 在后台时，
  agent 问你一句永远不会提醒你；更糟的是提问时 agent 常常正好从 running 转 idle，
  弹出来的反而是那句错的「回复完成」（点进去才发现它在等你答话）。
  现在每轮顺带用 **If-None-Match** 问一次 `/api/state`（没变化就是 304、不带 body），
  从 `pendingUiRequests` 拿提问：新提问、且 App 不在前台 → 发一条「<会话> 在等你回答」，
  渠道单独一个「等待你回答」（`IMPORTANCE_HIGH`，不会跟「回复完成」一起被静音），
  点进去直接落到那个会话；同一 `requestId` 只弹一次（`deviceId|sessionId|requestId` 去重，
  回答后从去重表清掉）。有提问挂着的会话**不再**发「回复完成」。
- **过程分组里的思考置底**（`ui/chat/ChatScreen.kt` 的 `ProcessGroupBlock`）：
  以前每个 step 先画思考卡片再画工具卡，连着几次调用时思考一直压在可视区顶端；
  现在先铺全部工具卡（含报错），最后再按顺序列思考（仍是每段一行、点开看正文）。
- 单测 326 条不变（这两处都在 Android 侧，没有可在 JVM 里断言的纯逻辑）。

## 0.5.43 — 2026-11-09

**把聊天页与会话列表页的「Android 手脚」也收成接口，两个页面第一次有了行为测试。**

- 新增 `data/PlatformActions.kt`（接口）与 `data/AndroidPlatformActions.kt`（实现，纯转发）：
  起看护服务、记落脚点、写「运行中发送」档位、记设备最近使用、读相册/剪贴板图片、存导出文件。
  `ChatViewModel` 与 `SessionsViewModel` 的构造参数里不再有 `@ApplicationContext Context`
  （也顺手清掉了两个 VM 上一直没人用的 `DeviceRepository`）—— 这正是它们此前一条单测都写不了的原因：
  单测里 `android.jar` 的每个方法都抛 `RuntimeException`。
- 行为测试两套（`ui/chat/ChatViewModelTest` 5 条、`ui/sessions/SessionsViewModelTest` 5 条）：
  - 聊天页：初始化拉历史并记住落脚点 / 历史失败要报错而不是空对话 /
    **停止走 `abort`**（防退回 `runtime/stop` 那个「卸运行时、下次要等几十秒」的老坑）/
    没有运行时就不发命令 / 「运行中发送」档位会落盘；
  - 会话列表：刷新后进 `Ready` 且按项目分组、组内只放顶层会话 / 有会话在跑才起看护 /
    失败落 `Failed` / 搜索只留命中项。
- 修掉会话列表页一个真问题：设备被删（或从未配对成功）时 `refresh()` 直接 `return`，
  页面永远停在 `Idle`，用户看到「还没有连上，点刷新重试」而刷新又什么都不做；
  现在落 `Failed("设备已不存在，回设备页重新添加")`，与首页一致。
- 顺手给 `StateCache` / `SessionActivity` 加了单测用的 `resetForTest()`：它们是进程级单例，
  不清就会串味（踩过：上一个用例塞的 runtime 让下一个用例多发一次 `abort`）。
- 单测 316 → 326。测试基座 `FakePlatformActions` 只记调用、不碰 Android。

## 0.5.42 — 2026-11-09

**架构收敛（C 批）：同一件事只有一份实现，界面状态只有一份来源。**

- **取设备这条路径收成一份**：新增 `data/Connection.kt` 的 `ConnectionResolver`
  （`DeviceDirectory` 最小接口 + `Connection(device, token)`）。四个 ViewModel 以前各写一遍
  「`devices.first { … }` → `tokenOf()` → 失败静默」，于是同一个坑（设备被删后 `first {}`
  **永久挂起**、`runCatching` 兜不住挂起）在不同页面各犯一次；现在统一 5 秒上限，
  找不到设备就当它不存在，调用方回设备页。
- **写状态收成一份**：新增 `data/SessionStateStore.kt`，`/api/state` 与 `/api/sessions/runtimes`
  落本地只有一个入口 —— 写 `StateCache` 与同步 `SessionActivity` 永远一起发生。
  之前四个页面各调各的、还有几处只写了缓存忘了同步运行态，表现是会话行的状态灯「有时亮有时不亮」。
- **列表页状态收成一份**：新增 `ui/common/LoadState.kt`（`Idle` / `Loading` / `Ready` / `Failed`），
  首页与会话列表页的 `loading: Boolean` + `error: String?` 换成它派生的只读属性；
  错误文案来自 `failureOf(e)`（内部走 `describeConnectionError`，401 仍然指向重新配对）。
  同时把会话列表页首帧那个「永远转圈」修掉了，并区分「连不上 / 正在拉 / 真的没有会话」。
- **DI 可替换**：新增 `di/AppBindings.kt`，`PideckApi` 与 `DeviceDirectory` 改成
  `@Binds` 绑接口（真实实现仍由 `AppModule` 提供）。要给 ViewModel 写行为测试时，
  用 `@TestInstallIn` 换掉这个 Module 即可，不必再搭 mock server。
- **ViewModel 终于能测了**：`HomeViewModel` 不再吃 `DeviceRepository`（它其实一个方法都没用到），
  依赖只剩 `SavedStateHandle` + `ConnectionResolver` + `PideckApi` + `SessionStateStore`，
  全都可以在 JVM 里造。测试基底 `test/.../FakePideckApi.kt`（34 个方法各抛「未打桩」，
  子类只覆盖要用的两三个）+ `HomeViewModelTest`（6 条：成功落 Ready 并填工作区 / 子会话不进「最近」/
  失败是 Failed 而不是空白 / 设备被删给可操作文案 / 开新会话失败只污染 `actionError` / 成功回传 id）。
- 单测 300 → 316（新增 `ConnectionResolverTest` 5 条、`LoadStateTest` 5 条、`HomeViewModelTest` 6 条）。

## 0.5.41 — 2026-11-09

**一次架构清理：仓库只留原生客户端，顺手修掉 10 个会咬人的老问题。**

### 仓库与流水线

- `app/`（0.4.x WebView 壳，1527 个跟踪文件）、根 `src/` + `tests/`（一代 TS 协议核心）、
  各自的 `package.json` / `tsconfig.json` / 四份过期调研文档全部移出主线，完整历史留在
  `archive/webview-shell` 分支上（`git switch archive/webview-shell` 就能看）；
- 发布签名材料从 `app/android/` 挪到仓库根 `keys/`（照样不入库），
  `native/app/build.gradle.kts` 指向新位置；
- 局域网下载页的脚本从 `app/scripts/` 挪到 `scripts/`：`serve-apk.py` 里那个
  `parents[2]` 跟着改成 `parents[1]`（不改的话计划任务启动即失败、8080 静默消失），
  下载任务已重新注册并核对过页面与包哈希；
- CI 重写成只跑 `native/`（`./gradlew :app:testDebugUnitTest`）：原来那个 workflow 的路径白名单
  里根本没有 `native/**`，它一直在跑已经删掉的旧前端；
- `AGENTS.md` 从 580 行压到 458 行，0.4.x 的三节手册（界面栈 / 动效 / 统计行）换成一段「已归档」；
  `README.md`、`native/README.md` 里的版本、单测数、目录表、死链一并校正。

### 修掉的问题

| 问题 | 现象 | 修法 |
|---|---|---|
| 统计行落盘只写 6 列、读的时候要 8 列 | 重启后「首字 / 流式 / 匀速 / 命中」全变 `—` | 写满 8 列，读放宽成「至少 6 列 + 缺列给默认」 |
| OkHttp 全局 `readTimeout(0)` | 普通 GET 撞上半开连接时永远挂着，`/api/state` 轮询静默停摆 | 另建 `jsonClient`（45 秒读超时）给所有一次性请求，SSE 继续用无限超时 |
| 发送没有看护 | 宿主断在半路时 `sending` 永远是 true，输入框一直显示「停止」 | 3 分钟收不到任何流帧就收摊并给一句提示 |
| 点停止后不再补拉历史 | 停止那一轮的回答不出现，统计行停在 `—` | 收尾包 `NonCancellable`，`delay(600)` 不会再把补拉打断 |
| `refreshHistory` 无序并发 | 旧请求后到、覆盖新结果，严重时 LazyColumn 报 `Key was already used` | 请求序号守卫，只有最新一次允许落地 |
| 工作区五个请求全 `runCatching{}.getOrNull()` | 断网/401 时显示「没有待办 / 没有改动 / 空文件树」 | 逐项记录失败原因，面板上直接写「部分面板没读到：…」 |
| 设备被删时 `devices.first {}` 永久挂起 | 会话页一直转圈 | 5 秒超时后放行 |
| 抽屉折叠状态在 IO 线程写 Compose 状态 | 上次展开的项目看起来又合上了 | 读盘留在 IO，写入回主线程 |
| 会话空态不区分原因 | 拉取失败也说「这个会话还没有消息」 | 分成 读取中 / 失败 / 服务端说拿不到 / 真的没有 |
| 会话行四份布局、相对时间两份实现 | 同一个会话在列表页显示「93 天前」、抽屉里显示「08-08」；后端标记漏了一处 | 抽 `ui/common/SessionRowText.kt` + `ui/common/TimeText.kt`，并加守门测试 |

### 会话行、时间口径

- 标题 + 元信息 + 后端标记现在只有一份实现（`ui/common/SessionRowText.kt`），四处会话行
  共用外壳之外的这一段；「活动」段这一行以前根本没有后端标记，同名会话在 pi / dsh / acp 之间分不清；
- 相对时间统一到 `ui/common/TimeText.kt`，口径照桌面端 `formatRelativeTime`：
  刚刚 / N 分钟前 / N 小时前 / N 天前 / 30 天以上 N 个月前（不再出现「08-08」这种按语言的格式）。

单测 289 → **300**（新增统计行落盘 5、OkHttp 超时 3、相对时间 5、会话行共用 3）。

## 0.5.40 — 2026-11-08（含 3 次修订）

**运行中的指示器从「浮在列表底部的胶囊」改成「统计行边框上跑的一颗彗星」。**

以前发出去之后，消息列表底部会浮出一颗带阴影的「● 生成中」小胶囊。它有两个毛病：
盖住最后一条消息（长回答追滚时正好压在最该看的那几行上），而且右下角「回到底部」的 FAB
也在同一角，两个浮层时不时叠在一处。

现在运行中的指示器长在**输入条上方那一行统计**上（`TurnStatsLine`）：

- 边框从 `Surface(border = BorderStroke(…))` 换成 `drawBehind` 自己画圆角描边，
  平时还是那条 1dp 的 `outlineVariant`；
- 运行中沿**描边路径**（`Path` + `PathMeasure`）截一小段（周长的 20%）出来，分 16 份逐段降透明度，
  画成「头亮、尾渐隐」的光带，1.6 秒匀速走完一圈 —— 拐弯处也贴着圆角走；
- 一开始试的是「整圈 sweep 渐变旋转」，在这么扁的一行长条上会同时亮起上下两条长边、
  四个角各闪一下，看着像闪烁，所以撤掉了（同版第二稿换成按路径截段）；
- 第二稿落地时每段的取法方向搞反了（`from` 取了 16 段里更靠后的那个点），`appendPathSegment`
  把它当成「绕过起点」，16 段各自盖住几乎整条边框 —— 跑起来只看到边框整圈变蓝、没有移动。
  第三稿改成按路径方向「尾 → 头」取段，并补一遍更粗更淡的外发光 + 头部一颗实心光点；
- 动画值只在 `drawBehind` 的绘制阶段读，**整行文字不重组**、尺寸不变（长回答的追滚不会被带跑偏）；
- 那一行的文字在运行中从 `onSurfaceVariant` 提到 `onSurface`；
- 结束后不再有无限动画在跑（`rememberInfiniteTransition` 只在 `streaming` 时才创建）。

单测 289 条不变（纯绘制改动，无逻辑分支）。

## 0.5.39 — 2026-11-07

**侧栏之外的第一批「桌面端功能搬过来」：技能/扩展开关、提示词库、提交历史。**

- **设置 → 技能与扩展**（新页面 `ui/settings/SkillsExtensionsScreen.kt`）：两个 Tab，
  直接开关宿主上的技能（`GET /api/skills`、`POST /api/skills/toggle`）与扩展
  （`GET /api/extensions`、`POST /api/extensions/toggle`）。与桌面端共用同一份配置，
  手机改了桌面端立刻是新的；扩展的开关在会话重启后生效，页面上有这句提示。
  只能开关、不能新建/删除 —— 增删技能与安装扩展在桌面端走 Electron IPC，HTTP 没有路由。
  顺带撤掉了设置页那句「技能扩展回桌面端看」的旧判断（那是只有 dsh 私有用例时的结论）。
- **输入区左下书本按钮 → 面板**（`ui/chat/ComposerPanelSheet.kt`），两段（同版第三稿：快捷消息在前）：
  - **快捷消息**（第一段）：一句话清单，点一条插进输入框、右侧箭头直接发出去（走当前投递档位），
    右侧 × 删除，顶部输入框可新增（去重 / 每条限 200 字 / 上限 30 条）。
    **这份清单存在手机上**：桌面端的快捷消息在 `userData/quick-messages.json`、
    只有 `quick-messages:get|save` 两个 IPC 通道，HTTP 侧没有路由，手机读不到。
- **提示词库**（第二段，上下两块）：
  - **本机模板**（`data/LocalPrompts.kt`）：「新建」→ 标题（可留空，取正文第一行）+ 多段正文，
    点一条**先看正文**再「插入到输入框」，右侧 × 删除；上限 50 条 / 正文 2 万字。
    **为什么要它**：桌面端「提示词」面板里的模板是 `~/.pi/agent/prompts/*.md`，只有
    `prompts:list` / `prompts:get` 两条 IPC，Web 侧没有路由；而 `/api/prompts` 是另一个库
    （桌面端「提示词库」那套，落本机 sqlite 的 `xueprompts` 表）。本机没导入过那个库时
    `/api/prompts` 返回的就是空数组 —— 面板不能只长一个空列表，所以长模板在这里自己存。
  - **桌面端提示词库**（`GET /api/prompts`）：搜索（退抖 300ms）、按分类过滤、滚到底自动翻页
    （有 `total` 时按总数判下一页）；点一条先显示模板正文（`GET /api/prompts/:slug?category=`），
    确认后「插入到输入框」。插入都是**追加**到已有草稿后面，不覆盖写到一半的内容。
    库为空时给一段说明（说清是哪个库、要桌面端导入才有内容），不再是笼统的「没有匹配的提示词」。
- **工作区「改动」页**：顶部显示分支名（原本就有，空改动时也保留），底部追加
  「最近提交 · N 条」（`/api/git/log?limit=15`），每条显示标题、短哈希、相对时间与分支引用。
  不是 git 仓库、或拿不到 log 时这一块直接不出现，不影响改动列表。
- 解析层放在 `data/SkillsAndPrompts.kt` 与 `data/Workspace.kt` 的 `GitLogParser`，
  快捷消息在 `data/QuickMessages.kt`、本机模板在 `data/LocalPrompts.kt`；单测
  `data/SkillsAndPromptsTest.kt`（13 条）+ `data/QuickMessagesTest.kt`（4 条）+
  `data/LocalPromptsTest.kt`（6 条）。总单测 268 → 289。

## 0.5.38 — 2026-11-07

**改模型 / 思考档位现在「立刻生效」，停止按钮不再把运行时卸掉，闪退有据可查。**

- **切模型、切思考档位走运行时命令**（`runtime/model`、`runtime/thinking`）。以前是
  `POST /api/sessions/:id/update`，只改会话记录 —— 跑着的 agent 还按旧模型回答，表现是
  「胶囊变了、回答没变」。现在跟桌面端顶栏同一条链路，宿主顺手把记录一起更新；
  运行时没起来（冷会话）才退回改记录，下次激活生效。宿主若降档（模型不支持那么高），
  以它回传的 `thinkingLevel` 为准，界面上看到的就是真实生效值。
- **停止 = `runtime/abort`**，只中断当前这一轮。以前发的是 `runtime/stop`，会把整个运行时
  卸掉：下次发消息要重新激活（几十秒、上下文热的那些状态全丢）。卸运行时只在并行/匿名
  会话收尾时用。
- 溢出菜单新增**「重启会话」**（`runtime/restart`）：上下文不丢、资源重载。宿主实现是
  「先写 200 头，每 2 秒一个空格心跳，结束才给 JSON」，所以按钮在跑完前置灰。
- **授权失效不再装没事**：冷启动时会先对存着的设备验一次 `/api/state`（3 秒超时），
  401/403 就落到「设备」页并在顶上摆一条常驻提示「这台设备的授权已经失效…重新配对」，
  而不是进首页看一屏红字、退出重进还一样。会话里撞到 401 也会留这条提示。
- **闪退可诊断**：`Application` 里装了未捕获异常处理器，栈写进 `filesDir/last-crash.txt`
  （含版本 / 系统 / 机型）。设置页新增「诊断」一段，可以直接看、复制、清除。
- **密钥库坏了自己修**（同版第二稿，真机上撞到的）：换签名重装 / 恢复备份 / 系统清理 Keystore 之后，
  令牌密文解不开（`AEADBadTagException`），而 `EncryptedSharedPreferences` 打开时就建好、每次读写都过
  GCM 校验 —— 不清掉「prefs 文件 + `_androidx_security_master_key_`」这两样，**重新配对也写不进去**，
  表现就是「怎么连都连不上」。现在 `DeviceRepository` 读/写令牌失败会自动 `resetStore()` 重建一次
  （删 prefs + 删密钥别名 + 新建空库），写令牌改用 `commit()` 以便感知失败；重建后能读到就照常用，
  读不到才在设备页提示「删掉这台、重新配对」。
- 顺带加固：读令牌（EncryptedSharedPreferences / Keystore）全部 `runCatching`，
  主密钥失效不再把进程崩掉，只表现为「没令牌 → 401 → 提示重新配对」；后台看护服务的
  轮询整轮兜底，异常只记日志不再走进程级崩溃。

## 0.5.37 — 2026-11-06

**侧栏加了「活动」段（先用一段试试手感）。**

- 聊天页左侧栏顶上多了一排 pill：**活动 / 聊天**，对应桌面端左侧栏那三段里的前两段
  （`项目` 还没做）。默认落在「聊天」，也就是原来的列表；切到「活动」才变成活动视图。
  选择记在进程里，换会话、关抽屉再打开都不会跳回第一段。
- **活动段跟桌面端一个结构**：上半是**宿主上装载着运行时的会话**（`/api/state` 的 `runtimes`，
  `idle` 也算 —— 跑完但运行时还挂着的会话留在上面），下半是**最近会话**，两段之间
  **不重复**（下半按 id 剔掉上半已经列出的）。上下两段都按最近活动倒序；上半没有小标题，
  空的时候只留一行「暂无运行中的 Agent 会话」；下半有「最近会话 · 共 N 条」小标题 +
  右侧「显示前 N 项 / 全部已显示」，先露 10 条，底部「加载更多 (N)」每次 +12、「收起」回 10 条。
- 行上是状态点 + 标题 + 相对时间。状态点沿用会话行那套：正在跑蓝圈转、等你回答橙点、
  完成绿点、失败红点、空闲灰点。
- 桌面端上半是 **agent 级**（子代理也单列一行），手机只到会话级：子代理要按会话逐个请求
  `/api/sessions/:id/subagents`，放进抽屉会变成一串串行请求；明细在会话页右侧工作区里已经有了。
- 桌面端分组区是插件（走 Electron IPC），HTTP 没有对应接口，这段不复刻。
- **修（同版第二稿）**：运行态以前只在 `SessionsViewModel` 初始化时从 `/api/state`
  （56KB、带 ETag）读一次，抽屉开着时从不重拉，别处刚开跑的会话永远显示成空闲。
  现在进抽屉先问一次，停在「活动」段时每 5 秒问一次，走 `/api/sessions/runtimes`（3KB）；
  「等你回答」那部分轻量接口没有，沿用上一次 `/api/state` 的集合。
- **修（同版第三稿）**：活动段头两稿把「运行中」理解成 `status == running`，只列真正在跑的会话，
  于是大多数时候上半是空的。桌面端 `collectActiveSessionRows` 走的是 `catalog.agents`
  （装载着运行时的 agent，`idle` 也在），`collectRecentActivityRows` 再用 `activeSessionIds`
  去重 —— 照这个改：上半 `SessionActivity.loadedSessionIds` 命中即列出，下半排除它们。
  中间还试过「全部会话一条平铺列表」，那也不对（那份是没分组时的旧样子，不是活动段）。
- **活动 / 聊天那排 pill 可以左右拖**（同版第四稿）：实心底块跟着手走，松手吸附到最近一段并
  切过去（位移过半，或快速一甩 —— 速度按 0.12s 预测位移），点按还是直接跳。吸附判定抽成纯函数
  `dragTargetSection(offsetFraction, velocitySectionsPerSecond, count)`，多段（以后加「项目」）自然支持。
  指示块用 `drawBehind` 画（读 `Animatable.value` 只重绘不重排），速度用 `VelocityTracker` 自己算
  —— `detectHorizontalDragGestures` 的 `onDragEnd` 不带速度。
- **选中块改成「液态玻璃」+ 去掉点按灰底**（同版第五稿）：原来那块是 `surface` 纯色 —— 浅色主题下
  白片压在浅灰轨道上、又是纯色，拖起来看不出哪块在动。现在底块是竖向渐变的玻璃片 + 1dp 高光边 +
  底部投影 + 一圈淡强调色外发光；**拖离原位时横向撑开最多 12%**，外发光随之变亮（撑开幅度 =
  离最近一格的距离比例），松手吸附后缩回。深色主题比轨道亮两档（只亮一档时底边和轨道糊在一起）。
  选中段的图标与文字改用强调色，未选仍是次要色。
  点按反馈从 `Surface(onClick)` 的 Material 水波纹换成 `clickable(indication = null)` ——
  原来手指刚按下去准备拖，先闪一层灰，看着像误触；现在反馈只有底块滑过去。
- **改成 KernelSU 那种 M3 expressive 选择块**（同版第六稿，用户给的参照是 KernelSU 底部导航）：
  每格改成**图标在上、文字在下**（19dp 图标 + `labelSmall`），条子整体变高（内缩 3dp、上下各 9dp
  内边距，约 54dp —— 原来 38dp 太扁，不像按钮）；选中那格垫一块**带双层投影的实心圆角块**
  （浅色主题纯白、深色主题 `#3A404B`，圆角 = 高度 × 0.42），不再用渐变玻璃 + 高光边。
  吸附动画从 `tween(220)` 换成 `spring(dampingRatio = 0.62f, stiffness = 420f)`，滑过去有一点回弹；
  拖动时仍按位移比例撑开最多 12%，叠一层 6% 强调色的"正在被拖"提示。选中格图标与文字用强调色。
- **同版第七稿**（用户要求「图标左、文字右、42dp，加项目那一段，切换带滚动动画」）：
  - 分段条改成**横向布局**（17dp 图标 + 5dp 间距 + `labelMedium` 文字），高度固定 **42dp**
    （`DRAWER_BAR_HEIGHT`），条子圆角 18dp、内缩 3dp；选中块圆角仍按高度 × 0.42。
  - 新增第三段**「项目」**（`DrawerSection.Projects`，`Icons.Filled.Folder`）：
    `DrawerProjectsPane` 列出工作区（名称 + 路径 + 该项目的顶层会话数），点一下在行下展开
    `projectDrawerSessions()` 排好的会话（子代理会话不算，展开状态不落盘），再点收起；
    数据来自 `SessionsViewModel.projects`（`/api/state` 的 `projects`）。
  - 三段内容切换改用 `AnimatedContent`：往右切从右侧推入 1/3 屏宽 + 淡入，往左切反向，
    220ms/180ms `FastOutSlowInEasing`，两段同时在场不会先空一帧。
  - 单测 262 → 264（`projectDrawerSessions` 排序/过滤子代理、`projectRowSubtitle` 路径优先）。
- **同版第八稿**（用户：「项目类应该显示之前聊天类的内容，UI 也没匹配，对齐桌面端看看这两项显示什么」）：
  对的，第七稿把「项目」做成了「项目行 + 点开才展开会话」，而桌面端的 `projects` 段和 `chats` 段
  **是同一套渲染、只是项目集合不同** —— `chatProjects = rootProjects.filter(isChatProject)`、
  `workspaceProjects = rootProjects.filter(p => !isChatProject(p))`，而
  `isChatProject(project) === project.kind === "chat"`。所以：
  - 两段共用一个 `DrawerGroupList`（原来「聊天」那个按项目分组的列表整段抽出来），
    都是「项目头 + 该项目下的会话树」，点组头折叠、每组先露 5 条。
  - **聊天** = `kind == "chat"` 的项目；**项目** = 其余工作区，**没有会话的项目也列出来**
    （桌面端就是这个用意，本机实测 9 个项目里 8 个是工作区，会话数从 1 到 85 不等）。
    分组口径抽成纯函数 `projectGroupsOf(projects, sessions, chat)` + `isChatProject(project)`，
    组内按 `updatedAt` 倒序、剔除子代理会话，项目按置顶 → 最近打开 → 名称排序。
  - 删掉第七稿的 `DrawerProjectsPane` / `ProjectRow` / `projectDrawerSessions` / `projectRowSubtitle`
    （被同一条渲染取代，留着就是第二份实现）。
  - 修**分段条文字不居中**：选择块是 `drawBehind` 按「宽度减掉 `DRAWER_BAR_PAD`」画的，
    而格子 `Row` 是从 0 开始铺满，于是文字整体偏上 3dp、外侧两格各偏约 1dp。
    现在 `Box(contentAlignment = Center)` + 格子行补 `padding(horizontal = DRAWER_BAR_PAD)`，
    文字与选择块同心。
  - 单测 268（新增 `ProjectGroupsTest` 6 条：kind 切分、空项目保留、组内倒序/去子代理、
    置顶优先、项目名回退目录名）。
## 0.5.36 — 2026-11-06

**新建页加思考胶囊；统计行改用宿主结算的节奏数据。**

> **适配的桌面端版本：0.10.0。** 这一版把 `runtime/state` 的 perf 字段（`ttftMs` / `totalMs` /
> `tps` / `endToEndTps` / `sessionTps` / `cacheHitPercent`）当作统计行的唯一来源，这些字段是
> 0.10.0 的运行时状态里才有的；更早的桌面端拿不到，会自动回退到本端秒表（首字仍准，
> 两档速度只能按本地求和估算）。设置页会显示桌面端版本，低于 0.10.0 时给一行提示。

- **新建页多一颗「思考」胶囊**：和模型胶囊同一行（模型那枚可伸缩、思考这枚固定宽度，
  超长也不会把对方挤掉）。默认「跟随电脑端默认」，选了具体模型只列它支持的档位，
  模型不支持思考时胶囊变成「不思考」且不可点。请求体里只在 pi 上带 `thinkingLevel`。
- **统计行收尾改成「读宿主的答案」**：`runtime/state` 的 `ttftMs / totalMs / tps / endToEndTps`
  就是桌面端那一行用的数，手机上直接拿来用（tokens 由 `endToEndTps × totalMs` 反推），
  同轮同值；拿不到时才回退本端秒表。
- **修 tok 数偏小**：一轮里带工具调用会有多条 assistant 消息，原来只取最后一条的
  `usage.outputTokens`（一步的量），12k 的一轮显示成 881、两档速度跟着一起小十几倍。
  现在回退路径按整轮求和。
- **修「切换会话后统计行数值消失或变了」**：这一轮结算过的数会存下来（`TurnStatsStore`，
  跟着会话 + 那条消息走），切回来直接显示同一份；认宿主 perf 也改成按 `perfAt ≈ meta.endedAt`
  对账，不再靠「两分钟内」这种会过期的时间窗口。翻历史时用整轮跨度算总耗时（首步 `startedAt`
  → 末步 `endedAt`），不再拿最后一步的 `durationMs` 冒充整轮。
- **统计行改成「宿主有新值才刷新」**：去掉每 2 秒按字数估算的节拍（连带删掉估算函数），
  改成每秒问一次 `runtime/state`，只有 perf / 累计 tokens / 命中率真的变了才重排这一行。
- **行里不再显示 tok 数**，最右侧换成**缓存命中率**；第二段「生成」改名「流式」，第四段
  「全程」改名「匀速」并改用宿主 `sessionTps`（整段会话的平均流式速度，与桌面端上下文弹层
  那行一致），不再拿本轮端到端充当：
  `首字 2.8s · 流式 186 tok/s · 匀速 197 tok/s · 命中 99%`。
- **统计行加了描边容器**：宽度与输入卡片一致（同样 12dp 水平内边距、16dp 圆角），
  1dp `outlineVariant` 描边、底色透明，读起来是输入框延伸出来的一条而不是悬空的文字。
- **设置页的「外观」与「会话列表」从一排 `FilterChip` 改成下拉选择**（和首页工作区/模型同款胶囊），
  当前值直接写在胶囊上，点开是带勾的菜单。
- 单测 236 → 247。

## 0.5.35 — 2026-11-06

**新建会话时可以选模型了，顺手修掉「模型列表要点一下刷新才出来」。**

- **首页新增「模型」胶囊**（只有 pi 后端显示，DSH 有自己的模型体系、ACP 宿主不落模型偏好）。
  默认是「跟随电脑端默认」：不带 `model` 字段，宿主按它自己的链路解析
  （`welcomeModel ?? 设置里的默认模型 ?? 第一个启用模型 ?? 上次用的`）。选了具体模型就写进
  `POST /api/sessions` 的 body（`{provider, modelId, modelName}`，见 `ChatPayloads.createSessionBody`），
  这一整个会话都用它；进会话页之后照样能在顶栏那颗胶囊里改。
  下拉首项是「跟随电脑端默认」——「不选」必须是个能点回来的选项。列表拉不到时胶囊自己变成
  「模型列表没拉到 · 点这里重试」，点一下重拉，不弹窗、不挡「开始」按钮。
  布局上模型单独占一行：模型名普遍比后端名长，三枚胶囊挤一行会把工作区、后端一起压扁。
- **修掉：会话页点开模型胶囊时列表是空的。** `ChatScreen` 的 `LaunchedEffect(Unit)` 在
  `ChatViewModel.init` 读出设备之前就跑了，`loadModels()` 当时 `device` 还是 null，直接
  `return` 且不会重试 —— 于是必须点一下右上角刷新才有列表。现在 `ChatViewModel` 有一个
  `deviceReady` 信号（init 里设备就位后 complete），`loadModels()` / `refreshContext()`
  都先 `await()` 它；另外点开选择器时若列表仍为空会再补一次。

单测 229 → 236（`CreateSessionBodyTest` 7 条：pi 带模型 / pi 不带 / acp 永不带 / dsh 不带 /
字段不全不发送 / 空白 backend 视作 pi / modelName 可为空）。

---

## 0.5.34 — 2026-11-06

**对齐桌面端 0.10.0**：查了一遍 0.10.0 的接口面（`/api/state`、`/api/models`、`/api/sessions`、
`/api/files`、`/api/file-content`、`/api/git/status`、`/api/chat` 七处处理代码逐字节相同，
路由与流帧类型集合未变，`/api/state` 只多了 `version`），在此基础上补三处会让手机与桌面表现不一致的地方。

- **ACP 会话忙碌时不再出现「加入当前回合」。** ACP 协议没有 steer 通道：点它只会把消息排到本轮之后，
  用户以为已经插进去了。桌面端 0.10.0 把那一格换成「立即发送」（先停当前回合再把这条发出去），
  本端照抄：`BusySendMode.options(backend)` 对 `acp` 返回 `[立即发送, 排队到下一轮, 并行发送]`，
  偏好里存的 `steer` 在 ACP 会话上自动落成「立即发送」（`BusySendMode.coerce`）。
  实现是 `runtime/stop` → 等这一轮真停下（最多 8 秒）→ 普通发送；没停稳会提示「稍后再试」，不会连发两条。
- **「已排队 N 条」改用宿主写进消息的序号对账。** 之前拿文本比对，同一句话排队两次、或回答里回显了这句话，
  都会一次消掉好几条。现在入队时记下当时的最大序号（`meta._piDeckMsgSeq`），
  只有序号更大的同文 user 消息才算这条到达，一条落盘只抵一条排队；老宿主没有序号时退回按出现次数对账。
- **宿主版本提示。** `/api/state` 的 `version` 只有 0.10.0 起才有：设置页除了显示版本，
  低于本客户端适配基线（`data/HostCompat.kt` 的 `BASELINE = "0.10.0"`）时给一行提示；
  拿不到版本（老宿主）不提示，避免假警报。

单测 212 → 229（`QueuedPromptsTest` 8 条、`BusySendModeTest` 新增 5 条、`HostCompatTest` 4 条，
并把 `ChatViewModelInitOrderTest` 的字段名跟着改）。

**没做的部分**（桌面 0.10.0 有、手机上不该照搬）：智能体记忆编辑与导入导出、宿主插件市场、
CodeBuddy 会话导入、项目批量移除、模型兼容性编辑、新建 WSL / 远端项目、文件编辑、羊皮纸配色、
TokenDance 折扣徽章（价格是渲染层按站点报价算的，`/api/models` 里没有价格字段）。

---
## 0.5.33 — 2026-11-05

**上下文弹层里加了缓存命中率：最近一轮 + 本会话平均。**

桌面端那一行 `缓存命中 87%` 一直没搬过来。它不是速度指标，是成本指标——但数据本来就在手上：
每条 assistant 消息落盘时 `meta.usage` 带了 `cacheReadTokens` / `cacheWriteTokens` / `inputTokens`，
所以不需要新接口、也不需要运行时活着。

口径与桌面 `getSessionCacheHitStats`、pi CLI footer 的 `latestCacheHitRate` 完全一致：

```
命中率 = cacheRead / (input + cacheRead + cacheWrite) × 100
```

分母三个字段都要算（`inputTokens` 只是未命中的部分），只除 input 会算出 >100%。

| 位置 | 说明 |
|---|---|
| 顶栏「上下文 37%」→ 弹层 | 新增一行 `缓存命中 最近 99% · 平均 95%（82 轮）` |
| 统计行 | **不动**：那是速度（首字 / tok/s），混一个百分比进去会让人读不懂 |
| 会话列表 | **不动**：不同会话命中率不可比（新开会话必然低），摆出来只会引疑惑 |

细节：

- 「最近」取最新一页里最后一条带 usage 的 assistant —— 历史接口从新到旧翻页，把各页拼成数组后
  末尾其实是最早那条，所以按页累加；
- 「平均」是逐条简单平均（与桌面 `average` 同口径），括号里是参与平均的轮数；
- 只在打开弹层 / 点「重新读取」时拉，不跟每轮轮询（命中率一轮才变一次，翻完会话最多 10 页请求）；
- `meta` 为 null（acp）→ 显示 `—`；**有输入但没有 cacheRead 是真 0%**，两者不混为一谈。

---

## 0.5.32 — 2026-11-05

**两处修复：首字时间的起点改为「本端发出请求那一刻」（与桌面同口径）；空表头的表格不再掉回段落。**

### 首字时间的口径

0.5.31 把桌面端那行数字搬到了手机上，但同一条回复两边报出来的首字差了一个数量级
（桌面 2s 左右，手机 28s）。原因在起点：桌面端的秒表起在宿主收到请求那一刻，天然不含
「渲染层 → 主进程」那一段（同机 IPC，毫秒级），而手机到宿主是跨设备，那一段被 0.5.31
记进了首字，于是同一轮回复在手机上显得「等了两倍多」。

| | 起点 | 包含什么 |
|---|---|---|
| 桌面端 | 宿主**收到** prompt（`notePromptRequested`） | 模型排队 + 思考 |
| 手机 0.5.32 | 本端**发出** `/api/chat` 请求（`markTurnRequestSent()`） | 与桌面几乎同一刻（实测差 27ms） |

中途试过把起点挪到「SSE 首帧到达」，结果把宿主收下请求后的排队剔了出去（实测 2.4s）：
同一轮手机报 `首字 2.7s`、桌面报 `5.1s`，四个数也没法相加。现在锚回请求发出时刻：

- 首字从 **本端 `/api/chat` 请求发出**起算（`markTurnRequestSent()`，紧靠 `api.chat(...).collect`）；
- 生成速度取「首字 → 收尾」那段，不用 `总耗时 − 首字`（会把排队稀释进分母）；
- 「全程」= 宿主 `durationMs`，于是 **首字 + 解码 ≈ 全程**，缺口只剩几毫秒的时钟对齐误差。

实测那一轮（12.036s / 1476 tok，其中思考 413）：`首字 5.1s · 1476 tok · 生成 212.8 tok/s · 全程 122.6 tok/s`。

### 生成速度的分母也对齐桌面

第一版手机上算出来比桌面快 7%（161 vs 150 tok/s）：桌面「流式 TPS」的分母从**首个任意增量**起算
（思考的第一个 token 就在计时了，`firstDeltaAt`），而手机用的是**首个正文字**。思考先行的那几百毫秒
被算进了分母，速度就偏低；反过来用正文字，速度偏高。现在 `TurnClock` 两个时刻都记：

| 桌面字段 | 手机字段 | 用在 |
|---|---|---|
| `firstTextAt` | `firstContentAt`（正文） | 首 token 延迟 |
| `firstDeltaAt` | `firstDeltaAt`（正文或思考） | 流式 TPS 的分母 |

另外桌面那行里的「均速」（`composerStats.sessionStreamingTps`）是**整段会话**的平均流式速度，
不是这一轮，所以它和手机的「全程」本来就不是一个东西，别直接对账。

### 统计行改成常驻

这一行以前是「没有数就不渲染」，于是聊到 acp、或翻到没有耗时字段的回合时它会消失，输入条跟着往上跳一格。
现在固定占一行，缺项用 `—`：

```
首字 — · — tok · 生成 — tok/s · 全程 — tok/s
首字 1.2s · 483 tok · 生成 104 tok/s · 全程 24 tok/s
```

流式期间照旧只报 `首字 x.xs · 生成中…`（首帧还没到时是 `首字 — · 生成中…`）。

### 顺带修：空表头的表格不显示了

模型经常写「键 | 值」这种**表头留空**的表：

```
| | |
|---|---|
| 文件 | apk/PiDeck-native-0.5.32-release.apk |
```

旧解析器遇到表头全空就直接不认，整段掉回段落，屏上是一堆竖线和 `---`。现在：

- 表头全空 → 认成表，但**不画表头行**（也不铺那条底色带），直接从数据行开始；
- 只有分隔行、没有数据行 → 仍当段落（不然屏上剩一个空盒子）。

单测 193 → **204 条**（新增估算系数、思考与工具入参计入、直播文案带 `≈` 与无值退回 `生成中…`、「首字从请求发出起算」「首字 + 解码 = 全程」「没有请求时刻时退回按下发送」「空表头的表」「showHeader 正常为 true」「只有分隔行当段落」）。


### 统计行流式期间每 2 秒刷新

以前这两个数要等落盘后的 `meta.usage.outputTokens` 才算得出来，于是整轮回复期间只有一行
`首字 x.xs · 生成中…`。现在：

```
流式中：首字 2.8s · ≈640 tok · 生成 152 tok/s · 全程 96 tok/s
收尾后：首字 2.8s · 1248 tok · 生成 150 tok/s · 全程 118 tok/s
```

- **全程**是真实的：请求发出 → 现在，墙钟直接量（与收尾后的口径同一个锚点）；
- **tokens 是估的**：流里没有 usage（帧只有 text/thinking/tool 增量），按字符数估 ——
  CJK ≈0.9 token/字、其余 ≈0.17 token/字符（本会话 66 条消息拟合），工具入参也算输出。
  中位误差约 15%，所以直播里一律带 `≈`；
- 收尾后 `settleTurnStats()` 用真 usage 覆盖，`≈` 消失。**所以收尾瞬间 tok 与两档速度会跳一下**，
  这不是抖动，是从估算切到真值；
- 节拍由 `startLiveStats()` 起、`stopLiveStats()` 收（`finally` 与结算两处都收），不会在空闲时继续跑。

顺带说明为什么没法更准：桌面端的实时 perf 是主进程内存里的对象，只走 IPC 推给渲染层，
`/api/state` 的 runtimes 里只有 `status` 等字段，HTTP 上拿不到半程 usage。

单测 201 → **204 条**

---

## 0.5.31 — 2026-11-05

**补上桌面端那条「首字 / tok/s」统计行；AI 提问卡可以收起来。**

### 节奏统计行

桌面端的那组数是**主进程在流式过程中现测的**（`ttftMs` / `totalMs` / `tps` / `endToEndTps`），
走 `agentsRuntimeState` 边沿推送，**不落在消息 meta 里** —— 手机订阅不到，所以壳自己开秒表：

- 口径完全对齐桌面端：`首字 = 首个正文增量到达 − 按下发送`（思考阶段只有 reasoning 时用首个增量兜底）、
  `生成 tok/s = outputTokens ÷ (总耗时 − 首字)`、`端到端 tok/s = outputTokens ÷ 总耗时`。
- 计时三段：按下发送 → 首个增量 → 收尾；tokens 数在落盘后从 `meta.usage.outputTokens` 取
  （流里没有 usage，只有 text / reasoning / tool 增量）。
- 位置：输入条上方一行小字，流式时显示「首字 1.2s · 生成中…」，收尾后显示
  「首字 1.2s · 483 tok · 生成 104 tok/s · 全程 24 tok/s」。

**已知边界**（数据来自宿主，不是拣着说）：

| 场景 | 首字 | tok/s |
|---|---|---|
| 本机发送并跑完（任意后端） | ✓ | ✓ |
| 翻历史 / 换设备看 pi 的旧回复 | — | 端到端（meta 有 `durationMs`） |
| 翻历史 / 换设备看 dsh 的旧回复 | — | —（meta 只有 usage） |
| acp | — | —（meta 为 null） |

### AI 提问卡可折叠

- 标题栏整条就是开关，**默认展开**，按 `requestId` 记忆；换一道新题重新展开。
- 收起时标题栏右侧仍留一行题干（单行省略），不会变成「有一张卡但不知道在问什么」。
- 展开/收起走 `AnimatedVisibility`，选项多时仍是卡片内部滚动（`heightIn(max = 320.dp)`）。

单测 184 → **193 条**（`data/TurnStatsTest.kt` 钉住口径、meta 解析的三种形状与文案格式）。

---

## 0.5.30 — 2026-11-05

**历史跳转：落到你发的那一句，并闪三下。**

两个毛病：

1. **跳错行**。列表顶上挂着「加载更早的消息」时，LazyColumn 的第 0 项是那个按钮，
   而 `rows` 的第 0 项是第一条消息 —— 原来直接拿 `rows.indexOfFirst { it.key == turn.key }`
   当下标，于是点每一条都落到**上一条**。现在由 `ui/chat/ChatRows.kt` 的
   `historyListIndex(rows, key, leadingItems)` 统一换算，前导项按 `viewModel.hasOlder` 补。
2. **落点不稳**。行高要等布局量完才知道，量之前滚动落在的是估算位置，长会话里会差一屏。
   现在滚完用 `listState.layoutInfo.visibleItemsInfo` 校验目标行是否真贴到顶部，不够就再滚
   （最多 3 次）。

顺带补上「闪一下」：目标气泡从 `primaryContainer` 向主题色过渡、同时描一圈边，
170ms 亮 / 230ms 灭、闪三下，1.8s 后清掉。只动颜色与描边、不碰尺寸 ——
不然列表会跳高度，把追滚带跑偏。

单测 180 → **184 条**（`ui/chat/ChatRowIndexTest.kt` 钉住下标换算的四种情形）。

---

## 0.5.29 — 2026-11-05

**启动页：工作区选择改成下拉，跟后端选择同一形态。**

原来是一排横向滚动的 `FilterChip`（`ui/home/HomeScreen.kt` 的 `WorkspacePicker`）：
项目一多就得左右划，划到一半就忘了选的是哪个，而且同名项目根本分不出来。现在：

- 工作区变成一枚胶囊 + `DropdownMenu`，形态与它右边的后端选择完全一致（同样是
  `SelectChip` + `Icons.Filled.KeyboardArrowDown`）。没选时显示「选择工作区」并走强调色；
  选好之后显示项目名，超长由胶囊自己省略。
- 下拉每项两行：项目名 + 完整路径（`labelSmall`），当前项右侧打勾。
- 工作区与后端并排一行：工作区外套 `Box(Modifier.weight(1f))`，后端那枚按内容定宽 ——
  与顶栏胶囊同一条约束（可伸缩的那一枚必须存在，否则窄屏上一边会被挤没）。
- 选中项下面单独补一行完整路径，确认这个「同名项目」到底是哪个目录。
- 一个工作区都没有时胶囊置灰不可点（空下拉只会让人以为卡住了）。

单测仍 180 条。

---

## 0.5.28 — 2026-11-05

**后端标记补齐第三处：聊天页左侧抽屉的会话行。**

0.5.27 只覆盖了首页「最近的会话」与「全部会话」两处，聊天页左上角抽屉里的会话行
（`native/app/src/main/java/dev/pideck/nativeapp/ui/chat/SessionDrawer.kt` 的 `DrawerSessionRow`）
还是只有一个时间。现在三处列表同一枚 `BackendBadge`：

- 抽屉行的时间右侧加标记，ACP 工具名从 `state.acpTools` 按 `acpToolId` 查。
- 抽屉最窄（390dp 机器上约 300dp），所以时间文本用 `weight(1f, fill = false)` 让位，
  标记只留 6dp 间距、单行不换行。
- `AgentBackend.badgeOf` 的返回类型从 `String?` 收紧为 `String`（每个分支都有值），
  调用处不必再写 `?: "Pi"`。

单测仍 180 条。

## 0.5.27 — 2026-11-05

**后端标记补到首页「最近的会话」。**

0.5.26 只把标记加在「全部会话」列表的行上（`ui/sessions/SessionsScreen.kt` 的 `SessionRow`），
而首页落地页那份「最近的会话」走的是另一个 composable（`ui/home/HomeScreen.kt` 的 `RecentSessionRow`），
于是用户装完打开首页看不到任何标记。

- 标签抽成共用控件 `ui/theme/Controls.kt` 的 `BackendBadge(label, muted)`，两个列表都用它。
- 首页「最近的会话」的时间行改成 `Row`：`项目 · 时间` 在左，后端标签在右。
- 文案仍由 `AgentBackend.badgeOf(backend, acpToolName)` 统一给，别在 UI 里各拼一份。

## 0.5.26 — 2026-11-05

**新建会话默认回到 pi；会话列表能看出这一条是哪个后端。**

- 后端选择器不再「记住上次选的后端」：每次进首页都是 `Pi`。桌面端的 `defaultAgentBackend`
  不经 HTTP 暴露，与其猜一个「上次用的」当默认，不如跟 pi 对齐。
  选的 ACP 工具在桌面端被删掉时自动退回 `Pi`（不会建出宿主不认识的会话）。
- 会话列表每行的时间后面加了后端小标签（`AgentBackend.badgeOf`）：
  `Pi`（弱色）/ `DSH` / ACP 工具名 / `图像生成` / `视频生成`。
  桌面端库里 dsh 与 pi 混着放，同名会话并列时靠它区分。
- 顺手修了 `RuntimeStateLiveTest` 的误报：它挑的是「第一个 idle 运行时」，
  而 idle 的 runtime 上下文窗口已经卸载（`contextWindow = 0`）→ 现在挑正在跑的那个，
  没有在跑的运行时才跳过。

### 测试

`data/AgentBackendTest.kt` 补 2 条（`badgeOf` 各后端文案 + 工具名缺失时退回 `ACP`；默认选项是 pi），
合计 180 条 JVM 单测。

## 0.5.25 — 2026-11-05

**新建会话可以选 Agent 后端了（Pi / DSH / ACP 工具）。**

桌面端 composer 里一直有后端选择器，但它读的是主进程 `createSessionDraft(body)` 的入参；
手机端只发 `{ projectId }`，所以新建出来的永远是默认后端。这次补上：

- 首页第一句输入框上方多了一行「后端 Pi / DSH / CodeBuddy」胶囊（下拉里带一句说明）。
  选项 = 内置 pi + DSH + `/api/state` 的 `acpTools`（桌面端把禁用的工具过滤掉了，这里直接用）。
- 选择随 `POST /api/sessions` 一起发：pi 不写 `backend`（宿主只认 `dsh` / `acp`，写别的会退回 pi），
  DSH 写 `"dsh"`，ACP 写 `"acp"` + `acpToolId`。
- 选择记在本地（`Prefs.agentBackendId`，`""` / `dsh` / `acp:<toolId>`）。桌面端的
  `defaultAgentBackend` 不走 HTTP，所以「默认项」只能是上次自己选的；
  工具被删掉时自动退回 pi，不会建出宿主不认识的会话。
- 会话页按后端收口：非 pi 会话不再摆模型与思考档位 —— 宿主对 acp 会话根本不落
  `model` / `thinkingLevel`（`createSessionDraft` 里 `acp ? void 0 : …`），DSH 走它自己的
  模型体系 —— 改为只显示一个后端标记。安全等级原本就只对 pi 生效（`privilegeControlFor`）。

### 限制

- `imagegen` / `videogen` 走不通这条路由（实测 `backend` 写它们，宿主创建出来的记录是空的），
  所以不列在选项里。
- 桌面端的 `defaultAgentBackend`、`hiddenModules`、`acpEnabled` 都不经 HTTP 暴露，
  手机端既读不到「默认后端」，也没法把 DSH 在后端列表里藏起来；要根治得宿主加一个
  `GET /api/launch-defaults`。
- DSH 模块在桌面端不可用时，发送会回 `dshUnavailable`（落在 `session.backendUnavailable`），
  手机上会显示宿主给的原文错误。

### 测试

`data/AgentBackendTest.kt`（7 条）：选项顺序（pi → dsh → 各 ACP 工具）、空 id 跳过、
pi 不发 `backend`、`dsh` / `acp` 的 wire 值、`idOf` ↔ `parse` 往返、工具被删后退回 pi、
工具名空时退回 id。合计 178 条 JVM 单测。

## 0.5.24 — 2026-11-05

**手机发的图片在会话页里能看见了，表格也按表格画了。**

### 图片

- 原因：宿主 `/api/sessions/:id/messages/page` 对 user 消息会附带
  `images: [{type, data, mimeType}]`（`data` 是裸 base64），而本地 `ChatMessage` 没声明这个字段，
  kotlinx 直接丢掉了 —— 会话页只剩一句「（N 张图片）」，图从来没被读进来。
- 现在 `ChatMessage.images` → `TimelineItem.UserMessage.images` → 用户气泡里的缩略图：
  单张大图（200dp，Fit）、多张两列网格（132dp，Crop），点开是全屏查看（黑底 Fit，点任意处关闭）。
- 解码在 `ui/chat/MessageImages.kt` 里做，按缩略图尺寸 `inSampleSize` 降采样 + `LruCache(24)`，
  不会因为一条消息四张 1568px 原图就把内存顶起来；解不出来就留占位块，不崩。
- 刚发出的消息立刻带图上屏（本地气泡直接用压缩好的 base64），不再显示「（1 张图片）」这种占位文字；
  落盘后由历史记录接管。

### 表格

- 原因：Markdown 解析器只认代码块 / 标题 / 列表 / 引用 / 分隔线，没有表格块。
  `| 项目 | 版本 |` 与 `|---|:--:|` 于是掉进「段落」：竖线原样漏出来，单元格被折成一行行文字，
  窄屏上还会把两列挤在一起。
- 现在按 GFM 解析（`MdBlock.Table`）：表头 + 分隔行的列数一致才算表格，`:--` / `:--:` / `--:`
  分别对应左 / 中 / 右对齐；渲染成表头底色 + 网格线的等宽表格，列数 ≥ 4 时横向滚动（每列 150dp），
  单元格内仍支持 `**粗体**` / 反引号行内代码。
- 容错：某一行少列补空、多列截断（模型手写表格经常对不齐，不能为了这个整块不认）；
  单元格里的 `\|` 当字面竖线；代码块里的 `|` 不会被误判成表格。

### 其它

- 新增 9 条单测（表格解析 6 条 + 图片映射 3 条），合计 171 条。

## 0.5.23 — 2026-11-05

**修 0.5.22 的「进不了会话页」**（0.5.22 装完点会话就闪回，功能一个都没法用）。

- 原因：聊天页 ViewModel 的 `init` 里读了一次本地偏好（上次选的发送档位），
  而被赋值的 state 声明在文件更靠后的位置。Kotlin 按文本顺序初始化属性，`init` 先执行时
  那个 `by mutableStateOf(...)` 的委托字段还是 `null` —— 一赋值就 `NullPointerException`，
  ViewModel 构造失败，会话页根本进不去。编译期完全看不出来。
- 修法：把「运行中发送」那组 state 挪到 `init` 之前，并加了一条守门测试
  （`ChatViewModelInitOrderTest`：init 里要赋值的 state 必须声明在 init 前面）。
- 功能与 0.5.22 一致，没有其他改动。

## 0.5.22 — 2026-11-05

**运行中的消息可以选「怎么发」了**，并补上这份更新日志。

会话还在跑的时候，输入框里打的内容有三种去处（桌面端「忙碌时发送」+「并行问询」两处的合并）：

- **加入当前回合**（steer）→ `POST /api/sessions/:id/prompt` + `streamingBehavior: "steer"`：
  不打断这一轮，模型在下一步 LLM 调用前就看到它，回复顺着已有的流继续逐字出来。
- **排队到下一轮**（followUp）→ 同一条通道 + `streamingBehavior: "followUp"`：
  本轮结束后才发。输入条上方会出现「已排队 N 条」的提示条，消息一旦落进历史，提示自动消失
  （宿主不回传队列内容，所以这一条是客户端自己的账）。
- **并行发送**（ask）→ 另开一个**匿名会话**（`POST /api/sessions/anonymous`，`noSession: true`，
  不落盘、不进项目列表）把问题发过去，答案显示在输入条上方的「并行问询」卡片里，
  逐字流式更新；可以「插入输入框」把它当成下一条消息的素材，关掉卡片时会顺手停掉那个匿名运行时。

细节：

- 档位只在「会话正在跑 + 输入框有内容」时出现，按钮排布是 `[档位] [停止] [发送]`；
  空闲时没有歧义，不显示选择器。
- 选过的档位记在本地（DataStore），下次进来还是它；换一档也不改会话记录。
- 运行中的消息**不带图片**：这三条通道的请求体里都没有图片字段，带图会明确提示，
  而不是把图悄悄丢掉。
- 三档的字符串与桌面端设置一致（`steer` / `followUp`），只有「并行发送」是客户端自己的
  `ask`，因为它本质上是另一条路（匿名会话）。

新增 `CHANGELOG.md`（本文件），并把「完整更新日志」的入口放进 README。

## 0.5.21 — 2026-11-05

- **顶栏不再挤掉历史按钮**：查看上下文后出现的「上下文 N%」胶囊会把右侧的历史按钮挤成 0 宽
  （Compose `Row` 按顺序分配，固定宽的胶囊 + 弹簧 `Spacer` 一超宽，最后一个按钮就没了）。
  改成模型胶囊外包一层可伸缩的 `Box(weight(1f))`，剩下的宽度全给它。
- **点完成通知直接进那个会话**：以前通知只把 App 叫起（`PendingIntent` 里没带任何标识），
  冷启动停在启动页、热启动停在原来的页面。现在完成通知带 `deviceId` + `sessionId`，
  冷启动直接把导航起点指向该会话，热启动经 `onNewIntent` 就地跳转；
  通知 id 也改成 `(deviceId, sessionId)` 的哈希，两台设备的同名会话不再互相覆盖。

## 0.5.20 — 2026-11-05

- **顶栏显示真实生效的默认模型与思考档位**：新建会话的草稿记录里本来没有 `model` /
  `thinkingLevel`（宿主的启动默认值只在 Electron 侧套用，Web API 不返回、也不写进记录），
  于是手机上新会话顶部显示「选择模型 / 思考 不思考」。现在记录为空时改读
  `POST /api/sessions/:id/runtime/state` 的 `provider` / `modelId` / `modelName` /
  `thinkingLevel`（运行起来后可得），只补显示、不回写记录；运行起来之前显示
  「默认模型 / 思考 默认」。

## 0.5.19 — 2026-11-05

- 权限位按后端分发：`pi` 会话用安全等级（`security`），`dsh` 会话才用权限预设；
  旧版本误写到 `pi` 会话上的 `permissionPreset` 会被清掉。

## 0.5.18 — 2026-11-05

- 会话状态灯改用语义色（运行中 / 等待输入 / 结束）。
- 修上下文用量解析（`runtime/state` 的回包套了两层 `value`，之前取不到数字）。

## 0.5.17 — 2026-11-05

- 运行中的会话在侧栏显示呼吸点；工作区折叠时移到标题行，不再占一行的宽度。

## 0.5.16 — 2026-11-05

- `@` 引用改为递归索引整个工作区（不再只看当前目录）。
- `/` 命令接宿主 `runtime/commands`：宿主认识的命令原样送出，客户端自己接管的（`/new`、
  `/compact`）留在本地处理。

## 0.5.15 — 2026-11-05

- 导出会话为 HTML（`runtime/export-html`）、权限预设切换、上下文用量与 `/compact` 压缩。
- 输入框的 `@` 文件引用与 `/` 斜杠命令（含参数补全）。

## 0.5.14 — 2026-11-05

- 输入区去掉方块状底板，改成向上渐隐的遮罩 + 实心圆角卡片，消息滚到底下时不再出现边界。

## 0.5.13 — 2026-11-05

- 侧栏选中的会话改成缩进圆角的一条（跟桌面端一致）。

## 0.5.12 — 2026-11-05

- 过程组里的思考逐段单行显示（`> 思考` 摘要 + 展开全文），不再整片铺开。

## 0.5.11 — 2026-11-05

- 工作区卡片名称上下等距；输入草稿按会话各自保留（换会话再回来还在）。

## 0.5.10 — 2026-11-05

- 输入条收成单张卡片：附件、`@`、`/`、发送全部放进卡片底部。

## 0.5.9 — 2026-11-04

- 换回原版桌面图标。
- 会话记录里缺 `model` / `thinkingLevel` 时不再显示错位。

## 0.5.8 — 2026-11-04

- 历史按钮改为「本会话问过的每一句」列表，点一条滚回该位置（原来只是滚动到顶）。

## 0.5.7 — 2026-11-04

- 侧栏工作区卡片加边框，每组默认先露 5 条（可展开）。
- 顶栏默认显示思考档位，新增历史记录按钮。

## 0.5.6 — 2026-11-04

- 侧栏收窄到 300dp，按钮统一矩形风格（和桌面端对齐）。

## 0.5.5 — 2026-11-04

- 侧栏样式收口（本轮同时把「下载页只写当前版本」写进仓库约定）。

## 0.5.4 — 2026-11-04

- 思考并入过程组，工具调用与思考不再交错成两段。
- 仓库收口到原生客户端：README、GitHub Release 流水线都改成构建 `native/`。

## 0.5.3 — 2026-11-04

- 过程组跟随贴底；思考回到消息流；右侧栏换图标。

## 0.5.2 — 2026-11-04

- 修文件树进不了二级目录。
- 文件 `@` 引用、子任务默认折叠。

## 0.5.1 — 2026-11-04

- AI 提问卡（宿主 `pendingUiRequests` 的选项要能回传）、过程组折叠、子任务面板。

## 0.5.0 — 2026-11-04

- 正式包换回 `top.caoayu.pideck`（与早期版本同包名，可就地覆盖升级），
  调试包保留 `.native` 后缀。
- release 签名复用发布用 keystore，出包流程写成文档。

---

## 0.1.x-native 阶段（2026-11-04，开发期迭代，未对外发布）

从零搭起原生客户端的那 24 个版本，按顺序大致是：

- 工程骨架 + 协议层 + 配对 + 会话列表（0.1.3 起）→ 聊天页时间线 / 流式渲染 / Composer（0.1.4）
- 对话框贴合底部、发送与流式时自动跟随（0.1.4–0.1.5）
- 订阅会话流显示「别处发起的回复」，后台看护服务 + 跑完通知（0.1.6）
- 扫码配对（0.1.7）、工作区抽屉（待办 / 改动 / 文件）（0.1.8）
- 设置页、工作区可折叠（0.1.9）、会话列表按项目分组折叠（0.1.10）
- 冷启动直进上次会话（0.1.11）、流式贴底与状态栏跟随主题（0.1.12）
- 折叠状态落盘 + 长按菜单（复制全文 / 重命名 / 只看这个项目）（0.1.13–0.1.14）
- 启动动画 + 首页（选工作区发起会话）（0.1.15）
- 之后补齐中文文案、错误提示与出包脚本（0.1.16–0.1.24）

这段时间踩过的坑（网络请求必须切 IO 线程、`/api/state` 的浮点时间戳会让整份响应解不出来）
记在 `AGENTS.md` 里。
