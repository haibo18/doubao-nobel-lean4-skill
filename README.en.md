# doubao-nobel-lean4-skill (Topic Hub)

This repository is the **index hub**: every candidate topic that could plausibly yield a Nobel Prize this year gets its **own GitHub repository**; this repo only maintains the bilingual topic catalog and links.

> 中文版本：[`README.md`](./README.md)

## Repository Model

- **Hub (this repo)**: bilingual overview plus `daily/INDEX.md` and `daily/INDEX.en.md` listing every topic repo with time, field, title and link.
- **Topic repos**: named `doubao-nobel-<short-english-slug>-skill`, each containing:
  - `README.md`: Chinese abstract (background, proposition, contribution, limits);
  - `README.en.md`: English abstract (aligned point-by-point with the Chinese version);
  - `Topic.lean`: Lean 4 formal statement (open goals marked);
  - `lakefile.toml`, `lean-toolchain`: Lake config and toolchain version.

## Selection and Rotation

Fields: Physics, Chemistry, Physiology or Medicine, Economics, Mathematics/Theoretical CS. Rotate Physics → Chemistry → Medicine → Economics → Math/CS; check the index first to avoid duplicates.

## Honesty Boundaries

- Most frontier conjectures are unproved; open goals in Lean files are marked with `sorry` and **do not constitute completed proofs**.
- "Prize-worthy" is a selection judgment based on public momentum and impact. It is **not a prize prediction, nor a claim of original research**.
- The cloud runtime has no Lean toolchain or Mathlib cache. Lean files stay within the core library (Init), are **not guaranteed to pass `lake build`**, and must not be claimed as compilation-verified.

## Layout

```
doubao-nobel-lean4-skill/        # Hub index repo
├── README.md
├── README.en.md
├── daily/
│   ├── INDEX.md                 # Chinese topic index (newest first)
│   └── INDEX.en.md              # English topic index
└── templates/                   # Templates for topic repos
```

## License

Code and documentation are distributed under Apache-2.0; Lean 4 and Mathlib remain the property of their respective rights holders.
