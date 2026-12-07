# AgentBridge 网络通信与中转协议静态审计

审计对象为桌面壳 0.16.2、随包 Worker/Broker 0.164.1。依据为本目录 manifest.txt、unpacked/config.json、两个 package.json 及下列源码。文中 E/ 表示 unpacked/，D/ 表示 binaries/worker/app/dist/。行号指原始资产。示例仅还原字段，标识符为虚构值。未启动程序、解析公网 DNS、访问服务或读取真实账户凭据。

## 1. 架构与目的地址

**已核实。** 桌面加载远端 /ui。默认 Broker 只有一个，配置为 `https://189-24-70-252.sslip.io`，域名中编码的 IPv4 为 `189.24.70.252`。实际入口优先取持久设置 settings.server，再取规范化的 AB_DESKTOP_SERVER 或随包值。更新 feed 默认同源 /desktop/update，但安装文件可来自网站 /dl/。Broker 的服务端实现采用 node:http，可监听 cfg.host/port 或继承 fd 3。TCP Upgrade 注册在同一服务器。源码不确定线上 TLS 终止位置、HTTP/2 ALPN、节点真实地理位置或实例数。见 E/config.json:2，E/main.js:106、202–203、375、786，binaries/app-update.yml:1–3，D/broker.js:10、189–236，D/desktop-update.js:60–79。

| 发起方 → 接收方 | 传输、内容和边界 | 证据 |
|---|---|---|
| Electron → Broker | HTTPS 页面和 JSON API，同源 Cookie；通知订阅 GET /api/stream，SSE 单向下行 | E/preload.js:414–476，D/web.js:542–587，D/api-live.js:5–102 |
| Worker → Broker | 主动 POST 领任务、等消息、回心跳、报结果；没有要求 Broker 从公网反向拨入个人电脑 | D/broker-client.js:54–125，D/api-worker.js:110–250、438，D/project-serve.js:227–309 |
| 本机 Claude → 本机 HTTP relay → Broker | 权限与项目 MCP 请求；relay 在 127.0.0.1 临时端口接收，支持等待和同一调用重接 | D/run-relay.js:91–147、225–245、315–361，D/broker-ctx.js:144–172 |
| git → 本机代理 → Broker → GitHub | 本机 CONNECT、跨网自定义 Upgrade、再转原始 TCP；默认 GitHub Web/API 为 github.com、api.github.com；服务端限制目标主机和端口 | D/github.js:3，D/git-route.js:14–26、51–76、113–182，D/tunnel.js:42–129 |
| 页面 → Broker → 阿里百炼 | 页面走 HTTP，分段音频带 seq；Broker 用服务端 Key 建真正的 WSS。内置 dashscope.aliyuncs.com 和 dashscope-intl.aliyuncs.com，两者路径均为 /api-ws/v1/inference/ | D/api-voice.js:8–17，D/voice.js:26、91–110、180–212、322 |
| Worker/浏览器 ↔ 文件存储 | 本地 Blob、S3 兼容桶、OSS 加速端点；客户端可凭限时链接直传直取，特定预览由 Broker 转字节 | D/blobs.js:74–145、547–625、966–1037，D/api-files.js:37–66 |
| 桌面 → 用户选择的 SSH 主机 | 从本机 SSH config/Include 收集主机，调用系统 OpenSSH 远程安装并配对，连接等待 15 秒，BatchMode，首次主机密钥策略 accept-new | E/lib/ssh.js:21–103、112–142 |
| 其他功能性出站 | 站点账户接口取配置 URL，Claude 状态查询 status.claude.com，项目网页读取按请求 URL，Linux 浏览器安装可取 dl.google.com。CDP 调试使用 stdio 3/4 的 NUL 分隔 JSON | D/site-link.js:46，D/claude-status.js:16，D/project-web.js:15–37，D/claude-login.js:142，D/cdp.js:1–35 |

## 2. 自动选路、迁移、断线与诊断

1. **桌面直连与代理。** Electron 向系统询问该 origin 的代理，在独立会话并行测 direct、system 的 /health。各预热一次，再取三次中位数，要求响应 JSON 的 name 为 agent-bridge。系统默认直连时跳过。两路均正常时，由代理切到直连要求至少快 20% 且省 30 ms；已经直连时，直连耗时不超过代理的 110% 或差值小于 20 ms 即维持。直连失败回系统；仅代理测量失败也可选直连。PAC 令该主机直连，本地地址直连，其余采用清理后的系统代理规则并保留 DIRECT 后备。测量用 5 秒请求预算，timeIt 另有兜底。E/main.js:207–249，E/lib/route.js:22–49、59–111、121–149、278–310。
2. **重测与抑制。** 每 20 秒看接口指纹和代理，变化后延迟 3 秒重测，定期重测间隔 30 分钟。直连时 60 秒内三次指定网络错误触发回退；首次故障抑制直连半小时，再次故障抑制到网络变化。网络变化/唤醒可重置故障状态；代理规则变化走 soon 重测。相同 origin、代理和接口指纹的直连选择最多记七天。TUN 接管下的 DIRECT 仍服从操作系统路由。net-watch 观察 Chromium 请求失败，neterror 提供显示文案。E/lib/route.js:22–49、157–162、215–231、324–355、382–408，E/lib/net-watch.js:16–34，E/lib/neterror.js:4。
3. **Broker 迁移。** 桌面处理响应头 X-Bridge-Moved；Worker 识别 410 加同名头，限制目标为 HTTPS origin 或指定回环 HTTP。先向新地址问 /health，再用现有设备凭据请求 hello；通过后备份并尝试原子替换配置、关闭旧会话、按条件更新 Codex 配置，原请求只在这一层重发一次。健康检查与已迁移设备数据共同构成迁移前提。配置写失败仍可在本次进程使用新地址。设备凭据在 hello 验证阶段已送往新 origin，迁移依赖原服务给出的目标可信。E/main.js:1555–1567、1598，D/broker-client.js:99–117，D/worker-move.js:14–80。
4. **Git 专用中继。** 本机代理用随机凭据且仅监听回环，限定登记过的 Git 主机。本机先向 Broker 申请 ab-tunnel，打开预算 20 秒，失败有直接 TCP 后备。Broker 对设备认证、目标和端口进行核对，每账户与 worker_id 组合最多 16 条；上游连接限 15 秒，无活动 10 分钟关闭。成功后回 HTTP 101，双向 pipe，Git 的 TLS 在客户端与 GitHub 间建立。D/git-route.js:14–26、39–80、113–182，D/tunnel.js:15–19、42–90、114–135。
5. **大陆文件选路。** 优先从可信回环反代取 X-Real-IP 或首个 X-Forwarded-For，否则用 socket 对端地址。内嵌 CN 表延迟解码、排序合并和二分查询；处理 IPv4、映射 IPv4 和 IPv6 高 64 位。OSS 尝试 oss-accelerate.aliyuncs.com、s3.oss-accelerate.aliyuncs.com 与签名 region 的组合，每 10 分钟复检。2xx 或指定探针的 404 表示端点能答，继续测试浏览器 CORS；全部无响应可保留旧状态，明确未开启或确定失败则退回原桶。会话附件需匹配大陆段、可用加速桶，浏览器还需 CORS，部分旧页面由 l 参数保留原线路。安装包有独立选路条件。D/broker-ctx.js:175–188，D/cn-ip.js:9–71、111–127，D/storage.js:51–53、351–397、450–470、495–515，D/api-files.js:60–65。
6. **慢连和故障探测。** slow-connect 订阅 Node/Undici 诊断事件，按 socket 关联解析、TCP 和 TLS 时间；慢阈值 1 秒、关联窗口 30 秒、日志限额每分钟 12 行。net-probe 并行检查网关、对 1.1.1.1:443 和 223.5.5.5:443 的公网可达性、邻近参照 oss-cn-hongkong.aliyuncs.com、目标 DNS，再测 Broker TCP 和路由跟踪。单步约 5 秒，跟踪限 40 秒、20 跳；这些 IP 和参照域名承担诊断用途。Worker 可在恢复后上报 incident。D/slow-connect.js:14–25、55–175、197，D/net-probe.js:24–34、153–250，D/worker-cutoff.js:27–53，D/api-worker.js:84–99。

**推断边界。** 上述机制能解释自动换线路、迁移、重试及按地域加速。所审客户端未见在多个通用 Broker 地址间竞速的静态节点表。外层负载均衡、CDN 或运维侧灾备不可由该结论排除。

## 3. 身份、会话与更新的信任边界

| 对象 | 已核实的建立、作用域与失效条件 |
|---|---|
| 页面登录 | /ui/login 经来源/账户尝试控制，建立 agent_bridge_加端口名的 Cookie。带 Path=/、HttpOnly、SameSite=Strict、Max-Age。Secure 的实际分支要求 trustProxy、回环代理和 HTTPS 转发标志。数据库保存 SID 的 SHA-256；30 天闲置、90 天绝对上限，按活动滚动续期。账户禁用、密码对应的 session kind 改变或退出可使会话失效。本地密码验证支持带盐 scrypt，站点账户另有站点登录和状态刷新。D/web.js:566–588、714，D/accounts.js:58–65、122–179、315，D/util.js:44–88，D/broker-ctx.js:87–137、175–202，D/store-accounts.js:534–565，D/store-core.js:110–112。 |
| 桌面记住密码 | login.json 存 origin、用户名和系统 safeStorage 加密后的 base64 数据；Linux basic_text/unknown 不启用。IPC 读取校验服务器页面来源。此文件、浏览器 Cookie 和 Worker 配置承担三种不同身份。E/lib/kept-login.js:25–51、67–105，E/main.js:1152–1167、1613–1615。 |
| 设备配对 | 已登录页面申请配对，设备检查一次性 code，上报步骤，以 code、host、platform 及可选 previous_token 兑换。首次有效期 30 分钟，进度可延长但自创建最多 2 小时。数据库以 code_hash 查找，事务原子消费未用且未过期的配对；服务端验证可复用设备。壳将设备凭据写入本机 Worker 配置，启动后按设备状态确认在线。另有 enrollment 分支，具备独立的审批/复用语义。E/lib/worker/manager.js:189、484，E/lib/worker/connect.js:90–168，E/lib/worker/pairing.js:40–100，D/api-account.js:125–143，D/computers.js:63、736–783、820–869、970–1001，D/store-accounts.js:430–478。 |
| API 身份 | Bearer 优先。设备键形如 abk_…，工具键 abm_… 被限制在 MCP 路由。设备键与 agent 绑定；旧共享 token 映射 owner，可叠加按 agent 配置的 X-Worker-Key 哈希验证。Worker 的 JSON 声明 agent/worker_id，服务端结合设备、账户、任务归属判断；等待期间可复查撤销。D/broker-client.js:54–82，D/broker-ctx.js:87–137，D/api-worker.js:10–60，D/broker.js:133、325–332，D/service.js:2574–2586。 |
| 数据库密文 | Sealer 用配置秘密经 HKDF-SHA256 派生 32 字节，AES-256-GCM 使用 12 字节随机 IV；格式 sealed:v1: 加 base64(IV、认证标签、密文)。兼容旧明文字段；持有数据库和配置的情形不在仅复制数据库的保护范围内。D/seal.js:7–31，D/storage.js:351–360。 |
| 桌面更新 | feed 含 version、单个 files 项及 ab.signed_at/sig。Ed25519 验规范文本，绑定版本、时间、文件名、字节数与 SHA-512。平台、文件扩展名和版本须相符，拒绝额外包、过期超过 400 天或超前一天的签名。URL 的主机不在该签名文本中；文件内容由摘要约束。下载前冻结并核对已验对象，electron-updater 负责下载摘要校验。信任内置发布公钥及资源位置可选测试公钥。E/lib/updatesig.js:34、55–87、90–161，E/lib/updater.js:204–264，D/desktop-update.js:29–47、64–79。 |
| Worker 自更新 | 取 Broker 版本和更新等待头，再取对应平台归档，下载 300 秒、解包 120 秒预算。先解到临时目录，然后核对入口、版本、发布签名清单与 Node 版本，再进入替换/回滚。当前源码内置非空公钥，updatesSigned() 条件成立；签名覆盖 dist、scripts、package.json 的逐文件 SHA-256 及时间，时效 120 天。不能据此声称本次已验证任何发布包。D/broker-client.js:80–94，D/self-update.js:36–89、138–171、171–230，D/updatesig.js:19–50、58–95、106–136。 |

## 4. 实时性与失败恢复

| 链路 | 默认值与状态转换 | 依据 |
|---|---|---|
| 页面 SSE | text/event-stream，可 gzip 并逐事件 flush。hello 发布版本、UI 标识、恢复状态、时间和服务状态；ping 每 10 秒。正常 retry 3000 ms；进程排空发 restart，指定 300–999 ms 随机重连。按账户重验登录，普通事件最多复用 5 秒鉴权结果，authEpoch 变化和 ping 强制复核。慢消费者积压阈值默认 2 MiB。 | D/api-live.js:5–102，D/knobs.js:174 |
| SSE 补发 | 读 Last-Event-ID 或 last 参数。事件 ID 由进程 epoch 和序号组成；每账户近期记录约束 500 条、累计 4 Mi 的序列化字符串长度、15 分钟。draft/side 等瞬时事件没有补发 ID。未知 epoch 或超范围时 hello 的 resumed 指示是否可补发。 | D/ui-feed.js:7–18、35–87，D/api-live.js:35–47 |
| 桌面通知订阅 | preload 先查 whoami，再开 EventSource。hello 重置退避；CLOSED 后另行重建延迟从 5 秒倍增到 60 秒。每 15 秒检查，一旦超过 45 秒未见所监听事件即重开。上线与登录 IPC 可立即重开。这个看门狗对应桌面通知订阅。 | E/preload.js:414–484 |
| Worker 领任务 | 首次或错误后 wait_seconds=0，正常 25 秒，更新 staging 时 3 秒，客户端 40 秒截止；服务端限制请求等待到 55 秒，刚启动还会缩短。空响应 204，有任务 200 JSON。失败退避 1、2、4、5、5… 秒，成功复位。领取即异步 ack；running 列表协调未确认任务，默认 60 秒未确认并且不在列表时可重排。 | D/worker.js:2114–2204，D/api-worker.js:110–151，D/service.js:1466–1534，D/knobs.js:143–144、159 |
| 在线与任务消息 | 心跳默认 5 秒，可由配置覆盖；设备在线视图窗口 75 秒；运行中任务的失联处置另有默认 10 分钟阈值（D/service.js:2801，D/knobs.js:121）。任务 news 默认请求等 20 秒，服务端最高 25 秒，客户端 30 秒超时，失败分支等待 2 秒。Broker 一般连接静默超时默认 180 秒。worker-live 的五分钟空闲回收针对本机会话子进程，最多留六个。 | D/worker.js:1126–1137、2306–2313，D/api-worker.js:210–250，D/computers.js:53、380，D/broker.js:217，D/worker-live.js:4–8，D/knobs.js:146、267 |
| 文件夹宿主 | ops 常规 25 秒、网络恢复试探 0 秒、客户端 40 秒；普通断线 1 秒倍增封顶 5 秒；特定拒绝等待 5 分钟。独立看门狗默认 3 分钟判断轮询停滞，先中止再重启轮询。已知操作和缓存结果用于应对重复投递。 | D/project-serve.js:46–57、131–147、227–309、330–421，D/knobs.js:201 |
| MCP 等待与重接 | 等待期间 SSE 注释每 15 秒；JSON-RPC 请求用关联键重接。Broker 对同键、同任务和秘密复用进行中的 Promise；最后连接脱离后默认宽限 10 分钟，已发结果留 15 秒、其他已结束结果留 2 分钟。Worker 检查对端支持重接，防止对旧 Broker 盲目重复执行。重试间隔上限 5 秒，默认失联放弃窗口 10 分钟，连续特定卡死另有限制。内存去重随进程消失，特定审批另有持久恢复逻辑；这不足以保证所有副作用跨崩溃恰好一次。 | D/relay-calls.js:12–95，D/run-relay.js:23–32、315–373、447–477，D/broker-ctx.js:144–172，D/service.js:796–814，D/knobs.js:227、282 |

## 5. 附件、分片与本地目录

**用户附件上传。** 页面带账户身份 POST /api/files。Broker 检查名称、整数大小、配额和后端状态；先插入 uploading 记录，再分配上传计划。最多 10,000 片，每片 8 MiB，严格大于 8 MiB 才分片，协议容量上限 78.125 GiB，实际受配额、单件上限和空间限制。分片号从 1 开始，最后一片取余数，PUT 计划按大小签发；finish 时检片数、编号去重并交后端合并，检查实际总字节数再设 ready。同文件正在 finish 有并发保护。Worker 提供的 SHA-256 可作为源文件元数据，finishNow 的直接验证是存储长度。D/api-files.js:7–20、78–87，D/files.js:21–37、236–249、311–427，D/thread-files.js:277–300。

**签名链接。** LocalBlobs 的 HMAC-SHA256 绑定 HTTP 方法、对象键、有效期，以及 PUT 的长度限制/上传批次/片号或 GET 的文件名/MIME/展示方式；恒时比较签名。对象存储使用 AWS SigV4 兼容的预签名 URL 和服务端签名请求。上传期限按大小取 2 至 24 小时；读链接要区分名义 TTL 与日对齐窗口，浏览器名义 15 分钟、Worker 名义 2 小时，linkSpan 从当日零点算到次日零点再加 TTL。本地 Worker 下载调用同一日对齐逻辑；S3 分支的 workerLink 调用 fetchUrl，按签发当时起算 2 小时。预览另有 6 小时 token。持链接者在约束内可使用，应把完整链接视为凭据。D/blobs.js:19–21、39–54、84–145、218–305、393–459、650–700，D/files.js:34–36、430–449、489–495、637–658。

**读文件与缩略图。** GET/HEAD 先核对账户；remote 返回 409，仍在上传的产物可先显示已有缩略图，ready 后通常 302 到数据链接。桶内独立文档预览及特定 MIME 可由 Broker 透传 Range，保留长度和 Content-Range，错误分 416/502。本地 Blob 支持 Range。按字节段读取不等同于客户端持久化断点续传。Worker 流式写新文件，单次 2 分钟无数据中断，超过声明上限中断。桌面本地预览亦有独立 Range 处理。D/api-files.js:37–66，D/files.js:447–488，D/blobs.js:295–381，D/broker-client.js:129–172，E/lib/local-files.js:67–79、210–216。

**产物与进度。** deliver 结合目录快照、写入记录、答复提名和交付清单筛选产物；文件名单可随回复先到。缩略图目标长边 480、生成目标上限 300 KiB，随清单合计 3 MiB，其余可另报 thumb。原件后台小件优先，全局两个上传槽；单文件顺序读片和累计 SHA-256，取各片 ETag，文件读前后检查变化，逐文件报 done，失败报 gave_up。完成报告最多四次，4xx 不重试。服务端可呈现待传数量及每件状态；存储迁移另有 onBytes 和进度对象。未见普通 Worker 交付协议要求每写一个网络块就上报全局百分比。D/deliver.js:20–58、126–214、454、523–531，D/thumbs.js:16–20、313，D/uploads.js:19、82–141、177–304，D/api-worker.js:298–318，D/thread-files.js:35、277–305，D/blobs.js:737–804，D/storage.js:561、675–708。

**上传速率。** Worker 的 paced PUT 按片重试，socket 静默 90 秒中止；上传期间约每秒探测 Broker /health，用最近三个延迟的中位数和基线比较。初始 1 MiB/s，拥塞时缩为原来的 50% 或 70%，延迟低且确实受限时增长 50%。这是共享链路上的让速机制。D/broker-client.js:175–205、225–244、274–353。

**本地文件夹拉取与推送。** 用户点取仍在源机的产物后，Broker 按账户、文件记录、任务和源目录找到项目宿主或运行宿主，先查询文件信息，再给宿主一份 upload 计划。宿主经 ops 长轮询取操作，直接把选定字节送到计划指明的存储，返回片号和 ETag，Broker 完成该记录。反方向，任务输入携带临时下载 URL，Broker 可投递 receive 到目标文件夹；宿主通过 ProjectHost 的下载实现写目标，已有原件可经真实路径、大小和时间核对后复用。只提供文件夹的设备也可服务 ops。D/api-files.js:158，D/folders.js:772–785、1732–1813、2233–2337，D/project-serve.js:90–98、256–257、385–421，D/project-receive.js:57–90、150–177、217–239，D/api-worker.js:153–199，D/service.js:1700–1707。

## 6. 核心 JSON 消息与字段

以下 JSON 为消息体示意，省略非必要字段。HTTP 状态码、SSE event/id/retry 与 JSON body 分层。任务详情可随平台、版本、权限和会话状态增加字段。

| 方向与条件 | 典型 JSON 或字段形状 | 字段语义与源码 |
|---|---|---|
| 桌面 → Broker，配对兑换 | `{"code":"<一次性码>","host":"demo","platform":"<平台>","previous_token":"<可选>"}` | 返回 `{"ok":true,"agent":"codex","worker_id":"demo","device_id":"<设备ID>","name":"demo","token":"<设备键>","reused":false}`。worker_id 标识工作进程，device_id 属于设备；持久设备凭据与一次性 code 分开。E/lib/worker/pairing.js:40–80，D/computers.js:820–869。 |
| Worker → Broker，claim | `{"agent":"codex","worker_id":"demo","info":"{}","wait_seconds":25,"running":["t_abcdef"]}` | 每次由 BrokerClient 添加前两个字段；info 是 JSON 编码的字符串，上限 32,000 字符；running 用于协调并行任务。无任务取 HTTP 204，无 JSON。D/broker-client.js:54–56，D/api-worker.js:113–151。 |
| Broker → Worker，有任务，字段节选 | `{"task":{"id":"t_abcdef","prompt":"示例"},"history":[],"session_id":null,"repos":[],"files":[{"id":"f_abcdef","name":"a.txt","size":4,"mime":"text/plain","url":"<限时链接>"}],"project":null}` | 完整对象另含 thread、git_host、条件凭据、guest、timeout_minutes、places 等。history 为上下文，session_id 为恢复标识，project 描述目录及承载设备。受信任的已配对 Worker 在受管仓库情形可收到 Git 凭据，附件链接另行限权。D/service.js:1638–1664、1685–1727。 |
| Worker → Broker，确认、进展和收尾 | `{"agent":"codex","worker_id":"demo","task_id":"t_abcdef","ack_only":true}` | 常规 heartbeat 可报 info、live、instance、steer_failed。draft 可报 text 或 from/add 增量；events 带数组并返回 saved。complete 带 task_id、status、文本 result/error 及可选 usage，对已结任务重报返回既有记录。D/api-worker.js:200–250、438，D/service.js:2574–2625。 |
| Broker → 页面，命名 SSE | hello 的 data 如 `{"version":"0.164.1","ui":"<资源标识>","resumed":false,"now":1000,"claude_status":null}`；ping 的 data 如 `{"now":11000}` | event 是 SSE 的外层文本字段，业务事件的 data 是其序列化对象；桌面通知消费 task、approval、thread。restart 带当前毫秒时间。D/api-live.js:35–47、79–94，D/ui-feed.js:35–59，E/preload.js:437–452。 |
| 宿主 ↔ Broker，目录操作 | `{"agent":"codex","worker_id":"demo","wait_seconds":25,"have":[],"version":"0.164.1","bg":[]}` | have 表示已掌握操作；答复含 ops、cancel，可含诊断 tell。结果另 POST，载荷加身份字段后为 `{"id":"<操作ID>","ok":true,"result":{}}` 或 ok=false 加 error、可选 code。以 id 关联和重报。D/api-worker.js:153–199，D/project-serve.js:256–257、330–421。 |
| Broker → 上传方，单片/多片计划 | `{"file_id":"f_abcdef","part_size":8388608,"upload":null,"parts":[{"n":1,"url":"<签名URL>"},{"n":2,"url":"<签名URL>"}],"thumb":null,"link_seconds":7200}` | 单 PUT 时 upload 为带 url 的对象且 parts 为 null。片号是 1 基。Worker 完成对象例 `{"id":"f_abcdef","parts":[{"n":1,"etag":"<ETag>"},{"n":2,"etag":"<ETag>"}],"sha":"<可选SHA256>"}`，包在 task_id 和 files 数组中，另加 Worker 身份。D/files.js:362–378、392–427，D/uploads.js:234–259。 |
| 本机 relay ↔ Broker，MCP | `{"jsonrpc":"2.0","id":"example","method":"ping","params":{}}` | JSON-RPC id 关联应用答复。relay-call 关联重接，run/approval secret 验证调用归属。等待以 SSE 注释保活，结果为 JSON-RPC result/content 或 error；该结构与浏览器事件流独立。D/run-relay.js:21–32、225–245、443–454，D/relay-calls.js:12–43，D/broker-ctx.js:144–172。 |

## 7. 部署模板、辅助客户端与跨层限制

**HTTP/2 有明确的部署模板证据。** binaries/worker/app/scripts/linux/install-server.sh:584–587 按 Nginx 版本生成 HTTP/2 TLS 监听指令。该文件 602–648 行配置 TLS 1.2/1.3，向回环 Broker 走 HTTP/1.1，关闭代理缓冲和请求缓冲，读写超时均为 3,600 秒。仅隧道 location 专门转发 Upgrade/Connection。一般路径的 client_max_body_size 为 16m，而 D/api-worker.js:194–199、288–296 的两类后端路由允许 32 或 34 MiB。**条件性影响**：若部署采用这份前置限制，超过 16 MiB 的单个请求可能在到达应用前被拒；大文件分片直传桶不经过同一请求路径。此处仅比对配置，未复现线上请求。

**项目自带的 MCP 服务。** D/project-mcp.js:367–442 中，宿主对项目配置的 URL 发 JSON-RPC POST，Accept 同时接受 JSON 和 SSE。接收并保存 Mcp-Session-Id，按请求 id 匹配响应，结束时可 DELETE 会话。SSE 分支先读取响应文本再解析各事件；与面向页面的持续推送行为不同。任务客户端调用位置见 D/worker-task.js:898、1158、1262、1384、1416、2375，用户输入文件定位见 D/their-files.js:22。

**其他独立的网络用途。** CLI 可查询 Broker 的 health/status（D/cli.js:260、452–456）；mac-host 的 reachOutside 进行 TCP 可达性检查，平台镜像获取另将已下载字节和总量映射为 done/total（D/mac-host.js:176–182、561、643，D/mac-image.js:110–123）。OSS 费用查询通过配置的服务端点请求（D/oss-cost.js:69）。语音配置检查依次对候选地区作握手，选首个 101，再传一秒静音验证并保存成功的 host 和密封的 key；这仅证明语音配置时有跨地区选择（D/voice.js:467–510）。随包部署工具另包含本机重启 HTTP 探针与 TCP/TLS 分时检查，见 binaries/worker/app/scripts/linux/restart-probe.mjs:3–8、38 及同目录 post-deploy-check.mjs:8–12、65–136。

## 8. 证据边界

- **可由源码确定**的是谁发起连接、默认入口、协议分支、权限检查、默认阈值、签名覆盖字段与存储选择条件。HTTP/2 字样也出现在 Chromium 错误分类；所审 Broker 入口采用 node:http。反代面向客户端可独立协商 HTTP 版本。
- **需要部署材料**才能判断当时线上反代、DNS/地址归属、实际 Broker 或 OSS 区域、加速/CORS 是否生效、运行时覆盖值，以及远端 /ui 当时使用的 JS。包内 Worker/app 目录列出的实物为 dist、scripts、package.json；package.json 的发布文件声明不能替代缺失的线上 UI 资源。
- **需要运行证据**才能判断实际传输、握手成功率、连接顺序、哪个版本被下载、哪台机器传了哪些文件。本报告未对个别用户或设备的通信作事实认定。随包服务端代码证明其实现能力，不能证明桌面启动了对公网监听的 Broker。
