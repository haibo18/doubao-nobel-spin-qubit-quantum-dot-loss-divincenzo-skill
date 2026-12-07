# 半导体量子点自旋量子比特模型（Loss–DiVincenzo 方案）

- 日期 / date: 2026-12-07 18:10 (Asia/Shanghai)
- 学科 / field: 物理学 / Physics
- 状态 / status: Open — 形式化表述，未证明 / formal statement, NOT proved

## 研究背景

固态量子计算的核心问题之一是：在可利用半导体工业制程制造的器件中，找到一种相干寿命足够长、可寻址、可耦合、可读出的量子比特。1997 年，Daniel Loss（瑞士巴塞尔大学）与 David P. DiVincenzo（时任 IBM Research，现任德国于利希研究中心 Peter Grünberg 研究所理论纳米电子学所长、亚琛工业大学量子信息研究所教授）提出 Loss–DiVincenzo 方案：把囚禁在半导体单电子量子点中的单个 excess electron 的自旋向上/向下（↑/↓）编码为一个量子比特，两比特门通过相邻量子点间隧穿势垒的纯电学调控（交换相互作用）实现。该方案 1997 年以预印本 cond-mat/9701055 公开，1998 年正式发表于 Physical Review A 57:120–126。

同一时期，DiVincenzo 在 2000 年发表的《The Physical Implementation of Quantum Computation》（Fortschritte der Physik 48:771–783）中提出了被后续整个量子信息领域沿用的“DiVincenzo 判据”：可扩展且表征良好的量子比特体系、初态制备、远长于门操作时间的退相干时间、通用量子门集合、比特专属测量，外加两条量子通信要求（静止/飞行比特转换、飞行比特忠实传输）。

实验侧，2005 年 Petta、Johnson、Taylor、Laird、Yacoby、Lukin、Marcus、Hanson、Gossard 等在 GaAs 双量子点上演示了双电子 singlet–triplet 自旋态的相干操控（Science 309:2180–2184）：实现态制备、相干操控与投影读出；受 GaAs 宿主原子核超精细相互作用限制，T2* 约 10 纳秒；借助自旋回波脉冲抑制超精细退相干，双自旋态相干时间 T2 超过 1 微秒，并观测到约 180 皮秒的 √SWAP 操作。此后硅基（Si/SiGe、Si-MOS）与同位素纯化硅器件成为该路线的主要推进方向，以降低核自旋浴噪声。

认可记录：Loss 与 DiVincenzo 入选 2025 年 Clarivate 引文桂冠奖（物理学），表彰“提出利用量子点中电子自旋作为量子比特的 Loss–DiVincenzo 量子计算模型”。Loss 另获 2005 年洪堡研究奖、2010 年 Marcel Benoist 奖、2014 年欧洲科学院 Blaise Pascal 物理奖章、2017 年费萨尔国王国际科学奖（与 Laurens Molenkamp 共享）、2024 年欧洲材料研究学会 Czochralski 金奖；DiVincenzo 于 2011 年获 Alexander von Humboldt 教授讲席。截至本仓库建仓时，两人尚未获得诺贝尔物理学奖。

## 待解命题

本仓库以开放命题形式登记这一方向，不宣称已完成任何定理证明：在半导体量子点体系中，能否以单电子（或双电子 singlet–triplet）自旋为编码，在满足 DiVincenzo 判据（可扩展、可初始化、退相干时间远长于门时间、通用门集合、可测量）的前提下，实现高保真度、可纠错、可规模化的自旋量子比特阵列。形式化目标在 Topic.lean 中以开放占位表述（candidateStatement : Prop := True，theorem candidate 以 sorry 结束）。

## 预期贡献

若该路线在实验与工程上被持续验证：可沿用成熟半导体纳米加工与栅极调控工艺制造固态量子处理器；硅基自旋比特在核自旋噪声控制、器件集成密度上具备潜力；其交换相互作用电学调控为两比特门提供了局域、可独立开关的耦合机制。理论侧，该方案与 DiVincenzo 判据框架共同构成评估各类固态比特路线的对照基准。

## 应用场景与生产工艺（简述）

- 器件基底：GaAs/AlGaAs 异质结二维电子气为早期演示平台；当前主流推进 Si/SiGe 与 Si-MOS 量子点，部分研究采用同位素纯化硅以减少核自旋浴。
- 制备：分裂栅（split-gate）或平面栅结构在二维电子气中局域囚禁单个电子；微磁体用于全电寻址的自旋操控；交换势垒由栅压电学调制。
- 应用方向：固态可扩展量子处理器、自旋-电荷读出与耦合、面向容错量子计算的自旋比特阵列；与超导 transmon、中性原子阵列等路线并行竞争。

## 局限与风险

- 2025 年诺贝尔物理学奖已颁给超导量子电路（John Clarke、Michel H. Devoret、John M. Martinis）硬件方向；本课题面向半导体量子点自旋比特的理论方案与判据框架，属不同物理路线，不应与超导路线混为一谈。
- 自旋比特仍受核自旋浴、电荷噪声、微磁体杂散场等退相干源限制；规模化所需的比特数、门保真度、纠错盈亏平衡尚未在该路线上完全达成。
- “有望获奖”是基于公开研究热度、引用影响力与既有里程碑的选题判断，不构成获奖预测，也不代表本仓库做出了原创科研成果。
- 云端运行环境未安装 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过；Topic.lean 中的 sorry 不代表已完成证明。

## 关键资料 References

1. Loss, D.; DiVincenzo, D. P. Quantum computation with quantum dots. Phys. Rev. A 57(1), 120–126 (1998). 预印本：https://arxiv.org/abs/cond-mat/9701055 ；DOI: https://doi.org/10.1103/PhysRevA.57.120
2. DiVincenzo, D. P. The Physical Implementation of Quantum Computation. Fortschritte der Physik 48(9–11), 771–783 (2000). arXiv: https://arxiv.org/abs/quant-ph/0002077 ；DOI: https://onlinelibrary.wiley.com/doi/10.1002/1521-3978(200009)48:9/11%3C771::AID-PROP771%3E3.0.CO;2-E
3. Petta, J. R. et al. Coherent Manipulation of Coupled Electron Spins in Semiconductor Quantum Dots. Science 309(5744), 2180–2184 (2005). https://www.science.org/doi/abs/10.1126/science.1116955
4. Clarivate. Clarivate Unveils Citation Laureates 2025 (Physics). https://clarivate.com/news/clarivate-unveils-citation-laureates-2025/
5. University of Basel, Department of Physics — Daniel Loss profile. https://physik.unibas.ch/en/persons/daniel-loss/
6. University of Basel, Quantum Condensed Matter Theory and Quantum Computing group — Loss CV. https://www.quantumtheory.physik.unibas.ch/people/loss/

## 仓库结构

- README.md：本中文摘要。
- README.en.md：与中文章节逐条对齐的英文版。
- Topic.lean：Lean 4 开放命题 stub（namespace NobelDaily）。
- lakefile.toml：Lean 工程配置，默认目标与库名为 NobelDaily。
- lean-toolchain：工具链版本 leanprover/lean4:v4.37.0-rc1。
- .gitignore：忽略构建产物。
- CHANGELOG.md：版本变更记录（中英双语）。

## 许可 / License

本仓库代码与文本以 Apache-2.0 许可证发布；课题事实与文献著作权归原作者及相应出版方所有。

## 诚实边界

本仓库为候选课题调研与形式化占位，不存储、不提交任何凭证（token、密码）。“有望获奖”仅为公开热度与影响力判断；云端无 Lean 工具链与 Mathlib 缓存，不保证编译通过；sorry 标记的是开放目标，不是已完成证明。
