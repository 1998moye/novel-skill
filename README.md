# novel-skill

Claude Code 小说创作技能套件，覆盖从构思到修改的完整创作流程。

## 包含技能

| 技能 | 功能 |
|------|------|
| `novel-inquiry` | 需求挖掘与协同构思 |
| `novel-worldbuilding` | 世界观设计（力量体系、社会结构、历史地理） |
| `novel-character` | 人物设计（动机、缺陷、弧光、关系网） |
| `novel-outline` | 卷级/章级大纲设计 |
| `novel-opening` | 开篇钩子设计 |
| `novel-write` | 正文写作（总指挥，协调场景/对话/情感/节奏） |
| `novel-scene` | 场景分析 |
| `novel-dialogue` | 对话设计 |
| `novel-emotion` | 情感描写 |
| `novel-pacing` | 节奏控制 |
| `novel-cliche` | 俗套检测与反套路 |
| `novel-continuity` | 连贯性检查 |
| `novel-revision` | 修改执行 |
| `novel-auto-load` | 上下文自动加载 |

## 安装

### Claude Code

将 `skills/` 目录下的所有子目录复制到 Claude Code 的技能目录：

**项目级（推荐）：**
```bash
# 在项目根目录执行
cp -r skills/* .claude/skills/
```

**用户级（全局可用）：**
```bash
# Windows
xcopy /E /I skills %USERPROFILE%\.claude\skills\

# macOS/Linux
cp -r skills/* ~/.claude/skills/
```

### Claude Code Desktop

同上。Desktop 版与 CLI 版共用 `~/.claude/skills/` 目录。

### 其他工具

本技能套件基于 Claude Code 的 Skill 格式设计，其他 AI 编程工具（Cursor、GitHub Copilot 等）可能不支持直接加载。如需适配，请将各 SKILL.md 文件中的指令手动整理为对应工具的提示词（prompt）使用。

## 使用

安装后，在 Claude Code 中直接输入技能名称即可触发：

```
/novel-inquiry    # 开始构思
/novel-write      # 写正文
/novel-continuity # 检查连贯性
```

完整使用说明见 `skills/` 各目录下的 `SKILL.md` 文件。

## 创作流程

```
inquiry/worldbuilding -> character -> outline -> opening -> write -> continuity/revision
```

## License

MIT
