# BMEN 600 Project — Group 19
**Authors:** Chelsea Taylor, Gillian Twible, Jerold Lukaszuk, Michael Cuch  
**Date:** November 26, 2026  

## Research Question
How do longitudinal changes in the median frequency of uterine EHG signals between approximately 23 and 31 weeks of gestation differ among pregnancies resulting in induced labour, cesarean delivery, or both, and which recording channels (S1–S4) demonstrate the greatest differences between groups?

---

## Dataset & Access Instructions
This project uses the **Icelandic 16-electrode Electrohysterogram Database (`icehg-ds`, v1.0.1)** hosted on PhysioNet:
* **Source URL:** https://www.physionet.org/content/icehg-ds/1.0.1/

### How to Access & Set Up the Data
1. Download the `icehg-ds` (version 1.0.1) files directly from PhysioNet (open-access dataset).
2. Upload the dataset folder to Google Drive at the following path:
   * `/content/drive/MyDrive/BMEN 600/EHG Dataset/files/icehg-ds/1.0.1`
5. Pre-processed intermediate cohorts and extracted median frequency tables are also included directly in this repository under `data/` and `results/` so downstream analysis can be reproduced without re-downloading raw WFDB records:
   * excel files Table1_induced.xlsx, Table2_cesarean.xlsx, and Table3_induced_cesarean.xlsx were used to make the tables of filtered data in colab in the file Filtered_data.ipynb.

---

## Software & Setup Instructions
* **Platform:** Google Colab (Python 3.10+)
* **Required Packages:**
  * `numpy`
  * `pandas`
  * `wfdb` (for reading PhysioNet EHG signal headers and records)
  * `scipy` (signal filtering and statistical testing)
  * `matplotlib`
 
---

## Repository Map

```text
BMEN-600-Group-19/
├── README.md                              # Project overview, setup, and reproduction guide
├── data/
│   └── processed/                         # Filtered cohort tables (Table1_induced.xlsx, Table2_cesarean.xlsx, etc.)
├── notebooks/
│   ├── Filtered_data.ipynb                # Data cleaning, bandpass filtering, and cohort table generation
│   ├── 02_Creating_S4_and_Trimming_EHG_Recordings-2.ipynb  # Longitudinal median frequency extraction across channels S1–S4
│   └── 03_Visually_Inspecting_The_Data.ipynb  # Statistical testing and visual inspection figure generation
└── Visual_Inspection_Notebook3Output/     # Exported EHG visual inspection plots (e.g., S4 channel outputs)
```

---

## Steps to Run the Analysis & Expected Outputs

1. **Data Filtering & Cohort Setup (`notebooks/Filtered_data.ipynb`)**
   * **Input:** Raw PhysioNet `icehg-ds` (v1.0.1) records and metadata tables.
   * **Output:** Generates the cleaned cohort spreadsheets in `data/processed/` (`Table1_induced.xlsx`, `Table2_cesarean.xlsx`) corresponding to **Table 1** and **Table 2** (cohort demographics and inclusion criteria) in the final report.
2. **Median Frequency Extraction & Statistical Analysis (`02_Creating_S4_and_Trimming_EHG_Recordings-2.ipynb`)**
   * **Input:** Filtered cohort files from `data/processed/`.
   * **Output:** Computes longitudinal median frequencies (23–31 weeks gestation) across recording channels S1–S4 and produces **Table 3 / Figure 1** (group comparison statistics).
3. **Visual Inspection & Channel Plots (`03_Visually_Inspecting_The_Data.ipynb`)**
   * **Input:** Processed EHG signal segments.
   * **Output:** Generates the signal quality and channel comparison plots saved in `Visual_Inspection_Notebook3Output/`, corresponding to **Figure 2 / Figure 3** in the final report.
