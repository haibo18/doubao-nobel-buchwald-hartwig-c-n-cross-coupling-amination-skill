# Changelog / 变更记录

## 0.1.0 — 2026-12-09 (Asia/Shanghai)

### Added / 新增

- 初始课题仓库：Buchwald–Hartwig 钯催化 C–N 交叉偶联（芳基卤化物与胺的芳基胺化，碳—氮键形成）；里程碑谱系 Kosugi–Migita 1983 前例、Guram–Buchwald 1994、Paul–Patt–Hartwig 1994、Guram–Rennels–Buchwald 1995、Wolfe–Wagaw–Buchwald 1996、Driver–Hartwig 1996；2018 Tetrahedron Prize、2019 Wolf Prize in Chemistry（Buchwald 与 Hartwig 共享，化学）。
- README.md（中文摘要）与 README.en.md（英文摘要，章节逐条对齐）。
- Topic.lean：Lean 4 占位 stub，namespace NobelDaily；合成方法学议题无可判定数学命题，证明目标以 sorry 标记，无证明对象。
- lakefile.toml、lean-toolchain（leanprover/lean4:v4.37.0-rc1）、.gitignore。
- References 节列出 Kosugi–Migita 1983 Chem Lett、Guram–Buchwald 1994 JACS、Paul–Patt–Hartwig 1994 JACS、Guram–Rennels–Buchwald 1995 Angew、Wolfe–Wagaw–Buchwald 1996 JACS、Driver–Hartwig 1996 JACS、Buchwald–Hartwig 2020 Isr J Chem 综述，以及 MIT、UC Berkeley 官方 Wolf Prize 新闻页与 2018 Tetrahedron Prize 新闻稿。

### Notes / 说明

- 「有望获奖」为基于公开热度与影响力的选题判断，不构成获奖预测，不代表原创科研成果。
- 云端无 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过；sorry 不代表已完成证明，本合成方法学议题本身无数学证明对象。

### Added (English)

- Initial topic repository: Buchwald–Hartwig palladium-catalyzed C–N cross-coupling (arylamination of aryl halides with amines, carbon–nitrogen bond formation); milestone lineage of the Kosugi–Migita 1983 precursor, Guram–Buchwald 1994, Paul–Patt–Hartwig 1994, Guram–Rennels–Buchwald 1995, Wolfe–Wagaw–Buchwald 1996 and Driver–Hartwig 1996; 2018 Tetrahedron Prize and 2019 Wolf Prize in Chemistry shared by Buchwald and Hartwig (Chemistry).
- README.md (Chinese summary) and README.en.md (English summary, section-aligned).
- Topic.lean: Lean 4 placeholder stub, namespace NobelDaily; this synthetic-methodology topic has no decidable mathematical proposition, proof goal marked sorry, no proof object.
- lakefile.toml, lean-toolchain (leanprover/lean4:v4.37.0-rc1), .gitignore.
- References section with the Kosugi–Migita 1983 Chem Lett, Guram–Buchwald 1994 JACS, Paul–Patt–Hartwig 1994 JACS, Guram–Rennels–Buchwald 1995 Angew, Wolfe–Wagaw–Buchwald 1996 JACS, Driver–Hartwig 1996 JACS, the Buchwald–Hartwig 2020 Isr J Chem review, and the official MIT and UC Berkeley Wolf Prize pages plus the 2018 Tetrahedron Prize press release.

### Notes (English)

- "Likely to be awarded" is a selection judgment based on public visibility and impact; it is not a prize prediction and does not claim original research.
- The cloud runtime has no Lean toolchain or Mathlib cache; lake build passing is not guaranteed, and sorry does not mean a completed proof; this synthetic-methodology topic has no mathematical proof object in the first place.
