# Survey: VASP elastic-constant workflow for single-element cubic crystals

English | [中文](vasp-elastic-cubic-elements-research.zh.md)

> Date: 2026-11-23
> Scope: no supercells; only single-element BCC/FCC cubic crystals (e.g. this repository's nine elements Ti, Zr, Hf, V, Nb, Ta, Mo, W, Re).
> Companion note: [Elastic constants of high-entropy alloys with VASP + SQS supercells](vasp-elastic-sqs-hea-research.md)

**Conclusion**: single-element cubic crystals need no extra GitHub tooling. VASP's built-in functionality gives the full Cij in one run. Existing frameworks also work but are overkill here. Three routes, ordered by simplicity:

## Route 1: plain VASP, `IBRION=6` (recommended)

One 2-atom BCC conventional cell (or 4-atom FCC conventional cell), one run.

**POSCAR** (W as an example; replace the lattice constant with the pre-relaxed equilibrium value):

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

**INCAR**:

```
PREC   = Accurate
ENCUT  = 520          # ≥1.3×ENMAX; the cell is deformed during the run, a low cutoff causes Pulay-stress errors
EDIFF  = 1E-8
ISMEAR = 1 ; SIGMA = 0.1
IBRION = 6 ; ISIF = 3
NFREE  = 4 ; POTIM = 0.015    # strains of ±1.5% and ±3%; NFREE=2 also works
LREAL  = .FALSE.
```

- **KPOINTS**: metals need a dense mesh. For a 2-atom BCC cell, start from a Γ-centred 21×21×21 and test convergence. Elastic constants are much more sensitive to k-points than energies ([forum case](https://vasp.at/forum/viewtopic.php?p=17946)).
- **Reading the result**: look for `TOTAL ELASTIC MODULI (kBar)` in OUTCAR and divide by 10 for GPa.
  - The order is XX YY ZZ XY YZ ZX, which differs from standard Voigt order. For a cubic crystal C44=C55=C66, so the order does not affect the result.
  - In elemental BCC/FCC every atom sits on an inversion centre, so the ionic-relaxation contribution is zero and the clamped-ion part equals the final result. This doubles as a self-check.
- **Prerequisite**: relax the lattice constant to zero pressure first (EOS fit or `ISIF=3`). Residual stress biases the result.
- Method references: [VASP wiki: IBRION](https://vasp.at/wiki/IBRION) and [Phonons from finite differences](https://vasp.at/wiki/Phonons_from_finite_differences).

## Route 2: energy-strain, the same physics as this repository's EMTO workflow

`elastic_analysis.py` uses exactly this method: B from the EOS, C′ from an orthorhombic volume-conserving distortion, C44 from a monoclinic one, fitting E = a2·δ² + a0. It carries over directly to VASP:

| Quantity | Distortion matrix (applied to the cubic cell) | Relation |
|---|---|---|
| B | Uniform volume scaling, 7–11 points | EOS fit |
| C′=(C11−C12)/2 | diag(1+δ, 1−δ, 1/(1−δ²)) | ΔE = 2V·C′·δ² |
| C44 | [[1,δ,0],[δ,1,0],[0,0,1/(1−δ²)]] | ΔE = 2V·C44·δ² |

Take δ from 0 to 0.05, about 6 points, each a single-point calculation (no atomic relaxation needed for an element). Then C11 = B + 4C′/3 and C12 = B − 2C′/3.

Two advantages:

- Energies converge faster than stresses and are less sensitive to cutoff and k-points.
- It maps one-to-one onto the EMTO results, so it **can directly validate the end members of the 1598 EMTO results**. The logic of `_robust_distortion_fit` can largely be reused.

## Route 3: existing frameworks

| Project | Notes |
|---|---|
| [jochym/Elastic](https://www.github.com/jochym/Elastic) ([docs](https://elastic.readthedocs.io/hotfix/usage.html), `pip install elastic`) | ASE extension that generates the minimal set of deformed cells for the crystal's symmetry and fits Cij afterwards. Has a command-line tool for generating VASP inputs and processing results in batch; the lightest option for elements |
| pymatgen + [atomate2 `ElasticMaker`](https://materialsproject.github.io/atomate2/reference/atomate2.vasp.flows.elastic.ElasticMaker.html) | Materials Project standard workflow (6 strains × 4 magnitudes). MP already has elastic tensors for the pure elements for direct comparison. Downside: needs the jobflow stack |
| [dpgen autotest elastic](https://docs.deepmodeling.com/projects/dpgen/en/latest/autotest/property/properties/Elastic-get-started-and-input-examples.html) | Supports VASP. Relaxes first, then applies strains set by `norm_deform`/`shear_deform` (both default to 1e-2), and outputs Cij, Bv, Gv, Ev. Depends on dpdispatcher; fairly heavy |
| [vasp_manager](https://github.com/dgaines2/vasp_manager) | Has an elastic mode built on VASP's own `IBRION=6`. Input files not verified |
| [ElasTool](https://github.com/gmp007/elastool), VASPKIT | Stress-strain automation. VASPKIT's interactive menus are the quickest for a single element |

## Recommendations

For the nine elements, **Route 1 as the main calculation and Route 2 as a cross-check** is sufficient; no framework is needed. Points to watch:

- BCC Ti, Zr and Hf are mechanically unstable at 0 K, so C′<0 is the expected result, consistent with the low-VEC pattern seen in EMTO.
- Re's ground state is HCP; BCC Re is only a reference value.
