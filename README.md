# Feishu Bot Builder

一个用于快速构建 **飞书（Feishu China）/ Lark（Global）** 机器人的 AI Agent Skill，by **卡尔AI工坊**。

针对不同业务需求先做最小架构路由（自定义 Webhook / 出站 OpenAPI / 会话型机器人），避免为单向通知强塞 Web 框架或事件订阅栈；内置 2026 年官方 SDK 规范、最小权限清单、幂等断点恢复、图片与 `.xlsx` 文件交付及安全上线验收门禁。

![carl](carl.png)

## 适用场景与默认选型

| 需求形态 | 接入方式 | 默认实现 |
| :--- | :--- | :--- |
| 单群单向文本 / 富文本 / 卡片通知（不传 `.xlsx` 等通用文件） | **自定义 Webhook（v2）** | HTTPS POST + URL 严格白名单校验 + HMAC-SHA256 签名 |
| 定时/触发式应用出站消息、图片（`im/v1/images`）或文件（`.xlsx`） | **出站 OpenAPI** | 企业自建应用 + `lark-oapi`（`lark_oapi.Client`，无需 Flask / 回调 / 事件订阅） |
| 接收消息/私聊/群聊命令、流式卡片回复（Card JSON 2.0）或卡片交互 | **会话型机器人** | `lark-channel-sdk`（`from lark_channel import FeishuChannel`）+ WebSocket 长连接或现有 HTTP 框架 |

## 目录结构

```text
feishu-bot-builder/
├── SKILL.md                           # 路由入口、硬边界与标准工作流
└── references/
    ├── platform-and-sdk.md            # 官方 SDK 选型（lark-oapi / lark-channel-sdk）、中国区与国际区域名、Webhook v2 校验与多 Bot 拓扑
    ├── auth-and-permissions.md        # 出站与私聊最小权限矩阵、open_id vs union_id 跨应用边界、外部单聊与凭据脱敏
    ├── outbound-files.md              # 文件（im/v1/files）与图片（im/v1/images）上传发送、多群独立幂等与独立告警通道
    ├── events-and-cards.md            # 长连接/Webhook 传输、SecurityConfig 严格模式、SQLite 收件箱隔离与 Card JSON 2.0
    └── verification.md                # 离线单测、doctor/dry-run 运维命令、--expected-chat-name 灰度门禁与验收分级
```

## 快速开始

### 方式一：Antigravity / Codex / Claude Code / GitHub Copilot（通用 `SKILL.md`）

将 `feishu-bot-builder/` 目录复制到你所用 Agent 的全局技能目录：

```bash
# Antigravity
cp -r feishu-bot-builder/ ~/.agents/skills/feishu-bot-builder/

# Codex CLI
cp -r feishu-bot-builder/ ~/.codex/skills/feishu-bot-builder/

# Claude Code
cp -r feishu-bot-builder/ ~/.claude/skills/feishu-bot-builder/

# GitHub Copilot
cp -r feishu-bot-builder/ ~/.copilot/skills/feishu-bot-builder/
```

然后在对话中直接描述目标即可，例如：

```text
帮我做一个飞书出站机器人，每天早上 9 点把汇总摘要和 Excel 报表发到指定飞书群，支持 dry-run 和幂等重试。
```

```text
帮我做一个基于长连接的飞书私聊 AI 助手，支持接收 PDF/XLSX 附件并用 Card JSON 2.0 回复。
```

### 方式二：其他支持 Custom Instructions 的编辑器

将 `feishu-bot-builder/SKILL.md` 及按需参考文档加入项目的规则/提示词目录（适用于 Cursor、Windsurf 等）。

## 技术基线（核验日期：2026-12-31）

| 组件 | 选型与说明 |
| :--- | :--- |
| **语言** | Python 3.8+（推荐跟随项目现有版本，如 Python 3.12） |
| **直连 OpenAPI / 长连接** | `lark-oapi`（PyPI 最新核验 `1.12.0`；兼容既有 `1.7.3+` 锁定版本） |
| **会话 / 事件 / 卡片抽象** | `lark-channel-sdk`（PyPI 最新核验 `1.4.0`；支持 `compat` / `audit` / `strict` 安全模式） |
| **多区域支持** | 显式区分飞书中国区（`https://open.feishu.cn/`）与国际 Lark（`https://open.larksuite.com/`） |
| **配置与安全** | 环境变量 / Secret Manager，`.env.example` 仅留占位符，禁止输出凭据与原始私密载荷 |

## 许可证

[Apache-2.0](LICENSE)
