---
name: agent-generator
description: 自动创建 OpenClaw 多 Agent 架构配置。当用户需要创建新的 Agent、配置 Telegram Bot 绑定、设置 Workspace 文件结构时使用此技能。适用场景：(1) 创建新的 Agent（marketing/dev/support 等）(2) 配置多 Bot Telegram 分工 (3) 生成标准化 Workspace 模板
---

# Agent Generator

快速创建 OpenClaw 多 Agent 架构，包含 Workspace 配置、Telegram Bot 绑定、openclaw.json 更新。

## 快速开始

### 模式 A：对话式创建

通过问答收集参数：

1. **agentId** - 唯一标识（英文字母/数字/连字符）
2. **name** - 显示名称
3. **description** - 职责描述
4. **model** - 模型选择（可选，有默认）
5. **tools** - 工具权限（可选，有默认）
6. **telegram** - 是否绑定 Telegram（可选）

### 模式 B：直接执行

```bash
# 创建持久型 Agent
openclaw agents add <agentId>

# 然后手动编辑 openclaw.json 添加配置
```

## 工作流程

### Step 1: 收集参数

问用户以下问题（逐步问，不要一次问完）：

1. **agentId**（必填）
   - 格式：英文字母、数字、连字符
   - 示例：`marketing`, `developer`, `support`, `researcher`

2. **name**（必填）
   - 显示名称
   - 示例："营销 Agent"、"开发 Agent"

3. **description**（必填）
   - Agent 的职责和专业领域
   - 示例："专精 Meta Ads、Google Ads、内容营销策略"

4. **model**（可选）
   - 默认：`openrouter/anthropic/claude-sonnet-4-5`
   - 客服可用：`openrouter/anthropic/claude-haiku-4-5`
   - 研究可用：`openrouter/anthropic/claude-opus-4-6`

5. **tools**（可选）
   - 根据角色推荐：
     - 客服：`allow: [read, memory_search]`
     - 营销：`allow: [read, web_search, write]`
     - 开发：`allow: [read, write, exec, web_search]`
     - 研究：`allow: [read, web_search, memory_search, write]`

6. **telegram**（可选）
   - 需要 Bot Token
   - dmPolicy 建议：`pairing`（配对后改为 `allowlist`）

### Step 2: 生成 Workspace

在 `~/.openclaw/workspace-{agentId}/` 创建以下文件：

```
SOUL.md       - 根据 description 生成人设
AGENTS.md     - 根据 tools 配置生成能力
USER.md       - 用户信息模板
IDENTITY.md   - 对外身份
MEMORY.md     - 空模板
HEARTBEAT.md  - 空模板
```

使用 `references/workspace-templates/` 中的模板，替换变量：

| 变量 | 来源 |
|------|------|
| `{name}` | 用户输入 |
| `{description}` | 用户输入 |
| `{language}` | 默认 "简体中文" |
| `{expertise_areas}` | 从 description 提取 |
| `{creature_description}` | 根据角色生成 |

### Step 3: 更新 openclaw.json

在 `agents.list` 中添加：

```json
{
  "id": "{agentId}",
  "name": "{name}",
  "workspace": "~/.openclaw/workspace-{agentId}",
  "model": { ... },
  "tools": { ... }
}
```

如有 Telegram，在 `channels.telegram.accounts` 和 `bindings` 中添加配置。

### Step 4: 验证

```bash
openclaw agents list
openclaw gateway restart
openclaw agents list --bindings
```

## Telegram Bot 配置

如需绑定 Telegram：

1. 让用户到 @BotFather 创建 Bot：
   - `/newbot` → 输入名称 → 取得 Token

2. 推荐做法：一个 Bot 对应一个 Agent

3. dmPolicy：
   - 初始：`pairing`
   - 配对后改为 `allowlist`，加入用户 Telegram ID

4. 提醒用户关闭 Bot Privacy：
   - @BotFather → /mybots → Bot Settings → Group Privacy → OFF

## 配置模板

完整 openclaw.json 示例见 [openclaw-multi-agent-config.md](openclaw-multi-agent-config.md)。

## 资源

### references/

- `workspace-templates/` - Workspace 文件模板
  - `SOUL.md.tpl`
  - `AGENTS.md.tpl`
  - `USER.md.tpl`
  - `IDENTITY.md.tpl`
- `openclaw-multi-agent-config.md` - 配置参考文档

## 限制

- 此技能不处理 Sub-Agent（子代理）创建
- 不支持本地模型配置（假设使用 OpenRouter）
- 不处理多 Gateway 进程场景
