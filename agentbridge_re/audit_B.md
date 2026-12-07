# 协作台 0.16.2 arm64 本地执行器与 Computer Use 静态审计

审计对象为桌面壳 0.16.2、内嵌 worker 0.164.1。以下源码位置相对本报告目录。为便于复核，表内 `D/` 指 `binaries/worker/app/dist/`，`S/` 指 `binaries/worker/app/scripts/`，`U/` 指 `unpacked/`。行号均指原文件。

**结论。** 借出文件夹后，文件工具和 Shell 命令都可以在持有文件的电脑上执行。文件工具验证路径，Shell 继承宿主进程权限。平台 Mac 为账户配置独立 Linux 的路径与普通桌面 Mac 借文件夹的路径不同。通用桌面接管在本版只实现了 Windows，截图按请求从窗口或屏幕局部取得，可随工具结果回到模型。Mac 上另有协作台自身窗口截图、浏览器页面捕获和附件缩略图，三者的取像对象和传输目的不同。

## 一、文件从哪台电脑读取，命令以谁的身份执行

| 环节 | 已核实的实现与源码证据 |
|---|---|
| 登录和文件服务 | `U/lib/worker/manager.js:199–231` 的 `WorkerManager.lendFolders` 按登录账户及设备状态启用文件 worker。`U/lib/worker/folders.js:69–152` 的 `FolderHost.launch` 使用 `this.spawn(lay.node, [lay.cli, 'worker', '--config', lay.config, '--folders-only', ...])`，通过 IPC 收到 up/lost，子进程结束后按状态重试。GPT 服务接管和断开后的恢复见 `manager.js:321` 起及 `disconnectGpt`（534 行起）。能连上文件服务与某个会话取得具体目录是两个独立步骤。 |
| 数据位置和设备身份 | `U/lib/datadir.js:17–31` 的 `chooseDataDir` 接受绝对路径覆盖 `AB_DESKTOP_DATA`，按打包和安装盘情况选择默认位置。`U/lib/worker/config.js:21–57` 的 `build/write` 保存 broker、token、workerId 和 dataDir，以 `mode: 0o600` 写临时文件并 rename。该模式和存放位置描述的是配置文件。 |
| 个人 Mac 的后台服务 | `U/lib/worker/mac.js:35–56,205–225` 的 `plist/installService` 生成登录用户的 LaunchAgent，通过 `bootstrap` 到 GUI 域，另有旧式 load 回退。`U/lib/worker/detect.js:16,59` 的 `findCodex/findOldCodex` 识别本机 CLI 和旧安装，Mac 专用查找见 `U/lib/worker/mac.js:246–263`。`U/lib/worker/proc.js:13–95` 的 `run/powershell/powershellFile/runCommand` 封装子进程。这条桌面路径使用本机 Node。 |
| 会话借目录 | `D/folders.js:556–598,622–630,1491–1535` 的 `openPicked/openProject/projectTool/useFolder` 区分用户选取和 agent 请求换目录。后者要求完整路径，核对候选设备，已有同一目录可复用，否则调用 `this.h.ask(task, "UseFolder", ...)` 并检查 allow。传到 worker 的操作绑定任务、账户、设备和项目根。 |
| 派发和返回 | `D/project-ops.js:468,756` 的 `ProjectOps.call/claim` 按账户和设备管理操作。`D/project-serve.js:230–257,378–414` 的 `loop/run/send/deliver` 由 worker 主动长轮询，常规 wait 为 25 秒，执行 `this.host.handle(op, ac.signal)`，用同一操作 ID 回报，失败有重发。在线电脑清单还区分 SSH 添加的文件服务器，见 `D/computers.js:586` 附近。 |
| 文件读取、改写及撤销 | `D/project.js:548–606,1066–1168` 的分派及 `write/edit` 调用 `relIn`、`mustStayInside`。`D/project-base.js:123–145,230–254` 先按根目录求相对路径，再对最近存在的祖先使用 `lstatSync` 和 `realpathSync.native`，拒绝向外的链接、junction 或断链。覆盖、编辑已有文件会 `mustHaveSeen`，并调用 `remember` 记录旧状态，文本更改考虑 BOM/CRLF。备份、恢复及冲突处理见 `D/project.js:881–905,1188–1217`。这只证明列出的检查和补偿逻辑存在。 |
| 本地附件预览 | `U/lib/local-files.js:96–217` 的 `asked/where/open/respond` 以设备 Bearer 向 broker 核对任务给出的媒体文件，将返回的绝对路径映射到 `ab-local://f/<id>/...`，只服务 GET/HEAD，支持字节范围。`D/api-account.js:98–109` 使用设备认证，`D/folders.js:2101–2116` 的 `localFile` 核对任务所属账户、项目设备、文件来源及根目录。此分支从本机读取媒体内容，核对请求发送的是标识或路径。 |
| 执行命令 | `D/folders.js:790–861` 对任务模式、计划任务及 `ask_before_run === "1"` 选择拒绝或进入 `RunOnComputer` 审批。代码不能支持“每条命令均重新询问”的结论。`D/project-run.js:64–76,100–154` 的 `shellFor/runCommand` 在 Unix 使用 bash 的 -lc 或 sh 的 -c，Windows 将命令写入临时 PowerShell 脚本，启动系统 PowerShell。执行前检查 cwd，随后 `spawn(file, args, { cwd, env: { ...process.env, ... }, stdio: ["ignore", "pipe", "pipe"], ... })`。默认 120 秒，限 1–1800 秒，超时或取消时终止进程组或 Windows 进程树。输出有约 2 MiB 的收集上限，长文本保留头尾。 |
| 后台任务与模型 CLI | `D/folders.js:801–852` 支持 background、output、stop，并从任务派生 owner。`D/runners.js:665,740` 的 `ClaudeRunner.run`、`D/codex.js:211` 的 Codex 执行路径都经 `D/util.js:491–509` 的 `runProcess` 启动外部 CLI。Windows 对需要 shell 的命令有专门分支。`D/runner-base.js:73` 的 `childEnv(extra, guest)` 区分访客环境。项目命令入口直接使用 pipes，本次检查没有发现该入口分配 PTY、调用 node-pty 或以 Node vm 解释项目命令。 |
| SSH | `U/main.js:1257–1271` 的桌面 IPC 检查 `fromServerPage`。`U/lib/ssh.js:81–108,134–146` 的 `hosts/sshExe/install` 从本机 SSH 配置读取已命名主机，校验主机、一次性码和 origin，再调用系统 OpenSSH。参数包含 `BatchMode=yes`、`StrictHostKeyChecking=accept-new` 和 `-T`，用于无交互远端安装。后续项目操作走设备 worker 的操作队列。 |

**安全含义（推断）。** 传给 Shell 的 cwd 限定其启动位置。源码在个人电脑这条项目命令路径上启动真实系统 Shell，同时传入进程环境。因而其实际文件和网络能力取决于宿主账号、OS 授权及额外部署限制，无法从项目路径校验推导出子进程的系统级隔离。此判断来自进程创建参数，审计未发出任何测试命令给产品。

## 二、工作区与操作系统隔离

| 情形 | 已核实的选择和边界 |
|---|---|
| 自动建目录（own） | `D/folders.js:243–264` 的 `makeAuto` 与 `D/project-workdir.js:16–86` 的 `defaultWorkBase/baseOf/makeWorkFolder/tidyWorkFolder` 配合。默认根为 `join(homedir(), "协作台")`，下设日期和清理后的会话名，重名加 -2 等后缀。可选自定义根，拒绝过宽目录。tidy 只收拾指定两级结构内的空会话目录。迁移入口为同文件 `moveWorkBase`（149 行起）。 |
| 项目原目录、Git 仓库和副本（direct/repo/copy） | `D/workspace.js:1–20,148–201` 的 `place` 区分已连接仓库的独立分支副本、用户选择的目录和并发写入时创建的 worktree。普通直接目录的修改落在原处。合格的 Git 写任务遇到另一个会话占用或分叉时才尝试创建副本，还受策略、设备版本及失败分支影响。创建失败分支允许在原目录继续，已选副本后来丢失的处理见 `D/folders.js:851–864`。非 Git 项目用目录占用协调并发，见同文件 835–853 行。 |
| 副本内容与合回 | `D/project-copy.js:1–21,716` 的 `copyOp` 分派创建、同步和合回等动作。设计保留未提交和未跟踪内容，对忽略项使用 .worktreeinclude 或专门的搬运流程。合回是单独操作，见 `D/workspace.js:441,485` 的 `merge/mergeOp`。`D/workspace-paths.js:1–30` 的 `inCopy/fromWas` 转换特定路径字段，`portsOf` 为每个 slot 分十个端口。路径改写和端口分配解决会话冲突，推断其本身无法限制任意子进程的权限。 |
| 平台 Mac 为每人提供 Linux | `D/worker.js:302–303` 明确以 `if (cfg.mac)` 创建 MacHost。`D/mac-linuxes.js:9–46` 的 `parentOf/childOf` 将设备映射到宿主和人员并核对撤销状态。`D/mac-ops.js:17–39` 定义平台设置和控制对象。`D/mac-host.js:450–470,1280–1291,1374,1403–1441` 通过 Apple container CLI 管理轻量 Linux VM。在 root 服务路径中切换到已登录用户调用 container。创建参数含网络、资源设置，以及挂到 /home/ab 和 Linux 状态目录的两个卷。安装 CLI 和配置走 container exec。此处看到的是平台配置下的实施路径，不能据此认定使用个人 Mac 借目录时也会建 VM。 |
| Linux 内部 | `S/mac/linux-image/Dockerfile:7` 起构建 Ubuntu 24.04 镜像，创建普通用户 ab，并以 tini 启动 ab-init。`S/mac/linux-image/ab-init:7–22` 设置两个目录属主和 0700，在配置和程序均存在时 `runuser -u ab -- env -i` 启动 worker。`S/mac/linux-image/managed-settings.json:2–16` 为 Claude 配置 sandbox、failIfUnavailable、拒绝不经沙盒执行、限制域名及 /etc/agent-bridge 读取。这些是 Claude 策略，不能直接推广到 Linux 中所有进程。`D/linux-groups.js:50–58,153–193` 设置 cgroup 内存和 PID 限额，CONV_PIDS 为 4096；这是资源控制。`S/mac/mac-probe.sh:1–27` 是装机探测脚本，设计上会创建临时资源并写报告，本次仅阅读。 |
| Windows 多用户运行 | `D/win-rooms.js:27–37,150–192` 的 `roomOf/Rooms.ready/protect/readOnly` 使用按人员派生的本地账号及目录 ACL。`S/windows/enable-rooms.ps1:57–60` 使用 csc 编译 ab-runas。`S/windows/ab-runas.cs:238–271,325–405` 的 `Protect/Run` 设置 ACL、批处理登录获取用户令牌，调用 `CreateProcessAsUser` 并把挂起的子进程加入 Job Object。Windows rooms 的运行身份与访问交互桌面的 screen helper 是两条路径。 |

## 三、Computer Use 从许可到截图返回

**平台判定（已核实）。** `D/screen.js:1010,1098–1124` 的 Screen 构造器只在 `process.platform === "win32"` 时提供生产 helper 工厂，其他平台为 null，实际操作抛出 `Working on the screen is only possible on a Windows computer for now.`。在该入口没有 macOS 截屏、输入、Retina 桌面坐标换算，或申请屏幕录制和辅助功能权限的分支。在桌面主进程、lib 及此执行链检索也未定位到调用 screencapture、ScreenCaptureKit、CGEvent、AXIsProcessTrusted、AppleScript/osascript、JXA、Swift/ObjC/Python 编译或桥接以实现 Mac 通用桌面控制的证据。该结论限于此版本的打包实现。

1. **授权和目标设备。** `D/folders.js:1156–1164,1342–1439` 的 `screenOn/screenFront/screenTool/screenCall` 要求用户发起的非计划任务，检查账户开关、设备和版本。只读任务可以观察，act/input/open 要求 write。前台许可依据账户设置生成。两个开关使用 `D/project-refs.js:120` 的 `value !== "0"`，缺省值按开启处理。可操作的应用另由账户列表和当前会话授权组成；遇到 need_app 会询问用户，同意后重试。设备操作的 root 为空。应用标识和标题过滤及管理后台的标题例外见 `D/screen.js:54–69`。允许进入后台页面时使用实际人员权限。
2. **设备与原生助手。** `D/project.js:323,445–447` 中 `ProjectHost.handle` 把 screen 操作交给 `this.screen.op(op.args)`。`D/screen.js:223–265,1518–1521` 的 `compiledHelper/startHelper` 查找 Windows .NET Framework 4 的 csc.exe，按 C# 源码 SHA-256 前 12 位命名缓存 exe，引用 System.Drawing 和 System.Web.Extensions，先编译临时文件再更名。随后 spawn 隐藏窗口进程。`ScreenHelper.begin/send`（137–192 行）用标准输入输出交换带 ID 的逐行 JSON。`ScreenHelper.once`（100–134 行）初次 ping 检查交互桌面，遇到无桌面的服务会话会拒绝。Windows 依赖包括 UI Automation COM、Win32 P/Invoke、.NET 图形库，以及启用文本识别时的 WinRT OCR。
3. **像素来源。** `S/windows/ab-screen.cs:2869–2933` 的 `Shot/Capture` 先由 WinOf 定位窗口，最小化窗口报错。一般通过 `PrintWindow(h, dc, 2)`（PW_RENDERFULLCONTENT）取得窗口自己绘制的图，再按 FrameOf 可见边框裁切。前台获准且 `Ours(h, app)` 时，改用 `Graphics.CopyFromScreen` 复制该屏幕矩形，可带菜单及覆盖内容。复制失败时退回 PrintWindow。窗口原始宽高须在 2–16000 像素之间。由此可推断，屏幕矩形中可见的重叠内容可能随图返回，应用授权不是逐像素的内容过滤。
4. **缩放、编码与坐标。** `S/windows/ab-screen.cs:403–404,2996–3058` 的启动代码请求每显示器 DPI 感知上下文 -4，异常时尝试 SetProcessDPIAware。`Picture` 设最长边默认 1280，可要求 200–2560。整窗不放大，局部最多放大 3 倍。用 HighQualityBicubic 重采样，JPEG 质量默认 80，限制 30–95，局部至少 90。响应含 `Convert.ToBase64String(ms.ToArray())`、mime、尺寸、比例，局部图另含裁切位置。`D/screen.js:46–49,302–304,763–800,1082–1097,1173` 的 `viewScale/inputRequest/Screen.see` 按窗口 ID 和整窗大小缓存显示比例。输出坐标乘比例，输入坐标按 `Math.round(x / scale)` 转回窗口像素。局部放大图保留原整窗坐标基准。例：2560 像素宽的整窗缩至 1280，图上 x=300 对应窗口 x=600，前提是宽为最长边、窗口尺寸未变。
5. **结果传输。** `D/screen.js:1491–1504` 将图像打包为 `{data, mime}`，连同文本交回。设备端 `D/project-serve.js:378–414` 将成功结果 POST 到 broker；`D/mcp.js:1458` 追加 `{ type: "image", data: r.image.data, mimeType: r.image.mime }` 到 MCP 工具结果。该链路允许截图离开设备，触发点包括 shot、带图 look 和操作后的反馈照。它按请求返回窗口图；本次没有观测网络流量、截图频率或服务端留存。
6. **控件操作和 OCR。** `S/windows/ab-screen.cs:1238–1241,1299–1303,1429–1453,1817–1875` 通过 UI Automation COM 读控件树、名称、状态并调用相应控件动作，关闭 AutoSetFocus；识别出的密码控件限制读写。对自绘内容，`Seen.Lines`（3198–3249 行）通过反射调用 Windows.Graphics.Imaging 和 Windows.Media.Ocr，按裁切偏移与放大率把识别词框换回窗口坐标。密码控件检查不能据以证明对整张截图做了脱敏。
7. **鼠标和键盘。** `S/windows/ab-screen.cs:2133–2288,2358–2370,2607–2780` 的后台消息路径、`FrontStep/BackStep/Input` 处理点击、移动、拖动、滚轮、文本和快捷键。后台对目标窗口发送鼠标消息、WM_CHAR 和按键消息，支持情况取决于控件及应用。前台路径获得前台后用 user32 SendInput 发出真实系统输入，支持修饰键组合及拖动。auto 依据步骤和窗口选择路径，前台操作额外检查许可与用户活动，人员在操作时可报 person_busy 或中止批次。控件级、后台消息级、前台输入级所需条件各异。

## 四、用户可见提示与急停

| 控制 | 已核实的行为和作用范围 |
|---|---|
| Esc 来源 | `U/lib/esc-watch.js:76–135` 的 `EscWatch.run/compiled` 在 Windows 本机编译并启动第二个 C# 助手。`U/lib/esc-watch.cs:84,105` 安装 WH_KEYBOARD_LL，用 `(k.Flags & LLKHF_INJECTED) == 0` 区分物理 Esc 与程序注入的 Esc。`U/main.js:288–317` 的 hold 回调在 hook 不可用时退回 Electron 全局 Escape 快捷键，此回退无法作同等来源区分。 |
| 停止动作 | `U/lib/glow.js:324–346` 的 `screenStopFile/writeStop` 写 screen-stop.json。`D/screen.js:895–903,1022–1041,1098–1108,1132–1159` 的 `Screen.stopped/op/ask` 检查新鲜的停止标记，活动时按 250 ms 间隔检测，给在途操作约 1500 ms 释放输入，必要时停止 helper。后续屏幕请求被拒绝，到本轮 done 或最多约 10 分钟。范围是屏幕操作；源码没有让这次 Esc 撤销已经发生的点击或杀掉独立的项目 Shell。 |
| 边框和悬浮球 | `D/screen.js:908–918,972,1044–1072` 通过进程 IPC 和 Windows 的 screen-working.json 通知桌面。`U/lib/glow.js:105,171–173,237–292,398–405` 的 Glow/ScreenWork/ScreenMark 根据显示器工作区和目标窗口位置展示边框，穿透鼠标事件，在支持条件下设置内容保护，并检查标记时间和进程是否存活。主窗可暂时收进悬浮窗，结束时有条件地恢复。`U/lib/float.js:559–575` 的 `picture(main)` 调用 `main.webContents.capturePage()`，按**宽**最多 2600 缩放，JPEG 84 编成 data URL，供悬浮动画绘制。这是 Mac 也能走的应用自身画面路径。 |
| 提示与抓取的时间差 | `D/screen.js:1132–1159` 的 `ask` 对首次纯观察可等收到窗口位置再提示，列窗口且没有位置时可以没有边框。操作请求会先通知。由此不能用“没看到边框”作为没有发生过观察的证据。 |

## 五、浏览器取像与附件缩略图

| 路径 | 已核实的画面来源与数据 |
|---|---|
| 登录浏览器 | `D/cdp.js:13–34` 的 `Cdp.pipe` 读写 Chromium 子进程的 fd 3/4，以 NUL 分隔 JSON。`D/claude-login.js:903–951` 的 `askPicture/show` 为已附加的页面调用 Page.startScreencast 和 Page.captureScreenshot，JPEG 质量 70。尺寸按视口和 `v.dpr || (v.mobile ? 2 : 1)` 设置 deviceScaleFactor 与最大帧尺寸，这是源码中确有的 Retina 相关缩放。`D/claude-login.js:1232–1240` 将鼠标、滚轮和按键派发到 CDP 页面会话。作用域为该浏览器页面，不能据此认定它能操作其他 macOS 应用。 |
| 附件缩略图 | `D/thumbs.js:15–20,49,203,261–276,313–326` 的 `pngThumb/systemThumb/thumbOf` 对已有图片文件生成缩略图，长边默认 480。PNG 使用 JS/zlib 处理，Mac 可通过 /usr/bin/sips 转 JPEG、质量 70，Windows 有 System.Drawing 路径。sips 的输入是本地文件。 |

## 六、原生二进制及证据边界

先读 manifest.txt，再对 unpacked、binaries、formatted 下的 650 个普通文件按内容运行 file，并另查 .node、.dylib 和符号链接。三个目录只识别出下列两个 Mach-O，未发现额外 .node、.dylib、PE 或 ELF。对两个可执行文件均读取了 otool -L，另用 nm、strings 和 SHA-256 交叉核对。

| 资产 | 已核实的元数据 | SHA-256 |
|---|---|---|
| `binaries/协作台_main_bin` | Mach-O 64-bit executable arm64。直接链接 Electron Framework 和 libSystem。未定义符号包括 _ElectronMain、_ElectronInitializeICUandStartNode 和 Electron fuse 查询。 | `bd92dbe12e98e073dcf5e5e21c720646e03ea14aa8ba0c248f7d76155aafa86e` |
| `binaries/worker/node/bin/node` | Mach-O 64-bit executable arm64。直接链接 CoreFoundation、Security、libc++、libSystem。strings 命中 v22.23.5 和 node::StartExecution。版本信息来自静态字符串。 | `b04f1b360921052cae62cbdc50f02c2a6a74ad1a6db3db42313acae17f97414e` |

**安装包补核（已核实）。** 当时已挂载的 `/Volumes/协作台 0.16.2/协作台.app/Contents/` 可只读访问。其 MacOS/协作台 与 Resources/worker/node/bin/node 的 SHA-256 分别与上表一致。对该 app 的普通文件做 file 扫描，共识别 14 个 arm64 Mach-O。除上述两项，还包括 Frameworks 内的 Electron Framework、chrome_crashpad_handler、libffmpeg.dylib、libvk_swiftshader.dylib、Mantle、ReactiveObjC、Squirrel、ShipIt，以及四个协作台 Helper（普通、GPU、Plugin、Renderer）。otool 显示 Electron Framework 引用 Squirrel、ReactiveObjC、Mantle 和 libffmpeg。对名称带末尾括号的 Helper，otool-classic 将括号误作成员选择，改用 llvm-objdump --macho --dylibs-used 核对。四个 Helper 均链接 Electron Framework、libsandbox 和 libSystem。

**解释与未验证项。** 元数据支持“Electron 启动器、框架组件和随附 Node 运行时”的识别，未见独立的 Mac 桌面接管二进制或 Node 原生插件。未对照发行方的签名构建及官方哈希，因此不能断言运行时逐字节等于上游发行物。产品确实随包分发自行编写的 Windows C# 原生接口助手源码，涉及 ab-screen.cs、esc-watch.cs 和 ab-runas.cs，分别有运行时或启用功能时的编译入口。此审计只读取源码与二进制元数据，没有启动应用、执行包内程序、编译助手、连接 broker 或实测系统权限。真实设备上是否授权、曾传输哪些文件或截图、是否部署了 VM 均未验证。
