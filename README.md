# Buchwald–Hartwig 钯催化 C–N 交叉偶联：芳基卤化物与胺的芳基胺化（碳—氮键形成；Buchwald–Hartwig）

- 日期 / date: 2026-12-09 18:10 (Asia/Shanghai)
- 学科 / field: Chemistry（化学）
- 状态 / status: Open — 合成方法学评估议题，非可证明数学命题 / Open synthetic-methodology tracking topic, NOT a provable mathematical proposition

## 研究背景

芳基 C–N 键（芳基胺、苯胺、杂芳基胺）是药物化学、天然产物与功能材料中最普遍的结构骨架之一。传统构建芳基 C–N 键的方法主要依赖 Ullmann–Goldberg 铜偶联与亲核芳香取代（S_NAr）：前者通常需要高温、过量铜盐，官能团兼容性与底物范围有限；后者只适用于被强吸电子基团活化的芳基底物。1990 年代初，Stephen L. Buchwald（MIT）与 John F. Hartwig（早期 Yale，后 UC Berkeley）两个团队在不同出发点上独立发展了钯催化的芳基卤化物（及芳基三氟甲磺酸酯）与游离胺之间的交叉偶联，可在温和条件下以可预测的方式形成芳基 C–N 键，即后来所称的 Buchwald–Hartwig 胺化反应。

**早期前例。** Kosugi、Kameyama 与 Migita 于 1983 年在《Chemistry Letters》报道了氨基三丁基锡烷与少量芳基溴在三（邻甲苯基）膦配体钯催化下生成二乙基苯胺的"amino-Stille"偶联；该工作范围有限，在随后约十年间很少被主文献引用，但成为两个团队回溯机理与适用性的起点。

**Buchwald 团队路线。** Guram 与 Buchwald 于 1994 年在《美国化学会志》（JACS 116:7901–7902）报道钯催化下芳基卤化物与胺的偶联；Guram、Rennels 与 Buchwald 于 1995 年在《Angewandte Chemie International Edition in English》（34:1348–1350）扩展了适用范围；Wolfe、Wagaw 与 Buchwald 于 1996 年在《JACS》（118:7215–7216）进一步提升官能团兼容性。Buchwald 团队后续发展出 dialkylbiaryl 膦配体家族（如 XPhos、BrettPhos 等），通过配体位阻与电子性质调控氧化加成、胺配位与还原消除，使反应能兼容伯胺、仲胺、酰胺、氨当量及富电子/缺电子芳基底物。

**Hartwig 团队路线。** Paul、Patt 与 Hartwig 于 1994 年在《JACS》（116:5969–5970）报道钯催化芳基卤化物与胺的偶联；Louie 与 Hartwig 于 1995 年在《Tetrahedron Letters》（36:3609–3612）、Driver 与 Hartwig 于 1995 年《JACS》（117:4708–4709）与 1996 年《JACS》（118:7217–7218）完成机理与底物范围刻画。Hartwig 团队通过分离与表征钯—胺基配合物等中间体，阐明了 Pd(0) 氧化加成、胺配位与去质子形成 Pd–amido、再经 C–N 还原消除回到 Pd(0) 的催化循环，并识别出 β-氢消除等竞争副反应。

**荣誉定位。** 二人于 2018 年共同获 Tetrahedron Prize for Creativity in Organic Chemistry，于 2019 年共同获 Wolf Prize in Chemistry，表彰其"独立地把交叉偶联用于构建碳—杂原子键"；Wolf 基金会指出，碳—氮键构成药物化学的基础，该方法以空前的效率与精度形成各类碳—杂原子键，深刻改变了有机合成与药物发现、生产的方式。需要强调：Buchwald–Hartwig 芳基胺化作为整体尚未获得诺贝尔化学奖；本课题以该 C–N 偶联方法学的发展谱系为追踪对象，不预测任何个人或机构获奖。

## 待解命题

本课题属于合成方法学评估议题，不对应可被形式化证明的数学命题。开放问题包括：在钯催化循环中，氧化加成、胺配位/去质子、C–N 还原消除与 β-氢消除之间如何竞争；配体位阻、电子性质与碱（如叔丁醇盐、NaHMDS 等）如何决定底物范围、化学选择性与官能团兼容性；伯胺/仲胺、酰胺、肼、氨当量及芳基氯化物等难活化底物如何被配体与催化剂体系覆盖；以及该反应在制药与材料工业放大中的催化剂负载、配体回收、溶剂选择与工艺稳定性边界。

需要说明：本仓库的 `Topic.lean` 仅为与本系列仓库统一结构而保留的占位 stub，不包含可判定命题；其中 `sorry` 标记的是"未作证明/无证明对象"，并非一个尚未完成的数学证明。

## 预期贡献

- 梳理 Buchwald–Hartwig 胺化的催化循环机理、代表配体与底物范围，作为钯催化碳—杂原子偶联方法学评估的可追溯事实底本。
- 记录 Kosugi–Migita 1983 前例、Guram–Buchwald 1994、Paul–Patt–Hartwig 1994、Guram–Rennels–Buchwald 1995、Wolfe–Wagaw–Buchwald 1996、Driver–Hartwig 1996 等里程碑论文的期刊卷页，为合成方法学与药物中间体工艺研发提供结构化参照。
- 为后续比对其他化学候选及其产业影响、获奖记录提供框架。

## 局限与风险

- 反应结果受配体、钯负载、碱、溶剂、底物取代基与纯度共同影响；文献报道的产率与范围多为特定条件下的结果，横向比较需注明口径。
- 部分早期里程碑论文未配可检索的数字对象标识（DOI），本仓库仅记录期刊、卷、页码，不臆造 DOI。
- 学者头衔、任职与荣誉来自大学官方页面、Tetrahedron/Wolf 基金会新闻稿及同行评议综述，可能随时间更新；引用时应以原始来源为准。
- 与诺贝尔化学奖的关联属学科性论证：2010 年化学奖授予 Heck、Negishi、Suzuki 的 C–C 交叉偶联，本课题所追踪的 C–N（碳—杂原子）偶联方向未获奖；2026 年化学奖已授予 Kagan 与 Soai（不对称有机合成中的非线性效应与自催化），本课题予以避让。本课题不构成对诺贝尔化学奖结果的预测，也不代表原创合成方法结论。

## 关键资料 References

- Kosugi, M., Kameyama, M., Migita, T. (1983) — "Arylation of Amines with Aryl Bromides in the Presence of Palladium Catalysts", Chemistry Letters, 927–928（amino-Stille 前例，三邻甲苯膦配体钯催化氨基三丁基锡烷与芳基溴偶联）: https://www.journal.csj.jp/doi/10.1246/cl.1983.927
- Guram, A. S., Buchwald, S. L. (1994) — "Palladium-Catalyzed Aromatic Aminations with In Situ Generated Amines", J. Am. Chem. Soc. 116, 7901–7902（Buchwald 团队早期钯催化芳基胺化）: https://chemistry-buchwald.mit.edu/year/1994
- Paul, F., Patt, J., Hartwig, J. F. (1994) — "Palladium-Catalyzed Formation of Carbon–Nitrogen Bonds: Reaction of Aryl Bromides with Amines", J. Am. Chem. Soc. 116, 5969–5970（Hartwig 团队早期钯催化 C–N 偶联）: https://hartwig.cchem.berkeley.edu/publications/?topic=2
- Guram, A. S., Rennels, R. A., Buchwald, S. L. (1995) — "A Simple Catalytic Method for the Conversion of Aryl Bromides to Arylamines", Angew. Chem. Int. Ed. Engl. 34, 1348–1350（扩展芳基胺化底物范围）: https://chemistry-buchwald.mit.edu/year/1995
- Wolfe, J. P., Wagaw, S., Buchwald, S. L. (1996) — "Palladium-Catalyzed Amination of Aryl Bromides: Mechanism and Catalyst Optimization", J. Am. Chem. Soc. 118, 7215–7216（提升官能团兼容性）: https://chemistry-buchwald.mit.edu/year/1996
- Driver, M. S., Hartwig, J. F. (1996) — "Palladium-Catalyzed Amination of Aryl Halides", J. Am. Chem. Soc. 118, 7217–7218（Hartwig 团队机理与底物范围）: https://hartwig.cchem.berkeley.edu/publications/?topic=2
- Buchwald, S. L., Hartwig, J. F. (2020) — "In Praise of Basic Research as a Vehicle to Practical Applications: Palladium-Catalyzed Coupling to Form Carbon-Nitrogen Bonds", Israel Journal of Chemistry 60(3–4):177–179, DOI 10.1002/ijch.201900167（二人合著综述，含早期文献目录与学术史）: https://pmc.ncbi.nlm.nih.gov/articles/PMC9140299/
- MIT Department of Chemistry — "Buchwald awarded 2019 Wolf Prize for Chemistry"（Buchwald MIT Camille Dreyfus Professor，与 Hartwig 共享 2019 Wolf 化学奖）: https://chemistry.mit.edu/chemistry-news/buchwald-awarded-2019-wolf-prize-for-chemistry/
- UC Berkeley College of Chemistry — "Professor John Hartwig awarded the 2019 Wolf Prize in Chemistry"（Hartwig UC Berkeley，2018 Tetrahedron Prize 与 2019 Wolf Prize 说明）: https://chemistry.berkeley.edu/news/professor-john-hartwig-awarded-2019-wolf-prize-chemistry
- Elsevier — "Elsevier announces the winners of the 2018 Tetrahedron Prize"（Buchwald 与 Hartwig 共享 2018 Tetrahedron Prize for Creativity in Organic Chemistry）: https://www.elsevier.com/about/press-releases/research-and-journals/elsevier-announces-the-winners-of-the-2018-tetrahedron-prize

## 仓库结构

- `README.md`：中文摘要（本文件）。
- `README.en.md`：英文摘要，与中文章节逐条对齐。
- `Topic.lean`：Lean 4 占位 stub（合成方法学议题无可判定数学命题，仅统一结构）。
- `lakefile.toml`：Lake 构建配置，库名 `NobelDaily`。
- `lean-toolchain`：Lean 工具链版本锁定。
- `.gitignore`：忽略 Lean 构建产物。
- `CHANGELOG.md`：版本变更记录（中英双语）。

## 许可 / License

本仓库代码与文档以 Apache-2.0 许可发布；所引用论文著作权归各自作者与出版机构所有。

### 诚实边界

「有望获奖」是基于公开热度与影响力的选题判断，**不构成获奖预测，不代表原创科研成果**。云端运行环境无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过；`sorry` 不代表已完成证明，且本合成方法学议题本身无数学证明对象。
