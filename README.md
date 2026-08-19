# ⚽ Football Match Deep Analysis Skill (v4.0 · JetQiao 引擎版)

> 足球比赛赛前深度分析与盘口推演 —— 一个用于 **Claude Code** 的结构化分析技能。
> Structured pre-match football analysis & betting-market read skill for Claude Code.

自 v4.0 起，本技能不再依赖纯提示词/人工推理，而是直接接入
**[JetQiao/football-prediction-skill](https://github.com/JetQiao/football-prediction-skill)（MIT License，当前锁定 v0.6.1）**
的确定性程序：赛单归一化、事件时间校验、Dixon-Coles 分层概率模型、方向/价值分离判定、回测与自包含离线 HTML 报告全部由该引擎完成。Claude 只负责检索并抽取有来源的赛前情报、调度 CLI、解读结果。

v3.2 及更早的纯提示词实现（6 条护栏 + 4 道验证门 + 手写盘口计算器）已整体归档到 [`legacy/`](legacy/)，仅供参考，不再是当前主实现。

## ✨ 核心特性（引擎能力）
- **事件时间纪律**：固定预测截点 `as_of`，强制 `observed_at <= as_of < kickoff_at`，按 `t24h / t6h / t90m / closing` 四个模型窗口分别建模、校准。
- **市场隔离**：严格区分 `target_market`（竞彩官方 HAD/HHAD/SP）、`reference_market`（独立市场）、`benchmark_market`（历史赔率），禁止用目标价格既生成概率又证明价值（防循环论证）。
- **方向与价值分离输出**：方向 `strong / moderate / slight / unavailable`；价值 `candidate / watch / no_edge / unverified / unavailable`。
- **回测与模型晋级**：`inspect-data` / `backtest` / `train` / `models --promote`，Brier、Log-loss、RPS、ECE 与稳定性门槛全部通过才能晋级生产模型。
- **自包含离线 HTML 报告**：单文件、离线可用、不发网络请求，保留 `as_of`、来源、模型版本、校准状态。
- **合规边界**：仅做分析；不执行下注、不承诺命中率或盈利；不含下注金额/资金管理建议；不面向未成年人。

## 📁 文件结构
| 路径 | 作用 |
|---|---|
| `SKILL.md` | 路由层：核心约束、命令入口、每日流程、回测与模型晋级 |
| `references/` | 引擎参考文档：数据契约、情报流程、数据源、赛事推演、训练与晋级（来自上游 v0.6.1） |
| `legacy/` | v3.2 纯提示词实现存档：`playbook.md`、`template.md`、`tally.md`、`tools/handicap.py`（不再维护） |
| `THIRD_PARTY_LICENSE-jetqiao.txt` | 引擎上游 `JetQiao/football-prediction-skill` 的 MIT 许可证全文 |
| `LICENSE` | 本仓库自身 Apache License 2.0（沿用原始模板项目） |
| `README.original.md` | 原作者（timepatience）README 存档（署名/出处） |

## 🚀 安装

1. 将本目录复制到 Claude Code 用户级技能目录：
   - **Windows**: `C:\Users\<you>\.claude\skills\football-match-deep-analysis\`
   - **macOS/Linux**: `~/.claude/skills/football-match-deep-analysis/`
2. 确保本机有 **Node.js >= 18**（引擎 CLI 依赖）。首次使用无需预装，Claude 会通过 `npx -y github:JetQiao/football-prediction-skill` 按需拉取；也可自行 `npm i -g github:JetQiao/football-prediction-skill` 安装 `football-predict` 命令加速后续调用。
3. 可选：按上游仓库 `.env.example` 配置 SportteryAPI / API-Football / The Odds API 等密钥以增强数据源；未配置时自动本地降级为官方接口。
4. 重启 Claude Code 或执行 `/skills` 确认加载。

## 💬 使用
直接说明需求即可触发，例如：
> 分析今天的竞彩赛单
> 回测英超近三个赛季的历史数据
> 德国 vs 科特迪瓦这场怎么看

触发词：`足球分析` / `赛前分析` / `盘口分析` / `比分预测` / `赛后复盘` / `竞彩足球` / `football analysis` 等。

具体命令入口、每日流程、回测/训练流程详见 `SKILL.md` 与 `references/`。

## 📝 版本沿革
- **v3.2 及更早**：基于 [timepatience/-Football-Match-Deep-Analysis-Skillv2](https://github.com/timepatience/-Football-Match-Deep-Analysis-Skillv2)（Apache-2.0）的修改增强衍生版，纯提示词实现（6 条护栏 + 4 道验证门 + `tools/handicap.py` 手写盘口计算器）。已归档至 `legacy/`。
- **v4.0**：切换主实现为 [JetQiao/football-prediction-skill](https://github.com/JetQiao/football-prediction-skill) v0.6.1（MIT License）—— 由确定性程序（Dixon-Coles 概率模型、事件时间快照、回测/训练/模型晋级）驱动，Claude 角色收窄为情报检索与 CLI 调度。

## 📜 许可
本仓库自身内容基于 **Apache License 2.0**（沿用原始模板项目，见 `LICENSE` 与 `README.original.md`）。
`SKILL.md` 中描述的引擎工作流与 `references/` 目录内容衍生自 `JetQiao/football-prediction-skill`（MIT License），完整许可证见 `THIRD_PARTY_LICENSE-jetqiao.txt`；该引擎另集成 SportteryAPI、Material Design Icons、flag-icons 等第三方组件，详见上游仓库 `NOTICE`。

## ⚠️ 免责声明
本技能生成内容仅用于足球赛事研究与数据讨论，**不构成投注建议**，不含下注金额/资金管理建议，不面向未成年人，请遵守当地法律。预测含不确定性，盘口以实时为准。理性对待，量力而行。
