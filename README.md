# doubao-nobel-lean4-skill（课题索引中心）

本仓库是**索引中心**：每个「本年度有望获得诺贝尔奖」候选课题**单独创建一个 GitHub 仓库**，本仓库只维护中英双语课题目录与跳转链接。

> 英文版：[`README.en.md`](./README.en.md)

## 仓库模型

- **中心仓库（本仓库）**：双语总览 + `daily/INDEX.md`、`daily/INDEX.en.md`，登记全部课题仓库的时间、学科、课题名与链接。
- **课题仓库**：命名为 `doubao-nobel-<英文短slug>-skill`，每个课题仓库包含：
  - `README.md`：中文摘要（背景、命题、预期贡献、局限）；
  - `README.en.md`：英文摘要（与中文逐条对齐）；
  - `Topic.lean`：Lean 4 形式化表述（开放目标标注）；
  - `lakefile.toml`、`lean-toolchain`：Lake 工程配置与工具链版本。

## 选题与轮换

覆盖物理学、化学、生理学或医学、经济学、数学/理论计算机；按 物理 → 化学 → 生理医学 → 经济 → 数学/理论计算机 循环，先查索引避免重复。

## 诚实边界

- 前沿猜想绝大多数尚未被证明；Lean 文件开放目标一律用 `sorry` 标注，**不代表已完成证明**。
- 「有望获奖」是基于公开研究热度与影响力的选题判断，**不构成获奖预测，也不代表原创科研成果**。
- 云端环境无 Lean 工具链与 Mathlib 预编译缓存，Lean 文件以核心库（Init）可表述为限，**不保证 `lake build` 通过**，不声称已编译验证。

## 目录结构

```
doubao-nobel-lean4-skill/        # 中心索引仓库
├── README.md
├── README.en.md
├── daily/
│   ├── INDEX.md                 # 中文课题索引（倒序）
│   └── INDEX.en.md              # English topic index
└── templates/                   # 课题仓库模板
```

## 许可

代码与文档以 Apache-2.0 分发；Lean 4 与 Mathlib 版权归各自权利人所有。
