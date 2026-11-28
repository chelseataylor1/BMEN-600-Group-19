# BMEN 600 Project — Group 19
**Authors:** Chelsea Taylor, Gillian Twible, Jerold Lukaszuk, Michael Cuch  
**Date:** November 26, 2026

## Research Question
How do longitudinal changes in the median frequency of uterine EHG signals between ~23 and 31 weeks of gestation differ among pregnancies resulting in induced labour, cesarean delivery, or both, and which recording channels (S1–S4) show the greatest differences between groups?

## Dataset & Access
We used the open-access **Icelandic 16-electrode Electrohysterogram Database (`icehg-ds`, v1.0.1)** from PhysioNet: https://www.physionet.org/content/icehg-ds/1.0.1/

1. Download the `icehg-ds` (v1.0.1) files from PhysioNet.
2. Upload the folder to Google Drive at `/content/drive/MyDrive/BMEN 600/EHG Dataset/files/icehg-ds/1.0.1`.
3. Filtered cohort spreadsheets (`Table1_induced.xlsx`, `Table2_cesarean.xlsx`, and `Table3_induced_cesarean.xlsx`) are also included in `data/processed/` so downstream analysis can be run directly.

## Software & Setup
* **Platform:** Google Colab (Python 3.10+)
* **Packages:** `numpy`, `pandas`, `wfdb`, `scipy`, `matplotlib`

## Repository Structure
```text
BMEN-600-Group-19/
├── README.md
├── data/
│   └── processed/                         # Filtered cohort tables (.xlsx)
├── notebooks/
│   ├── Filtered_data.ipynb                # Data cleaning, filtering, and cohort tables
│   ├── 02_Creating_S4_and_Trimming_EHG_Recordings-2.ipynb  # Median frequency extraction and stats (S1–S4)
│   └── 03_Visually_Inspecting_The_Data.ipynb # Signal quality checks and channel plots
└── Visual_Inspection_Notebook3Output/     # Exported figures
```

## How to Run & Expected Outputs
1. **`notebooks/Filtered_data.ipynb`**: Reads the raw PhysioNet records, applies bandpass filtering, and saves the cohort spreadsheets in `data/processed/` (generates **Tables 1–2** in the report).
2. **`notebooks/02_Creating_S4_and_Trimming_EHG_Recordings-2.ipynb`**: Computes longitudinal median frequencies (23–31 weeks) across channels S1–S4 and runs group comparisons (generates **Table 3** and **Figure 1**).
3. **`notebooks/03_Visually_Inspecting_The_Data.ipynb`**: Generates signal quality and channel comparison plots saved in `Visual_Inspection_Notebook3Output/` (generates **Figures 2–3**).
