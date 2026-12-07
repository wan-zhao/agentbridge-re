# AgentBridge 极简自研复刻蓝图（去商业化 MVP 方案）

> **设计目标**：吸收 AgentBridge 逆向分析中**最精华的工程范式**（全出站 HTTP/SSE 免内网穿透、任务级 MCP + `RunRelay` 反向操控本机、`Claude Code CLI` 双向流常驻会话 + 运行中插话、零依赖单体 Broker、大文件分片直传与按需懒拉取），**彻底剔除商业化与多租户冗余**，用极低成本与代码量在 **海外实体机 + 中转 VPS + 本地客户端** 三端独立复刻一套单人/小团队自用的跨地域 AI 协作与远程电脑操控系统，并**补齐原版缺失的 macOS 通用 Computer Use 能力**。

---

## 1. 裁剪原则：保留精华 vs 彻底剔除

| 保留（核心护城河） | 彻底剔除（商业化/多租户包袱） |
|---|---|
| ✅ **全出站通信**：海外机与本地机均只发起出站 HTTPS，无需公网 IP / 端口映射 / FRP | ❌ 多租户账户体系、注册/邀请码、订阅计费、管理后台 (`api-admin.js`)、站点联动 (`site-link.js`) |
| ✅ **MCP 反向工具路由**：海外 Claude 调 MCP → Broker 队列 → 本地客户端执行文件/Shell/桌面操控 | ❌ 平台 Mac Apple Container VM 多用户隔离集群 (`mac-host.js`) 与 Windows 多用户房间 (`win-rooms.js`) |
| ✅ **真实 CLI 双向流**：海外机直接跑 `claude -p --output-format stream-json --input-format stream-json`，支持 `--resume` 与 `steer` 插话 | ❌ 复杂多订阅 Claude 账号池自动调度与登录浏览器视频流 (`claude-accounts.js`, `claude-login.js`) |
| ✅ **`RunRelay` 断线重接去重**：127.0.0.1 本地回环中继 + `call_id` 幂等缓存 + SSE 保活，抗跨海网络抖动 | ❌ 阿里云 OSS 费用审计、CN IP 静态大表与加速探测（单人直接用直连 VPS / Cloudflare R2 / S3 预签名即可） |
| ✅ **单文件零依赖 Broker**：Node.js ≥22 (`node:http` + `node:sqlite`) 或 Go 单二进制，一键部署 | ❌ Electron 双层 Ed25519 商业发版签名流水线、Worker 自我热替换交班（自用 `git pull` / Docker / `scp` 即可） |
| ✅ **安全底线保留**：路径穿越检查、物理 Esc 急停、命令高危审批、静态 Pre-Shared Token + TLS | ❌ Spaces 多协调员复杂编排、语音百炼 ASR 代理、公告/周报邮件、桌面悬浮动画命中窗 |

---

## 2. 极简三端架构与数据流

### 2.1 三端拓扑图

```mermaid
flowchart LR
    subgraph LOCAL["1. 本地电脑 (macOS / Windows)"]
        WEB["浏览器打开 Web UI\n(或极简 Tauri/Electron 套壳)"]
        AGENT_L["本地执行 Agent (local-agent)\n• 单一二进制 / Node 脚本\n• 纯出站连 Broker (WS 或 25s 长轮询)\n• 本地文件工具 (含 realpath 防越界)\n• 本地 Shell (带高危命令拦截/审批)\n• 本地 Computer Use (macOS + Windows)\n• 物理 Esc 急停监听"]
    end

    subgraph VPS["2. 中转 VPS (香港/新加坡/日本低延迟节点)"]
        CADDY["Caddy (自动 HTTPS / HTTP/2)"]
        HUB["极简 Broker (单一进程 + SQLite)\n• 托管单页 Web UI\n• 静态 Token / Basic Auth 鉴权\n• SSE 推送给前端 (/api/events)\n• 任务队列 (海外机领取)\n• Op 反向队列 (本地机领取)\n• MCP JSON-RPC 网关 (/mcp/local)\n• 临时文件流式/分片中转 (或 R2/S3)"]
        CADDY --> HUB
    end

    subgraph OVERSEAS["3. 海外实体机 (美/欧/日家庭宽带或独服)"]
        AGENT_R["海外 Runner (remote-runner)\n• 纯出站连 Broker 领任务\n• 本地 RunRelay (127.0.0.1 随机端口)\n• 启动/复用 Claude Code CLI (stream-json)\n• 可选 Codex CLI\n• 会话目录本地持久化 (--resume)"]
        CLAUDE["Claude Code CLI\n(原版官方 CLI + 个人订阅/API)"]
        AGENT_R -- "stdin/stdout NDJSON" --> CLAUDE
        CLAUDE -- "MCP HTTP -> 127.0.0.1" --> AGENT_R
    end

    WEB -- "HTTPS + SSE" --> CADDY
    AGENT_L -- "出站 HTTPS (Token)" --> CADDY
    AGENT_R -- "出站 HTTPS (Token)" --> CADDY
```

### 2.2 极简执行时序（全链路仅 6 个核心端点）

```mermaid
sequenceDiagram
    autonumber
    participant UI as 本地浏览器 Web UI
    participant LA as 本地 local-agent
    participant BK as 中转 VPS Broker
    participant RR as 海外 remote-runner + RunRelay
    participant CC as Claude Code CLI

    UI->>BK: GET /api/events (SSE 实时流)
    LA->>BK: POST /api/local/poll (25s 长轮询挂起)
    RR->>BK: POST /api/remote/claim (25s 长轮询挂起)

    UI->>BK: POST /api/tasks {prompt, cwd, session_id, allow_screen}
    BK-->>RR: 返回任务 {task_id, prompt, cwd, session_id}
    RR->>CC: 写入 stdin (或 spawn claude -p --output-format stream-json --input-format stream-json --resume)

    CC->>RR: MCP tools/call (read_file / run_shell / screen_click) -> 127.0.0.1 RunRelay
    RR->>BK: POST /mcp/local (带 call_id + task_secret)
    opt 高危操作 (如删除/未知 Shell/首次桌控)
        BK-->>UI: SSE approval_required
        UI->>BK: POST /api/approvals/:id {allow: true}
    end
    BK-->>LA: 唤醒 /api/local/poll 下发 {op_id, tool, args, cwd}
    LA->>LA: 路径校验 / 执行 Shell / 截屏与键鼠操作 (检测 Esc 急停标志)
    LA->>BK: POST /api/local/result {op_id, ok, text, image_base64}
    BK-->>RR: 返回 MCP JSON-RPC Result
    RR-->>CC: 工具结果回到模型上下文

    loop 流式回传与插话
        CC-->>RR: stream-json 文本与工具事件
        RR->>BK: POST /api/remote/report {task_id, events, done}
        BK-->>UI: SSE 推送渲染
        opt 运行中插话
            UI->>BK: POST /api/tasks/:id/steer {text}
            BK-->>RR: 在 report 响应或长轮询中下发 steer
            RR->>CC: 写入活跃进程 stdin
        end
    end
```

---

## 3. 三端最轻量技术选型与核心模块清单

为了把维护成本降到最低，推荐**全栈 TypeScript + Node.js ≥22（零原生编译依赖）**，或 **Broker 用 Go + 两侧用 Node.js**。下表给出最轻量的 **全 TypeScript（Node.js ≥22）单仓方案**（单仓库 ~1,500–2,500 行核心代码即可跑通 MVP）：

### 3.1 中转 VPS（Broker Hub）

- **基础设施**：1 核 1G 轻量 VPS（香港/新加坡/东京，延迟 <60ms）+ **Caddy**（3 行配置自动签发 HTTPS & HTTP/2，彻底省去 Nginx 繁琐配置与 body limit 踩坑）。
- **技术栈**：Node.js ≥22 + `node:http`（或 Hono）+ 内置 `node:sqlite`（WAL 模式，单文件 `hub.db`）。
- **鉴权**：3 个高熵静态 Bearer Token（`UI_TOKEN`、`REMOTE_TOKEN`、`LOCAL_TOKEN`），写死在 `.env`，零用户系统代码。
- **核心模块（约 600 行）**：
  1. `auth.ts`：校验 `Authorization: Bearer <token>`（UI 首次登录后写 `HttpOnly; Secure; SameSite=Strict` Cookie）。
  2. `store.ts`：`node:sqlite` 建 4 张表：`sessions`（会话与 Claude `session_id`）、`tasks`（任务状态与结果）、`messages`（历史与流式日志）、`files`（临时附件元数据）。
  3. `sse.ts`：`/api/events` SSE 推送 + 10s `ping` + 内存环形队列（最近 200 条）支持 `Last-Event-ID` 断线补发。
  4. `queues.ts`：
     - `TaskQueue`：海外机 `POST /api/remote/claim` 25s 长轮询挂起与唤醒。
     - `OpRouter`：`/mcp/local` JSON-RPC 接入 → 内存 `call_id` 10 分钟去重表 → 挂起唤醒本地机 `POST /api/local/poll` → 等待 `/api/local/result` 回传（期间每 15s 写保活）。
     - `ApprovalGate`：高危工具挂起等待前端点击允许/拒绝（超时 5 分钟自动拒绝）。
  5. `files.ts`：小文件（≤8 MiB）直接流式落 VPS 本地 `/tmp/hub-files`（24h 定时清理）；大文件可按需切换 Cloudflare R2 / S3 预签名直传。
  6. `ui/`：极简单页前端（Vite + React/Preact 或单文件 HTML+Alpine.js），支持会话列表、Markdown/代码块渲染、文件拖拽上传、审批弹窗、运行中插话输入框。

### 3.2 海外实体机（Remote Runner）

- **基础设施**：海外实体机（macOS Mini / Linux 主机，自带稳定原生海外 IP），已登录官方 `claude`（Claude Code CLI）或 `codex`。
- **技术栈**：Node.js ≥22 单进程守护（`systemd` 或 `launchd` 保活）。
- **核心模块（约 500 行）**：
  1. `poller.ts`：出站长轮询 `POST /api/remote/claim`（`wait_seconds=25`，40s 客户端超时，失败指数退避 `1/2/4/8s` 封顶）。
  2. `claude-session.ts`：
     - 参照 AgentBridge 最优实践：以 `claude -p --output-format stream-json --verbose --input-format stream-json` 启动常驻子进程（保留进程池，闲置 5 分钟自动退出）；
     - 续聊传 `--resume <claude_session_id>`；
     - 收到 `steer` 指令直接向子进程 `stdin` 写 `{"type":"user","message":{...}}\n` 实现运行中插话；
     - 实时解析 `stdout` NDJSON，批量节流（每 200ms 或遇工具事件）POST `/api/remote/report` 回报 Broker。
  3. `run-relay.ts`：
     - 每次运行在 `127.0.0.1:<随机端口>` 起轻量 HTTP Server，生成临时 `mcp-config.json` 传给 `claude --mcp-config`；
     - 截获 Claude 发来的 MCP JSON-RPC 请求，附加唯一 `call_id` 与任务 `secret` 转发到 VPS `/mcp/local`；若跨海连接中断，自动携原 `call_id` 重试最多 5 分钟，避免重复执行有副作用的本地命令。
  4. `worktree-sync.ts`（可选）：只做最轻量的附件下载/结果上传（按需调 VPS 文件接口，大文件用 Paced PUT 限速 1–4 MiB/s 防阻塞控制流）。

### 3.3 本地客户端（Local Agent + 补齐 macOS Computer Use）

- **形态选择**：
  - **最极简形态（推荐 MVP）**：**纯 CLI 后台守护进程 `local-agent`（零桌面打包）** + **系统浏览器直接打开 `https://hub.yourdomain.com`**。省去 Electron 200MB 体积和全部 IPC 维护！
  - **进阶桌面形态（按需）**：若需要系统托盘、本地文件夹拖拽路径、全局快捷键和屏幕红框，用 **Tauri v2（~8MB）** 套壳加载同一 Web URL 即可，远比 Electron 轻量。
- **核心模块（约 600 行）**：
  1. `ops-poller.ts`：纯出站长轮询 `POST /api/local/poll`（25s 挂起，40s 超时，独立 3 分钟看门狗自动重启防半开 TCP 僵死），收到操作后调用 `executor.handle(op)`，结果 `POST /api/local/result`。
  2. `fs-tools.ts`：
     - 严格限定允许访问的白名单根目录（配置在 `~/.mybridge/config.json`，如 `~/Projects`、`~/Workspace`）；
     - 复刻 `realpathSync` 祖先链路校验，拦截软链接逃逸；
     - 提供 `read_file`、`list_files`、`search_files`（调用本机 `rg`）、`write_file`、`edit_file`（写入前留内存/临时备份支持一键撤销）。
  3. `shell-tool.ts`：
     - `child_process.spawn`（默认 120s 超时、2 MiB 截断、整组 `kill(-pid)` 清理孤儿进程）；
     - 维护只读命令白名单（`git status/diff/log`, `ls`, `cat`, `rg`, `pytest`, `npm test` 自动放行），其余写/删/网络命令强制走 Broker `ApprovalGate` 人工点击确认。
  4. **`computer-use`（同时支持 macOS + Windows，弥补原版缺口！）**：
     - **macOS 实现（~150 行 Swift 小工具 `mac-screen` 编译成单一原生二进制，或直接调系统框架）**：
       - **截屏**：调用 macOS 原生 `screencapture -x -t jpg`（或 `ScreenCaptureKit` / `CGWindowListCreateImage`），用 `/usr/bin/sips`（零外部依赖！）等比缩放到长边 **1280px**、JPEG 质量 80，同时记录逻辑点宽高与物理像素比（Retina `scale = pixelWidth / logicalWidth`）用于精准坐标还原；
       - **键鼠模拟**：用 100 行 Swift 调 `CoreGraphics`（`CGEvent`：`mouseMoved` / `leftMouseDown/Up` / `scrollWheel` / `keyboardSetUnicodeString` / 组合快捷键）+ 可选 `Accessibility`（`AXUIElement`）读前台窗口列表与控件树（需用户在系统设置一次性授予「屏幕录制」与「辅助功能」权限）；
       - **物理 Esc 急停**：Swift `CGEvent.tapCreate` 监听 `kCGEventKeyDown` 且 `eventSourceUserData != OUR_MAGIC_TAG`，一旦真人按 Esc 立刻写内存/临时文件熔断标志，终止本轮所有桌控动作。
     - **Windows 实现**：复用与原版类似的思路——独立轻量 C#（或 PowerShell + Win32 P/Invoke）助手，支持 `PrintWindow` / `CopyFromScreen`、`SendInput`、UI Automation 与 `WH_KEYBOARD_LL` 物理 Esc 急停。

---

## 4. 极简协议规范（核心 6 个 API）

相比 AgentBridge 超过 20 个 `api-*.js` 路由文件，自研单人版只需 **6 个 HTTP 接口 + 1 个 MCP 端点** 即可跑通完整闭环：

| 端点 | 调用方 | 核心作用与 Payload |
|---|---|---|
| `GET /api/events` | Web UI | SSE 实时流（`hello` / `ping` / `task_delta` / `approval_req` / `task_done`），支持 `Last-Event-ID` |
| `POST /api/tasks` | Web UI | 创建任务 `{prompt, session_id?, cwd?, allow_shell?, allow_screen?, files?}`；另配 `POST /api/tasks/:id/steer` 插话、`POST /api/approvals/:id` 审批 |
| `POST /api/remote/claim` | 海外 Runner | 25s 长轮询领任务 `{runner_id, running_ids[]}` → 返回任务或 HTTP 204 |
| `POST /api/remote/report` | 海外 Runner | 上报心跳、流式事件、完成状态 `{task_id, events[], status, session_id, result}`，响应顺带返回新 `steer` / `cancel` 指令 |
| `POST /mcp/local` | 海外 `RunRelay` | 标准 MCP Streamable HTTP / JSON-RPC 2.0，暴露 12 个精简核心工具（6 文件 + 2 Shell + 4 Screen），靠 `X-Call-Id` 做 10 分钟断线重接去重 |
| `POST /api/local/poll` & `/result` | 本地 Agent | 25s 长轮询领取待执行本地操作 `{op_id, tool, args, cwd}` 并回报 `{op_id, ok, text, image_base64?}` |

---

## 5. 最小工具集设计（12 个核心工具替代 53 个）

| 类别 | 工具名 | 执行端 | 备注 |
|---|---|---|---|
| **本地文件 (6)** | `local_read`, `local_list`, `local_search`, `local_edit`, `local_write`, `local_delete` | 本地 `local-agent` | 全程强校验 `realpath` 位于白名单目录内；`edit/write` 前校验已读并留撤销备份 |
| **本地终端 (2)** | `local_run`, `local_stop` | 本地 `local-agent` | 支持同步（≤120s）与后台模式；非白名单命令经 Broker 弹网页审批 |
| **桌面操控 (4)** | `screen_windows`, `screen_shot`, `screen_click_drag`, `screen_type_key` | 本地 `local-agent` | 默认长边 1280 JPEG 80 Base64 回传；逻辑坐标统一映射；支持物理 Esc 急停 |

> **为什么不需要自建 Memory / Schedules / Skills / Spaces 工具？**
> 因为海外机跑的是**原版完整 Claude Code CLI**！`CLAUDE.md`、`.claude/skills/`、原生记忆、Subagent、Git 操作均直接利用 Claude Code 原生能力即可，只需把「触达你本地电脑」这 12 个工具通过一个精简 MCP Server 桥接进来。

---

## 6. 分阶段 MVP 落地路线图与成本估算

### 6.1 4 阶段实施路径（约 2 周可独立完成）

1. **Week 1 上半（核心通路跑通，~600 行）**：
   - VPS 部署 Caddy + Node Broker（SQLite + `/api/tasks` + `/api/events` SSE + `/api/remote/claim` + `/api/remote/report`）。
   - 海外机跑 `remote-runner`，拉起 `claude -p --output-format stream-json --input-format stream-json` 并把实时流推送到极简网页。
   - **验收**：国内打开网页与海外 Claude Code 丝滑流式对话、支持 `--resume` 续聊与运行中 `steer` 插话。
2. **Week 1 下半（跨机本地文件与 Shell，~500 行）**：
   - 补齐 Broker `/mcp/local` + `OpRouter` + `/api/local/poll` & `/result` 与海外 `RunRelay` 10 分钟重接去重。
   - 本机运行 `local-agent`，打通 6 个文件工具 + 2 个 Shell 工具 + 审批弹窗。
   - **验收**：海外 Claude 直接读取/修改你本地 Mac 上的代码仓库并运行本地测试命令，无需开放本地任何入站端口。
3. **Week 2 上半（macOS / Windows Computer Use + 急停，~400 行）**：
   - 编写 150 行 Swift `mac-screen`（`screencapture` + `sips` 缩放 + `CGEvent` 键鼠 + `CGEventTap` 物理 Esc 急停），接入 `local-agent` 的 4 个 `screen_*` 工具。
   - **验收**：海外 Claude 截图观察本机窗口、精准点击/输入，按 Esc 1 秒内硬熔断。
4. **Week 2 下半（体验打磨与工程加固，~300 行）**：
   - 增加大文件附件中转（>8 MiB 分片或直连 R2）、移动端自适应网页、本机 `launchd` 开机自启、可选极简 Tauri 托盘壳。

### 6.2 安全加固基线（单人自用同样必做）

1. **最小目录授权**：`local-agent` 默认只挂载显式声明的白名单目录（绝不放开 `$HOME` 或 `/`），强制 `realpath` 解析防软链逃逸。
2. **高危命令默认审批**：除只读命令白名单外，`local_run` 与 `local_delete` 必须由网页审批确认（并在审批卡片显示完整命令与 `cwd`）。
3. **桌控三道保险**：默认关闭 `allow_screen`（仅在当前对话手动勾选开启）+ 物理 Esc 硬熔断 + 截屏前不主动聚焦敏感密码管理器（黑名单进程名如 `1Password`、`Keychain Access` 直接拒绝截屏与输入）。
4. **凭证隔离**：海外机与本地机使用不同 Token（`REMOTE_TOKEN` 只能调 `/api/remote/*` 和 `/mcp/local`，`LOCAL_TOKEN` 只能调 `/api/local/*`），任一端泄露都不至于直接接管另一端。

### 6.3 硬件与云资源成本参考

- **中转 VPS**：1 核 1G 亚太优化线路 VPS（香港/新加坡/日本），约 **$3–$6 / 月**。
- **大文件对象存储（可选）**：Cloudflare R2（10 GB/月免费且免出站流量费），**$0 / 月**。
- **海外实体机 + Claude**：利用自有海外 Mac/Linux 主机与已有 Claude 订阅/API，无额外中间平台抽成。
