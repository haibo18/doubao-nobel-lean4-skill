# doubao-nobel-lean4-skill

每隔 10 分钟产出 1 个「本年度有望获得诺贝尔奖」候选方向的课题，配套**中英双语文档**与 **Lean 4 形式化表述**，并推送到本仓库。

> 英文版：[`README.en.md`](./README.en.md)

## 定位与诚实边界

- 选题覆盖：物理学、化学、生理学或医学、经济学、数学（含理论计算机与交叉前沿）。
- 本仓库只做**课题梳理、摘要撰写与 Lean 4 形式化表述**；前沿猜想绝大多数尚未被证明，Lean 文件中的开放目标一律用 `sorry` 标注，**不代表已完成证明**。
- 「有望获奖」是基于公开研究热度与影响力的选题判断，**不构成获奖预测，也不代表真实科研成果**。
- 云端运行环境未安装 Lean 工具链与 Mathlib 预编译缓存，Lean 文件以核心库（Init）可表述为限，**不保证 `lake build` 通过**；后续在本地完整工具链中再做编译校验。

## 目录结构

```
doubao-nobel-lean4-skill/
├── README.md                 # 本文件（中文总览）
├── README.en.md              # English overview
├── lakefile.toml             # Lake 工程配置（核心库，无 Mathlib 依赖）
├── lean-toolchain            # Lean 工具链版本
├── daily/
│   ├── INDEX.md              # 中文课题索引（按时间倒序）
│   ├── INDEX.en.md           # English topic index
│   └── YYYY-MM-DD/
│       └── HHMM/
│           ├── topic.md      # 中文摘要：背景、命题、预期贡献、局限
│           ├── topic.en.md   # English abstract (aligned with topic.md)
│           └── Topic.lean    # Lean 4 形式化表述（开放目标标注）
└── templates/                # 新增课题时复制的模板
```

## 每个课题的产出要求

1. **选题**：从尚未覆盖的方向中选取，跨学科轮换；先查 `daily/INDEX.md` 避免重复。
2. **中文摘要 `topic.md`**：研究背景、待证/待解命题、预期贡献、当前局限与风险。
3. **英文摘要 `topic.en.md`**：与中文逐条对齐，术语一致，不增删实质结论。
4. **Lean 4 `Topic.lean`**：定义相关概念、陈述目标命题；未证明部分用 `sorry`，并在注释中标注 `Status: Open`。
5. **索引**：在 `INDEX.md` 与 `INDEX.en.md` 顶部追加一行（时间、学科、课题名、路径）。
6. **提交**：commit message 格式 `daily(YYYY-MM-DD HHMM): <课题名>`。

## 学科轮换顺序

物理学 → 化学 → 生理学或医学 → 经济学 → 数学/理论计算机，循环进行；同日已覆盖的学科优先跳过。

## 许可

代码与文档以 Apache-2.0 分发；Lean 4 与 Mathlib 版权归各自权利人所有。
