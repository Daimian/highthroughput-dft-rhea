# 调研：用 VASP + SQS 超胞计算高熵合金弹性常数

[English](vasp-elastic-sqs-hea-research.md) | 中文

> 调研日期：2026-11-23
> 背景：本仓库用 EMTO-CPA 算完了 1598 个 BCC 难熔高熵合金的弹性常数。本文调研用 VASP 做补充或验证时的建胞方法、计算方法和现成工具。
> 姊妹篇：[单元素立方晶体的 VASP 弹性常数流程](vasp-elastic-cubic-elements-research.zh.md)

VASP 处理不了 CPA 那种"平均原子"，只能拿一个有限大小、原子真实排布的超胞去模拟无序合金。所以流程分两步：先用 **SQS**（特殊准随机结构，一种排布尽量接近完全随机的超胞）建胞，再算弹性常数。

## 一、整体流程

```
SQS 超胞（如 4×4×4 BCC = 128 原子）
  → 弛豫：体积 + 原子位置，保持立方外形
  → 对晶胞施加 6 种独立应变 × 4 个大小（±0.5%、±1%），每个都弛豫原子（ISIF=2）
  → 用应力-应变线性拟合得到 21 个 Cij（SQS 没有对称性）
  → 投影回立方：得到 C11 / C12 / C44
  → Born 稳定性判据、VRH 平均（直接用现有的 elastic_analysis.py）
```

### 1. 建胞：SQS 工具

| 工具 | 特点 |
|---|---|
| [sqsgenerator](https://github.com/dgehringer/sqsgenerator) | 用 Warren-Cowley 短程序参数衡量随机程度，核心是 C++，支持 OpenMP/MPI，有 Python API，能接 ase/pymatgen。可以 `pip` 或 conda 安装，MIT 许可。**多组元首选** |
| [icet](https://icet.materialsmodeling.org/advanced_topics/sqs_generation.html) `generate_sqs` / `generate_sqs_from_supercells` | 基于 cluster space 做模拟退火。后一个函数可以指定超胞形状（比如固定为立方 4×4×4） |
| ATAT `mcsqs` | 老牌工具，文献里用得最多。[SimplySQS](https://arxiv.org/pdf/2510.18020)（代码在 [bracerino/atat-sqs-gui](https://github.com/bracerino/atat-sqs-gui)）在它外面包了一层自动化、可复现的流程 |
| [High-Entropy-Alloys](https://asif-iqbal-bhatti.github.io/High-Entropy-Alloys/) | 面向高熵合金的脚本合集，包括多组元 SQS 生成、mcsqs 转 POSCAR，但不算弹性常数 |

和本仓库数据直接相关的两点：
- **成分取整**：CSV 里是任意原子百分比（比如 W91Re9）。128 原子时每个原子约 0.78 at%，必须取整，取整误差要记录下来。
- **超胞用立方外形**（常规胞 n×n×n），这样晶轴和立方轴对齐，后面投影最简单。

### 2. 算弹性常数：两条路

**A. VASP 内置有限差分**：`IBRION=6, ISIF=3, NFREE=4, POTIM=0.015`（[VASP wiki: IBRION](https://vasp.at/wiki/IBRION)）
- 一次计算就能得到刚性离子部分（`SYMMETRIZED ELASTIC MODULI`）和离子弛豫贡献（`ELASTIC MODULI CONTR FROM IONIC RELAXATION`）。
- **但它会顺带算完整的离子 Hessian 矩阵**。128 原子 × 3 个方向 × NFREE 次位移，相当于几百上千次单点计算，对 SQS 太贵。适合 2 原子纯元素胞，用来做基准。
- 坑：OUTCAR 的 Voigt 顺序是 XX YY ZZ XY YZ ZX，和标准的 4=yz、5=xz、6=xy 不一样，需要重排。另外结果对 POTIM、ENCUT、smearing 都比较敏感（[论坛讨论](https://vasp.at/forum/viewtopic.php?p=18434)）。

**B. 显式应变 + 应力-应变拟合（SQS 推荐这条）**
- 6 种应变 × 4 个大小 = 24 个计算，加上 1 个参考态，每个都用 `ISIF=2` 弛豫原子。SQS 里内部弛豫的贡献不小，这一步不能省。HEA 文献里常见的就是这种 ±0.5%、±1%、每个合金 25 个计算的做法（[参考](https://par.nsf.gov/servlets/purl/10179123)）。
- 拟合要减去参考态的残余应力（`eq_stress`），这样能消掉 Pulay 应力的影响。

### 3. 投影回立方

SQS 的弹性张量严格说是三斜的（Tasnádi 等，[PRB 85, 144112](https://link.aps.org/doi/10.1103/PhysRevB.85.144112)）。在轴对齐的立方超胞里，最近的立方张量就是分组平均：

- C11 = (C11+C22+C33)/3
- C12 = (C12+C13+C23)/3
- C44 = (C44+C55+C66)/3

他们还发现，这个立方投影随 SQS 尺寸收敛得比原始张量快。另外 [Caro](https://arxiv.org/pdf/1408.1219) 指出，这个投影在晶轴没对齐时会有问题，所以超胞要保持立方外形。

## 二、现成的 GitHub / 软件

| 项目 | 方法 | 适合干什么 |
|---|---|---|
| **pymatgen** elasticity 模块（`DeformedStructureSet` + `ElasticTensor.from_independent_strains(..., vasp=True)`，[文档](https://pymatgen.org/pymatgen.core.elasticity.html)） | 应力-应变 | **最推荐的底层库**。只负责生成形变结构和拟合，提交作业用自己的 Slurm 脚本。`vasp=True` 会处理 VASP 的单位（kBar）和应力符号 |
| [atomate2 `ElasticMaker`](https://materialsproject.github.io/atomate2/reference/atomate2.vasp.flows.elastic.ElasticMaker.html) | 应力-应变（Materials Project 的标准流程） | 全自动，但需要 jobflow 加数据库这套基础设施。默认会按对称性减少形变数（`sym_reduce` 开着，`symprec=0.1`），对 SQS 要确认它不会误判对称性。有人反映结果和 MP 网站上的值对不上（[matsci 帖子](https://matsci.org/t/use-the-atomate2-elastic-workflow-to-reproduce-the-elastic-constants-given-on-next-gen-materialsproject-org/58589)） |
| [ElasTool](https://github.com/gmp007/elastool)（[文档](https://zhongliliu.github.io/elastool)） | 应力-应变，也支持有限温度 | 自动化的 VASP 流程，能接 ELATE 做可视化，可以 pip 安装 |
| [FPTE](https://github.com/MahdiDavari/FPTE) | 应力-应变，可以用 AIMD 算有限温度 | 想算温度相关的弹性常数时可以看看 |
| [elastic-vasp](https://anaconda.org/conda-forge/elastic-vasp) | 能量-应变 | 只支持 VASP |
| VASPKIT（[论文](https://arxiv.org/pdf/1908.08269)） | 能量-应变 / 应力-应变 | 交互式菜单，上手最快，但不太适合批量脚本化。具体任务号以 vaspkit.com 为准（未核实） |
| [MechElastic](https://ar5iv.labs.arxiv.org/html/2012.04758) | 只做后处理 | 输入 Cij，输出各种力学量 |
| httk | 带 SQS 三斜张量对称化 | 文献里提到它实现了自动算弹性常数（[来源](https://arxiv.org/pdf/2111.01111)），代码未核实 |

**没有找到一个现成仓库能把"SQS 建胞 → VASP 弹性常数 → 立方投影"全部串起来**，HEA 这一块需要自己拼。最省事的组合是：**sqsgenerator（建胞）+ pymatgen（形变和拟合）+ 现有的 `jobs/` Slurm 作业数组 + `elastic_analysis.py`（导出力学量）**，基本只要写一个生成器和一个解析器。

## 三、INCAR 要点（应变胞，路线 B）

```
PREC = Accurate ; ENCUT ≈ 1.3×ENMAX（所有计算保持一致）
ISMEAR = 1 ; SIGMA = 0.2        # 金属，Methfessel-Paxton
EDIFF = 1E-7                    # 应力对电子收敛很敏感
IBRION = 2 ; ISIF = 2 ; NSW = 100 ; EDIFFG = -1E-3
ISYM = 0 ; LREAL = .FALSE.
```

- 赝势用带半芯态的版本：Ti_sv、Zr_sv、Hf_pv、V_sv、Nb_sv、Ta_pv、Mo_pv、W_pv、Re_pv（VASP 推荐的就是这些）。
- 128 原子胞的晶格常数大约 13 Å，k 点 3×3×3 到 4×4×4 起步，要做收敛测试。

## 四、成本评估与建议

128 原子 × 25 个计算 × 1598 个合金，算力上不现实。建议：

1. **先拿 2 原子纯 W/Mo/Nb 胞跑 IBRION=6**，和实验值对照，把参数定下来（见姊妹篇）。
2. **挑 20–50 个代表性合金跑 SQS**，比如覆盖不同 VEC、含 Hf 的角落、那 12 个 C′≤0 的合金。用来验证 EMTO-CPA 的趋势，尤其是低 VEC 区 C′ 的符号。
3. 如果要全库规模，就得考虑机器学习势（atomate2 有 forcefield 版本的 `ElasticMaker`，默认用 CHGNet），用 VASP 那批数据做基准。
