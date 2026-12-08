# 调研：单元素立方晶体的 VASP 弹性常数流程

[English](vasp-elastic-cubic-elements-research.md) | 中文

> 调研日期：2026-11-23
> 范围：不考虑超胞，只算单元素 BCC/FCC 立方晶体（比如本仓库的九个元素 Ti、Zr、Hf、V、Nb、Ta、Mo、W、Re）。
> 姊妹篇：[用 VASP + SQS 超胞计算高熵合金弹性常数](vasp-elastic-sqs-hea-research.zh.md)

**结论**：单元素立方晶体不需要额外的 GitHub 工具，VASP 自带的功能一次计算就能出完整的 Cij。现成框架也有，但对这种情况有点大材小用。下面按简单程度排了三条路。

## 路线 1：纯 VASP，`IBRION=6`（推荐）

一个 2 原子的 BCC 常规胞（或 4 原子 FCC 常规胞），一次计算。

**POSCAR**（以 W 为例，晶格常数换成先弛豫好的平衡值）：

```
W bcc
1.0
 3.172 0 0
 0 3.172 0
 0 0 3.172
W
2
Direct
0 0 0
0.5 0.5 0.5
```

**INCAR**：

```
PREC   = Accurate
ENCUT  = 520          # ≥1.3×ENMAX；计算中晶胞会变形，截断能低会带来 Pulay 应力误差
EDIFF  = 1E-8
ISMEAR = 1 ; SIGMA = 0.1
IBRION = 6 ; ISIF = 3
NFREE  = 4 ; POTIM = 0.015    # 应变 ±1.5% 和 ±3%；也可以用 NFREE=2
LREAL  = .FALSE.
```

- **KPOINTS**：金属要很密，2 原子 BCC 胞从 Γ 中心 21×21×21 起步做收敛测试。弹性常数对 k 点比能量敏感得多（[论坛案例](https://vasp.at/forum/viewtopic.php?p=17946)）。
- **读结果**：在 OUTCAR 里找 `TOTAL ELASTIC MODULI (kBar)`，除以 10 换成 GPa。
  - 顺序是 XX YY ZZ XY YZ ZX，和标准 Voigt 顺序不同。不过立方晶体的 C44=C55=C66，所以顺序不影响结果。
  - 单元素 BCC/FCC 里每个原子都在反演中心上，离子弛豫贡献为零，所以刚性离子部分就等于最终结果，也可以用来自检。
- **先决条件**：先用 EOS 拟合或 `ISIF=3` 把晶格常数弛豫到零压。残余应力会让结果有偏差。
- 方法说明见 [VASP wiki: IBRION](https://vasp.at/wiki/IBRION) 和 [Phonons from finite differences](https://vasp.at/wiki/Phonons_from_finite_differences)。

## 路线 2：能量-应变法，和本仓库的 EMTO 流程是同一套物理

`elastic_analysis.py` 用的就是这个方法：B 从 EOS 来，C′ 用正交体积守恒畸变，C44 用单斜畸变，拟合 E = a2·δ² + a0。在 VASP 里完全可以照搬：

| 量 | 畸变矩阵（施加到立方胞上） | 关系 |
|---|---|---|
| B | 等比缩放体积，7–11 个点 | 拟合 EOS |
| C′=(C11−C12)/2 | diag(1+δ, 1−δ, 1/(1−δ²)) | ΔE = 2V·C′·δ² |
| C44 | [[1,δ,0],[δ,1,0],[0,0,1/(1−δ²)]] | ΔE = 2V·C44·δ² |

δ 取 0 到 0.05，大约 6 个点，每个都是单点计算（单元素不用弛豫原子）。再由 C11 = B + 4C′/3、C12 = B − 2C′/3 得到 C11 和 C12。

好处有两个：

- 能量比应力收敛得快，对截断能和 k 点没那么敏感。
- 和 EMTO 的结果是一一对应的，**可以直接用来验证 1598 个 EMTO 结果的端元**。`_robust_distortion_fit` 的逻辑基本可以照搬。

## 路线 3：现成框架

| 项目 | 说明 |
|---|---|
| [jochym/Elastic](https://www.github.com/jochym/Elastic)（[文档](https://elastic.readthedocs.io/hotfix/usage.html)，`pip install elastic`） | ASE 的扩展，会根据晶系对称性生成最少的形变胞，算完再拟合 Cij。有命令行工具，可以先生成 VASP 输入、算完再统一处理，单元素用起来最轻量 |
| pymatgen + [atomate2 `ElasticMaker`](https://materialsproject.github.io/atomate2/reference/atomate2.vasp.flows.elastic.ElasticMaker.html) | Materials Project 的标准流程（6 种应变 × 4 个大小）。纯元素在 MP 上都有现成的弹性张量，可以直接对比。缺点是要搭 jobflow 那一套 |
| [dpgen autotest elastic](https://docs.deepmodeling.com/projects/dpgen/en/latest/autotest/property/properties/Elastic-get-started-and-input-examples.html) | 支持 VASP。先弛豫，再按 `norm_deform`/`shear_deform`（默认都是 1e-2）施加应变，输出 Cij、Bv、Gv、Ev。依赖 dpdispatcher，比较重 |
| [vasp_manager](https://github.com/dgaines2/vasp_manager) | 有一个 elastic 模式，底层用的就是 VASP 内置的 `IBRION=6`。输入文件未核实 |
| [ElasTool](https://github.com/gmp007/elastool)、VASPKIT | 应力-应变自动化。VASPKIT 是交互式菜单，算单个元素最快 |

## 建议

对九个元素，**用路线 1 主算、路线 2 交叉验证**就够了，不需要引入任何框架。几个要注意的地方：

- Ti、Zr、Hf 的 BCC 相在 0 K 力学不稳定，C′<0 是正常结果，和 EMTO 里看到的低 VEC 规律一致。
- Re 的基态是 HCP，算 BCC 的 Re 只是一个参考值。
