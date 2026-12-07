# 协作台 0.16.2 arm64 静态审计 C

**主窗口从 Broker 加载业务网页。桌面端随包携带本地辅助页面和可独立升级的 Node Worker。远端 Claude Code 作为命令行子进程执行任务，访问用户电脑时，Broker 将 MCP 调用转换为指定设备主动领取的操作。** 因此，同一个对话中的模型进程、项目文件、浏览器界面可以分别位于三台机器。

样本以本目录 `manifest.txt` 为索引。下文 U 表示 `unpacked/`，D 表示 `binaries/worker/app/dist/`，I 表示 `binaries/worker/app/scripts/install/`。除明确标注“推断”“未验证”的地方，描述的均为本版源码可达行为。未启动程序、连接服务器或测试账号。源码中的 Windows 分支属于这个安装包携带的跨平台实现。

## 1. 窗口、页面来源和导航

|界面|容器和来源|可核对的行为与位置|
|---|---|---|
|主窗|BrowserWindow 自身的 webContents，远程 HTTP(S)|U/main.js:629、647、786，`win.loadURL(appUrl())`。preload.js，contextIsolation/sandbox 开启、nodeIntegration 关闭。|
|float|独立透明 BrowserWindow，本地 pages/float.html|U/lib/float.js:146、225、713、733。主进程定期从业务页调用 floatSnapshot，清洗后发给胶囊。点击问答等动作可再交回主业务页。断网时本地绘制层仍属于安装包。|
|float-hit|另一个 BrowserWindow，本地 pages/float-hit.html|U/lib/float.js:238、304。接收命中区域鼠标、滚轮与键盘输入，通过 hitInput 转交胶囊。|
|connect|独立 BrowserWindow，本地 pages/connect.html|U/main.js:1402、1432、1494。U/lib/worker/views.js 的 first、none、steps、login、done、notOnline、failed 生成视图数据，主进程决定连接、取消、重试等动作。|
|find|主窗承载的 WebContentsView，本地 pages/find.html|U/main.js:663、U/lib/find.js:16–54。输入发生在子视图，查找发生在宿主 webContents，匹配计数再回传。|
|glow|独立覆盖窗口，本地 pages/glow.html|U/main.js:289、U/lib/glow.js:71、139。Esc 提示可使用同页的 esc 哈希，显示屏边缘效果。|
|offline|复用主窗，本地 pages/offline.html|U/main.js:739–801，加载失败走 loadFile 并传 host、reason、n；U/pages/offline.js 和 preload.js 的 retry 重新加载远程入口。|

默认是 `https://189-24-70-252.sslip.io/ui`。U/config.json、U/main.js:106、202–203 的优先级为已保存 settings.server、合法 AB_DESKTOP_SERVER、包内配置。U/lib/links.js 的 normalizeServer 仅保留 origin。主窗发生顶层导航、重定向或打开新窗口时，guard/classify 区分同源网页、同源 blob、允许创建的 about:blank 子窗、交系统打开的其他 HTTP(S)/mailto、拒绝的其他协议。子窗有单独的 childWindowOptions。U/main.js:1555–1566、1598–1608 的 followMove 只采信当前 origin 的响应，检查 X-Bridge-Moved 后保存新 origin；目标要求 HTTPS，localhost/127.0.0.1 可用 HTTP。通知跳转特定对话另走 openThread，待业务页的会话清单就绪后调用 select(id)，见 U/main.js:1058–1074。

网络路径也有切换。U/lib/route.js 的 Route.start、remembered、choose、trouble 与 U/main.js:205–237 通过独立 session 测直连和系统代理，同等条件优先保持现状，达到差值阈值才切换；使用 PAC 单独处理服务器主机。网络指纹、origin、代理规则匹配时可复用近期选择，直连遇故障可退回系统代理。此决策改变连接路径，服务器迁移才改变业务 origin。

## 2. 三条更新路径

|对象|触发、验证、替换边界|
|---|---|
|Web HTML/JS/CSS|D/web.js:19、94–108、205–231、293–312、421 以 ../ui/app.html 提供 /ui，合并脚本片段、给资源加版本标记，页面与未版本化资源可重新验证，匹配的版本化资源可长期缓存。D/api-live.js:45 把 `ui: appUiTag()` 放入 SSE hello。web.js:223 的注释说明已打开的页面比较自己的 tag 并在不同时重载。**证据边界**：本提取目录没有 binaries/worker/app/ui/，能够核实 HTML 供应、标记生成和广播；浏览器侧比较、延迟重载等细节仅有服务器注释佐证。这是页面版本切换，没有观察到开发时模块 HMR。|
|Worker 侧车|D/worker.js:1478 的 stageUpdate、D/self-update.js:36、138–168、171–231。Broker 报版本，已安装副本加更新锁，下载 /download/agent-bridge.tar.gz（Windows 为 zip），临时解包，核入口、目标版本、Node engines。updatesSigned() 取决于可信钥匙集，本版 D/updatesig.js:28–48 内嵌公钥，checkRelease 验签与内容；覆盖范围为 dist、scripts、package.json 及签名文件。保留备份，失败还原，startSuccessor/servingBy/standBy 交接服务权。随包 Node 运行时不会随此包升级。|
|Electron 壳与本地页面|binaries/app-update.yml 指定 generic 源和缓存目录；U/main.js:375 以当前 origin 构造 /desktop/update，U/lib/updater.js:224 再附 system。verifyUpdate 校验目标系统相符的产物、版本、文件名、size、SHA-512、时间及项目 Ed25519 签名，冻结/核对实际交给 electron-updater 的对象，再 downloadUpdate；ready 后按策略或用户操作安装。U/lib/updatesig.js:45–80、110–161；U/lib/updater.js:244–274、364–415。Mac 另等原生 updater 接收，Windows 有退出后重开和显示状态的 watcher（U/lib/reopen.js:299，reopenLater）。|

三者的信任与版本分别生效。部署 Web 前端可调整已经暴露的桌面 API 的调用方式；新增 preload 方法或本地页功能则要交付壳更新。侧车能先于壳升级，所以清单里的 Worker 0.164.1 是随包版本，只能由运行时证据确定某台机器实际使用的版本。

## 3. 谁启动什么，谁执行模型

|位置|职责与源码证据|
|---|---|
|桌面 Electron 主进程|窗口、导航、系统通知、目录选择、网络、麦克风权限、可选 SSH 安装、加密保存登录、配对编排、启动或停止文件服务。U/main.js 的 setUpIpc、lendFolders、setUpSession；U/lib/settings.js、notify.js、worker/connect.js。|
|桌面 Node Worker|登录识别后按账号借出文件夹。U/lib/worker/folders.js:84 明确启动 `[lay.cli, 'worker', '--config', lay.config, '--folders-only', ...]`；退出登录停止壳管理的借出实例。手动“连接 GPT”走 U/lib/worker/connect.js:45、90–164，检测 Codex 登录、兑换配对码、写 Worker 配置、运行 I/codex-mcp.mjs、由 launchd 或 Windows 登录服务承接常驻 Codex Worker 和文件服务。U/lib/worker/layout.js 的 AGENT 与 bundled/layout 区分随包载荷与用户数据中的安装副本。连接向导和已经注册的常驻服务有不同生命周期。|
|Broker|D/cli.js:193–208 明确分开 broker 和 worker。D/web.js 提供 UI，api-*.js 处理身份/任务/工具路由，service.js、store*.js 管理状态与调度，api-live.js 推送变化。D/worker.js:2175 主动 claim 工作，D/worker-task.js:104 上报 complete。package.json 的单一 bin 指向 dist/cli.js，因此安装包带两种角色的实现。桌面启动链选择 worker；没有由桌面常规启动分支启动 broker 的证据。|
|执行 Claude 或 Codex 的节点|D/runners.js 的 makeRunner / ClaudeRunner 和 D/codex.js 的 CodexRunner 在被选中的 Worker 机器启动相应 CLI。Broker、模型执行节点可逻辑分离；是否部署在同一物理主机、是否“海外”、请求最终出口及供应商网络路径，静态包无法验证。|

**Claude。** D/runners.js:263、309、349–367、402–434 根据能力组合非交互 -p、--output-format stream-json --verbose，旧能力回退 json。双向流另加 --input-format stream-json。可设置模型、任务 MCP 配置和 permission-prompt-tool。D/claude-session.js 的 ClaudeSession 维持进程和 stdin，多轮重用；恢复已有对话传 --resume 和 sessionId，具备能力时可从指定条目分叉。D/claude-stream.js 的 modelEvent、describeClaudeTool、usageDetail 解析事件、用量和工具步骤。读到的任务主路径由 CLI 驱动，没有发现该路径用 Broker 直接调用 Anthropic Messages API 代替 CLI。CLI 内部如何访问供应商不在样本中。

**插话与侧聊。** D/worker-steer.js:12–24、70–116 的 deliverSteer 通过 taskId 找运行中的发送器，带附件时先传输，再往活跃会话注入用户消息，seen/reply 回报 Broker；发送器尚未注册可等待，已结束可能返回 false。readNowSends 提供停止当前步骤以立即读取的能力。D/worker-side.js 的 SideDesk.answer、inCopy 是旁支问答。运行中插话能力有 runner/会话条件，不能由按钮推论所有 Codex 进程都支持同一协议。

**Codex。** D/codex.js:146–185 的 args/run 使用 exec --json、-o 输出、按任务模式设置 read-only/workspace-write，提示走 stdin。安全有效的 sessionId 走 exec 的 resume 分支；支持模型参数、部分图片、逐行事件解析。I/codex-mcp.mjs 和 D/codexsetup.js 配置 claude_collab；I/codex-skill/claude/SKILL.md 明示 Codex 先 bridge_status，再 send_task，可传 workdir、group、topic、mode，最后 get_result。Skill 是调用指引，真正派单和等待发生在 Broker。

**账号与执行环境。** D/api-claude.js 与 D/claude-login.js 对接执行节点上的 Claude 登录流程；后者描述并实现节点上的 CLI、浏览器、画面与输入转发。D/claude-accounts.js 以 CLAUDE_CONFIG_DIR 隔离订阅，按可用额度和账号归属选池，延续会话时可复制会话文件。D/claude-models.js 维护 CLI 模型选项。D/claude-shared.js 管 Windows rooms 共用 Claude 可执行文件的升级校验；与桌面壳、Worker 包及 Web 的发布周期分别处理。

## 4. 从远端模型到用户文件的往返

1. 网页任务或 Codex 的 claude_collab 发起任务。D/api-tasks.js、D/api-mcp.js 的 tools 和 D/mcp.js 的 buildTools/McpHandler 记录调用方账户、设备、会话和请求；工作目录归属与目标计算节点可以不同。
2. 计算 Worker 以 /api/worker/claim 领取任务。D/worker-task.js 构造运行目录、提示和本轮工具配置，D/prompts.js 向模型说明使用哪一端的项目工具。模型侧用任务级 MCP；可经 D/run-relay.js 的 RunRelay 中转到 Broker。D/api-mcp.js 的 runEndpoint 对 project/approval 采用任务级凭据，处理 JSON-RPC、等待、取消、断线重试和关联同一次调用。
3. /mcp/project 的 ProjectMcp.handle（D/mcp.js:1389–1477）在 tools/list 按模式和上下文过滤工具。tools/call 交给 `svc.folders.projectTool(...)`。D/folders.js:622 起重新检查正在执行任务，区分 Broker 自己能完成的记忆、调度、项目协作和需要设备执行的文件、命令、屏幕操作。工具列出和实际执行分别有检查。
4. D/project-ops.js 的 ProjectOps 关联账号、设备、操作 ID、等待者、取消和返回。文件主机在 D/project-serve.js:257 主动长轮询 /api/worker/ops，收到操作后在 :387 调用 `this.host.handle(op, ac.signal)`，:402 向 /api/worker/ops/result 回传。D/project.js 的 ProjectHost 执行，按类别转项目文件、运行器、后台命令或屏幕处理器。D/project-ops.js:871 完成等待者，ProjectMcp 回送文本、图片，特定文件由 relay 存入运行目录。**本机无需让远端直接连入 Electron，也无需远程挂载整个项目。** 操作结果和需要的文件内容仍可跨机传送。
5. 项目自定义 MCP 走第二条分支。D/api-mcp.js 的 /mcp/project 可注明 server，D/mcp.js 的 ProjectMcp.passOn → D/folders.js:1020 projectServerCall → 文件主机 → D/project-mcp.js 的 ProjectMcpServers。readMcpJson/confOf 解析 .mcp.json，按条目使用 stdio、HTTP 或 SSE；项目条目核对 approved 状态，按会话复用；callConf 对本机/账号工具可过滤 enabled/disabled。动态工具名来自对应服务的 tools/list，安装包无法穷举某个账户后来添加的工具。
6. 项目 Hooks 在文件主机执行。D/project-hooks.js 的 loadHooks/runHooks/asClaudeTool/withUpdatedInput 读取 .claude/settings.json 和 settings.local.json，把已支持的操作映射为 Claude 工具事件；D/project.js:510–521 可在 PreToolUse 拒绝、要求询问或更新输入，实际操作后发 PostToolUse；另外处理 SessionStart、UserPromptSubmit、Stop。Hooks 是操作执行的前后处理。claude-stream.js 对 CLI 工具事件的解析是进度展示，不能单凭此推断它拦截所有原生工具或把每条 Shell 都转发本机。

**权限与数据范围。** U/main.js:1279 的 pickFolder 返回路径，跨机执行另经项目绑定、任务身份、模式和操作判断。U/lib/local-files.js 的 where/open/respond 用于本机媒体预览，与项目 MCP 文件操作不同。D/screen.js:1010 默认仅 win32 构造 ScreenHelper；D/folders.js 的 screenOffered/screenTool 按任务提供工具。Mac arm64 桌面安装包带有 Windows 电脑操作代码，不能据此确认这台 Mac 可作为同等能力的被控桌面。

**跨机恢复的实际数据。** D/worker-task.js:2132–2137 在回合后安排会话副本上传。D/session-copy.js 的 keep（:125）将压缩后的 Claude 会话文件交给 /api/worker/session-copy；另一台执行机在 claim 得到 session_copy 且本机没有该会话时，由 restore（:79）与 putBack（:64）恢复到此机器上 Claude 使用的会话目录，然后再 --resume。这条链会经 Broker 传递会话内容，和仅传 task ID 有实质差别。D/project-base.js 的 relIn/mustStayInside 处理普通项目文件路径与链接越界；Shell、外部 MCP 和电脑操作有各自执行条件，不能从文件路径检查推断统一的 OS 沙箱。

## 5. 工具和业务能力

附录 B 逐项列出固定 MCP 工具并定位定义。D/mcp.js 的 buildTools 有六个跨 Agent 工具；ApprovalMcp 有 approve；ProjectMcp 按请求模式、来源、repo、日程、记忆设置、屏幕资格、Space/协调员或成员角色过滤。实际可见清单取决于会话。以下各层还有业务 API 或 Worker 内部操作，不能据其存在直接给模型增加同名工具。

|能力|运行位置与证据|
|---|---|
|文件与项目|D/project.js 的 ProjectHost，project-find.js、project-run.js、project-bg.js、project-notebook.js、project-web.js。读写、精确编辑、搜索、删除、移动、目录清单、Notebook 编辑、项目命令、后台输出/停止、Web 获取。use_folder、use_repo 变更工作上下文，present 声明交付物。|
|Skill 与工具库|D/tools-local.js 的 localSkills/localMcp/localToolsView 枚举本机配置；tools-skill.js 的 skillBundle、安全相对路径、平台筛选及 skillForRun 处理包；tools-store.js 的 AccountTools 保存账号工具；tools-format.js 处理配置表示，api-tools.js 提供管理接口。导入 Skill、注册 MCP、由模型调用 MCP 工具是三个步骤。|
|Schedules|D/api-schedules.js、schedules.js 及 schedule-rules.js/schedule-time.js 管理周期、运行、暂停，按时产生任务；check_back_later 和 watch_pull_request 由 wakes.js 管。无人值守回合受专门的工具/审批约束。|
|Memory|D/api-memory.js、memory.js、store-memory.js。列出、读取、写入、替换、追加、删除记忆，搜索历史和最近对话。Broker 按账户、设置、任务归属决定可见范围。|
|Spaces|D/api-spaces.js、spaces.js、space-peers.js、lanes.js。协调员启动、指派、读取、停止子对话，成员可见项目文件库和允许查看的同伴；lane 管同类工作排队。可核实多对话/多 Agent 协作；跨账户人员权限应以具体成员/API 鉴权为准，不能由名称推定所有参与者共享全部消息。|
|交接|I/codex-skill/claude/SKILL.md 的 send_task 是跨 Agent 委托；D/repo-move.js 的 RepoMoves.useRepo 和 session-copy.js 的 findSession/putBack 支持切换工作环境、恢复会话素材；D/handoff.js 的 ServingLock、writeRunning、writeCarry 处理同设备进程交班与未完操作；D/handover.js 的 readHandover 处理 present 交付单。四种动作的对象不同。|
|Approvals/Holds|D/api-mcp.js、mcp.js 的 ApprovalMcp、approvals.js 的 Approvals 接受本轮权限询问，等待允许/拒绝；通知/悬浮窗可展示审批。D/api-holds.js、holds.js 的 Holds 管独占资源、排队、释放；D/lanes.js:88 明确注册 lane。D/hold-kinds.js:27、113–114 还注册 screen、folder、merge、deploy、direct。D/knobs.js:322–328 默认 direct 为 on，其余这五类中的四类为 shadow（记录冲突），可配置 on/shadow/off；线上设定未验证。|
|Computer Use|D/mcp.js:1161–1369、D/screen.js 的 requestOf、inputRequest，Windows 原生助手在 binaries/worker/app/scripts/windows/ab-screen.cs。查看窗口、读取控件/截图、打开应用、语义控件操作和鼠键操作序列。远程登录浏览器的画面控制属于单独的 claude-login 路径。|
|语音|U/main.js 的 setUpSession 按 origin 和音频类型放行麦克风，在 Mac 请求系统权限。D/voice.js 和 api-voice.js 描述/实现页面音频分块，经 Broker 持有的 WebSocket 交百炼实时 ASR，结果回到输入框由用户确认发送。业务页录音工作线程原件缺失，实际服务开通与识别效果未验证。|

## 附录 A　contextBridge 与 IPC 对照

方向按页面视角。send 是单向通知，invoke 有异步响应，sendSync 同步返回，on/listen 是主进程向页面推送，无同名 ipcMain.handle。U/main.js 的 setUpIpc:1083–1294 对主业务页多数请求校验主窗 webContents、顶层 frame 及当前 origin；find 校验视图所有权，float/hit 同时检查窗口所有权和 file:，connect 核对引导窗 sender。onLiveEvent:981 单独检查主窗与 origin。以下用完整 channel 名；无 IPC 的属性明确标出。

|window.abDesktop 成员（U/preload.js）|Channel|主进程行为或返回|
|---|---|---|
|version、newTitle、mic、platform、translated、titleBarOverlay|无|版本来自启动参数；标题及麦克风能力提示，平台，Rosetta 条件标记，条件标题栏高度。|
|deviceId；thisComputer()|ab:device-id；ab:this-computer|同步读取可选旧设备 ID，或读取当前 id/host/connecting。|
|fullScreen；onFullScreen(fn)|ab:fullscreen?；ab:fullscreen|Mac 标题栏模式读初值、订阅状态推送。|
|pickFolder()；pathOf(file)|ab:pick-folder；无|系统目录选择器返回路径或 null；后者直接调用 webUtils.getPathForFile，失败返回空串。|
|connectGpt()；findInPage(text)|ab:connect-gpt；ab:find:open|打开连接向导；打开本地查找栏，初始文本最多 200 字符。|
|setNotify(p)；setTheme(t)|ab:notify-prefs；ab:theme|通知选项 notify/sound/when/off 清洗后供 notify.decide 使用；主题清洗、保存并刷新窗口。|
|freshConnections()；netInfo(since)|ab:net:fresh；ab:net:info|关闭现有连接并按需调整路由，每 20 秒限一次；返回路径及指定时间后错误。|
|escBy()|ab:esc:by|escWatch.who 判定 person/program/unknown。|
|ssh.hosts()；ssh.install(host,code)|ab:ssh:hosts；ab:ssh:install|列本机 SSH 配置主机；串行调用 ssh.install，绑定当前 origin。|
|local.open({task,pfile,path})|ab:local:open|调用 local.open，返回媒体 URL/name/size/type 或失败原因，路径/项目文件择用。|
|update.state()；update.onChange(fn)；update.install()；update.check()|ab:update:state?；ab:update；ab:update:install；ab:update:check|同步状态；订阅状态变化；安装就绪包；主动检查每分钟最多一次。|
|float.show()；float.settings()；float.setSettings({motion,onMinimize})|ab:float:show；ab:float:settings?；ab:float:set|主窗进入胶囊、同步读设置、清洗保存设置并通知胶囊。|
|keptLogin.available；keptLogin.who()|ab:login:state?|系统存储是否可用、已保存用户名。|
|keptLogin.login()；keptLogin.save(username,password)；keptLogin.forget()|ab:login:get；ab:login:save；ab:login:forget|隔离 preload 取本 origin 凭据并自行 POST /ui/login，网页只得登录结果；401 时忘记；主进程保存或删除此 origin 的登录信息。|
|retry()，仅 file: 分支|ab:retry|离线主窗重新 load()，该上下文仅暴露 retry。|

**无页面 API 的配套 IPC。** U/preload.js 的 watchStream 在根路径或 /ui[/] 检查 /ui/whoami 并监听 /api/stream，ab:logged-in / ab:logged-out 启停借出文件服务；ab:event 提交裁剪后的 task、approval、seen 给通知决策；主进程推 ab:reconnect 触发重连。makePairings 收主进程 ab:pairing:create，使用当前网页的同源登录 POST /api/pairings，回 ab:pairing:result，主进程以 pairingResult 关联请求。该内部路径未作为网页函数暴露。

|本地页面成员|Channel|主进程行为/发送含义|
|---|---|---|
|abConnect.ready()、fit(height)、act(action)、onView(fn)|ab:connect:ready、ab:connect:fit、ab:connect:act、ab:connect:view|就绪时重发已有 view；高度限制在 120–640 并首次显示；connect/retry/getCodex/later/cancel/close 由 setUpConnectIpc 分流；view 为视图推送。|
|abFind.query(text,forward,again)、close()、onShow(fn)、onResult(fn)|ab:find:query、ab:find:close、ab:find:show、ab:find:result|交 state.find.query/close；推送初始文本、active/matches/text/final。|
|abFloatHit.input(e)、onCursor(fn)|ab:float:hit、ab:float:cursor|校验 t、x/y、dx/dy、k，送 hitInput；反向通知光标样式。|
|abFloat.platform、radius|无|平台和系统窗口圆角值。|
|abFloat.ready()、zones({rects,hold})、act(a)|ab:float:ready、ab:float:zones、ab:float:act|onReady、setZones（最多八个矩形）、act（打开对话或回答审批）。|
|abFloat.painted()、reveal()、left()|ab:float:signal|分别发送 painted/reveal/left，floatCtl.signal 推进收起/还原动画。|
|abFloat.onKey(fn)、onBlur(fn)、onState(fn)、onSettings(fn)|ab:float:key、ab:float:blur、ab:float:state、ab:float:settings|胶囊接收按键、焦点离开、会话/审批摘要、设置。|
|abFloat.onEnter(fn)、onGo(fn)、onLeave(fn)、onShot(fn)、onRevealed(fn)、onAnswered(fn)、onReset(fn)|ab:float:enter、ab:float:go、ab:float:leave、ab:float:shot、ab:float:revealed、ab:float:answered、ab:float:reset|胶囊接收进入准备、开始动画、退出、窗口快照、主窗已显示、审批已答、重置。|

上述本地 API 各自定义于 U/preload-connect.js、preload-find.js、preload-float-hit.js、preload-float.js 的 exposeInMainWorld。U/main.js:1177–1228、1494–1531 注册入站处理，U/lib/find.js 与 float.js、main.js 的 sendConnectView 产生出站消息。glow 没有独立 contextBridge 接口。

## 附录 B　固定 MCP 工具逐项索引

|端点|工具名|D/mcp.js 定义行|
|---|---|---|
|/mcp|`bridge_status`|100|
|/mcp|`send_task`|119|
|/mcp|`get_result`|213|
|/mcp|`get_thread`|242|
|/mcp|`list_tasks`|277|
|/mcp|`cancel_task`|312|
|/mcp/approval|`approve`|425|
|/mcp/project|`space_start`|452|
|/mcp/project|`space_tell`|479|
|/mcp/project|`space_read`|503|
|/mcp/project|`space_list`|520|
|/mcp/project|`space_stop`|530|
|/mcp/project|`space_set`|543|
|/mcp/project|`space_files`|562|
|/mcp/project|`space_file_read`|573|
|/mcp/project|`space_peers`|585|
|/mcp/project|`space_peer_read`|597|
|/mcp/project|`lane_enter`|614|
|/mcp/project|`lane_leave`|633|
|/mcp/project|`present`|643|
|/mcp/project|`use_folder`|696|
|/mcp/project|`use_repo`|713|
|/mcp/project|`schedule_create`|732|
|/mcp/project|`schedule_list`|774|
|/mcp/project|`schedule_pause`|784|
|/mcp/project|`check_back_later`|799|
|/mcp/project|`watch_pull_request`|820|
|/mcp/project|`memory_list`|840|
|/mcp/project|`memory_read`|857|
|/mcp/project|`memory_write`|877|
|/mcp/project|`memory_str_replace`|898|
|/mcp/project|`memory_append`|919|
|/mcp/project|`memory_delete`|938|
|/mcp/project|`conversation_search`|950|
|/mcp/project|`recent_chats`|969|
|/mcp/project|`read_file`|988|
|/mcp/project|`list_files`|1007|
|/mcp/project|`search_files`|1022|
|/mcp/project|`edit_file`|1042|
|/mcp/project|`write_file`|1059|
|/mcp/project|`delete_file`|1066|
|/mcp/project|`move_file`|1074|
|/mcp/project|`run_command`|1081|
|/mcp/project|`command_output`|1104|
|/mcp/project|`stop_command`|1116|
|/mcp/project|`notebook_edit`|1123|
|/mcp/project|`web_fetch`|1142|
|/mcp/project|`screen_windows`|1161|
|/mcp/project|`screen_look`|1184|
|/mcp/project|`screen_open`|1213|
|/mcp/project|`screen_act`|1235|
|/mcp/project|`screen_input`|1290|
|/mcp/project|`screen_shot`|1350|

按源码固定 name 定义计，共 53 项。另有仅供运行链内部使用的标记，例如 D/project-refs.js:43、52 的 _skill_files、_repo，区别于 tools/list 公布的工具。

## 附录 C　复核关键调用的源码摘录

以下摘录直接取自样本，以文件内实际行号标识。

`binaries/worker/app/dist/cli.js`

```js
 202  await runWorker(values["folders-only"] ? { ...cfg, runner: "none", serveProjects: true } : cfg, dirname(file), file);
```

`unpacked/lib/worker/folders.js`

```js
  84  child = this.spawn(lay.node, [lay.cli, 'worker', '--config', lay.config, '--folders-only', '--log-file', this.o.logFile], {
```

`binaries/worker/app/dist/codexsetup.js`

```js
 139  const table = [COMMENT, `[mcp_servers.${COLLAB_SERVER}]`, `url = "${broker}/mcp"`, 'bearer_token_env_var = "AGENT_BRIDGE_TOKEN"', ...keep];
```

`binaries/worker/app/dist/worker.js`

```js
 321  const relay = new RunRelay(cfg);
 336  this.projects = serveProjects(cfg, this.client, this.handDir, this.key, undefined, this.gitRoute ? (h) => this.gitRoute.settingsFor(h) : null, { asked: (since, ago) => this.tellStory(since, ago) });
2175  const r = await this.client.post("/api/worker/claim", { info: this.info, wait_seconds: wait, running: [...running.keys(), ...othersRunning(this.handDir, this.key)] }, 40_000);
```

`binaries/worker/app/dist/runners.js`

```js
 349  a.push(...(this.caps.streamJson ? ["--output-format", "stream-json", "--verbose"] : ["--output-format", "json"]));
 364  a.push("--resume", input.sessionId);
 534  const session = new ClaudeSession(cmd, all, { cwd: input.cwd, env, cwdForPaths: input.cwd, idleMs: opts.idleMs, effort: this.effortFor(input) }, hooks);
```

`binaries/worker/app/dist/worker-task.js`

```js
 225  steerSends.set(taskId, (t, pics, echo) => l.session.send(t, pics, echo));
2137  this.ctx.track(`session-copy:${this.task.id}`, keep(this.ctx.client, { dirs: accounts.allDirs(), sessionId, taskId: this.task.id }));
```

`binaries/worker/app/dist/codex.js`

```js
 148  const a = ["exec", "--json", "-o", outFile, "--sandbox", input.mode === "write" ? "workspace-write" : "read-only"];
```

`binaries/worker/app/dist/project-serve.js`

```js
 257  got = (await this.client.post("/api/worker/ops", { wait_seconds: lostAt ? 0 : 25, have, version: VERSION, bg: this.host.bgList(), ...(lost ? { lost } : {}) }, 40_000, this.poll.signal)).data;
 387  body = { id: op.id, ok: true, result: await this.host.handle(op, ac.signal) };
 402  await this.client.post("/api/worker/ops/result", body, 60_000);
```

`binaries/worker/app/dist/project.js`

```js
 510  const pre = await runHooks(root, "PreToolUse", { ...base, tool_name: tool.name, tool_input: tool.input }, tool.name, signal);
 519  const post = await runHooks(root, "PostToolUse", { ...base, tool_name: tool.name, tool_input: tool.input, tool_response: { text: (r.text ?? "").slice(0, 20_000) } }, tool.name, signal);
```

`binaries/worker/app/dist/web.js`

```js
 421  ["GET", "/ui", page(APP_FILE)],
```

`binaries/worker/app/dist/api-live.js`

```js
  45  out(`retry: 3000\n\n${missed ? "" : `id: ${service.uiNow()}\n`}event: hello\ndata: ${JSON.stringify({ version: VERSION, ui: appUiTag(), resumed: !!missed, now: Date.now(), claude_status: service.claudeOutage.view() })}\n\n`);
```

`binaries/worker/app/dist/self-update.js`

```js
 143  const res = await fetch(`${cfg.broker}/download/agent-bridge.${win ? "zip" : "tar.gz"}`, { signal: AbortSignal.timeout(300_000) });
 159  checkRelease(fresh, want);
```

`unpacked/lib/updater.js`

```js
 224  au.setFeedURL({ provider: 'generic', url: `${this.o.feed()}/${this.o.system}`, useMultipleRangeRequest: false });
 244  u = verifyUpdate(info, { system: this.o.system, keys: this.o.keys(), now: this.now() });
 274  await au.downloadUpdate();
 415  this.au.quitAndInstall(true, true);
```
