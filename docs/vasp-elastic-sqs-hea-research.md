# Survey: elastic constants of high-entropy alloys with VASP + SQS supercells

English | [中文](vasp-elastic-sqs-hea-research.zh.md)

> Date: 2026-11-23
> Background: this repository has computed the elastic constants of 1598 BCC refractory high-entropy alloys with EMTO-CPA. This note surveys how to build cells, which calculation methods to use, and which existing tools are available for complementing or validating those results with VASP.
> Companion note: [VASP elastic-constant workflow for single-element cubic crystals](vasp-elastic-cubic-elements-research.md)

VASP cannot represent the "average atom" of CPA. A disordered alloy has to be modelled by a finite supercell with an explicit arrangement of atoms. The workflow therefore has two steps: build the cell as an **SQS** (special quasirandom structure, a supercell whose arrangement mimics a fully random alloy as closely as possible), then compute the elastic constants.

## 1. Overall workflow

```
SQS supercell (e.g. 4×4×4 BCC = 128 atoms)
  → relax volume + atomic positions, keeping the cubic cell shape
  → apply 6 independent strains × 4 magnitudes (±0.5%, ±1%), relaxing atoms in each (ISIF=2)
  → linear stress-strain fit gives 21 Cij (an SQS has no symmetry)
  → project back to cubic: C11 / C12 / C44
  → Born stability criteria, VRH averages (reuse the existing elastic_analysis.py)
```

### 1.1 Building the cell: SQS tools

| Tool | Notes |
|---|---|
| [sqsgenerator](https://github.com/dgehringer/sqsgenerator) | Measures randomness with Warren-Cowley short-range-order parameters. C++ core with OpenMP/MPI, Python API that works with ase/pymatgen. Install via `pip` or conda; MIT licence. **First choice for many components** |
| [icet](https://icet.materialsmodeling.org/advanced_topics/sqs_generation.html) `generate_sqs` / `generate_sqs_from_supercells` | Simulated annealing over a cluster space. The second function lets you fix the supercell shape (e.g. a cubic 4×4×4) |
| ATAT `mcsqs` | The long-established tool and the most common in the literature. [SimplySQS](https://arxiv.org/pdf/2510.18020) (code at [bracerino/atat-sqs-gui](https://github.com/bracerino/atat-sqs-gui)) wraps it in an automated, reproducible workflow |
| [High-Entropy-Alloys](https://asif-iqbal-bhatti.github.io/High-Entropy-Alloys/) | Script collection for HEAs, including multi-component SQS generation and mcsqs-to-POSCAR conversion; does not compute elastic constants |

Two points that matter directly for this repository's data:
- **Composition rounding**: the CSV uses arbitrary atomic percentages (e.g. W91Re9). With 128 atoms each atom is about 0.78 at%, so compositions must be rounded, and the rounding error should be recorded.
- **Use a cubic supercell shape** (conventional cell n×n×n) so the cell axes align with the cubic axes; this makes the projection step trivial.

### 1.2 Computing elastic constants: two routes

**A. VASP's built-in finite differences**: `IBRION=6, ISIF=3, NFREE=4, POTIM=0.015` ([VASP wiki: IBRION](https://vasp.at/wiki/IBRION))
- A single run gives the clamped-ion part (`SYMMETRIZED ELASTIC MODULI`) and the ionic-relaxation contribution (`ELASTIC MODULI CONTR FROM IONIC RELAXATION`).
- **But it also computes the full ionic Hessian**: 128 atoms × 3 directions × NFREE displacements, i.e. hundreds to thousands of single-point calculations. Too expensive for an SQS; suited to 2-atom elemental cells as a benchmark.
- Pitfalls: OUTCAR uses the Voigt order XX YY ZZ XY YZ ZX, which differs from the standard 4=yz, 5=xz, 6=xy and must be reordered. Results are also fairly sensitive to POTIM, ENCUT and smearing ([forum thread](https://vasp.at/forum/viewtopic.php?p=18434)).

**B. Explicit strains + stress-strain fit (recommended for SQS)**
- 6 strains × 4 magnitudes = 24 calculations plus 1 reference, each relaxing atoms with `ISIF=2`. Internal relaxation contributes noticeably in an SQS and cannot be skipped. The ±0.5%, ±1%, 25-calculations-per-alloy protocol is common in the HEA literature ([reference](https://par.nsf.gov/servlets/purl/10179123)).
- Subtract the reference cell's residual stress (`eq_stress`) in the fit; this cancels Pulay stress.

### 1.3 Projecting back to cubic

Strictly speaking, the elastic tensor of an SQS is triclinic (Tasnádi et al., [PRB 85, 144112](https://link.aps.org/doi/10.1103/PhysRevB.85.144112)). For an axis-aligned cubic supercell, the closest cubic tensor is given by group averages:

- C11 = (C11+C22+C33)/3
- C12 = (C12+C13+C23)/3
- C44 = (C44+C55+C66)/3

They also found that this cubic projection converges faster with SQS size than the raw tensor. [Caro](https://arxiv.org/pdf/1408.1219) points out that the projection misbehaves when the axes are not aligned, which is another reason to keep the supercell cubic.

## 2. Existing GitHub projects / software

| Project | Method | Best for |
|---|---|---|
| **pymatgen** elasticity module (`DeformedStructureSet` + `ElasticTensor.from_independent_strains(..., vasp=True)`, [docs](https://pymatgen.org/pymatgen.core.elasticity.html)) | Stress-strain | **Recommended base library.** Only generates deformed structures and fits; job submission stays with your own Slurm scripts. `vasp=True` handles VASP's units (kBar) and stress sign |
| [atomate2 `ElasticMaker`](https://materialsproject.github.io/atomate2/reference/atomate2.vasp.flows.elastic.ElasticMaker.html) | Stress-strain (Materials Project standard workflow) | Fully automated, but needs the jobflow + database infrastructure. By default it reduces deformations by symmetry (`sym_reduce` on, `symprec=0.1`); for an SQS, make sure it does not misdetect symmetry. Users have reported results that differ from the values on the MP website ([matsci thread](https://matsci.org/t/use-the-atomate2-elastic-workflow-to-reproduce-the-elastic-constants-given-on-next-gen-materialsproject-org/58589)) |
| [ElasTool](https://github.com/gmp007/elastool) ([docs](https://zhongliliu.github.io/elastool)) | Stress-strain, also finite temperature | Automated VASP workflow, integrates with ELATE for visualisation, pip-installable |
| [FPTE](https://github.com/MahdiDavari/FPTE) | Stress-strain, finite temperature via AIMD | Worth a look for temperature-dependent elastic constants |
| [elastic-vasp](https://anaconda.org/conda-forge/elastic-vasp) | Energy-strain | VASP only |
| VASPKIT ([paper](https://arxiv.org/pdf/1908.08269)) | Energy-strain / stress-strain | Interactive menus, quickest to start with, less suited to batch scripting. Check vaspkit.com for the exact task codes (not verified) |
| [MechElastic](https://ar5iv.labs.arxiv.org/html/2012.04758) | Post-processing only | Takes Cij, outputs mechanical properties |
| httk | Includes symmetrisation of triclinic SQS tensors | A paper reports it automates elastic-constant calculations ([source](https://arxiv.org/pdf/2111.01111)); code not verified |

**No existing repository was found that chains "SQS generation → VASP elastic constants → cubic projection" end to end**; for HEAs this has to be assembled. The simplest combination is **sqsgenerator (cells) + pymatgen (deformations and fit) + the existing `jobs/` Slurm job arrays + `elastic_analysis.py` (mechanical properties)**, which mostly requires writing one generator and one parser.

## 3. INCAR essentials (strained cells, route B)

```
PREC = Accurate ; ENCUT ≈ 1.3×ENMAX (keep identical across all calculations)
ISMEAR = 1 ; SIGMA = 0.2        # metals, Methfessel-Paxton
EDIFF = 1E-7                    # stresses are sensitive to electronic convergence
IBRION = 2 ; ISIF = 2 ; NSW = 100 ; EDIFFG = -1E-3
ISYM = 0 ; LREAL = .FALSE.
```

- Use potentials with semicore states: Ti_sv, Zr_sv, Hf_pv, V_sv, Nb_sv, Ta_pv, Mo_pv, W_pv, Re_pv (these are VASP's recommended ones).
- A 128-atom cell has a lattice constant of about 13 Å; start from a 3×3×3 to 4×4×4 k-mesh and test convergence.

## 4. Cost and recommendations

128 atoms × 25 calculations × 1598 alloys is not feasible computationally. Recommended:

1. **Start with 2-atom elemental W/Mo/Nb cells using IBRION=6**, compare with experiment, and fix the parameters (see the companion note).
2. **Run SQS on 20–50 representative alloys**, e.g. covering different VEC, the Hf-containing corner, and the 12 alloys with C′≤0. Use them to validate the EMTO-CPA trends, especially the sign of C′ in the low-VEC region.
3. For library-wide coverage, consider machine-learned potentials (atomate2 has a force-field `ElasticMaker`, defaulting to CHGNet), benchmarked against the VASP subset.
