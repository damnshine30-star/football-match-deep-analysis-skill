---
name: football-match-deep-analysis
description: 足球比赛赛前深度分析、盘口推演与赛后复盘（引擎：JetQiao/football-prediction-skill v0.6.1）。生成带事件时间快照、T-24h/T-6h/T-90m/收盘四窗口模型、方向与价值分离判定、严格参考/目标市场隔离、有来源赛前情报、Dixon-Coles 分层概率、多窗口模型验证、滚动回测与自包含离线 HTML 报告的可解释竞彩足球预测。Triggers on 足球分析, 赛前分析, 足球预测, 盘口分析, 比分预测, 让球分析, 大小球预测, 世界杯预测, 赛后复盘, 赛后分析, 竞彩足球, 胜平负概率, football analysis, match preview, match prediction, post-match review.
---

# 足球比赛深度分析（JetQiao 引擎版 · v0.6.1）

本技能自 v4.0 起不再使用纯提示词/人工推理的旧实现（已归档于 `legacy/`），改为直接调用
**[JetQiao/football-prediction-skill](https://github.com/JetQiao/football-prediction-skill)（MIT License，v0.6.1）**
的确定性程序完成赛单归一化、事件时间校验、Dixon-Coles 概率模型、价值策略、回测与 HTML 渲染。
Claude 只负责查找并抽取**有来源**的赛前事实，不再凭经验直接给出结论；所有概率与价值判断必须由该引擎输出。

第三方许可见 `THIRD_PARTY_LICENSE-jetqiao.txt`；旧版（纯提示词护栏 + 手写换算器）已整体移入 `legacy/` 目录，仅作参考，不再是本技能的主实现。

## 核心约束（继承自引擎，不得违反）

- 固定预测截点 `as_of`；只允许 `observed_at <= as_of < kickoff_at` 的数据进入模型。
- 预测必须归属 `t24h / t6h / t90m / closing` 四个模型时间窗口之一；只有同时点模型可复用市场融合与校准。
- 明确区分 `reference_market`（独立参考市场，如用户传入或 The Odds API）、`target_market`（竞彩官方 HAD/HHAD/SP）、`benchmark_market`（football-data 历史赔率）。
- 不得用目标竞彩价格生成概率后，再用同一价格证明存在价值（禁止循环论证）。
- 方向判断与价格价值必须分开输出：方向为 `strong / moderate / slight`（无有效概率时为 `unavailable`）；价值为 `candidate / watch / no_edge / unverified / unavailable`。
- 不执行下注，不承诺命中率或盈利，不使用"稳、必选、稳赚"等措辞；不面向未成年人；提示遵守当地法律。

## 命令入口

优先检查是否已安装本地命令：

```bash
football-predict doctor
```

未安装时使用仓库入口（无需预装，Node >= 18 即可）：

```bash
npx -y github:JetQiao/football-prediction-skill doctor
```

下文统一以 `football-predict` 表示当前可用入口。可选环境变量（SportteryAPI 地址/密钥、API-Football、The Odds API 等）见上游仓库 `.env.example`；未配置时自动使用官方接口本地降级。

## 选择工作流

- 分析某日竞彩：执行「每日流程」。
- 用户提供历史 CSV、询问训练或无法晋级：读取 [训练与晋级](references/training.md) 后执行数据体检、回测或训练。
- 用户询问小组排名或淘汰赛：读取 [赛事推演](references/tournament.md) 后运行 `tournament`。
- 单场不在竞彩赛单中：按 [数据契约](references/data-contracts.md) 构造输入 JSON，再运行 `daily --input`。

## 每日流程

1. 确定竞彩销售日期和预测截点。未指定时使用用户本地当前时间；历史日期必须使用明确赛前截点或让 CLI 选择最早开赛前 90 分钟。
2. 获取赛单并写入不可变快照：

   ```bash
   football-predict sync \
     --date YYYY-MM-DD \
     --as-of "YYYY-MM-DDTHH:MM:SS+08:00" \
     --out /tmp/football-predict-YYYY-MM-DD
   ```

3. 核对源场次数与解析场次数。HAD 未开售、仅 HHAD 在售或玩法暂未开放的比赛也必须保留。
4. 读取 `intel_queue_*.json`。只对 A 级场做深度联网检索，并按 [情报流程](references/intelligence.md) 写入结构化 `facts[]`。不得使用截点后或开赛后的信息。
5. 校验情报：

   ```bash
   football-predict validate-intel /tmp/football-predict-YYYY-MM-DD/intel.json
   ```

6. 使用相同 `as_of` 生成报告：

   ```bash
   football-predict daily \
     --date YYYY-MM-DD \
     --as-of "YYYY-MM-DDTHH:MM:SS+08:00" \
     --input /tmp/football-predict-YYYY-MM-DD/matches_YYYY-MM-DD.json \
     --intel /tmp/football-predict-YYYY-MM-DD/intel.json
   ```

7. 回复只提供 HTML 绝对路径、场次数、明确/中等/轻微方向数量、价值候选数量、方向不可用数量和关键降级警告。概率不是承诺。

## 市场与特征

使用 `--features features.json` 注入赛前 Elo/xG，使用 `--market market.json` 注入独立参考市场。读取 [数据源与降级](references/sources.md) 确认来源和角色。

- 官方竞彩 HAD/HHAD/SP 默认是 `target_market`。
- 用户传入或 The Odds API 的独立市场默认是 `reference_market`。
- football-data 历史赔率默认是 `benchmark_market`。
- 只有竞彩自身多玩法时，可以展示"目标市场共识"方向，但价值必须标记为 `unverified`，并禁止独立价值候选。

## 回测与模型

先体检数据：

```bash
football-predict inspect-data season-1.csv season-2.csv season-3.csv
```

生产概率回放：

```bash
football-predict backtest season-1.csv season-2.csv season-3.csv \
  --pipeline production --no-open
```

独立价值策略回放：

```bash
football-predict backtest history.csv --pipeline independent-value --no-open
```

训练 challenger：

```bash
football-predict train season-1.csv season-2.csv season-3.csv \
  --competition 英超 \
  --alias "Premier League" \
  --no-open
```

训练产物包含模型、`dataset_profile.json` 和 `training_report.html`。优先把 HTML 绝对路径交付给用户，不要只复述一行指标。

查看模型注册表：

```bash
football-predict models
```

只有多窗口样本外样本量、市场覆盖、Brier、Log-loss、RPS、ECE 和稳定性门槛全部通过的模型才能使用 `--promote` 晋级。未通过时保留为 challenger，不得因为单段 ROI 漂亮而强行作为生产结论。football-data 历史赔率只能验证 `closing`；非收盘时点缺少同截点基线时不得晋级。

每日预测赛后可结算：

```bash
football-predict evaluate-daily prediction_YYYY-MM-DD.json results.json
```

## 输出规则

- 保留 `prediction_*.json`、`report_*.html`、`manifest_*.json` 和快照 ID。
- HTML 必须单文件、离线可用且不发网络请求。
- 报告保留 `as_of`、来源、模型版本、训练截止、校准状态、数据缺失、方向依据和价值状态原因。
- 不在回复中粘贴完整赛单表；HTML 是主要交付物。

## 赛事状态与去重（沿用旧版的联网核实纪律）

在调用 `sync`/`daily` 之前，仍需人工核实比赛未被腰斩/改期，并核对「球队级别（成年/U23/女足/预备队）+ 赛事全称 + 主办地 + 当地日期」四元组，避免同名异赛数据污染 `as_of` 快照。已结束的比赛（出现 FT/完整 box score）应转为赛后复盘：调用 `evaluate-daily` 对比 `prediction_*.json` 与实际 `results.json`，而不是重新走 `daily` 生成赛前式预测。

## 更新

```bash
football-predict update --check
football-predict update
```

更新后另起一个新的 Claude Code 任务加载新版 Skill，无需先卸载或手工重装。

## 参考文件

- `references/data-contracts.md` — 非竞彩赛单/自定义输入的 JSON 数据契约。
- `references/intelligence.md` — 赛前情报检索与 `facts[]` 结构化流程。
- `references/sources.md` — 数据源角色与降级规则。
- `references/tournament.md` — 小组赛/淘汰赛推演（`tournament` 命令）。
- `references/training.md` — 历史 CSV 训练、回测与模型晋级。
- `legacy/` — v3.2 纯提示词实现（护栏、`playbook.md`、`template.md`、`tools/handicap.py`）存档，仅供参考，不再维护。
- `THIRD_PARTY_LICENSE-jetqiao.txt` — 引擎上游 MIT 许可证全文。
- `README.md` / `README.original.md` / `LICENSE` — 本仓库历史与原始来源（github.com/timepatience/-Football-Match-Deep-Analysis-Skillv2）。
