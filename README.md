# White matter microstructure becomes increasingly left-lateralized across the human lifespan

Numerical source data for the manuscript:

> **Hanekamp, S., Ray, K., Caron, B., Thavornfung, J., Flexwala, A., Mehboob, M. F., & Pestilli, F.**
> *White matter microstructure becomes increasingly left-lateralized across the human lifespan.*
> Department of Psychology and Department of Neuroscience, The University of Texas at Austin.

This repository holds the per-subject, per-tract values behind every main and supplementary figure and table in the paper. That covers fractional anisotropy (FA) and tract volume for each hemisphere, plus laterality indices (LI) for FA, mean diffusivity (MD) and volume. The data cover **1,605 healthy individuals aged 3 to 86 years** from four open datasets and **28 bilateral white matter tracts**.

---

## Table of contents

- [Study overview](#study-overview)
- [Key findings](#key-findings)
- [Repository contents](#repository-contents)
- [Data dictionary](#data-dictionary)
  - [Left/right hemisphere data](#1-hanekamp-numerical-source-data---all-l-and-r-datacsv)
  - [Laterality index data](#2-hanekamp-numerical-source-data---all-li-fa-datacsv)
  - [Tract names](#tract-names)
  - [Age bins](#age-bins)
- [Laterality index](#laterality-index)
- [Datasets](#datasets)
- [Processing pipeline](#processing-pipeline)
- [Statistical analyses](#statistical-analyses)
- [Quick start](#quick-start)
- [Notes and caveats](#notes-and-caveats)
- [Reproducibility and code](#reproducibility-and-code)
- [Citation](#citation)
- [Acknowledgements](#acknowledgements)
- [Contact](#contact)

---

## Study overview

Many studies have looked at hemispheric asymmetry in single tracts (most often the arcuate fasciculus), usually in small samples of fewer than 40 people and over a narrow age range. This study gives a population-scale, whole-brain picture of **white matter microstructural lateralization across nine decades of life**:

- **1,605 participants** aged 3 to 86 years (mean ≈ 36 years)
- **4 openly available datasets**: PING, HCP (s1200), HCP test–retest and Cam-CAN
- **28 bilateral tracts** (56 tracts per subject, roughly 90,000 tracts in total)
- Fully reproducible processing on the free cloud platform [brainlife.io](https://brainlife.io)

## Key findings

1. **The brain becomes more left-lateralized with age.** Mean FA laterality across all tracts rises steadily across age bins (one-way ANOVA, *F*(8, 41288) = 22.7, *p* < .0001).
2. **The right hemisphere declines faster.** FA follows an inverted-U shape across the lifespan in both hemispheres (quadratic fits: right *F*(2, 43687) = 925.44, *R²* = 0.04; left *F*(2, 43712) = 670.26, *R²* = 0.03). The right hemisphere starts at a lower FA and decreases faster. This fits the "right hemi-aging" model.
3. **The effect survives confounds.** A linear mixed-effects model (hemisphere, age, sex and tract volume as fixed effects; site as a random effect) shows a significant **age × hemisphere interaction** (*F*(1, 83375) = 36.99, *p* < .0001). Per tract, 18 of 28 tracts show a significant Bonferroni-corrected age × hemisphere interaction.
4. **Lateralization is tract-specific and dynamic.**
   - The cingulum, MDLF-ang and motor-thalamic tracts are significantly left-lateralized in every decade from 10–20 to 80–90 years.
   - SLF 1 & 2 is right-lateralized in early adulthood (20–40 years) and turns left-lateralized after 40.
   - The pArc, TPC, uncinate and VOF show both right and left lateralization, depending on age.
5. **Laterality trajectories are often non-linear.** When LI is modeled as a function of age, a **cubic** model fits best overall (AICc weight = 1.0, *R²* = 0.225). Per tract, 19 tracts favor a cubic fit, 4–5 a linear fit and 4 a quadratic fit.

---

## Repository contents

```
.
├── README.md
├── Hanekamp-Numerical Source Data - All L and R data.csv   # FA and volume per subject × tract × hemisphere
└── Hanekamp-Numerical Source Data - All LI FA data.csv     # Laterality indices (FA, MD, volume) per subject × tract
```

| File | Rows | Unit of observation | Measures |
|---|---:|---|---|
| `All L and R data.csv` | 91,517 | subject × tract × hemisphere | FA, Volume |
| `All LI FA data.csv` | 44,647 | subject × tract | LI FA, LI MD, LI Volume |

Both files are plain comma-separated text in long ("tidy") format with a single header row. Missing values are empty cells. They mark tract measurements removed during outlier detection or quality control (see [Notes and caveats](#notes-and-caveats)).

---

## Data dictionary

### 1. `Hanekamp-Numerical Source Data - All L and R data.csv`

Tract-averaged microstructure and macrostructure for each hemisphere separately. This file is the source for the hemisphere-specific analyses: the quadratic FA-vs-age fits (Fig. 4B), the mixed-effects models (Tables 3–4) and the supplementary FA and volume plots (Figs. S4–S5).

| Column | Type | Description |
|---|---|---|
| `subjectID` | string | Subject identifier from the source dataset (e.g. `CC110182` for Cam-CAN, `P1158` for PING, six-digit IDs for HCP). |
| `Data` | string | Source dataset: `PING`, `HCP`, `retest` (HCP test–retest) or `CAMCAN`. |
| `Sex` | string | `F` or `M`. |
| `Binned` | string | Ten-year age bin (see [Age bins](#age-bins)). |
| `Age` | integer | Age in years (rounded to whole years in this file). |
| `Hemisphere` | string | `left` or `right`. |
| `Tract` | string | Tract name (see [Tract names](#tract-names)). |
| `FA` | float | Mean fractional anisotropy along the tract (unitless, 0–1; 3 decimal places). |
| `Volume` | float | Tract volume (mm³). |

### 2. `Hanekamp-Numerical Source Data - All LI FA data.csv`

Laterality indices per subject and tract. This file is the source for the laterality analyses: the Wilcoxon tests by tract and age bin (Fig. 3, Figs. S1–S3), the ANOVA across age bins (Fig. 4A) and the polynomial trajectory models (Tables 5–6).

| Column | Type | Description |
|---|---|---|
| `subjectID` | string | Subject identifier. |
| `Data` | string | Source dataset: `PING`, `HCP`, `retest` or `CAMCAN`. |
| `Tract` | string | Tract name. |
| `Sex` | string | `F` or `M`. |
| `Binned` | string | Ten-year age bin. |
| `Age` | float | Age in years (PING ages have decimals, e.g. `3.42`). |
| `LI FA` | float | Laterality index of fractional anisotropy. |
| `LI MD` | float | Laterality index of mean diffusivity. |
| `LI Volume` | float | Laterality index of tract volume. |

> **Note:** Column names in this file contain spaces (`LI FA`, `LI MD`, `LI Volume`). Quote them in R (`` `LI FA` ``) or use bracket access in pandas (`df["LI FA"]`).

### Tract names

The 28 bilateral tracts come from the White Matter Anatomy segmentation ([brainlife.app.188](https://doi.org/10.25663/brainlife.app.188)). Five corpus callosum segments from the full 61-structure segmentation were left out because they are not split by hemisphere.

| CSV label | Full name | ROI 1 | ROI 2 | Type |
|---|---|---|---|---|
| `AnterioFrontoCerebellar` | Anterior-Fronto-Cerebellar | Frontal | Cerebellum | Projection |
| `Arc` | Arcuate fasciculus | Frontal | Temporal | Association |
| `Aslant` | Frontal Aslant Tract (FAT) | Frontal | Frontal | Association |
| `Baum` / `baum` | Foveal optic radiation (Baum's loop) | Thalamic | Occipital | Projection |
| `Cingulum` / `cingulum` | Cingulum | Frontal | Temporal | Association |
| `ContraAnterioFrontoCerebellar` | Contralateral Anterior-Fronto-Cerebellar | Frontal | Cerebellum | Projection |
| `ContraMotorCerebellar` | Contralateral Motor-Cerebellar | Motor | Cerebellum | Projection |
| `CST` | Corticospinal tract | Medulla | Motor cortex | Projection |
| `FrontoThalamic` / `frontoThalamic` | Fronto-Thalamic | Frontal | Thalamic | Projection |
| `IFOF` | Inferior fronto-occipital fasciculus | Frontal | Parietal | Association |
| `ILF` | Inferior longitudinal fasciculus | Occipital | Temporal | Association |
| `MDLFang` | Middle longitudinal fasciculus (angular gyrus branch) | Occipital | Parietal | Association |
| `MDLFspl` | Middle longitudinal fasciculus (superior parietal lobule branch) | Occipital | Parietal | Association |
| `Meyer` / `meyer` | Meyer's loop | Thalamic | Occipital | Projection |
| `MotorCerebellar` | Motor-Cerebellar | Motor | Cerebellum | Projection |
| `MotorThalamic` / `motorThalamic` | Motor-Thalamic | Thalamic | Motor cortex | Projection |
| `OccipitoCerebellar` | Occipito-Cerebellar | Occipital | Cerebellum | Projection |
| `pArc` | Posterior arcuate fasciculus | Temporal | Parietal | Association |
| `ParietoCerebellar` | Parieto-Cerebellar | Parietal | Cerebellum | Projection |
| `ParietoThalamic` / `parietoThalamic` | Parieto-Thalamic | Parietal | Thalamic | Projection |
| `SLF1And2` | Superior longitudinal fasciculus I & II | Frontal | Parietal | Association |
| `SLF3` | Superior longitudinal fasciculus III | Frontal | Parietal | Association |
| `SpinoThalamic` / `spinoThalamic` | Spino-Thalamic | Medulla | Thalamic | Projection |
| `TemporoThalamic` / `temporoThalamic` | Temporo-Thalamic | Thalamic | Temporal | Projection |
| `ThalamicoCerebellar` | Thalamico-Cerebellar | Thalamic | Cerebellum | Projection |
| `TPC` | Temporo-parietal connection | Temporal | Parietal | Association |
| `Uncinate` | Uncinate fasciculus | Frontal | Temporal | Association |
| `VOF` | Vertical occipital fasciculus | Occipital | Occipital | Association |

> **Capitalization differs between files.** Eight tracts are written in lower camelCase in the L/R file (`baum`, `cingulum`, `frontoThalamic`, `meyer`, `motorThalamic`, `parietoThalamic`, `spinoThalamic`, `temporoThalamic`) and in upper camelCase in the LI file. Normalize case (for example, lower-case both) before joining the two files.

### Age bins

| Bin | N | Mean age | Range | % female |
|---|---:|---:|---|---:|
| `0-10` | 16 | 7.2 | 3.4–9.8 | 56.2 |
| `10-20` | 28 | 15.4 | 11–19.5 | 43.0 |
| `20-30` | 643 | 26.0 | 20–29 | 47.1 |
| `30-40` | 537 | 32.6 | 30–39 | 63.9 |
| `40-50` | 96 | 44.7 | 40–49 | 49.9 |
| `50-60` | 79 | 54.6 | 50–59 | 48.2 |
| `60-70` | 86 | 64.6 | 60–69 | 49.0 |
| `70-80` | 84 | 74.7 | 70–79 | 54.5 |
| `80-90` | 36 | 82.2 | 80–86 | 45.0 |
| **All** | **1,605** | **36.2** | **3.4–86** | **53.6** |

*(From Table 1 of the manuscript.)* The age distribution is uneven: the 20–40 range, which is mostly HCP, accounts for about 73% of the sample.

---

## Laterality index

For each subject and tract pair, laterality is computed as

```
LI = (Left − Right) / (Left + Right)
```

- **LI > 0** → **left-lateralized** (higher value in the left-hemisphere tract)
- **LI < 0** → **right-lateralized** (higher value in the right-hemisphere tract)
- LI is bounded between −1 and 1

The same formula is applied to FA (`LI FA`), MD (`LI MD`) and volume (`LI Volume`). A non-zero LI by itself does not mean a tract is lateralized. In the paper, lateralization is inferred statistically by testing whether the LI distribution differs from zero.

`LI FA` values in the LI file can be reproduced from the `FA` columns of the L/R file. The match is within about 0.001, because FA in the L/R file is rounded to three decimals.

---

## Datasets

| Dataset | N (final) | Mean age | Age range | % female | Scanner / key acquisition |
|---|---:|---:|---|---:|---|
| **PING**: Pediatric Imaging, Neurocognition, and Genetics | 39 | 11.8 | 3.4–20.3 | 48.8 | Multi-vendor 3T (GE, Siemens, Philips); 2 mm isotropic HARDI dMRI |
| **HCP**: Human Connectome Project, s1200 | 1,043 | 28.7 | 22–37 | 54.4 | Siemens 3T; 1.25 mm isotropic; b = 1000/2000/3000 s/mm², 90 dirs/shell |
| **HCP retest**: HCP Test–Retest | 14 | 29.8 | 22–35 | 72.5 | As HCP (repeated-measures images not included) |
| **Cam-CAN**: Cambridge Centre for Ageing and Neuroscience | 523 | 53.0 | 18–86 | 50.9 | Siemens 3T; 2 mm isotropic; b = 1000/2000 s/mm², 30 dirs/shell |

All participants were healthy, with no known neurological or severe psychiatric conditions according to each study's inclusion criteria. Raw imaging data are **not** redistributed here. Get them from the original providers under their data use agreements:

- PING: see Jernigan et al., *The Pediatric Imaging, Neurocognition, and Genetics (PING) Data Repository*, NeuroImage 124, 1149–1154 (2016)
- HCP: <https://www.humanconnectome.org/>
- Cam-CAN: <http://www.mrc-cbu.cam.ac.uk/datasets/camcan/>

---

## Processing pipeline

All processing ran on [brainlife.io](https://brainlife.io) using versioned, openly available apps. In outline:

1. **Anatomical preprocessing.** Bias correction and ACPC alignment of T1w/T2w (Cam-CAN: app.273, app.350; PING: app.99, app.116; HCP: minimally preprocessed). 5-tissue-type segmentation (MRtrix3, app.239). FreeSurfer 7.1 `recon-all` (app.0).
2. **Diffusion preprocessing** (PING, Cam-CAN; [app.68](https://doi.org/10.25663/bl.app.68)). Denoising, Gibbs ringing removal, gradient check, FSL `topup`/`eddy` with outlier replacement, ANTs N4 bias correction and registration to T1w. HCP used minimally preprocessed dMRI.
3. **Model fitting.** DTI (app.292 / app.319). CSD at *L*max = 2, 4, 6, 8 ([app.238](https://doi.org/10.25663/brainlife.app.238)).
4. **Tractography.** Anatomically constrained probabilistic tractography (MRtrix3 ACT, [app.297](https://doi.org/10.25663/brainlife.app.297) / app.319). *L*max = 8 (HCP, PING) or 6 (Cam-CAN). Step size 0.2 mm. Max curvature 35°. Length 25–250 mm (HCP, Cam-CAN) or 20–220 mm (PING).
5. **Tract segmentation.** 61-structure White Matter Anatomy segmentation ([app.188](https://doi.org/10.25663/brainlife.app.188)).
6. **Streamline cleaning.** Outlier streamline removal ([app.195](https://doi.org/10.25663/brainlife.app.195)).
7. **Tract profiles.** 200-node profiles for DTI measures (Vistasoft, [app.361](https://doi.org/10.25663/brainlife.app.361)), compiled with [app.397](https://doi.org/10.25663/brainlife.app.397). Values are averaged along each tract to give the per-tract numbers in this repository.
8. **Outlier detection.** Within each dataset and measure, subjects whose Euclidean distance from the dataset-average profile exceeded a threshold were flagged. Subjects were kept only if none of their tracts were outliers on any measure.
9. **Quality assurance.** Two expert observers inspected all raw and processed data using brainlife.io QA apps (app.300, app.298, app.312, app.309, app.311).

---

## Statistical analyses

| Analysis | Input file | Paper reference |
|---|---|---|
| Wilcoxon signed-rank test of LI vs. 0 per tract and age bin (Bonferroni-corrected) | LI | Fig. 3, Figs. S1–S3 |
| One-way ANOVA of subject-mean LI FA across age bins | LI | Fig. 4A |
| Quadratic regression of mean FA on age, per hemisphere | L/R | Fig. 4B |
| Linear mixed-effects model / ANCOVA: FA ~ hemisphere + age + sex + volume + age × hemisphere, site as random effect (all tracts and per tract) | L/R | Tables 3–4 |
| Linear, quadratic and cubic models of LI on age, compared with AICc, AICc weights, BIC, SSE, MSE, RMSE and *R²* (all tracts and per tract) | LI | Tables 5–6 |
| FA and volume per hemisphere across the lifespan | L/R | Figs. S4–S5 |

---

## Quick start

### Python (pandas)

```python
import pandas as pd

lr = pd.read_csv("Hanekamp-Numerical Source Data - All L and R data.csv")
li = pd.read_csv("Hanekamp-Numerical Source Data - All LI FA data.csv")

# Mean LI FA per age bin (cf. Fig. 4A)
bin_order = ["0-10","10-20","20-30","30-40","40-50","50-60","60-70","70-80","80-90"]
subj_mean = li.groupby(["subjectID", "Data", "Binned"], as_index=False)["LI FA"].mean()
print(subj_mean.groupby("Binned")["LI FA"].agg(["mean", "sem", "count"]).reindex(bin_order))

# Wilcoxon signed-rank test of LI FA vs. 0 for one tract and bin (cf. Fig. 3)
from scipy.stats import wilcoxon
x = li.query("Tract == 'Cingulum' and Binned == '70-80'")["LI FA"].dropna()
print(wilcoxon(x))

# Recompute LI from the left/right file (normalize tract case first)
lr["tract_key"] = lr["Tract"].str.lower()
wide = lr.pivot_table(index=["subjectID", "Data", "tract_key"],
                      columns="Hemisphere", values="FA").reset_index()
wide["LI_FA"] = (wide["left"] - wide["right"]) / (wide["left"] + wide["right"])
```

### R (tidyverse / lme4)

```r
library(readr); library(dplyr); library(lmerTest)

lr <- read_csv("Hanekamp-Numerical Source Data - All L and R data.csv")
li <- read_csv("Hanekamp-Numerical Source Data - All LI FA data.csv")

# Mixed-effects model with site as a random effect (cf. Table 3)
m <- lmer(FA ~ Hemisphere * Age + Sex + Volume + (1 | Data), data = lr)
anova(m)

# Polynomial LI trajectories for one tract (cf. Table 6)
d  <- filter(li, Tract == "SLF1And2", !is.na(`LI FA`))
m1 <- lm(`LI FA` ~ poly(Age, 1, raw = TRUE), d)
m2 <- lm(`LI FA` ~ poly(Age, 2, raw = TRUE), d)
m3 <- lm(`LI FA` ~ poly(Age, 3, raw = TRUE), d)
AIC(m1, m2, m3); BIC(m1, m2, m3)
```

These snippets are starting points for exploring the data. They are not the exact scripts used to produce the published statistics, so expect small numerical differences that depend on software and model specification.

---

## Notes and caveats

- **Missing values.** Empty cells mark tract-level measurements that were removed (for example, by outlier detection or failed segmentation). About 4–5% of FA/volume cells and about 8% of LI cells are empty. Drop or handle them before analysis.
- **Subject counts differ slightly between files.**
  - The LI file has 1,605 unique subjects (PING 39, HCP 1,043, retest 14, Cam-CAN 523), matching the manuscript.
  - The L/R file has `retest` rows for 40 subjects whose IDs also appear under `HCP`, plus one more HCP subject. If you combine the files or count subjects, check for these overlapping IDs and decide how to treat them, for example by keeping one session per subject.
- **Age precision.** `Age` is an integer in the L/R file and a decimal in the LI file (for example, PING ages such as `3.42`). Use the LI file when exact ages matter.
- **Tract-name case** differs between files (see [Tract names](#tract-names)).
- **Units.** FA is unitless (0–1). Volume is in mm³. LI values are unitless (−1 to 1).
- **Cross-sectional design.** The data are cross-sectional, so age effects reflect differences between individuals, not within-person change over time. Dataset (site/scanner) and age are partly confounded: children come from PING, young adults mostly from HCP and older adults from Cam-CAN. The paper models site as a random effect, but harmonization methods such as ComBat were not applied.

---

## Reproducibility and code

All processing used open, versioned apps on **[brainlife.io](https://brainlife.io)** (see [Processing pipeline](#processing-pipeline) for app IDs and DOIs). Each app can be re-run on the source data through the brainlife.io web interface or CLI. A full description of the shared preprocessing, tractography and segmentation workflow is in:

> Hayashi, S., Caron, B. A., et al. *brainlife.io: a decentralized and open-source cloud platform to support neuroscience research.* *Nature Methods* 21, 809–813 (2024).

---

## Citation

If you use these data, please cite the manuscript:

```bibtex
@article{hanekamp_whitematter_laterality,
  title   = {White matter microstructure becomes increasingly left-lateralized across the human lifespan},
  author  = {Hanekamp, Sandra and Ray, Kimberly and Caron, Bradley and Thavornfung, Jedsada and
             Flexwala, Alisha and Mehboob, Mohammed F. and Pestilli, Franco},
  journal = {TBD},
  year    = {TBD},
  doi     = {TBD}
}
```

Please also cite the original data sources (PING, HCP, Cam-CAN) and brainlife.io as their terms require.

---

## Acknowledgements

Data were provided in part by the Human Connectome Project, WU-Minn Consortium (Principal Investigators: David Van Essen and Kamil Ugurbil; 1U54MH091657), funded by the 16 NIH Institutes and Centers that support the NIH Blueprint for Neuroscience Research, and by the McDonnell Center for Systems Neuroscience at Washington University. Cam-CAN data were obtained from the Cam-CAN repository (<http://www.mrc-cbu.cam.ac.uk/datasets/camcan/>). PING data were provided by the Pediatric Imaging, Neurocognition, and Genetics Study. The brainlife.io project, development and operations are supported by awards to Franco Pestilli.

---

## Contact

**Franco Pestilli** (corresponding author): pestilli@utexas.edu
Pestilli Lab, Department of Psychology & Department of Neuroscience, The University of Texas at Austin

For questions about the data files, please open an [issue](https://github.com/PESTILLILAB/White-matter-microstructure-lateralization-across-the-human-lifespan/issues) in this repository.
