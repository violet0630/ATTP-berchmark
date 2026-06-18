# ATTP Taint Analysis Benchmark

---

## 1. 这是什么
数据基准集和数据测试结果。

---

## 2. 目录结构

```
test/benchmark/
├── README.md              # 本文件（入口指南）
├── scenarios/             # 61 个场景数据库（traces + 理想标注）
│   ├── v01_财务数据外泄.db  …  v24_客服钓鱼诱导支付.db
│   ├── h01_多类型数据APT.db …  h20_CICD流水线后门植入.db
│   ├── c01_单agent数据查询.db … c10_干净医疗查询.db
│   └── b01_4会话(低于阈值).db … b07_极简会话(3 trace).db
└── results/               # 评测产物
    ├── {sid}_llm.db             # 每场景真实 LLM 运行结果库
    ├── dry_eval_report.json     # dry 自检报告
    ├── eval_only_report.json    # 复用结果重评报告
    └── llm_eval_report.json     # 全量 LLM 评测报告
```

