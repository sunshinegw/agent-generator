# OpenClaw 多 Agent 配置参考

## agents.list 结构

```json
{
  "agents": {
    "defaults": {
      "model": {
        "primary": "minimax-portal/MiniMax-M2.5",
        "fallbacks": ["minimax-portal/MiniMax-M2.5-Lightning"]
      },
      "maxConcurrent": 10,
      "models": {
        "minimax-portal/MiniMax-M2.5": {
          "alias": "minimax-m2.5"
        },
        "minimax-portal/MiniMax-M2.5-highspeed": {
          "alias": "minimax-m2.5-highspeed"
        },
        "minimax-portal/MiniMax-M2.5-Lightning": {
          "alias": "minimax-m2.5-lightning"
        }
      }
    },
    "list": [
      {
        "id": "main",
        "default": true,
        "name": "总管",
        "workspace": "~/.openclaw/workspace"
      },
      {
        "id": "agent-id",
        "default": false,
        "name": "显示名称",
        "workspace": "~/.openclaw/workspace-agentid",
        "model": {
          "primary": "minimax-portal/MiniMax-M2.5"
        },
        "tools": {
          "allow": ["read", "write", "memory_search", "memory_get", "web_search", "cron"]
        }
      }
    ]
  }
}
```

### 配置说明

| 字段 | 必填 | 说明 |
|------|------|------|
| `defaults.model.primary` | ✅ | 默认模型 |
| `defaults.model.fallbacks` | ❌ | 备用模型 |
| `defaults.maxConcurrent` | ❌ | 默认 4，建议 10+ |
| `defaults.models` | ❌ | 模型别名配置 |
| `list[].id` | ✅ | 唯一标识 |
| `list[].default` | ❌ | 只有一个可为 true |
| `list[].name` | ✅ | 显示名称 |
| `list[].workspace` | ✅ | 工作目录 |
| `list[].model` | ❌ | 覆盖默认模型 |
| `list[].tools` | ❌ | 工具权限 |

### maxConcurrent 说明

- `main lane` 默认只处理 4 个同时连接
- 建议设为 10 或更高：
  ```json
  "defaults": {
    "maxConcurrent": 10,
    "subagents": {
      "maxConcurrent": 20
    }
  }
  ```

## channels.telegram 结构

### 完整配置（推荐）

```json
{
  "channels": {
    "telegram": {
      "enabled": true,
      "accounts": {
        "bot_id": {
          "dmPolicy": "allowlist",
          "botToken": "YOUR_BOT_TOKEN",
          "allowFrom": ["YOUR_TELEGRAM_ID"],
          "streaming": "partial"
        },
        "default": {
          "dmPolicy": "allowlist",
          "botToken": "ANOTHER_BOT_TOKEN",
          "allowFrom": ["YOUR_TELEGRAM_ID"],
          "streaming": "partial"
        }
      }
    }
  }
}
```

### 字段说明

| 字段 | 值 | 含义 |
|------|-----|------|
| `dmPolicy` | `pairing` | 首次需配对，会给配对码 |
| `dmPolicy` | `allowlist` | 只有白名单用户可以发消息 |
| `dmPolicy` | `open` | 所有人都可以发消息 |
| `allowFrom` | `["telegram_id"]` | 白名单用户的 Telegram ID |
| `streaming` | `partial` | 支持部分流式回复 |
| `streaming` | `off` | 关闭流式 |

### dmPolicy 推荐流程

1. **初始**：设为 `pairing`，让用户配对
2. **配对后**：改为 `allowlist`，加入用户 Telegram ID
3. **测试**：确认无误后保持 `allowlist`

## bindings 结构

```json
{
  "bindings": [
    {
      "agentId": "main",
      "match": { "channel": "telegram", "accountId": "main_bot" }
    },
    {
      "agentId": "agent-id",
      "match": { "channel": "telegram", "accountId": "bot_id" }
    }
  ]
}
```

### 说明

| 字段 | 必填 | 说明 |
|------|------|------|
| `agentId` | ✅ | 对应 agents.list 中的 id |
| `match.channel` | ✅ | 频道类型（telegram/discord/slack 等） |
| `match.accountId` | ✅ | 对应 channels.telegram.accounts 中的 key |

### 示例

```json
{
  "bindings": [
    {
      "agentId": "main",
      "match": { "channel": "telegram", "accountId": "default" }
    },
    {
      "agentId": "secretary",
      "match": { "channel": "telegram", "accountId": "secretary_bot" }
    }
  ]
}
```

### 绑定优先级

| 优先级 | 匹配条件 |
|--------|----------|
| 1（最高） | peer（精确 DM/群组 ID） |
| 2 | parentPeer（Thread 继承） |
| 3 | guildId + roles |
| 4 | guildId |
| 5 | accountId（精确匹配） |
| 6 | accountId: "*" |
| 7（最低） | fallback |

## 常用模型推荐

### OpenRouter 模型

| 用途 | 模型 | 特点 |
|------|------|------|
| 日常对话/客服 | claude-haiku-4-5 | 便宜快速 |
| 营销/开发 | claude-sonnet-4-5 | 品质与成本平衡 |
| 深度研究/分析 | claude-opus-4-6 | 最强推理 |
| 低成本批量 | google/gemini-2.0-flash-exp | 极低成本 |

### 模型选择策略

```json
// 客服 Agent - 用 Haiku
{
  "model": {
    "primary": "openrouter/anthropic/claude-haiku-4-5"
  }
}

// 营销/开发 Agent - 用 Sonnet
{
  "model": {
    "primary": "openrouter/anthropic/claude-sonnet-4-5"
  }
}

// 研究 Agent - 用 Opus
{
  "model": {
    "primary": "openrouter/anthropic/claude-opus-4-6"
  }
}
```

> **成本优化**：日常简单任务用 Haiku，复杂任务用 Sonnet，重要决策才用 Opus。

## 工具权限推荐

| Agent 类型 | allow | deny |
|------------|-------|------|
| 客服 | read, memory_search | exec, write, browser |
| 营销 | read, web_search, write | browser |
| 开发 | read, write, exec, web_search | - |
| 研究 | read, web_search, memory_search, write | exec |
| 秘书/助理 | read, write, memory_search, memory_get, web_search, cron | exec |

### 常用工具清单

- **读取类**：`read`, `memory_search`, `memory_get`
- **写入类**：`write`
- **执行类**：`exec`（谨慎授权）
- **网络类**：`web_search`
- **调度类**：`cron`
- **通讯类**：`sessions_send`, `message`

> **安全原则**：最小权限，只给任务必需的工具。

## 完整配置示例

```json
{
  "agents": {
    "defaults": {
      "model": {
        "primary": "minimax-portal/MiniMax-M2.5",
        "fallbacks": ["minimax-portal/MiniMax-M2.5-Lightning"]
      },
      "maxConcurrent": 10,
      "models": {
        "minimax-portal/MiniMax-M2.5": {
          "alias": "minimax-m2.5"
        },
        "minimax-portal/MiniMax-M2.5-highspeed": {
          "alias": "minimax-m2.5-highspeed"
        },
        "minimax-portal/MiniMax-M2.5-Lightning": {
          "alias": "minimax-m2.5-lightning"
        }
      }
    },
    "list": [
      {
        "id": "main",
        "default": true,
        "name": "总管",
        "workspace": "~/.openclaw/workspace"
      },
      {
        "id": "secretary",
        "name": "知微",
        "workspace": "~/.openclaw/workspace-secretary",
        "model": {
          "primary": "minimax-portal/MiniMax-M2.5"
        },
        "tools": {
          "allow": ["read", "write", "memory_search", "memory_get", "web_search", "cron"]
        }
      }
    ]
  },
  "tools": {
    "profile": "full"
  },
  "bindings": [
    {
      "agentId": "main",
      "match": { "channel": "telegram", "accountId": "default" }
    },
    {
      "agentId": "secretary",
      "match": { "channel": "telegram", "accountId": "secretary_bot" }
    }
  ],
  "channels": {
    "telegram": {
      "enabled": true,
      "accounts": {
        "default": {
          "dmPolicy": "allowlist",
          "botToken": "BOT_TOKEN_MAIN",
          "allowFrom": ["YOUR_TELEGRAM_ID"],
          "streaming": "partial"
        },
        "secretary_bot": {
          "dmPolicy": "allowlist",
          "botToken": "BOT_TOKEN_SECRETARY",
          "allowFrom": ["YOUR_TELEGRAM_ID"],
          "streaming": "partial"
        }
      }
    }
  }
}
```
