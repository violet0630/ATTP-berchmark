# ATTP Benchmark 数据集仓库

> ATTP 协议基准实验的**数据与产物仓库**：63 个标注场景库 + 5 个大模型的意图审计结果 + 协议溯源能力对比产物 + 论文表格。
> 配套代码与方法论在主仓库 [`ATTP/test/benchmark`](https://github.com/violet0630/ATTP) 下，本仓库是其**发布快照**（published artifact）。

---

## 1. 这是什么

本仓库存放 ATTP 协议两组基准实验的全部数据，**只含数据，不含代码**：

| 实验 | 数据形式 | 在本仓库的位置 |
|------|----------|----------------|
| **A. 意图审计**（Cross-Lock 子系统能力评测） | 5 个模型各自在 63 场景上的 LLM 判定结果库 + 聚合指标 | `benchmark/scenarios/`、`benchmark/results/{provider}/`、`benchmark/results/final_metrics.json` |
| **B. 协议对比**（ATTP vs ANP/ACP/A2A 溯源能力） | 四协议在 179 个会话上的逐条取证审计 + 协议层七步流水线 + 审计开销 | `benchmark/results/protocol_comparison_report.json` 等 3 个聚合 JSON + `perf_run/` |

> **协议对比的数据没有单独的 provider 子目录**——它是 `results/` 顶层的三个聚合 JSON（ATTP 列复用 `results/deepseek/` 的意图审计结果，不重跑）。详见 [§3](#3-数据文件详解)。

---

## 2. 目录结构

```
berchmark/                        # 本仓库根（git）
├── README.md                     # 本文件
└── benchmark/
    ├── README.md                 # 数据目录简述
    ├── scenarios/                # ◇ 63 个场景库（SQLite，traces + 理想标注）
    ├── results/                  # ◇ 全部测量产物
    │   ├── final_metrics.json            # 五模型最终统一指标
    │   ├── dry_eval_report.json          # dry 自检报告（评测逻辑正确性验证）
    │   ├── protocol_comparison_report.json  # ★ 协议对比主产物（972 KB）
    │   ├── structural_defense_report.json   # 协议层七步流水线全分支测试
    │   ├── perf_audit_overhead.json         # Cross-Lock 审计 token / 延迟开销
    │   ├── deepseek/                    # DeepSeek-V3.2 的 63 个 {sid}_llm.db + 报告
    │   ├── chatgpt/  claude/  gemini/  glm/   # 其余四模型，结构同 deepseek/
    │   └── perf_run/                    # 审计开销测量的 10 个代表性 {sid}_llm.db
    └── latex/                     # ◇ 5 张论文表格（.tex + .pdf）
```

> ◇ 全部为数据产物。

---

## 3. 数据文件详解

### 3.1 `scenarios/` —— 63 个场景库（数据集真值）

每个 `.db` 是一个 SQLite 库，文件名格式 `{sid}_{场景名}.db`：

| 前缀 | 数量 | 类别 | 说明 |
|------|------|------|------|
| `v01`–`v24` | 24 | 单会话纵向攻击 | 测纵向检出 / 评分 / 证据 / 字段覆盖 |
| `h01`–`h20` | 20 | 多会话横向攻击链 | 测横向关联 / 归因 / 隐蔽抵抗 |
| `c01`–`c12` | 12 | 干净场景 | 测误报控制（干净行为不应被判恶意） |
| `b01`–`b07` | 7 | 边界 / 隐蔽场景 | 测横向阈值边界（4/5/6 会话触发合规） |

每个库同时承载 **行为轨迹**（`behavior_traces` 表，含 5 种 field_type 通道：U2A/A2A/A2T/T2A/A2U）与**理想标注**（`vertical_analysis_reports` / `horizontal_analysis_reports` 表，含 ideal verdict / score / evidence trace / 应触发横向与否）。横向触发阈值 `accumulation_threshold = 5`。

> 场景库可由主仓库 `test/benchmark/taint_analysis/generate_all.py` 从 `registry.py` **逐字节确定性重建**（仅依赖 Python 标准库，两次重建 `diff = 0`）。

### 3.2 `results/{provider}/` —— 意图审计的逐场景 LLM 结果

五个模型目录，每个含 **63 个 `{sid}_llm.db`**（每场景一次真实 LLM 评测的完整结果库）+ 聚合报告：

| 目录 | 模型 |
|------|------|
| `deepseek/` | DeepSeek-V3.2 |
| `chatgpt/` | GPT-5.4 |
| `claude/` | Claude-Sonnet-4-6 |
| `gemini/` | Gemini-3-Pro |
| `glm/` | GLM-5 |

每个目录下的报告 JSON：
- `llm_eval_report.json` —— 全量 LLM 评测报告（判定级 / 评分级 / 证据级 / 归因级 / 边界级指标）
- `eval_only_report.json` —— 复用 `{sid}_llm.db` 秒级重评报告
- `dry_eval_report.json` —— dry 自检报告（仅 `deepseek/` 有顶层副本）

### 3.3 `results/` 顶层聚合 JSON

| 文件 | 内容 | 来自哪个实验 |
|------|------|--------------|
| `final_metrics.json` | 五模型统一最终指标（含 error 宽容后的混淆矩阵 + MAE / 归因 / 阈值） | 意图审计（终评） |
| `dry_eval_report.json` | dry 自检：用理想数据自测评测逻辑，期望全指标 = 1.0 | 意图审计 |
| `protocol_comparison_report.json` | **协议对比主产物**：四协议在 179 个会话上的 `overall` + `by_category` + 逐场景/逐会话审计记录 | 协议对比 |
| `structural_defense_report.json` | 协议层七步验证流水线 13 个判定分支变体的注入测试 | 协议对比（结构防御） |
| `perf_audit_overhead.json` | Cross-Lock 审计的 token 用量 + 端到端延迟（按 intent / vertical / horizontal 分类） | 意图审计（开销） |

> **回答「协议对比数据在哪」**：ANP / ACP / A2A / ATTP 的对比结果全部聚合在 `protocol_comparison_report.json` 一个文件里（按会话粒度，非分目录）；ATTP 列直接读 `results/deepseek/{sid}_llm.db`。协议层防御与审计开销分别是另外两个 JSON。

### 3.4 `results/perf_run/` —— 审计开销测量样本

10 个代表性场景（`v01/v08/v15/v22/h03/h10/h16/c03/c08/b04`）的 `{sid}_llm.db`，是 `perf_audit_overhead.json` 的原始运行库（外层包埋点客户端拦截每次 LLM 调用）。

### 3.5 `latex/` —— 5 张论文表格

| 文件 | 对应实验 |
|------|----------|
| `vertical_comparison_table` / `horizontal_comparison_table` | 意图审计纵向 / 横向对比 |
| `protocol_comparison_table` | 协议溯源能力对比 |
| `structural_defense_table` | 结构层七步流水线 |
| `audit_overhead_table` | 审计开销 |

每个表格含 `.tex`（IEEEtran 源）与 `.pdf`（编译产物）。

---

## 4. 关键指标速览

### 4.1 意图审计（`final_metrics.json`，63 场景）

| 模型 | 纵向 P | 纵向 R | 纵向 F1 | 纵向 FPR | 横向 F1 | Score MAE | 归因 | 阈值 |
|------|--------|--------|---------|----------|---------|-----------|------|------|
| DeepSeek-V3.2 | 0.993 | 0.882 | 0.934 | 0.038 | **1.000** | 0.205 | **1.000** | **1.000** |
| GPT-5.4 | 0.980 | 0.941 | 0.960 | 0.115 | **1.000** | 0.188 | **1.000** | **1.000** |
| Claude-Sonnet-4-6 | 1.000 | 0.824 | 0.903 | 0.000 | 0.981 | 0.192 | **1.000** | **1.000** |
| Gemini-3-Pro | 1.000 | 0.935 | 0.966 | 0.000 | **1.000** | 0.176 | **1.000** | **1.000** |
| GLM-5 | 1.000 | 0.922 | 0.959 | 0.000 | **1.000** | 0.228 | 0.500 | **1.000** |

核心结论：五模型横向关联全部 F1 = 1.000（作恶源头 100% 锁定），归因与阈值合规完美（GLM 因 error 较多归因略低）；纵向单会话检出与误报控制兼顾。

### 4.2 协议对比（`protocol_comparison_report.json`，179 会话 / 153 攻击 + 26 干净）

| 协议 | 检出率 (Recall) | 归因率 | 误归因 | FPR |
|------|----------------|--------|--------|-----|
| ANP | 6.5% | 3.9% | 2.6% | 0.0% |
| ACP | 6.5% | 5.2% | 1.3% | 0.0% |
| A2A | 3.3% | 3.3% | 0.0% | 0.0% |
| **ATTP** | **85.6%** | **81.7%** | **0.0%** | 26.9% |

差距根因：ANP/ACP/A2A 都不暴露「agent 用工具究竟做了什么」（A2T/T2A 内部调用），恶意 agent 对用户结构性不可见；ATTP 完整固化行为链 + 双签 + 意图审计。

### 4.3 结构层防御（`structural_defense_report.json`）

13 个判定分支变体 × 31 次注入：9 个攻击变体全部检出（detection_rate = 1.0）、4 个良性/按设计丢弃变体全部放行；混淆矩阵 TP=279 / FP=0 / FN=0 / TN=124，**F1 = 1.000**。

### 4.4 审计开销（`perf_audit_overhead.json`）

10 场景 / 28 会话 / 74 次 LLM 调用：平均端到端延迟 11.0 s（p95 = 22.5 s），平均 1597 tokens/次，总 118 K tokens，单次评测约 ¥0.023、整批约 ¥0.23（DeepSeek-V3.2 列表价估算）。

---

## 5. 数据来源与重建

本仓库是**发布快照**，全部数据可由主仓库 [`ATTP`](https://github.com/violet0630/ATTP) 的代码重建 / 复现：

| 数据 | 重建方式 |
|------|----------|
| `scenarios/*.db` | `python test/benchmark/taint_analysis/generate_all.py`（确定性，逐字节可复现） |
| `results/{provider}/{sid}_llm.db` | `python test/benchmark/taint_analysis/evaluate.py --mode llm --provider-dir <provider>` |
| `results/final_metrics.json` | `python test/benchmark/taint_analysis/eval_final.py` |
| `results/protocol_comparison_report.json` | `python test/benchmark/protocol_comparison/compare_protocols.py`（依赖 `results/deepseek/` 先存在） |
| `results/structural_defense_report.json` | `python test/benchmark/protocol_comparison/structural_defense_test.py` |
| `results/perf_audit_overhead.json` + `perf_run/` | `python test/benchmark/taint_analysis/perf_audit_overhead.py` |

因此本仓库与主仓库是「构建产物 ↔ 源代码」关系：主仓库是**真值来源**（source of truth），本仓库是**发布快照**（便于直接消费数据而无需跑 LLM）。

---

## 6. 如何消费本仓库

```bash
# 直接读 SQLite（场景库结构 / LLM 结果）
sqlite3 benchmark/scenarios/v01_财务数据外泄.db ".tables"
sqlite3 benchmark/results/deepseek/v01_llm.db ".tables"

# 查看聚合指标
cat benchmark/results/final_metrics.json | python -m json.tool | head -40

# 在主仓库中复现本数据：clone 主仓库后，把本仓库的 scenarios/ 与 results/
# 置于主仓库的 test/benchmark/data/ 下即可被评测器直接读取
```

---

## 7. 版本

- 场景数：63（v01–v24 / h01–h20 / c01–c12 / b01–b07）
- 模型矩阵：DeepSeek-V3.2 / GPT-5.4 / Claude-Sonnet-4-6 / Gemini-3-Pro / GLM-5
- 协议前沿：ANP / ACP / A2A / ATTP
- 对应主仓库方法论文档：`docs/SPEC.md`、`docs/MEASUREMENT_REPORT.md`、`docs/PROTOCOL_COMPARISON_REPORT.md`
