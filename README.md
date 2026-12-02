# Alzheimer's Disease Data Analysis

Two analyses of open Alzheimer's datasets, done in Python for the Data Analysis course of my MSc in Computer Science Engineering at Széchenyi István University (SZE), 2025.

| | Project | Dataset | What it does |
|---|---|---|---|
| 1 | [Dementia progression and cognitive decline (OASIS-2)](#1-dementia-progression-and-cognitive-decline-oasis-2) | OASIS-2 longitudinal MRI cohort: 150 subjects, 373 sessions | Statistical comparison of brain volume, MMSE and CDR across diagnostic groups, plus longitudinal tracking of patients who converted to dementia. **Full written report included.** |
| 2 | [Predicting Alzheimer's diagnosis from clinical and lifestyle data](#2-predicting-alzheimers-diagnosis-from-clinical-and-lifestyle-data) | Kaggle Alzheimer's Disease Dataset: 2,149 patients, 35 variables | Data cleaning, hypothesis tests, and Logistic Regression vs Random Forest classifiers with feature importance. |

**Author:** Aiman Tariq · [GitHub](https://github.com/aim-t)

---

## 1. Dementia progression and cognitive decline (OASIS-2)

📄 **Report:** [report/OASIS2_Dementia_Progression_Report.pdf](report/OASIS2_Dementia_Progression_Report.pdf)
📊 **Slides:** [report/OASIS2_Analysis_Slides.pptx](report/OASIS2_Analysis_Slides.pptx)
💻 **Notebook:** [notebooks/oasis2/oasis2_longitudinal_analysis.ipynb](notebooks/oasis2/oasis2_longitudinal_analysis.ipynb)

**Questions:** How far apart are normal and demented subjects on structural (brain volume) and cognitive (MMSE) measures? Do cognitive scores and clinical staging (CDR) agree? What does decline look like across repeated visits, especially for subjects who converted from normal to dementia during the study?

### Key findings

| Finding | Result |
|---|---|
| Normalised whole brain volume (nWBV), normal vs dementia | 0.741 vs 0.716 (−3.3%), t = 6.33, p < 0.001 |
| MMSE, normal vs dementia | 29.23 vs 24.58 (−4.65 points on a 30-point scale), t = 13.92, p < 0.001 |
| MMSE vs Clinical Dementia Rating | r = −0.675 |
| Age vs brain volume | r ≈ −0.51 (age confounds the group comparison) |
| Education vs MMSE | weak positive (r ≈ 0.19) |
| Longitudinal attrition | fewer than 10 subjects remain by visit 5 |

The group differences are statistically reliable, but the distributions overlap a lot, so they don't separate individuals cleanly. Converted subjects score in the normal MMSE range at baseline, so a single screening at baseline does not predict who will convert. Dropout is not random with respect to disease progression, and the report treats this as the main constraint on what the longitudinal data can support.

<p align="center">
  <img src="figures/oasis2/brain_volume.png" width="90%"><br>
  <img src="figures/oasis2/converted_patient_journey.png" width="90%">
</p>

All figures: [figures/oasis2/](figures/oasis2/)

### Methods
Independent-samples t-tests for group comparisons, Pearson correlation for continuous variables, and per-visit and per-subject trajectory plots. Results are reported at session level. The report covers the implications of this, along with its other limitations (Section 8).

---

## 2. Predicting Alzheimer's diagnosis from clinical and lifestyle data

| Notebook | Contents |
|---|---|
| [01_data_cleaning.ipynb](notebooks/kaggle/01_data_cleaning.ipynb) | Drop identifier and redacted columns (`PatientID`, `DoctorInCharge`), check for missing values, save the cleaned CSV |
| [02_eda_statistics_modeling.ipynb](notebooks/kaggle/02_eda_statistics_modeling.ipynb) | Correlation matrix, t-tests and chi-square tests, Logistic Regression vs Random Forest, ROC curves, confusion matrices, feature importance |
| [03_key_predictors_and_risk_scores.ipynb](notebooks/kaggle/03_key_predictors_and_risk_scores.ipynb) | Descriptive comparison of healthy vs diagnosed patients, a linear risk score from the top 3 predictors, example predictions for hypothetical patient profiles |

### Results (stratified 80/20 train/test split, 430 test patients)

| Model | Accuracy | Recall | Precision | F1 | ROC-AUC |
|---|---|---|---|---|---|
| Logistic Regression | 0.816 | 0.737 | 0.742 | 0.739 | 0.885 |
| **Random Forest** | **0.937** | **0.875** | **0.943** | **0.908** | **0.939** |

- **Significant differences (t-test, p < 0.05):** Functional Assessment (p ≈ 1e-68), ADL (p ≈ 1e-56) and MMSE (p ≈ 8e-29) differ strongly between groups. Age, BMI and cholesterol do not.
- **No significant association (chi-square):** ethnicity, gender, education level, smoking, family history.
- **Top Random Forest features:** Functional Assessment, ADL, MMSE, Memory Complaints, Behavioral Problems. Lifestyle variables rank far lower.

<p align="center">
  <img src="figures/kaggle/feature_importance.png" width="60%">
  <img src="figures/kaggle/roc_curves.png" width="38%">
</p>

All figures: [figures/kaggle/](figures/kaggle/)

---

## Repository structure

```
├── report/                 OASIS-2 written report (PDF) and presentation slides
├── notebooks/
│   ├── oasis2/             OASIS-2 longitudinal analysis
│   └── kaggle/             Kaggle dataset: cleaning → analysis/modelling → key predictors
├── data/                   Datasets (see data/README.md for sources and licences)
├── figures/                Figures exported from the notebook outputs
└── requirements.txt
```

## Running the notebooks

The notebooks are committed with their outputs, so you can read them on GitHub without running anything. To rerun them:

```bash
pip install -r requirements.txt
jupyter notebook
```

The Kaggle data is included. The OASIS-2 data is not redistributed here because of its data use agreement. See [data/README.md](data/README.md) for how to download it.

## Notes on provenance

This was coursework, and parts of it were done in a browser Jupyter session. The OASIS-2 preprocessing code (renaming columns and imputing a few missing values to produce `oasis2_cleaned.csv`) was not saved. The steps are described in [data/README.md](data/README.md). Everything else is the original notebook code. The only changes are file paths (to match this folder layout) and one typo in an import line, and every notebook was rerun from this layout to confirm it reproduces the reported results.

## Acknowledgements

- OASIS-2: Marcus, D.S. et al. (2010). *Open Access Series of Imaging Studies: Longitudinal MRI Data in Nondemented and Demented Older Adults.* Journal of Cognitive Neuroscience, 22(12), 2677–2684. Data provided by OASIS (Principal Investigators: D. Marcus, R. Buckner, J. Csernansky, J. Morris; P50 AG05681, P01 AG03991, P01 AG026276, R01 AG021910, P20 MH071616, U24 RR021382).
- Kaggle Alzheimer's Disease Dataset: Rabie El Kharoua (2024), [kaggle.com/datasets/rabieelkharoua/alzheimers-disease-dataset](https://www.kaggle.com/datasets/rabieelkharoua/alzheimers-disease-dataset).
