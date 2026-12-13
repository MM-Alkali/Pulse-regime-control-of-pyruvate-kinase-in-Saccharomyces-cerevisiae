# Pulse-regime control of pyruvate kinase in *Saccharomyces cerevisiae*

Code and data for the figures and simulations in:

> Muawiya, M.A. *et al.* (2026) *[title]*. **[journal]**. doi: [to be assigned]

Single-pulse (SP) and repetitive-pulse (RP) glucose perturbation of glucose-limited
*S. cerevisiae* chemostats under aerobic and anaerobic conditions, combining physiology,
metabolomics, quantitative proteomics, dynamic flux balance analysis (dFBA) and a
Cdc19-GFP reporter strain. The repository holds the MATLAB dFBA pipeline, the R scripts
that generate every data figure, and the processed data each one reads.

---

## Which script makes which figure

| Figure | Panels | Script | Output file |
|---|---|---|---|
| Fig. 4 | A–E | `figures/Figure4_panels.R` | `Fig4a_PCA`, `Fig4b_pulse_response`, `Fig4c_oxygen_response`, `Fig4d_modules`, `Fig4e_categories` |
| Fig. 5 | A–D | `figures/Figure5_panels.R` | `Fig5a`–`Fig5d` |
| Fig. 6 | A, B | `dfba/Run.m` | `Main_Comparison_SP_RP.png` (panels extracted at assembly) |
| Fig. 6 | C–E | `figures/CDC19_GFP_MFI.R` | `CDC19_GFP_MFI_75s`, `_150s`, `_300s` |
| Fig. S2–S3 | model validation | `dfba/Run.m` | `Supplementary_Model_Validation_*.png`, one per condition |
| Fig. S4 | PYK sensitivity, 0–100% | `dfba/Run.m` | `PYK_Sensitivity_Aerobic.png`, `PYK_Sensitivity_Anaerobic.png` |
| Fig. S5 | flux variability analysis | `dfba/Run.m` | `FVA_Combined.png` |
| Fig. S6 | PCA loadings, PC1 and PC2 | `figures/Figure4_panels.R` | `FigS_PCA_loadings` |

`Run.m` is self-contained: one run produces every MATLAB figure in the table above.
The R scripts are independent of it and of each other, and can be run in any order.

Figures 1–3 are instrument traces and offline analytics plotted from the raw
fermentation logs; those logs are in `data/physiology/` and are not scripted here.

Each script writes one file per panel, as PDF (vector, for assembly) and 600 dpi PNG,
into `output/`. Panel letters are added at assembly, not by the scripts.

---

## Repository layout

```
├── dfba/                       MATLAB dFBA pipeline
│   └── Run.m                   entry point — runs all four conditions
├── figures/                    R scripts, one per figure
│   ├── Figure4_panels.R
│   ├── Figure5_panels.R
│   └── CDC19_GFP_MFI.R
├── data/
│   ├── proteomics/
│   │   ├── C_Lim.csv           2,083 proteins × 12 samples, carbon limitation
│   │   └── Functional_Groups.xlsx   one sheet per functional category
│   ├── metabolomics/
│   │   └── enzyme_abundance.csv     glycolytic enzymes, 12 replicate columns
│   ├── flow_cytometry/
│   │   └── cdc19_gfp_mfi.csv   MFI per run and state, three pulse periods
│   └── physiology/             fermentation logs, offline analytics
└── output/                     generated figures and CSVs (not committed)
```

---

## Requirements

**R** 4.3 or later, with `data.table`, `tidyverse` (dplyr, tidyr, ggplot2, purrr,
tibble), `readxl`, `patchwork`, `ggrepel`, `scales`.

```r
install.packages(c("data.table", "tidyverse", "readxl", "patchwork", "ggrepel", "scales"))
```

**MATLAB** R2023b or later, with:

- [COBRA Toolbox](https://opencobra.github.io/) v3.0
- [GLPK](https://www.gnu.org/software/glpk/), or any LP solver COBRA supports
- Statistics and Machine Learning Toolbox
- yeast-GEM (version used: `[fill in]`)

Exact versions this analysis was run under are in `SESSIONINFO.md`.

---

## Running it

Paths in every script are relative to the repository root. Set the working directory
there once — open `paper-figures.Rproj`, or `setwd("/path/to/this/repo")` — then:

```r
source("figures/Figure4_panels.R")     # Fig. 4A–E, Fig. S6
source("figures/Figure5_panels.R")     # Fig. 5A–D
source("figures/CDC19_GFP_MFI.R")      # Fig. 6C–E
```

Each script begins with `rm(list = ls())` and stops with a directory listing if an
input file is missing, so a wrong working directory fails immediately rather than
silently plotting stale objects left in the session.

For the dFBA, in MATLAB:

```matlab
cd dfba
Run
```

That single call does all of it: loads yeast-GEM, simulates all four conditions over a
150 s pulse cycle, runs the PYK sensitivity sweep from 0 to 100% of theoretical capacity,
performs FVA at 95% of optimal growth, generates every MATLAB figure listed above, and
writes figures and CSV summaries to `../output/`. Expect `[runtime]` on a desktop machine.

Place the experimental data files in `data/` before running — `Run.m` reads them for the
model-validation figures and stops if they are absent.

---

## dFBA model and constraints

Pyruvate kinase (Cdc19) capacity is the single manipulated constraint: held at 60% of
theoretical capacity during the anaerobic feed phase, unconstrained aerobically. The
60% value is the optimum identified by the sensitivity sweep, not an assumption.

| Condition | PYK constraint | PYK flux (mmol/gDW/h) | PDC/PYK | Ethanol yield (mol/mol) | µ (h⁻¹) |
|---|---|---|---|---|---|
| Anaerobic SP | 60% | 57–75 | ~100% | 2.0 | ~0 |
| Anaerobic RP | 60% | 64–66 | ~100% | 2.0 | ~0 |
| Aerobic SP | unconstrained | ~13 | ~5% | 0 | 0.45 |
| Aerobic RP | unconstrained | ~13 | ~5% | 0 | 0.45 |

FVA confirms that PYK does not uniquely constrain flux aerobically, where respiration
provides an alternative pyruvate sink (Fig. S5).

---

## Notes on the data

**`enzyme_abundance.csv`** carries twelve replicate abundance columns (four conditions
× three biological replicates). `Figure5_panels.R` computes all means, fold changes and
paired *t*-tests from those replicate columns directly. Any precomputed summary column
in the file is not used and should not be relied on.

**Functional-group assignment.** `Figure4_panels.R` joins `C_Lim.csv` to
`Functional_Groups.xlsx` on UniProt accessions harvested from every identifier-like
column in the workbook, because the identifier columns differ between sheets. Roughly
1,090 of the 2,083 quantified proteins carry an assignment; the remainder are plotted as
`unassigned`. Glycolysis, the smallest group, resolves to 12 enzymes, of which 10 were
quantified with measurable variation.

**Statistics.** Paired two-tailed Student's *t*-tests throughout, n = 3 biological
replicates, df = 2. Proteomic contrasts are Benjamini–Hochberg-corrected within each
contrast. Flow-cytometry contrasts are Holm-corrected within two families: the three
induction contrasts (DSS vs SS1) across pulse periods, and the six post-release
contrasts (SS2 vs DSS and SS2 vs SS1) across pulse periods.

**Colour.** All figures use the Okabe-Ito palette and were checked for deuteranopia and
protanopia separation. Condition colours are fixed across every figure:
SSAe `#56B4E9`, DSSAe `#0072B2`, SSAn `#E69F00`, DSSAn `#D55E00`.

---

## Licence

[MIT / CC-BY-4.0 — choose one and add the LICENSE file]

## Contact

Muawiya Muhammad Alkali — muawiyamuhd@mail.ecust.edu.cn
State Key Laboratory of Bioreactor Engineering, East China University of Science and Technology
