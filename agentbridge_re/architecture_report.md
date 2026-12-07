# AgentBridge (`协作台.app` v0.16.2 arm64) 完整静态逆向架构报告

> **审计方法与声明**：本报告基于本地安装包 `AgentBridge-0.16.2-arm64.dmg` 的**纯静态拆解与源码审计**完成（主控解包 + 三路子 Agent 并行深度审计：[audit_A.md](./audit_A.md)、[audit_B.md](./audit_B.md)、[audit_C.md](./audit_C.md)）。全程**未执行**安装包内的任何二进制文件、脚本或 JS，也未连接其线上服务器。文中严格区分**已核实源码事实**、**技术推断**与**未验证项**。
>
> **路径缩写约定**：下文 `U/` = `agentbridge_re/unpacked/`（`app.asar` 解包），`D/` = `agentbridge_re/binaries/worker/app/dist/`（随包内嵌 Node Worker/Broker 编译产物），`S/` = `agentbridge_re/binaries/worker/app/scripts/`。完整文件索引见 [manifest.txt](./manifest.txt)。

---

## 1. 核心执行摘要

1. **壳子形态与资产真相**：`协作台.app`（Bundle ID：`com.ferrycofc.agentbridge`，v0.16.2）是标准 **Electron arm64 壳子** + 随包内嵌标准 **Node.js v22.23.5 arm64 运行时**（`Resources/worker/node/bin/node`）+ 完整未混淆的 **`agent-bridge` v0.164.1 ESM 源码包**（`Resources/worker/app/dist/`，201 个 `.js` 文件，零外部运行时 npm 依赖，纯 Node.js ≥22.13 内置模块 + `node:sqlite`）。
2. **为什么客户端 DMG 里包含整套服务端代码**：`agent-bridge` 是单一 CLI 入口（`D/cli.js`）的 Monorepo，同时包含 `broker`（中转服务端）与 `worker`（执行端）实现。在个人桌面端运行时，Electron **不会启动 `broker`**，默认仅在用户登录后拉起 `worker --folders-only`（只借出本地文件夹）；仅在用户主动点击「连接 GPT」后，才注册 OS 常驻服务运行完整 `codex` Worker。
3. **三端协作核心范式（全出站 + MCP 反向路由）**：
   - **主 UI 为远程 Web 网页**：主窗口默认加载 `https://189-24-70-252.sslip.io/ui`，通过 5 个 `preload*.js` 暴露 **58 个 IPC Channel**；另有 6 个轻量辅助界面（悬浮窗、查找栏、连接引导、边缘发光、离线页）随壳内置。
   - **海外节点驱动真实 CLI**：计算节点通过纯出站 HTTP 长轮询领取任务，以子进程驱动 **Claude Code CLI**（`-p --output-format stream-json --input-format stream-json`，多轮常驻 `ClaudeSession`，支持 `--resume`、跨机 `session-copy` 与运行中 `steer` 插话）或 **Codex CLI**（`codex exec --json`）。
   - **本机无需公网穿透**：远端 Claude 通过本地回环中继 `RunRelay` 调用 Broker 的 `/mcp/project`；Broker 将工具调用压入 `ProjectOps` 队列，由用户本机 Worker 主动通过 **HTTP 25 秒长轮询**（`POST /api/worker/ops`）领取并在本机执行 `ProjectHost.handle`，再 POST `/api/worker/ops/result` 返回给远端模型。
4. **“多路自动接力”的真实实现**：客户端中**不存在**多个通用 Broker 地址的静态竞速节点表。其高可用与加速能力由 5 层独立机制组合而成：**Electron 直连 vs 系统代理 `/health` 竞速选路**（`route.js`）、**Broker 热迁移重定向**（`X-Bridge-Moved` + 410）、**大陆 IP 二分表 + OSS Accelerate 文件加速**（`cn-ip.js` + `storage.js`）、**`RunRelay` 10 分钟断线重接去重**（`run-relay.js` + `relay-calls.js`），以及 **Git 专用 `ab-tunnel` 失败降级直连**（`git-route.js`）。
5. **Computer Use（桌面操控）平台真相**：**本版本通用桌面操控仅实现了 Windows**（运行时调用 `.NET Framework 4` `csc.exe` 编译内置 C# 助手 `S/windows/ab-screen.cs` 与急停钩子 `U/lib/esc-watch.cs`）。在 macOS 上，`D/screen.js:1010` 构造器直接置空 helper，调用即报错不支持，源码中未发现任何 macOS 通用截屏/Accessibility/`CGEvent` 键鼠模拟实现（macOS 仅有悬浮窗自截屏 `capturePage` 与远端登录浏览器的 CDP 截屏）。

---

## 2. 总体架构拓扑与三端通信时序

### 2.1 三端逻辑拓扑图

```mermaid
flowchart TB
    subgraph LOCAL["本地用户电脑 (macOS / Windows)"]
        EL["Electron 壳子 (协作台.app v0.16.2)\n• 主窗加载远程 /ui\n• 6 个本地辅助窗 (float/find/connect/glow/offline)\n• Route 直连/代理竞速\n• ab-local:// 本地媒体预览\n• safeStorage 记住密码"]
        W_LOCAL["本地 Node Worker 侧车 (v0.164.1)\n• 默认: worker --folders-only\n• 可选: 常驻 codex Worker\n• ProjectServe 25s 长轮询 /api/worker/ops\n• ProjectHost (文件/Shell/.mcp.json/Hooks)\n• Windows 独占: ab-screen.cs + esc-watch.cs"]
        EL -- "IPC / spawn / 配置(0600)" --> W_LOCAL
    end

    subgraph BROKER["中转与控制平面 (Broker VPS + 对象存储)"]
        NGX["外层反代 (部署模板 Nginx)\nHTTPS / HTTP/2 终止\nUpgrade 仅放行隧道"]
        API["AgentBridge Broker (node:http + node:sqlite)\n• Web UI 托管 + uiTag 版本广播\n• SSE /api/stream (10s ping + Last-Event-ID)\n• 任务调度 /api/worker/claim\n• ProjectOps 工具路由 /mcp/project <-> /api/worker/ops\n• 审批中枢 /mcp/approval\n• Git TCP 隧道 ab-tunnel (HTTP 101)\n• 语音代理 (阿里百炼 WSS)"]
        OSS["本地 Blob / S3 / 阿里云 OSS\n(>8 MiB 分片直传 + CN IP 加速选路)"]
        NGX --> API
        API -. "预签名 URL / 元数据" .-> OSS
    end

    subgraph REMOTE["海外/远端计算节点 (Linux / 平台 Mac Apple Container VM)"]
        W_REM["远端 Node Worker (v0.164.1)\n• 25s 长轮询 /api/worker/claim\n• 5s 心跳 / 20s news 轮询\n• RunRelay (127.0.0.1 临时端口)\n• Paced PUT 拥塞感知上传\n• session-copy 会话压缩上传/恢复"]
        CLI["Claude Code CLI / Codex CLI\n• claude -p --output-format stream-json\n  --input-format stream-json\n• ClaudeSession 多轮常驻 + --resume + steer"]
        W_REM -- "stdin/stdout NDJSON" --> CLI
        CLI -- "JSON-RPC MCP (本地回环)" --> W_REM
    end

    EL -- "HTTPS Cookie + SSE /api/stream" --> NGX
    W_LOCAL -- "纯出站 HTTPS 长轮询 /api/worker/ops & /ops/result" --> NGX
    W_REM -- "纯出站 HTTPS /claim /draft /events /complete /mcp/*" --> NGX
    EL -. "预签名直传/直取" .-> OSS
    W_LOCAL -. "按需上传/下载" .-> OSS
    W_REM -. "Paced PUT 产物直传" .-> OSS
```

### 2.2 端到端完整通信与执行时序图

```mermaid
sequenceDiagram
    autonumber
    actor User as 用户 (Electron /ui)
    participant EL as Electron 壳子 + Preload
    participant LW as 本地 Worker (--folders-only)
    participant BK as 中转 Broker (node:http + SQLite)
    participant OSS as 对象存储 (OSS/S3)
    participant RW as 海外 Worker + RunRelay
    participant CC as Claude Code CLI

    Note over EL,BK: 阶段 1: 登录、选路与实时通道建立
    EL->>BK: GET /health (直连 vs 系统代理并行竞速)
    User->>BK: POST /ui/login (Cookie Session)
    EL->>BK: GET /api/stream (SSE, 带 Last-Event-ID)
    BK-->>EL: event: hello {version, ui, claude_status} + 每 10s ping
    EL->>LW: 登录成功后 spawn node cli.js worker --folders-only
    LW->>BK: POST /api/worker/ops {wait_seconds: 25, have: []} (长轮询挂起)
    RW->>BK: POST /api/worker/claim {wait_seconds: 25, running: []} (长轮询挂起)

    Note over User,CC: 阶段 2: 下发任务与 Claude 启动
    User->>BK: POST 任务请求 (绑定本地借出目录 & 附件)
    BK-->>RW: HTTP 200 返回任务包 {task, history, session_id, files, project}
    RW->>BK: POST /api/worker/heartbeat {task_id, ack_only: true}
    opt 跨机恢复历史会话
        RW->>BK: 拉取 session_copy 压缩包并恢复至 Claude 会话目录
    end
    RW->>CC: spawn claude -p --output-format stream-json --input-format stream-json (注入本地 RunRelay MCP 地址)

    Note over CC,LW: 阶段 3: 远端模型跨机操控本地文件 / Shell / Windows 桌面
    CC->>RW: JSON-RPC tools/call (如 read_file / run_command / screen_shot) -> 127.0.0.1 RunRelay
    RW->>BK: POST /mcp/project (携带 relay-call 关联键 + 任务 Secret)
    Note right of BK: 15s SSE 注释保活；10 分钟断线重接去重
    opt 需要用户审批 (如 RunOnComputer / UseFolder)
        BK-->>EL: SSE 推送 approval 事件 (触发系统通知/悬浮窗)
        User->>BK: 允许 / 拒绝审批
    end
    BK-->>LW: 唤醒挂起的 /api/worker/ops 返回 {ops: [{id, op, args}]}
    LW->>LW: ProjectHost.handle: PreToolUse Hook -> 路径越界校验 -> 文件/Shell/ab-screen.cs -> PostToolUse Hook
    LW->>BK: POST /api/worker/ops/result {id, ok: true, result (含文本或 Base64 截图)}
    BK-->>RW: 返回 JSON-RPC Tool Result (含 image content)
    RW-->>CC: 回传工具结果，Claude 继续推理

    Note over CC,User: 阶段 4: 流式推送、插话与产物交付
    loop 每轮执行过程
        CC-->>RW: stdout stream-json (思考/工具步骤/文本增量)
        RW->>BK: POST heartbeat (5s) / draft / events
        BK-->>EL: SSE 推送实时流式进度
        opt 用户运行中插话 (Steer)
            User->>BK: POST steer 消息
            BK-->>RW: /api/worker/news (20s 长轮询) 下发 steer
            RW->>CC: 向常驻 ClaudeSession stdin 写入用户消息
        end
    end
    RW->>BK: 请求上传计划 -> 获取预签名 URL (大文件 >8 MiB 分片)
    RW->>OSS: Paced PUT (初始 1 MiB/s + 每秒 /health 拥塞调速)
    RW->>BK: POST /api/worker/complete + session-copy 异步上传
    BK-->>EL: SSE 推送任务完成与产物列表 (支持按需懒拉取)
```

---

## 3. 职责边界划分：本地壳子 vs 本地侧车 vs 远端节点

| 层级与载体 | 实际运行的代码位置 | 已核实核心职责 | 不在此层的内容 |
|---|---|---|---|
| **本地 Electron 壳子**<br>(`协作台.app` / `app.asar`) | `U/main.js`, `U/preload*.js`, `U/lib/*.js`, `U/pages/*` | 1. 加载远程 `/ui` 主界面并做同源导航守卫（`guard`/`classify`）<br>2. 承载 6 个本地辅助界面（悬浮窗 `float`、命中层 `float-hit`、连接向导 `connect`、页内查找 `find`、桌面操控红框 `glow`、离线页 `offline`）<br>3. 提供 58 个 IPC Channel（目录选择器、文件拖拽路径、系统通知、主题、记住密码 `safeStorage`、麦克风授权、`ab-local://` 媒体预览、本机 SSH 配置免密安装）<br>4. 直连 vs 系统代理 `/health` 竞速路由（`route.js`）<br>5. 监听 `/api/stream` 判定登录态，启停本地 `--folders-only` Worker，管理「连接 GPT」常驻服务<br>6. Windows 编译并运行物理 Esc 急停钩子（`esc-watch.cs`）<br>7. Ed25519 验签壳子更新（`updater.js` + `updatesig.js`） | ❌ 不包含业务 Web UI 前端代码（`ui/` 不在安装包内）<br>❌ 不直接执行远端 Claude / Codex CLI<br>❌ 不启动 Broker 服务端<br>❌ 不直接做工具协议解析或文件 Diff 编辑 |
| **本地 Node Worker 侧车**<br>(`Resources/worker/`) | `Resources/worker/node/bin/node` + `D/cli.js`（以 `--folders-only` 或 `codex` 模式启动） | 1. 常规登录态：`worker --folders-only`（`runner: "none", serveProjects: true`），只通过 `D/project-serve.js` 25s 长轮询 `/api/worker/ops`<br>2. 执行 `ProjectHost.handle`：本地文件读写/编辑/搜索/撤销、Notebook 编辑、`child_process` Shell 执行与后台命令管理、项目 `.mcp.json` 下游转发（stdio/HTTP/SSE）、`.claude/settings.json` Hooks（Pre/PostToolUse）<br>3. 工作区管理：自动建目录 `~/协作台/<日期>/<会话名>`、Git worktree 并发副本与合回<br>4. Windows 专属 Computer Use：按需用 `csc.exe` 编译 `S/windows/ab-screen.cs`，执行 `PrintWindow`/`CopyFromScreen`/UIA/OCR/键鼠模拟<br>5. 按需文件双向传输：收到 `upload` 计划直传 OSS，收到 `receive` 从临时链接拉取写入本地目录<br>6. 若用户点击「连接 GPT」：升级为常驻 `codex` Worker（macOS LaunchAgent / Windows 登录服务）并写入 `~/.codex/config.toml` 的 `claude_collab` MCP<br>7. Worker 自更新与平滑交班（`self-update.js` + `handoff.js`） | ❌ 常规模式不运行 `broker.js`、`store*.js`、`web.js`、`api-*.js`<br>❌ 个人 Mac 桌面不启动 `mac-host.js` Linux VM（仅当配置 `cfg.mac` 开启才激活）<br>❌ macOS 不构造 `ScreenHelper` |
| **中转 Broker 服务器**<br>（线上 VPS，源码随包附带） | `D/broker.js`, `D/web.js`, `D/api-*.js`, `D/service.js`, `D/store*.js`, `D/mcp.js`, `D/folders.js`, `D/blobs.js`, `D/tunnel.js` | 1. 托管远程 Web UI（`../ui/app.html`，**原始 `ui/` 目录未打入 DMG**）并通过 SSE `hello.ui` 广播版本标记触发页面热重载<br>2. 账户体系、Cookie Session、设备配对（Pairing Code → `abk_...`）、API 鉴权、SQLite 单文件持久化（WAL + 后台读线程）与 `Sealer` AES-256-GCM 密文存储<br>3. SSE 事件总线（`/api/stream`）与 500 条/15 分钟断线补发（`ui-feed.js`）<br>4. 任务队列与调度（`/api/worker/claim`）、定时任务（`schedules.js`）、记忆（`memory.js`）、协作室（`spaces.js`）、资源锁（`holds.js`）、审批中枢（`/mcp/approval`）<br>5. 远程工具反向路由：`/mcp/project` JSON-RPC ⇄ `ProjectOps` ⇄ `/api/worker/ops`<br>6. 文件上传计划签发、CN IP 二分表 + OSS Accelerate 选路、本地 Blob 签名、Range 预览透传<br>7. Git 专用 TCP 隧道（`ab-tunnel` HTTP 101）与语音识别代理（阿里百炼 WSS） | ❌ 本身不直接跑模型推理（可与计算节点解耦部署；线上是否同机部署属未验证项） |
| **海外/远端计算节点**<br>（Linux / 平台 Mac） | `D/worker.js`, `D/worker-task.js`, `D/runners.js`, `D/claude-session.js`, `D/claude-stream.js`, `D/run-relay.js`, `D/mac-host.js`, `D/claude-accounts.js` | 1. 主动长轮询 `/api/worker/claim` 领取任务，按 `CLAUDE_CONFIG_DIR` 隔离多订阅账号池并调度额度<br>2. 平台 Mac 宿主机（`cfg.mac`）：通过 Apple `container` CLI 为每个账户启停独立 Ubuntu 24.04 Linux VM + `tini`/`ab-init` + `managed-settings.json` Claude 沙箱 + cgroup（`CONV_PIDS=4096`）<br>3. 拉起真实 `claude` CLI（`stream-json` 双向常驻）或 `codex` CLI，支持 `--resume`、分叉、`steer` 实时插话与 `side-chats` 旁支问答<br>4. 启本地回环 `RunRelay` 代理 MCP 请求，支持断线重接与 SSE 保活<br>5. 产物筛选（`deliver.js`）、缩略图生成（`thumbs.js`）、Paced PUT 上传与 `session-copy` 跨机会话备份/恢复<br>6. 远端浏览器登录辅助（`claude-login.js` + `cdp.js` 推流与键鼠转发） | ❌ 无法直连用户局域网电脑，所有本机操作必须经 Broker 反向投递 |

---

## 4. 网络通信、多路选路、鉴权与文件传输机制

### 4.1 通信协议全景

| 链路 | 底层协议 | 方向与端口 | 关键实现与源码 |
|---|---|---|---|
| 页面实时事件流 | **SSE** (`text/event-stream`, 支持 gzip + 逐事件 flush) | Broker → Electron | `D/api-live.js:5-102`, `E/preload.js:414-476`。每 **10s** 发 `ping`，默认 `retry: 3000`；排空重启发 `restart`（300–999ms 随机抖动重连）。按进程 epoch + 序号实现 `Last-Event-ID` 补发（每账户上限 500 条 / 4 Mi 字符 / 15 分钟）。 |
| Worker 任务领取 | **HTTP 长轮询** (`POST /api/worker/claim`) | Worker → Broker | `D/worker.js:2114-2204`, `D/api-worker.js:110-151`。常规 `wait_seconds=25`（首次/错后 0，更新 staging 3），客户端 **40s** 超时，服务端上限 55s；无任务返回 HTTP 204；失败按 `1, 2, 4, 5, 5...` 秒退避。 |
| 本地目录操作队列 | **HTTP 长轮询** (`POST /api/worker/ops`) | 本地 Worker → Broker | `D/project-serve.js:227-309`。常规 `wait_seconds=25`、客户端 **40s** 超时；失败 1s 倍增封顶 5s（特定拒绝等 5 分钟）；独立 **3 分钟**看门狗检测轮询卡死并中止重启。结果经 `POST /api/worker/ops/result`（60s 超时）回报。 |
| 任务心跳与运行中插话 | **HTTP 短轮询 + 长轮询** | Worker → Broker | 心跳默认 **5s**（设备在线窗口 75s，失联任务默认 10 分钟处置）；`/api/worker/news` 长轮询 **20s**（服务端最高 25s、客户端 30s）接收 `steer` 插话与控制指令。 |
| 远端 Claude MCP 中继 | **JSON-RPC 2.0 over HTTP + SSE 注释保活** | Claude → `127.0.0.1` `RunRelay` → Broker | `D/run-relay.js:91-373`, `D/relay-calls.js:12-95`。等待期间每 **15s** 发 SSE 注释保活；携带 `relay-call` 关联键与任务 Secret；同一调用在 Broker 内存复用意向 Promise，断连后保留 **10 分钟**宽限期供重接去重。 |
| Git 跨网代理 | **本地 HTTP CONNECT + 自定义 HTTP 101 `ab-tunnel`** | `git` → 本地回环代理 → Broker → GitHub | `D/git-route.js:14-182`, `D/tunnel.js:42-135`。本地代理用随机凭据仅监听 `127.0.0.1`，先请求 Broker `ab-tunnel`（20s 预算，失败回退直接 TCP）；Broker 校验目标主机（默认 `github.com`/`api.github.com`）与端口，单账户+worker 上限 16 条，上游 15s 超时、10 分钟闲置断开，TLS 端到端在 `git` 与 GitHub 间建立。 |
| 语音实时转写 | **HTTP 分块上行 + 服务端 WSS** | 网页 → Broker → 阿里百炼 | `D/api-voice.js:8-17`, `D/voice.js:26-322`。网页带 `seq` 分片 HTTP 提交音频，Broker 持服务端 Key 建真正 WebSocket 至 `dashscope.aliyuncs.com` 或 `dashscope-intl.aliyuncs.com`（`/api-ws/v1/inference/`）。 |
| 反代层 HTTP/2（部署模板） | **外侧 HTTPS/HTTP/2，内侧 HTTP/1.1** | 客户端 ↔ Nginx ↔ Broker | `S/linux/install-server.sh:584-648` 配置 Nginx 启用 HTTP/2 TLS 1.2/1.3，关闭代理/请求缓冲、读写超时 3600s，仅隧道路径放行 `Upgrade`。注：模板 `client_max_body_size 16m` 小于 `D/api-worker.js:194-296` 应用层允许的 32/34 MiB，采用该模板时单次超大回报可能在反代层被拒。 |

### 4.2 所谓“多路自动接力”与网络自愈的真实机制

静态代码审计证实：**客户端配置文件只有一个默认 Broker 域名 `https://189-24-70-252.sslip.io`（`U/config.json:2`，sslip.io 对应 IPv4 `189.24.70.252`），并不存在多台通用 Broker 服务器的静态竞速列表**。用户感知到的“多路切换/自动接力”实际由以下 5 套机制协同完成：

1. **桌面直连 vs 系统代理竞速（`U/lib/route.js:22-408`）**：
   - Electron 询问系统代理规则，在独立 `session` 并行探测 `direct` 与 `system` 路径的 `/health`（要求返回 JSON `name === "agent-bridge"`；各预热 1 次再取 3 次中位数，5s 预算）。
   - 切换防抖阈值：代理切直连需**至少快 20% 且省 30ms**；直连维持条件为不超过代理 110% 或差值 <20ms。通过生成动态 PAC 让 Broker 主机直连、其余走原系统代理。
   - 故障熔断与记忆：直连下 60s 内出现 3 次指定网络错误立即切回系统代理（首次抑制直连 30 分钟，再次抑制至网络变化）；相同 `(origin, proxy, 接口指纹)` 的直连结论缓存 7 天；每 20s 监控网卡指纹变化、每 30 分钟定期复测。
2. **Broker 热迁移重定向（`U/main.js:1555-1608`, `D/worker-move.js:14-80`）**：
   - 桌面拦截当前 origin 响应头 `X-Bridge-Moved` 并持久化新 HTTPS origin；Worker 捕获 `HTTP 410 + X-Bridge-Moved` 后，先探新地址 `/health`，再用原设备 Token 调 `hello` 验证数据已迁移，随后原子替换本地配置文件并更新 Codex MCP 配置，原请求自动重发一次。
3. **大陆 IP 判定与 OSS 加速选路（`D/cn-ip.js`, `D/cn-ip-data.js`, `D/storage.js:351-515`）**：
   - Broker 从可信回环反代取客户端真实 IP，在内嵌 CN IPv4/IPv6 段表中二分查询；每 10 分钟探测 `oss-accelerate.aliyuncs.com` / `s3.oss-accelerate.aliyuncs.com` 及浏览器 CORS 可用性。命中大陆 IP 且加速端点可用时，附件签发加速链接，否则退回原桶。
4. **慢连诊断与网络故障探针（`D/slow-connect.js`, `D/net-probe.js`）**：
   - `slow-connect.js` 挂钩 Node/Undici 诊断通道，按 socket 拆解 DNS/TCP/TLS 耗时（>1s 记慢日志）；断线恢复时 `net-probe.js` 并行测网关、`1.1.1.1:443`、`223.5.5.5:443`、`oss-cn-hongkong.aliyuncs.com` 及路由追踪（20 跳）并上报 incident。
5. **`RunRelay` 长任务调用断线重接（`D/run-relay.js`, `D/relay-calls.js`）**：
   - 解决跨海长耗时 MCP 工具调用因 TCP 闪断导致的重复执行或丢失结果问题（详见 4.1 节）。

### 4.3 鉴权与信任边界

| 身份/对象 | 实现方式与关键参数 | 源码位置 |
|---|---|---|
| **Web 登录 Session** | `POST /ui/login` 签发 `agent_bridge_<port>` Cookie（`HttpOnly`, `SameSite=Strict`, 可信 HTTPS 反代时 `Secure`）；DB 仅存 SID 的 SHA-256；**30 天闲置 / 90 天绝对上限**滚动续期；密码用带盐 `scrypt`；`authEpoch` 递增强制 SSE 重验。 | `D/web.js:566-588`, `D/accounts.js:58-179`, `D/store-core.js:13` |
| **桌面记住密码** | `login.json` 保存 `origin`、用户名与 Electron `safeStorage` 加密后的 Base64 密文；由独立隔离的 `preload.js` 直接 `POST /ui/login`，主业务网页拿不到明文密码。 | `U/lib/kept-login.js:25-105`, `U/preload.js` |
| **设备配对与 Worker Token** | 已登录页 `POST /api/pairings` 生成一次性码（30 分钟有效、进度可延至 2 小时，DB 存 `code_hash` 事务原子消费）；设备兑换永久凭据 `abk_...`（绑定设备与 agent）写入 `mode: 0o600` 配置文件；工具键 `abm_...` 严格限定在 MCP 路由。 | `U/lib/worker/pairing.js:40-100`, `D/computers.js:736-869`, `D/broker-ctx.js:87-137` |
| **DB 敏感字段加密** | `Sealer` 通过 HKDF-SHA256 派生 32 字节密钥 + AES-256-GCM（12 字节随机 IV），格式 `sealed:v1:<base64>`。 | `D/seal.js:7-31` |
| **文件预签名链接** | 本地 Blob 使用 HMAC-SHA256（恒时比较，绑定方法/键/有效期/长度/片号或 MIME）；对象存储使用 AWS SigV4 预签名 URL（上传 2–24h，下载浏览器名义 15m / Worker 2h 且按日零点对齐以利缓存）。 | `D/blobs.js:19-459`, `D/files.js:34-495` |
| **双层更新签名** | **Electron 壳**：Ed25519 验签（绑定 version/signed_at/文件名/size/SHA-512，400 天防过期）+ 冻结更新对象交 `electron-updater`；<br>**Worker 侧车**：内嵌 Ed25519 公钥验签发布清单及 `dist/scripts/package.json` 逐文件 SHA-256（120 天有效期）。 | `U/lib/updatesig.js:34-161`, `D/updatesig.js:19-136` |

### 4.4 文件分片上传、拥塞让速与按需懒拉取

- **大文件分片协议（`D/files.js:21-427`, `D/uploads.js:82-304`）**：
  - 阈值：**严格大于 `8 MiB`（`8,388,608` 字节）**触发分片，分片号从 1 开始，最多 10,000 片（协议上限 78.125 GiB）。
  - 流程：`POST /api/files` 建 `uploading` 记录并拿预签名上传计划 → 客户端顺序读片直传对象存储/Blob 并累计 SHA-256 与各片 ETag → `finish` 接口核对片数、编号去重、合并分片并校验总字节数后转 `ready`。
- **拥塞感知限速（Paced PUT，`D/broker-client.js:175-353`）**：
  - Worker 全局最多 2 个上传槽，小文件优先；上传期间每秒探测 Broker `/health`，以最近 3 次延迟中位数对比基线：**初始 1 MiB/s**，延迟升高缩至 50%/70%，链路通畅则增长 50%，避免大文件上传把同一跨海链路的交互控制流打满。
- **产物懒拉取与先图后件（`D/deliver.js`, `D/thumbs.js`, `D/folders.js:1732-2337`）**：
  - 产物文件清单与低分辨率缩略图（长边 480、单张 ≤300 KiB、总计 ≤3 MiB）随回复先到达 UI；仍在源机的文件状态标为 `remote`，仅当用户点击打开时，Broker 向源机 Worker 下发 `upload` 操作，由源机直传对象存储后转 `ready`。
  - 本地已存在媒体文件则通过 Electron 自定义协议 `ab-local://f/<id>/...` 直接从本机磁盘 Range 读取预览（先带设备 Token 向 Broker 核验任务与路径归属，见 `U/lib/local-files.js:96-217`）。

---

## 5. 本地执行器、工作区隔离与 Computer Use 深度审计

### 5.1 本地文件读写与 Shell 执行

- **文件工具安全边界（`D/project.js:548-1168`, `D/project-base.js:123-254`）**：
  - 所有读写/编辑/删除/移动先通过 `relIn` 与 `mustStayInside` 校验相对路径，并对最近存在祖先执行 `lstatSync` + `realpathSync.native`，**拒绝逃逸到根目录外的符号链接、Windows junction 及断链**。
  - 覆盖/编辑已有文件前强制检查 `mustHaveSeen`（必须先读过），并调用 `remember` 备份旧内容支持撤销，保留 BOM/CRLF。
- **Shell 执行机制与安全边界（`D/project-run.js:64-154`, `D/folders.js:790-861`）**：
  - Unix 调用 `bash -lc` 或 `sh -c`，Windows 写临时 `.ps1` 后启系统 PowerShell，底层为 `child_process.spawn(..., { cwd, env: { ...process.env, ... }, stdio: ["ignore", "pipe", "pipe"] })`。
  - **重要发现**：项目命令入口**未分配 PTY（无 `node-pty`）**；默认超时 120s（范围 1–1800s），取消/超时终止整组进程/进程树；输出收集上限约 **2 MiB**（保留头尾）。
  - **审批与隔离**：是否弹出 `RunOnComputer` 审批取决于任务模式、是否定时任务及账户设置 `ask_before_run === "1"`，并非所有命令默认逐条询问。**推断**：由于 `spawn` 继承了宿主进程环境与用户身份，路径校验仅约束了启动 `cwd`，个人电脑上的 Shell 子进程没有 OS 级沙箱拦截。

### 5.2 四类工作区与操作系统隔离机制

| 隔离层级 | 触发场景 | 实现细节与源码 |
|---|---|---|
| **1. 自动新建会话目录 (`own`)** | 未指定项目目录的新对话 | `D/folders.js:243-264`, `D/project-workdir.js:16-86`：默认在 `~/协作台/<日期>/<清洗后的会话名>` 下自动建目录（重名追加 `-2`），支持自定义工作根（拒绝过宽根目录如 `/` 或 `$HOME`）及两级空目录自动清理 `tidyWorkFolder`。 |
| **2. 原目录 / Git Worktree 副本 (`direct` / `repo` / `copy`)** | 借出本地项目或关联 Git 仓库 | `D/workspace.js:148-201`, `D/project-copy.js:1-716`：普通目录直接原地修改；Git 写任务遇到另一会话并发占用或分叉时自动创建独立 worktree 副本（保留未提交/未跟踪文件，支持 `.worktreeinclude` 搬运忽略项），通过 `workspace-paths.js` 改写路径并为每个 slot 分配 10 个端口；完成后由独立 `mergeOp` 合回。非 Git 目录靠目录占用锁协调并发。 |
| **3. 平台 Mac 独立 Linux VM（`Apple container`）** | 平台托管的 Mac 宿主机（需配置 `cfg.mac`） | `D/worker.js:302`, `D/mac-host.js:450-1441`, `S/mac/linux-image/`：通过 Apple `container` CLI 为每个账户启动独立 **Ubuntu 24.04 轻量 Linux VM**，挂载用户目录 `/home/ab` 与状态目录两个卷，以 `tini` -> `ab-init` -> `runuser -u ab -- env -i` 启动内部 Worker；内置 `managed-settings.json` 强制开启 Claude sandbox（`failIfUnavailable`）并禁止读取 `/etc/agent-bridge`；配合 `D/linux-groups.js` 施加 cgroup 内存与 PID 限额（`CONV_PIDS=4096`）。注：普通个人 Mac 借出文件夹**不会**走此路径。 |
| **4. Windows 多用户房间 (`win-rooms`)** | 平台 Windows 宿主机 | `D/win-rooms.js:27-192`, `S/windows/ab-runas.cs`：通过 `csc.exe` 编译 `ab-runas.cs`，按人员创建隔离本地账号与目录 ACL，用 `CreateProcessAsUser` + Job Object 隔离进程。 |

### 5.3 Computer Use（桌面操控）底层调用链

1. **平台分流铁证（已核实）**：
   - `D/screen.js:1010,1098-1124`：`Screen` 构造器仅在 `process.platform === "win32"` 时创建 helper 工厂；macOS / Linux 上调用任何 `screen_*` 工具直接抛出 `Working on the screen is only possible on a Windows computer for now.`。
   - 全包静态扫描未发现任何 macOS 桌面操控调用（无 `screencapture`、`ScreenCaptureKit`、`CGEvent`、`AXIsProcessTrusted`、`osascript`/JXA 或自定义原生 `.node` 模块）。
2. **Windows 原生助手实现（`D/screen.js` + `S/windows/ab-screen.cs`）**：
   - **运行时动态编译**：首次使用时查找 Windows 系统自带 `.NET Framework 4` 的 `csc.exe`，按 `ab-screen.cs` SHA-256 前 12 位缓存编译后的 `.exe`（引用 `System.Drawing` 和 `System.Web.Extensions`），以隐藏进程启动并通过 `stdin/stdout` 逐行 JSON-RPC 交互；首次 `ping` 校验必须处于交互桌面会话（拒绝无桌面的服务会话）。
   - **截屏与像素来源**：默认调用 `PrintWindow(h, dc, 2)`（`PW_RENDERFULLCONTENT`）抓取目标窗口离屏内容并裁去不可见阴影框；当前台授权且窗口属于已授权应用时，改用 `Graphics.CopyFromScreen` 复制屏幕矩形（可捕获弹出菜单，但也会拍到覆盖其上的窗口）。
   - **缩放、压缩与坐标映射**：启动时请求 Per-Monitor DPI 感知（`-4`）；整窗默认最长边 **1280px**（可调 200–2560，不放大，局部裁切最多放大 3 倍），`HighQualityBicubic` 重采样，**JPEG 质量 80**（局部 ≥90），Base64 编码后通过 `D/project-serve.js` -> `D/mcp.js:1458` 以 `{ type: "image", data, mimeType }` 直接回传给模型。`D/screen.js` 缓存每个窗口的缩放比 `scale`，输出坐标乘 `scale`，输入坐标按 `Math.round(x / scale)` 还原为真实窗口像素。
   - **语义控件、OCR 与键鼠模拟**：支持三层操作策略——① **UI Automation COM** 读取控件树并执行语义操作（关闭 `AutoSetFocus`，密码控件限制读写）；② 反射调用 **WinRT `Windows.Media.Ocr`** 对自绘区域做文字与坐标框识别；③ **后台窗口消息**（鼠标/`WM_CHAR`/按键）或获取前台后的 **Win32 `SendInput`**（前台操作会检测人类键鼠活动，冲突时返回 `person_busy`）。
3. **物理 Esc 急停与视觉边界提示**：
   - `U/lib/esc-watch.js` 在 Windows 运行时编译第二个 C# 助手 `U/lib/esc-watch.cs`，挂低级键盘钩子 `WH_KEYBOARD_LL`，以 `(k.Flags & LLKHF_INJECTED) == 0` 精准区分**真人按下 Esc** 与程序注入的 Esc；触发后写入 `screen-stop.json`，`D/screen.js` 每 250ms 轮询该文件，给在途操作 1500ms 释放按键并立即中断本轮屏幕操控（最长锁定 10 分钟；不影响独立运行的 Shell）。
   - `U/lib/glow.js` 通过进程 IPC / `screen-working.json` 在目标窗口或屏幕边缘渲染穿透鼠标的发光边框（`U/pages/glow.html`）。
4. **macOS 上仅有的两条独立取像路径（非通用 Computer Use）**：
   - **悬浮窗收起动画自截屏**：`U/lib/float.js:559-575` 仅截取协作台自身的 `main.webContents.capturePage()`（宽 ≤2600，JPEG 84），仅用于本地动画绘制。
   - **远端登录浏览器画面**：`D/claude-login.js:903-951` + `D/cdp.js` 通过 Chromium fd 3/4 管道调用 CDP `Page.startScreencast` / `Page.captureScreenshot`（JPEG 70，按 `deviceScaleFactor` 处理 Retina DPR）并转发页面内鼠键，仅限协助登录 Claude 的受控浏览器页。

### 5.4 原生二进制资产静态核查

对解包目录 650 个普通文件及挂载的 `.app` 整体扫描结果（全程只用 `file` / `otool -L` / `llvm-objdump` / `nm` / `strings` / SHA-256，未执行）：

| 二进制资产 | 架构与依赖 (`otool -L`) | 关键特征与 SHA-256 |
|---|---|---|
| `binaries/协作台_main_bin`<br>(`Contents/MacOS/协作台`) | Mach-O 64-bit arm64；仅链接 `@rpath/Electron Framework` 与 `/usr/lib/libSystem.B.dylib` | 标准 Electron 启动器（符号含 `_ElectronMain`、`ElectronInitializeICUandStartNode`、Electron fuse）；SHA-256：`bd92dbe12e98e073dcf5e5e21c720646e03ea14aa8ba0c248f7d76155aafa86e` |
| `binaries/worker/node/bin/node` | Mach-O 64-bit arm64；仅链接 `CoreFoundation`、`Security`、`libc++.1`、`libSystem.B` | 标准 Node.js 运行时（`strings` 命中 `v22.23.5` 与 `node::StartExecution`）；SHA-256：`b04f1b360921052cae62cbdc50f02c2a6a74ad1a6db3db42313acae17f97414e` |
| `.app/Contents/Frameworks/` 其余 12 个 Mach-O | 均为标准 Electron 组件 | `Electron Framework`、`chrome_crashpad_handler`、`libffmpeg.dylib`、`libvk_swiftshader.dylib`、`Mantle`、`ReactiveObjC`、`Squirrel`、`ShipIt` 及 4 个 `协作台 Helper`；**未发现任何 `.node` 原生插件或自定义编译的 Go/Rust/Swift/C++ 侧车二进制**。 |

---

## 6. 前端架构、热更新、IPC 清单与远端 Claude 桥接

### 6.1 七类界面载体与三层独立热更新

| 界面 / 更新层 | 来源 / 触发机制 | 关键源码与特征 |
|---|---|---|
| **主业务窗口** | 远程加载 `https://189-24-70-252.sslip.io/ui` | `U/main.js:629,786`；开启 `contextIsolation` + `sandbox`，禁用 `nodeIntegration`；优先级 `settings.server` > `AB_DESKTOP_SERVER` > `U/config.json`。 |
| **6 个本地辅助界面** | 随包内置 `U/pages/*.html` | `float`（独立透明胶囊窗）、`float-hit`（透明命中拦截窗）、`connect`（连接 GPT 引导窗）、`find`（主窗内 `WebContentsView` 页内查找栏）、`glow`（屏幕操控边缘发光覆盖窗）、`offline`（主窗加载失败回退页）。 |
| **更新层 1：Web UI 热更新** | Broker 为 `../ui/app.html` 静态资源生成版本标记，通过 SSE `hello.ui` 广播 | `D/web.js:205-231`, `D/api-live.js:45`。页面比对本地 tag 不一致时整页重载（非开发态 HMR）。注：`ui/` 原件不在 DMG 内，客户端重载逻辑由 `D/web.js:223` 注释佐证。 |
| **更新层 2：Worker 侧车自更新** | Broker 响应头告知新版本 → 下载 `/download/agent-bridge.tar.gz`（Win 为 `.zip`） | `D/worker.js:1478`, `D/self-update.js:138-231`。Ed25519 校验签名清单与逐文件 SHA-256，校验 `engines.node`，替换 `dist/scripts/package.json`（保留备份与失败回滚），通过 `handoff.js` 启动后继进程平滑交班。不升级内嵌 `node` 二进制。 |
| **更新层 3：Electron 壳更新** | `<origin>/desktop/update/<system>` + `electron-updater` | `U/lib/updater.js:224-415`, `U/lib/updatesig.js:45-161`。先由自研代码校验 Ed25519 签名、平台、size 与 SHA-512，再冻结更新对象交 `electron-updater` 下载安装。 |

### 6.2 `preload*.js` 暴露的完整 IPC 接口清单（共 58 个 Channel）

| Preload 文件与全局对象 | 暴露方法 / 属性 | 对应 IPC Channel（方向：页面视角） | 主进程核心行为（`U/main.js`） |
|---|---|---|---|
| `U/preload.js`<br>`window.abDesktop`（主业务页，强制校验主窗 + 顶层 frame + 当前 origin） | `version`, `newTitle`, `mic`, `platform`, `translated`, `titleBarOverlay`, `pathOf(file)` | （无 IPC，静态属性或 `webUtils.getPathForFile`） | 版本、平台、Rosetta 状态、拖拽文件本地真实路径 |
| | `deviceId`, `thisComputer()` | `ab:device-id` (sync), `ab:this-computer` (invoke) | 返回设备 ID / 主机名 / 连接状态 |
| | `fullScreen`, `onFullScreen(fn)` | `ab:fullscreen?` (sync), `ab:fullscreen` (on) | macOS 全屏状态同步与推送 |
| | `pickFolder()` | `ab:pick-folder` (invoke) | 弹出系统目录选择器返回本地路径 |
| | `connectGpt()`, `findInPage(text)` | `ab:connect-gpt` (send), `ab:find:open` (send) | 打开连接 GPT 向导；打开页内查找栏 |
| | `setNotify(p)`, `setTheme(t)` | `ab:notify-prefs` (send), `ab:theme` (send) | 保存通知偏好；切换明暗主题 |
| | `freshConnections()`, `netInfo(since)` | `ab:net:fresh` (invoke), `ab:net:info` (invoke) | 重置连接并触发选路（20s 节流）；查询网络错误日志 |
| | `escBy()` | `ab:esc:by` (invoke) | 查询最近 Esc 是真人(`person`)还是程序(`program`)触发 |
| | `ssh.hosts()`, `ssh.install(host, code)` | `ab:ssh:hosts` (invoke), `ab:ssh:install` (invoke) | 解析 `~/.ssh/config` 命名主机；调系统 OpenSSH 免交互远端安装配对 |
| | `local.open({task, pfile, path})` | `ab:local:open` (invoke) | 经 Broker 核验后签发 `ab-local://f/<id>/...` 本机预览 URL |
| | `update.{state, onChange, install, check}` | `ab:update:state?`, `ab:update`, `ab:update:install`, `ab:update:check` | 壳子更新状态读取、订阅、安装与手动检查（每分钟限 1 次） |
| | `float.{show, settings, setSettings}` | `ab:float:show`, `ab:float:settings?`, `ab:float:set` | 收起主窗至悬浮胶囊、读写悬浮窗动画/最小化设置 |
| | `keptLogin.{available, who, login, save, forget}` | `ab:login:state?`, `ab:login:get`, `ab:login:save`, `ab:login:forget` | 读取系统安全存储凭据并由 preload 代发 `/ui/login`（页面不接触明文密码） |
| | `retry()`（仅离线 `file:` 上下文暴露） | `ab:retry` (send) | 离线页重试加载远程 `/ui` |
| `U/preload.js` 内部隐藏桥接（不暴露给网页） | `watchStream` / `makePairings` | `ab:logged-in`, `ab:logged-out`, `ab:event`, `ab:reconnect`, `ab:pairing:create`, `ab:pairing:result` | 监听同源 `/api/stream` 通知主进程启停 `--folders-only` Worker、投递桌面通知事件、代发 `/api/pairings` 换取配对码 |
| `U/preload-connect.js`<br>`window.abConnect` | `ready`, `fit`, `act`, `onView` | `ab:connect:ready`, `ab:connect:fit`, `ab:connect:act`, `ab:connect:view` | 连接向导就绪、自适应高度(120–640)、按钮动作与视图推送 |
| `U/preload-find.js`<br>`window.abFind` | `query`, `close`, `onShow`, `onResult` | `ab:find:query`, `ab:find:close`, `ab:find:show`, `ab:find:result` | 页内查找输入、关闭、回显与命中数回传 |
| `U/preload-float-hit.js`<br>`window.abFloatHit` | `input`, `onCursor` | `ab:float:hit`, `ab:float:cursor` | 悬浮命中层转发鼠标/滚轮/按键输入及光标样式同步 |
| `U/preload-float.js`<br>`window.abFloat` | `ready`, `zones`, `act`, `painted`, `reveal`, `left`, `onKey`, `onBlur`, `onState`, `onSettings`, `onEnter`, `onGo`, `onLeave`, `onShot`, `onRevealed`, `onAnswered`, `onReset` | `ab:float:ready`, `ab:float:zones`, `ab:float:act`, `ab:float:signal`, `ab:float:key`, `ab:float:blur`, `ab:float:state`, `ab:float:settings`, `ab:float:enter`, `ab:float:go`, `ab:float:leave`, `ab:float:shot`, `ab:float:revealed`, `ab:float:answered`, `ab:float:reset` | 悬浮胶囊全生命周期同步、热区注册(最多 8 矩形)、收起/展开动画信号与审批快捷回复 |

### 6.3 远端 Claude / Codex 协作机制与 53 项 MCP 工具全集

1. **模型驱动方式（非直接调 Messages API，而是 CLI 子进程编排）**：
   - **Claude Code（`D/runners.js:263-534`, `D/claude-session.js`, `D/claude-stream.js`）**：执行节点拉起真实 `claude` CLI，传入 `-p --output-format stream-json --verbose` 与双向 `--input-format stream-json`，动态生成任务级 MCP 配置指向本地 `RunRelay` 及 `--permission-prompt-tool`；通过 `ClaudeSession` 常驻 stdin 复用多轮会话，支持 `--resume <sessionId>` 与分叉；运行中通过 `D/worker-steer.js` 直接向活跃进程 stdin 注入插话消息。
   - **跨机会话延续（`D/session-copy.js:64-125`）**：每轮结束后将 Claude 本地会话文件压缩上传至 `/api/worker/session-copy`；若后续对话被调度到另一台海外节点，新节点先下载还原会话文件至对应目录，再执行 `--resume`。
   - **Codex CLI（`D/codex.js:146-185`, `D/codexsetup.js:139`）**：执行 `codex exec --json -o <outFile> --sandbox <read-only|workspace-write>`，支持 `resume`；同时向本机 Codex 注入 `mcp_servers.claude_collab`（指向 `<broker>/mcp`）及 `SKILL.md`，使本地 Codex 能通过 `send_task` 把任务派给海外 Claude 并 `get_result` 取回结果。
2. **三类 MCP 端点与 53 个固定工具（`D/mcp.js`）**：
   - **`/mcp`（跨 Agent 编排，6 项）**：`bridge_status`, `send_task`, `get_result`, `get_thread`, `list_tasks`, `cancel_task`。
   - **`/mcp/approval`（实时权限审批，1 项）**：`approve`。
   - **`/mcp/project`（任务级工作台工具，46 项，按模式/设备/权限动态裁剪）**：
     - **文件与项目执行（14 项）**：`read_file`, `list_files`, `search_files`, `edit_file`, `write_file`, `delete_file`, `move_file`, `run_command`, `command_output`, `stop_command`, `notebook_edit`, `web_fetch`, `use_folder`, `use_repo`, `present`（共 15 项，其中 `present` 声明交付物）。
     - **电脑操控（6 项，仅 Windows 生效）**：`screen_windows`, `screen_look`, `screen_open`, `screen_act`, `screen_input`, `screen_shot`。
     - **协作室与队列（12 项）**：`space_start`, `space_tell`, `space_read`, `space_list`, `space_stop`, `space_set`, `space_files`, `space_file_read`, `space_peers`, `space_peer_read`, `lane_enter`, `lane_leave`。
     - **定时任务与唤醒（5 项）**：`schedule_create`, `schedule_list`, `schedule_pause`, `check_back_later`, `watch_pull_request`。
     - **记忆与对话检索（8 项）**：`memory_list`, `memory_read`, `memory_write`, `memory_str_replace`, `memory_append`, `memory_delete`, `conversation_search`, `recent_chats`。
   - **动态扩展**：① 项目 `.mcp.json` 定义的第三方 MCP 服务（stdio/HTTP/SSE）经 `/mcp/project` -> `D/folders.js:1020` -> 本地 `D/project-mcp.js` 透明反向转发，并在本地宿主运行；② 项目 `.claude/settings.json` / `settings.local.json` 的 Hooks 由本地 `D/project-hooks.js` 在 `PreToolUse` / `PostToolUse` 等节点拦截或改写输入；③ Skill 包由 `D/tools-local.js` + `D/tools-skill.js` 打包同步到运行环境。

---

## 7. 核心源码摘录与通信 JSON 协议示例

### 7.1 关键源码摘录

1. **桌面默认仅启动 `--folders-only` 侧车（`U/lib/worker/folders.js:84` & `D/cli.js:202`）**：
```js
// unpacked/lib/worker/folders.js:84
child = this.spawn(lay.node, [lay.cli, 'worker', '--config', lay.config, '--folders-only', '--log-file', this.o.logFile], { ... });

// binaries/worker/app/dist/cli.js:202
await runWorker(values["folders-only"] ? { ...cfg, runner: "none", serveProjects: true } : cfg, dirname(file), file);
```

2. **海外节点启动 Claude CLI 双向流与本地 `RunRelay`（`D/runners.js:349,364` & `D/worker.js:321,2175`）**：
```js
// binaries/worker/app/dist/runners.js:349,364
a.push(...(this.caps.streamJson ? ["--output-format", "stream-json", "--verbose"] : ["--output-format", "json"]));
a.push("--resume", input.sessionId);

// binaries/worker/app/dist/worker.js:321,2175
const relay = new RunRelay(cfg);
const r = await this.client.post("/api/worker/claim", {
  info: this.info, wait_seconds: wait, running: [...running.keys(), ...othersRunning(this.handDir, this.key)]
}, 40_000);
```

3. **本地 Worker 主动长轮询领取并回传工具操作（`D/project-serve.js:257,387,402`）**：
```js
// binaries/worker/app/dist/project-serve.js:257,387,402
got = (await this.client.post("/api/worker/ops", { wait_seconds: lostAt ? 0 : 25, have, version: VERSION, bg: this.host.bgList(), ...(lost ? { lost } : {}) }, 40_000, this.poll.signal)).data;
body = { id: op.id, ok: true, result: await this.host.handle(op, ac.signal) };
await this.client.post("/api/worker/ops/result", body, 60_000);
```

4. **Broker SSE `hello` 广播 UI 版本标签（`D/api-live.js:45`）**：
```js
// binaries/worker/app/dist/api-live.js:45
out(`retry: 3000\n\n${missed ? "" : `id: ${service.uiNow()}\n`}event: hello\ndata: ${JSON.stringify({ version: VERSION, ui: appUiTag(), resumed: !!missed, now: Date.now(), claude_status: service.claudeOutage.view() })}\n\n`);
```

### 7.2 核心上下行 JSON 协议 Schema 示例（标识符均已脱敏/示意）

**1) 设备配对兑换（Desktop → Broker `POST /api/pairings/claim`）**
```json
// Request
{ "code": "<one-time-code>", "host": "macbook-pro", "platform": "darwin", "previous_token": null }
// Response
{ "ok": true, "agent": "codex", "worker_id": "macbook-pro", "device_id": "dev_xxx", "name": "macbook-pro", "token": "abk_<device_secret>", "reused": false }
```

**2) 远端 Worker 领取任务（Worker ↔ Broker `POST /api/worker/claim`）**
```json
// Request (空任务时返回 HTTP 204)
{ "agent": "claude", "worker_id": "overseas-node-1", "info": "{\"version\":\"0.164.1\"}", "wait_seconds": 25, "running": ["t_1001"] }
// Response (HTTP 200)
{
  "task": { "id": "t_1002", "prompt": "检查本地项目构建失败原因" },
  "history": [],
  "session_id": "sess_abc",
  "repos": [],
  "files": [{ "id": "f_001", "name": "error.log", "size": 2048, "mime": "text/plain", "url": "https://<broker>/files/signed/..." }],
  "project": { "device_id": "dev_xxx", "root": "/Users/demo/project" }
}
```

**3) 本地文件夹宿主领取与回报操作（Local Worker ↔ Broker `/api/worker/ops` & `/ops/result`）**
```json
// Poll Request
{ "agent": "codex", "worker_id": "macbook-pro", "wait_seconds": 25, "have": [], "version": "0.164.1", "bg": [] }
// Poll Response
{ "ops": [{ "id": "op_9001", "op": "read_file", "root": "/Users/demo/project", "args": { "path": "package.json" } }], "cancel": [] }
// Result Post
{ "agent": "codex", "worker_id": "macbook-pro", "id": "op_9001", "ok": true, "result": { "text": "{...}", "image": null } }
```

**4) 远端 `RunRelay` ↔ Broker MCP 调用（`/mcp/project` JSON-RPC 2.0）**
```json
// Request (Headers 含任务级 Secret 与 relay-call 关联键)
{ "jsonrpc": "2.0", "id": "req-42", "method": "tools/call", "params": { "name": "screen_shot", "arguments": { "window": "w_1" } } }
// Response (等待中每 15s 下发 SSE 注释保活，完成后返回 JSON-RPC result)
{ "jsonrpc": "2.0", "id": "req-42", "result": { "content": [{ "type": "text", "text": "1280x720" }, { "type": "image", "data": "<base64-jpeg>", "mimeType": "image/jpeg" }] } }
```

**5) 大文件分片上传计划与完成回报（>8 MiB）**
```json
// Broker -> Uploader (Upload Plan)
{
  "file_id": "f_big01",
  "part_size": 8388608,
  "upload": null,
  "parts": [
    { "n": 1, "url": "https://<oss-or-accel>/...?X-Amz-Signature=..." },
    { "n": 2, "url": "https://<oss-or-accel>/...?X-Amz-Signature=..." }
  ],
  "thumb": null,
  "link_seconds": 7200
}
// Worker -> Broker (Upload Complete)
{
  "agent": "claude",
  "worker_id": "overseas-node-1",
  "task_id": "t_1002",
  "files": [{ "id": "f_big01", "parts": [{ "n": 1, "etag": "\"etag1\"" }, { "n": 2, "etag": "\"etag2\"" }], "sha": "<sha256>" }]
}
```

**6) 浏览器 SSE 实时推送事件（Broker → Electron `GET /api/stream`）**
```text
retry: 3000
id: 1733500000:42
event: hello
data: {"version":"0.164.1","ui":"<ui-tag>","resumed":false,"now":1733500000000,"claude_status":null}

event: ping
data: {"now":1733500010000}
```

---

## 8. 证据边界与未验证项

- **已核实（100% 源码实证）**：Electron 壳与内嵌 Node Worker/Broker 0.164.1 的全套模块逻辑、58 个 IPC Channel、53 个固定 MCP 工具、HTTP 长轮询 / SSE / `RunRelay` / `ab-tunnel` 协议细节、Windows `ab-screen.cs` 与 `esc-watch.cs` 实现、macOS 平台不支持通用桌面操控的代码分支、以及 14 个 `.app` Mach-O 二进制的动态库与哈希。
- **未包含在样本中（缺失项）**：线上业务前端 `ui/` 静态 HTML/JS/CSS 源码不在 DMG 内（仅能在 `D/web.js` 中看到供应与版本标记机制）。
- **未验证（静态审计边界）**：线上实际部署拓扑（Broker 与计算节点是否分离、真实节点数量与地理位置、Nginx 16 MiB 限制是否在线上生效、OSS 加速与 CORS 当前开启状态、以及 `Holds` 各类锁在线上是 `on` 还是 `shadow`）。
