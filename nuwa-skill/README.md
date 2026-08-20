# 🐍 女娲造人（huashu-nuwa）

> 输入人名 / 主题 / 甚至只是模糊需求，自动深度调研 → 思维框架提炼 → 生成可运行的人物 Skill。

来源：[alchaincyf/nuwa-skill](https://github.com/alchaincyf/nuwa-skill)（MIT License，作者 Huashu 花叔）。
本目录仅收录**运行所需的核心文件**（`SKILL.md` / `scripts/` / `references/` / `examples/`），略去了原仓库中的推广图片、多语言 README 等非功能性资源；许可证与出处见本目录 `LICENSE`。

## 📁 文件结构
| 文件/目录 | 作用 |
|---|---|
| `SKILL.md` | 路由层：入口分流、调研流程、提炼方法论、输出模板生成 |
| `scripts/` | 字幕下载 / 清洗、调研摘要合并、质量自检脚本 |
| `references/` | 提炼方法论、蒸馏保真度评分卡、目标 Skill 模板 |
| `examples/` | 已蒸馏的人物 Skill 示例（芒格、费曼、纳瓦尔等） |
| `LICENSE` | MIT License（沿用原项目） |

## 🚀 安装
将本目录复制到 Claude Code 用户级技能目录：
- **Windows**: `C:\Users\<you>\.claude\skills\nuwa-skill\`
- **macOS/Linux**: `~/.claude/skills/nuwa-skill/`

重启 Claude Code 或执行 `/skills` 确认加载。

## 💬 使用
触发词：`造skill` / `蒸馏XX` / `女娲` / `造人` / `XX的思维方式` / `做个XX视角` / `更新XX的skill`，或模糊需求如「我想提升决策质量」「有没有一种思维方式能帮我看透商业本质」。

```
蒸馏芒格
做一个费曼视角的skill
```
