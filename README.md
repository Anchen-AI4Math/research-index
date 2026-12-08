# AI4Math Research Index

Anchen AI4Math 的研究导航：集中查找课题、源码、状态文档与验证证据。

## 独立仓库与共享工作区

| 项目 | 研究方向 | 进展与证据入口 |
| --- | --- | --- |
| [3SUM](https://github.com/Anchen-AI4Math/3sum) | 算法分析、复杂度与解析证书 | [研究阶段与成果归档](https://github.com/Anchen-AI4Math/3sum#readme) · [1.960614 Lean 证书](https://github.com/Anchen-AI4Math/three-sum-1960614) · [DOI](https://doi.org/10.5281/zenodo.23408567) |
| [Average Sensitivity](https://github.com/Anchen-AI4Math/average-sensitivity-lean) | 多项式阈值函数、Lean 形式化 | [1881/500: Lean Verified; Lean + nanoda passed](https://github.com/bigospeedrun/verifier/issues/49#issuecomment-6364666620) · [DOI](https://doi.org/10.5281/zenodo.24596575) |
| [Prove2Me Workspace](https://github.com/Anchen-AI4Math/prove2me_workspace) | 多课题研究与共享 Lean/Mathlib 环境 | [工作区说明](https://github.com/Anchen-AI4Math/prove2me_workspace#readme) |
| [Sharp diagonal Hlawka](https://github.com/Anchen-AI4Math/hlawka-diagonal-certificates) | 复数 ℓp 最优 Hlawka 常数，p ≥ 21 的计算机辅助证明 | [论文预印本 v2](https://github.com/Anchen-AI4Math/hlawka-diagonal-certificates/blob/main/paper/main.pdf) · [完整 Lean / 平台证明通过，零开放依赖](https://github.com/Anchen-AI4Math/hlawka-diagonal-certificates/blob/main/formalization/README.md) · [正式 mission 已批准，campaign 认证 cutoff 21](https://prove2.me/missions/8e2bd9f5-57b1-4d55-aab4-a94532a6d6b8) · [DOI](https://doi.org/10.5281/zenodo.23444667) |
| [Angel–Devil](https://github.com/Anchen-AI4Math/angel-devil) | Berlekamp/Kutz 1 阶围困与 Máthé 2 阶必赢的 Lean 形式化；整数力量完整分类 | [分类 Proved；228 个本地定理验证通过；开放叶子 0](https://github.com/Anchen-AI4Math/angel-devil/blob/main/verification/classification-audit.md) · [统一 mission：分类 Proved，4/4 里程碑完成](https://prove2.me/missions/Angel-Devil%3A_Complete_Integer-Power_Classification) · [DOI](https://doi.org/10.5281/zenodo.24597331) |

本目录汇总研究成果与公开验证材料，不复制证明源码。未公开源码的项目使用公开归档链接。

## 预印本与计算证书

| 项目 | 结果与边界 | 复现与引用 |
| --- | --- | --- |
| 覆盖时间比较 | 加权无自环版本的最优常数介于 3/2 和 2；Lean 验证的是 3/2 下界构造。 | [Zenodo v2](https://doi.org/10.5281/zenodo.24681976) |
| 加权子序列普适指数 | 游程编码下的精确删除优化算法，预印本。 | [Zenodo](https://doi.org/10.5281/zenodo.24629319) |
| van der Waerden 下界 | 显式二染色与 Lean 证书给出 W(3,33) > 1088；不是精确值。 | [源码](https://github.com/Anchen0823/vdw-3-33-1088-lean) · [DOI](https://doi.org/10.5281/zenodo.24967144) |
| ζ(9) 研究笔记 | 局部构造、计算与开放问题；未证明 ζ(9) 无理。 | [源码](https://github.com/Anchen-AI4Math/zeta9-research-notes) · [DOI](https://doi.org/10.5281/zenodo.22951155) |

## 研究工具与学习

- [MathForge](https://github.com/Anchen0823/MathForge)：记录数学尝试、Lean 验证与依赖。
- [Lean Odyssey](https://github.com/Anchen0823/lean-odyssey)：用 Lean 4 练习本科数学证明的交互式课程。

## Lean 社区贡献

Anchen0823 向 Lean 社区的[黎曼猜想形式化仓库](https://github.com/leanprover-community/riemann-hypothesis)提交了两项证明精简。两项贡献均已由上游合并。下列构建在贡献者的 fork 上使用上游锁定的 Lean 4.37.0-rc1 和 Mathlib 版本完成。

| 上游 PR | 证明改动 | 构建通过的范围 |
| --- | --- | --- |
| [#901 周期数列分块求和](https://github.com/leanprover-community/riemann-hypothesis/pull/901) | 从区间开头拆出一个周期，省去对周期倍数的辅助归纳。 | [单个求和模块](https://github.com/Anchen0823/riemann-hypothesis/actions/runs/45347431248) |
| [#922 约化基的 Gram–Schmidt 展开与唯一性](https://github.com/leanprover-community/riemann-hypothesis/pull/922) | 复用展开公式和正交分量的唯一性，删去四个私有辅助引理。 | [约化基目录全部 7 个模块](https://github.com/Anchen0823/riemann-hypothesis/actions/runs/45351355454) |

在 P vs NP 协作题库中，Anchen0823 证明了对每个真循环支撑分别取绝对值后仍成立的傅里叶抵消界。题目 L-lib-925 已由上游于 2026-11-28（北京时间）合并，题台记入 41 分。[上游证明](https://github.com/open-goat/pequalnp-proofs/pull/44335) · [贡献者记录](https://pequalnp.com/a/Anchen0823)

L-meta-35130 证明了对这张八顶点图，允许一个 NOT 无法使边检测电路更短，并给出了 15 门单调构造。上游于 2026-11-28（北京时间）合并，题台记入 48 分。[上游证明](https://github.com/open-goat/pequalnp-proofs/pull/48351) · [积分账本](https://data.pequalnp.com/data/contributors.18e7ed16294b.json)

L-meta-34730 给出了一个八顶点图的 15 门单调电路，并证明允许使用 NOT 的扇入至多二电路也至少需要 15 门。上游于 2026-11-28（北京时间）合并，题台记入 37 分。[上游证明](https://github.com/open-goat/pequalnp-proofs/pull/47322) · [积分账本](https://data.pequalnp.com/data/contributors.848a5f907ee9.json)

## 工作区课题

以下条目来自公开工作区的课题索引。题名描述研究对象或目标，不表示本组织已经证明对应命题；最新进展请打开每项的状态文档。

### 幻方

| 课题 | 进展入口 |
| --- | --- |
| Magic Squares I: order-three enumeration | [magic-squares](https://github.com/Anchen-AI4Math/prove2me_workspace/blob/main/missions/magic-squares/status.md) |
| Magic Squares II: semi-magic count | [semi-magic](https://github.com/Anchen-AI4Math/prove2me_workspace/blob/main/missions/semi-magic/status.md) |
| Magic Squares III: normal order-three squares | [normal3](https://github.com/Anchen-AI4Math/prove2me_workspace/blob/main/missions/normal3/status.md) |
| Magic Squares IV: special order-three classes | [magic-squares-iv](https://github.com/Anchen-AI4Math/prove2me_workspace/blob/main/missions/magic-squares-iv/status.md) |
| Magic Squares V: general counting theory | [magic-squares-v](https://github.com/Anchen-AI4Math/prove2me_workspace/blob/main/missions/magic-squares-v/status.md) |
| Magic-square node reattachment (maintenance) | [magic-squares-reattach](https://github.com/Anchen-AI4Math/prove2me_workspace/blob/main/missions/magic-squares-reattach/status.md) |

### 数论

| 课题 | 进展入口 |
| --- | --- |
| Every odd number: at most five primes | [five-primes](https://github.com/Anchen-AI4Math/prove2me_workspace/blob/main/missions/five-primes/status.md) |
| Weak Goldbach | [weak-goldbach](https://github.com/Anchen-AI4Math/prove2me_workspace/blob/main/missions/weak-goldbach/status.md) |
| Elementary number theory textbook (proposal) | [nt-textbook-proposal](https://github.com/Anchen-AI4Math/prove2me_workspace/blob/main/missions/nt-textbook-proposal/DRAFT.md) |
| Distinct prime polynomial record search | [prime-polynomials](https://github.com/Anchen-AI4Math/prove2me_workspace/blob/main/missions/prime-polynomials/status.md) |
| Equal sums of two squares: parametrization and infinite families | [two-squares](https://github.com/Anchen-AI4Math/prove2me_workspace/blob/main/missions/two-squares/status.md) |
| Zeta(7) irrationality research attempt | [zeta7](https://github.com/Anchen-AI4Math/prove2me_workspace/blob/main/missions/zeta7/status.md) |
| Zeta(9) irrationality research | [zeta9](https://github.com/Anchen-AI4Math/prove2me_workspace/blob/main/missions/zeta9/status.md) |
| Zudilin: one of zeta(5,7,9,11) is irrational | [zudilin](https://github.com/Anchen-AI4Math/prove2me_workspace/blob/main/missions/zudilin/explanation_reduction.md) |
| Pi irrationality measure: OpenAI exponent-two campaign entry | [pi-irrationality-measure](https://github.com/Anchen-AI4Math/prove2me_workspace/blob/main/missions/pi-irrationality-measure/status.md) |

### 分析

| 课题 | 进展入口 |
| --- | --- |
| Irrationality of Euler gamma | [euler-gamma](https://github.com/Anchen-AI4Math/prove2me_workspace/blob/main/missions/euler-gamma/SESSION-CHECKPOINT.md) |

### 概率

| 课题 | 进展入口 |
| --- | --- |
| The Bunkbed conjecture is false | [bunkbed](https://github.com/Anchen-AI4Math/prove2me_workspace/blob/main/missions/bunkbed/status.md) |
| Zipf distribution: finite laws and infinite extension | [zipf](https://github.com/Anchen-AI4Math/prove2me_workspace/blob/main/missions/zipf/status.md) |

### 逻辑

| 课题 | 进展入口 |
| --- | --- |
| Fast-growing hierarchies above epsilon-zero: feasibility | [fgh-scout](https://github.com/Anchen-AI4Math/prove2me_workspace/blob/main/missions/fgh-scout/FEASIBILITY-REPORT.md) |

### 组合数学

| 课题 | 进展入口 |
| --- | --- |
| Binary strings with no adjacent ones | [no-adjacent](https://github.com/Anchen-AI4Math/prove2me_workspace/blob/main/missions/no-adjacent/status.md) |
| Snaky in 21 Maker moves | [snaky-21](https://github.com/Anchen-AI4Math/prove2me_workspace/blob/main/missions/snaky-21/status.md) |

### 近似算法

| 课题 | 进展入口 |
| --- | --- |
| Karmarkar-Karp II: geometric grouping and residual LP rounding | [kk-bin-packing](https://github.com/Anchen-AI4Math/prove2me_workspace/blob/main/missions/kk-bin-packing/status.md) |

### 算法

| 课题 | 进展入口 |
| --- | --- |
| 3SUM: sharp binomial tail and exponent 1.999017 | [3sum-sharp-tail](https://github.com/Anchen-AI4Math/prove2me_workspace/blob/main/missions/3sum-sharp-tail/status.md) |
| 3SUM: quartic switch and exponent 1.960614 | [3sum-1960614](https://github.com/Anchen-AI4Math/prove2me_workspace/blob/main/missions/3sum-1960614/status.md) |

### Prove2Me 公开贡献

以下条目直接链接公开的平台证明；不表示整个所属任务已经完成。

| 课题 | 本次贡献与验证范围 |
| --- | --- |
| [Shor：Polyak 收敛、速率与 Fejer 分析](https://prove2.me/missions/72b6c65f-d58c-4552-a22b-c94a95f07884) | 主定理 Proved，7/7 里程碑完成。本轮新增五项里程碑证明及次梯度有界性引理，并为此前已证明的主定理补充真实依赖归约；七次提交 ACCEPTED，源码与依赖路径已核验。[公开贡献与署名索引](contributions/shor-polyak-fejer/index.json) |
| [准 Fejer、非精确 FBF 与原始—对偶收敛](https://prove2.me/theorems/3524d2ee-fc02-4016-8a0c-fa4624f408b7) | 主定理 3.1（含两项一致单调性强收敛结论）及全部 8 个任务里程碑已证明。九项形式化提交 ACCEPTED，源码与真实依赖已核验；复用既有 GradErrors 引理。[公开贡献索引](contributions/quasi-fejer-opial/index.json) |

| [BBD-tree ANN：几何计数引理](https://prove2.me/missions/ec4a6855-4424-44b2-aa7d-8554d2c274be) | [矩形直径](https://prove2.me/theorems/20fe6f3f-1f68-46b8-9c3f-d13b96cd44f3)与[开球相交盒子计数](https://prove2.me/theorems/612c0a31-3699-4a67-bdc7-3f0e595fcb76)两项提交 ACCEPTED；本次核验里程碑 3/6，根任务仍 Open，尚无连接到根的证明归约。[公开贡献索引](contributions/bbd-ann/index.json) |

| [差分隐私：VC 维数误差下界](https://prove2.me/theorems/76a1cb7d-7a8a-45ea-a8ea-f916e463eff4) | 根定理 Proved，3/3 里程碑完成；2 项提交 ACCEPTED，提交源码与根依赖已核验。[公开贡献索引](contributions/private-release-vc/index.json) |
| [网络巡检：均衡检测率与防守策略](https://prove2.me/theorems/2c212a8b-c3df-4cd8-8a63-4c899a3f4363) | 根定理 Proved，8/8 里程碑完成；6 项提交 ACCEPTED，提交源码与根依赖已核验。[公开贡献索引](contributions/network-inspection/index.json) |

| [奇数素数和：23 → 21 → 19](https://prove2.me/missions/276f36e4-c119-430a-8ba3-94ec566f6249) | campaign 已认证 19；根定理 Proved、4/4 里程碑完成，根提交 ACCEPTED；源文件、实际依赖路径及零开放叶子已核验。已有输入未作完整独立复验，目标 3 仍开放。[公开贡献索引](contributions/odd-goldbach/index.json) |

## 如何理解进展

研究阶段与验证状态分开记录：

| 维度 | 可用状态 |
| --- | --- |
| 研究阶段 | 探索中、证明中、形式化中、成果归档、暂停 |
| 验证状态 | 实验观察、纸面论证、Lean 检查、独立复验 |
| 发表状态 | 未投稿、已投稿、评审中、已发表 |

只有明确的证据才能支持相应状态。平台接受记录、Lean 构建和论文发表分别注明来源；不从课题名称推断完成情况。本次整理仅核对公开导航与路径，没有重新运行各课题证明。

## 维护方法

默认 agent 收尾维护流程见 [MAINTENANCE.md](MAINTENANCE.md)。该流程维护组织主页与本目录，不更新个人主页。

1. 新建独立课题仓库时，在上方仓库表添加一行，链接到其 README 和验证记录。
2. 共享工作区新增课题时，更新工作区 `missions/index.json`，并同步本目录的课题表与 [catalog.json](catalog.json)。
3. 每个课题在自己的仓库维护状态、下一步工作和证据；总目录保持导航简洁。
4. 仓库迁移后更新入口链接；暂停的课题保留入口并在源状态文档注明。

建议相关仓库使用 `ai4math`，并按实际内容添加 `lean4`、`formal-verification`、`number-theory` 或 `algorithms` 等 Topics。

## 索引来源

- 整理日期：2026-10-17。
- 收录工作区课题：24 个。
- [固定版本的原始课题索引](https://github.com/Anchen-AI4Math/prove2me_workspace/blob/d4934b2df43c0d63150a3b0348d3084e5e04bd4a/missions/index.json)。
- 课题状态链接指向 `main`，随源仓库更新；[catalog.json](catalog.json) 保存本次收录清单和来源提交。
