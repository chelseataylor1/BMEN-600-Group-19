# BMEN 600 Project — Group 19
**Authors:** Chelsea Taylor, Gillian Twible, Jerold Lukaszuk, Michael Cuch  
**Date:** November 26, 2026

## Research Question
How do longitudinal changes in the median frequency of uterine EHG signals between ~23 and 31 weeks of gestation differ among pregnancies resulting in induced labour, cesarean delivery, or both, and which recording channels (S1–S4) show the greatest differences between groups?

## Dataset & Access
We used the open-access **Icelandic 16-electrode Electrohysterogram Database (`icehg-ds`, v1.0.1)** from PhysioNet: https://www.physionet.org/content/icehg-ds/1.0.1/

1. Download the `icehg-ds` (v1.0.1) files from PhysioNet.
2. Upload the folder to Google Drive at `/content/drive/MyDrive/BMEN 600/EHG Dataset/files/icehg-ds/1.0.1`.

## Software & Setup
* **Platform:** Google Colab (Python 3.10+)
* **Packages:** `numpy`, `pandas`, `wfdb`, `scipy`, `matplotlib`

## Repository Structure
```text
BMEN-600-Group-19/
├── Visual_Inspection_Notebook3Output/     # Output from Notebook 3
│   ├── EHG_Visual_Inspection_S1.zip   # Visual Inspection of EHG S1 (.png)
│   ├── EHG_Visual_Inspection_S2.zip   # Visual Inspection of EHG S2 (.png)
│   ├── EHG_Visual_Inspection_S3.zip   # Visual Inspection of EHG S3 (.png)
│   └── EHG_Visual_Inspection_S4.zip   # Visual Inspection of EHG S4 (.png)
├── data/processed
│   ├── OutputFromNotebook4_EHG_Dataset/   # Output from Notebook 4
│   │   ├── Notebook4a.csv  #
│   │   ├── Notebook4b.csv  #
│   │   └── Notebook4c.csv  #
│   ├── OutputFromNotebook1_EHG_Dataset.zip   # Output from Notebook 1
│   └── OutputFromNotebook2_EHG_Dataset.zip   # Output from Notebook 2
├── notebooks/
│   ├── 04_Notebook_Group/   # Notebook 4
│   │   ├── 04a_Cesarean_medfreq.ipynb  # Median frequency extraction and stats (S1-S4)
│   │   ├── 04b_Induced_cesarean_medfreq.ipynb  # Medfreq extraction and stats (S1-S4)
│   │   └── 04c_Induced_medfreq.ipynb  # Median frequency extraction and stats (S1-S4)
│   ├── 00_DatasetExploration.ipynb # Google Drive loads PhysioNet ICEHG dataset
(compares raw vs filtered S1 EHG)
│   ├── 01_Matched_Pregnancy_Selection_and_Dataset_Preparation.ipynb # Downloads, filters, and preprocesses Dataset a cleanly matched cohort structuring signal tables for downstream modeling/analysis
│   ├── 02_Creating_S4_and_Trimming_EHG_Recordings-2.ipynb # 70-matched EHG from GitHub Dataset, computes filtered S4 signal (S1 - S2 + S3), trims the first and last 2.5 mins, then packages 35 matched pregnancies in (.zip) archives
│   ├── 03_Visually_Inspecting_The_Data.ipynb # Channels plots (S1 - S4) into (.zip)
│   └── 05_Calculated Changes and Comparing Delivery Groups.ipynb # Stat visualization on group difference/size, Kruskal-Wallis and Mann-Whitney U tests across 3 Cohort delivery outcomes
└── README.md
```

## How to Run & Expected Outputs
1. **`notebooks/Filtered_data.ipynb`**: Reads the raw PhysioNet records, applies bandpass filtering, and saves the cohort spreadsheets in `data/processed/`.
2. **`notebooks/02_Creating_S4_and_Trimming_EHG_Recordings-2.ipynb`**: Computes longitudinal median frequencies (23–31 weeks) across channels S1–S4 and runs group comparisons (generates **Table 3** and **Figure 1**).
3. **`notebooks/03_Visually_Inspecting_The_Data.ipynb`**: Generates signal quality and channel comparison plots saved in `Visual_Inspection_Notebook3Output/` (generates **Figures 2–3**).
