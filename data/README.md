# Data

## `kaggle/`: Alzheimer's Disease Dataset (included)

| File | Description |
|---|---|
| `alzheimers_disease_data.csv` | Original download: 2,149 patients × 35 columns (demographics, lifestyle, medical history, clinical measures, cognitive and functional assessments, diagnosis) |
| `alzheimers_cleaned.csv` | Output of `notebooks/kaggle/01_data_cleaning.ipynb`: `PatientID` and `DoctorInCharge` (redacted) removed, 33 columns |

Source: Rabie El Kharoua (2024), <https://www.kaggle.com/datasets/rabieelkharoua/alzheimers-disease-dataset>. See the Kaggle page for licence terms.

## `oasis2/`: OASIS-2 Longitudinal (not included)

OASIS-2 is released under the OASIS Data Use Agreement, so the data file is not committed to this repository (it is listed in `.gitignore`).

To reproduce the analysis:

1. Download the OASIS-2 longitudinal demographics file (`oasis_longitudinal.csv`) from <https://sites.wustl.edu/oasisbrains/> (also mirrored on Kaggle as "MRI and Alzheimers").
2. Apply the preprocessing below and save the result as `data/oasis2/oasis2_cleaned.csv`.

### Preprocessing applied to produce `oasis2_cleaned.csv`

The original preprocessing code was not preserved. These steps were worked out from the cleaned file:

| Original column | Cleaned column | Notes |
|---|---|---|
| `Subject ID` | `Subject ID` | |
| `Visit` | `Visit` | |
| `M/F` | `Gender` | |
| `Age` | `Age` | |
| `EDUC` | `Education` | years |
| `SES` | `Socioeconomic_Status` | 1 = highest, 5 = lowest; missing values filled (most frequent value) |
| `MMSE` | `MMSE` | missing values filled |
| `CDR` | `CDR` | |
| `Group` | `Diagnosis` | `Nondemented` → `Normal`, `Demented` → `Dementia`, `Converted` → `Converted_to_Dementia` |
| `nWBV` | `Normalized_Whole_Brain_Volume` | |
| `eTIV` | `Estimated_Total_Intracranial_Volume` | |
| `ASF` | `Atlas_Scaling_Factor` | |
| `MR Delay` | `Days_Since_Baseline` | |
| — | `Age_at_Visit` | derived: `Age + Days_Since_Baseline / 365.25` |
| `MRI ID`, `Hand` | dropped | `Hand` is constant (all right-handed) |

Result: 373 rows × 14 columns, no missing values.
