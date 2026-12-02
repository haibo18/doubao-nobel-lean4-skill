# doubao-nobel-lean4-skill

Every 10 minutes, one candidate topic from a field that could plausibly yield a Nobel Prize this year is produced, with **bilingual (Chinese/English) documentation** and a **Lean 4 formal statement**, then pushed to this repository.

> 中文版本：[`README.md`](./README.md)

## Scope and Honesty Boundaries

- Fields covered: Physics, Chemistry, Physiology or Medicine, Economics, Mathematics (including theoretical CS and interdisciplinary frontiers).
- This repository only performs **topic survey, abstract writing, and Lean 4 formalization**. Most frontier conjectures are unproved; open goals in Lean files are marked with `sorry` and **do not constitute completed proofs**.
- "Prize-worthy" is a selection judgment based on public research momentum and impact. It is **not a prize prediction, nor a claim of original research results**.
- The cloud runtime has no Lean toolchain or Mathlib precompiled cache. Lean files stay within what the core library (Init) can express and are **not guaranteed to pass `lake build`**; compilation checks should be done later in a full local toolchain.

## Layout

```
doubao-nobel-lean4-skill/
├── README.md                 # Chinese overview
├── README.en.md              # This file
├── lakefile.toml             # Lake config (core library, no Mathlib dependency)
├── lean-toolchain            # Lean toolchain version
├── daily/
│   ├── INDEX.md              # Chinese topic index (newest first)
│   ├── INDEX.en.md           # English topic index
│   └── YYYY-MM-DD/
│       └── HHMM/
│           ├── topic.md      # Chinese abstract: background, claim, impact, limits
│           ├── topic.en.md   # English abstract (aligned with topic.md)
│           └── Topic.lean     # Lean 4 formal statement (open goals marked)
└── templates/                # Templates copied for each new topic
```

## Per-Topic Deliverables

1. **Selection**: pick an uncovered direction, rotating across fields; check `daily/INDEX.en.md` first to avoid duplicates.
2. **Chinese abstract `topic.md`**: background, proposition to prove/solve, expected contribution, current limits and risks.
3. **English abstract `topic.en.md`**: aligned point-by-point with the Chinese version, consistent terminology, no added or removed claims.
4. **Lean 4 `Topic.lean`**: define relevant concepts and state the target proposition; use `sorry` for unproved parts and mark `Status: Open` in comments.
5. **Index**: prepend one row to both `INDEX.md` and `INDEX.en.md` (time, field, title, path).
6. **Commit**: message format `daily(YYYY-MM-DD HHMM): <topic title>`.

## Field Rotation

Physics → Chemistry → Physiology or Medicine → Economics → Mathematics/Theoretical CS, cycling; skip fields already covered earlier the same day when possible.

## License

Code and documentation are distributed under Apache-2.0; Lean 4 and Mathlib remain the property of their respective rights holders.
