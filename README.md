# AgentBridge (`协作台.app` v0.16.2 arm64) 静态逆向架构分析与极简复刻蓝图

本仓库收录对 `AgentBridge-0.16.2-arm64.dmg`（`协作台.app`）执行的**纯静态逆向架构分析报告**与**去商业化极简自研复刻方案**。

> **说明**：仓库仅包含分析报告、子模块审计底稿与静态资产清单，不包含原始 `.dmg` 安装包、解包后的第三方程序源码及二进制文件。

## 文档导航

- **[完整逆向架构报告 (`architecture_report.md`)](./agentbridge_re/architecture_report.md)**
  - 三端逻辑拓扑图与完整执行时序图（Mermaid）
  - 本地 Electron 壳子 / 本地 Node 侧车 / 中转 Broker / 海外计算节点职责边界
  - 网络协议、智能选路、鉴权体系、大文件分片直传与拥塞调速
  - 本地执行器、工作区隔离与 Computer Use（Windows 专属实现 vs macOS 平台现状）
  - 58 个 IPC Channel、53 项固定 MCP 工具、源码摘录与通信 JSON Schema
- **[极简自研复刻蓝图 (`replication_blueprint.md`)](./agentbridge_re/replication_blueprint.md)**
  - 剔除商业化与多租户包袱后的最小可行架构（海外实体机 + 中转 VPS + 本地客户端）
  - 6 个核心 HTTP/MCP 端点、12 项核心工具集与补齐 macOS 原生 Computer Use 的设计
  - 分阶段 2 周 MVP 落地路线图与安全加固基线
- **专项静态审计底稿与清单**
  - [资产清单 (`manifest.txt`)](./agentbridge_re/manifest.txt)
  - [子报告 A：网络通信与中转协议审计 (`audit_A.md`)](./agentbridge_re/audit_A.md)
  - [子报告 B：本地执行器与 Computer Use 审计 (`audit_B.md`)](./agentbridge_re/audit_B.md)
  - [子报告 C：前端热更新与远端 Claude 桥接审计 (`audit_C.md`)](./agentbridge_re/audit_C.md)
