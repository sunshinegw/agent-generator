# agent-generator

自动创建 OpenClaw 多 Agent 架构配置的技能。

## 功能

- 通过对话式问答快速创建新的 Agent
- 自动生成 Workspace 文件结构（SOUL.md、AGENTS.md、IDENTITY.md 等）
- 生成 openclaw.json 配置片段
- 提供 Telegram Bot 绑定指引

## 文件结构

```
agent-generator/
├── SKILL.md                                    # 技能说明
├── .gitignore                                  # Git 忽略文件
├── README.md                                   # 本文件
└── references/
    ├── openclaw-multi-agent-config.md         # 配置参考文档
    └── workspace-templates/                   # Workspace 模板
        ├── SOUL.md.tpl                        # 人设模板
        ├── AGENTS.md.tpl                      # 能力定义模板
        ├── USER.md.tpl                        # 用户信息模板
        └── IDENTITY.md.tpl                    # 对外身份模板
```

## 使用方式

当用户需要创建新的 Agent 时，按照 SKILL.md 中的流程执行：

1. 收集参数（agentId、name、description 等）
2. 生成 Workspace 文件
3. 更新 openclaw.json
4. 验证配置

## 配置参数

| 参数 | 必填 | 说明 |
|------|------|------|
| agentId | ✅ | 唯一标识（英文字母/数字/连字符） |
| name | ✅ | 显示名称 |
| description | ✅ | Agent 职责描述 |
| model | ❌ | 模型选择 |
| tools | ❌ | 工具权限 |
| telegram | ❌ | 是否绑定 Telegram |

## Telegram Bot 配置

如需绑定 Telegram：
1. 到 @BotFather 创建 Bot
2. 获取 Bot Token
3. 设置 dmPolicy（推荐：pairing → allowlist）
4. 关闭 Bot Privacy

详细步骤见 SKILL.md。

## 开源协议

MIT License
