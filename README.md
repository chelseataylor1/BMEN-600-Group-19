# BMEN 600 Project — Group 19
**Authors:** Chelsea Taylor, Gillian Twible, Jerold Lukaszuk, Michael Cuch  
**Date:** November 26, 2026

## Research Question
How do longitudinal changes in the median frequency of uterine EHG signals between ~23 and 31 weeks of gestation differ among pregnancies resulting in induced labour, cesarean delivery, or both, and which recording channels (S1–S4) show the greatest differences between groups?

## Dataset & Access
We used & downloaded the open-access **Icelandic 16-electrode Electrohysterogram Database (`icehg-ds`, v1.0.1)** from PhysioNet: https://www.physionet.org/content/icehg-ds/1.0.1/

## Software & Setup
* **Platform:** Google Colab (Python 3.10+)
  Uploaded folder to Google Drive at `/content/drive/MyDrive/BMEN 600/EHG Dataset/files/icehg-ds/1.0.1`.
* **Packages:** `numpy`, `pandas`, `wfdb`, `scipy`, `matplotlib`
  Colab setup sufficiently & clearly explains requirements and processes.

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
│   │   ├── Notebook4a.csv
│   │   ├── Notebook4b.csv
│   │   └── Notebook4c.csv
│   ├── OutputFromNotebook1_EHG_Dataset.zip
│   └── OutputFromNotebook2_EHG_Dataset.zip
├── notebooks/
│   ├── 04_Notebook_Group/   # Notebook 4
│   │   ├── 04a_Cesarean_medfreq.ipynb  # Median frequency extraction and stats (S1-S4)
│   │   ├── 04b_Induced_cesarean_medfreq.ipynb  # Medfreq extraction and stats (S1-S4)
│   │   └── 04c_Induced_medfreq.ipynb  # Median frequency extraction and stats (S1-S4)
│   ├── 00_DatasetExploration.ipynb # Google Drive loads PhysioNet ICEHG dataset
(compares raw vs filtered S1 EHG)
│   ├── 01_Matched_Pregnancy_Selection_and_Dataset_Preparation.ipynb
│   ├── 02_Creating_S4_and_Trimming_EHG_Recordings-2.ipynb
│   ├── 03_Visually_Inspecting_The_Data.ipynb
│   └── 05_Calculated Changes and Comparing Delivery Groups.ipynb # Stat visualization on group difference/size, Kruskal-Wallis and Mann-Whitney U tests across 3 Cohort delivery outcomes
└── README.md
```

## How to Run & Expected Outputs
1. **`notebooks/01_Matched_Pregnancy_Selection_and_Dataset_Preparation.ipynb`**: This Colab notebook installs `wfdb` and downloads the PhysioNet ICEHG Dataset **(`icehg-ds`, v1.0.1)**, selects matched pregnancies with 2 EHG recordings, filters, and trims the signals, while exporting the prepared dataset for downstream analysis in `data/processed/OutputFromNotebook1_EHG_Dataset.zip`.
2. **`notebooks/02_Creating_S4_and_Trimming_EHG_Recordings-2.ipynb`**: This Colab notebook loads 35 matched pregnancies (70 EHG recordings) from GitHub repository, computes the filtered **S4** signal (`S1 - S2 + S3`), trims the first and last 2.5 minutes of each recording, then packages the processed dataset in (.zip) archives in `data/processed/OutputFromNotebook2_EHG_Dataset.zip`.
3. **`notebooks/03_Visually_Inspecting_The_Data.ipynb`**: This notebook loads the 70 trimmed EHG recordings (.csv) Channels plots (S1 - S4) into (.zip)

Computes longitudinal median frequencies (23–31 weeks) across channels S1–S4 and runs group comparisons (generates **Table 3** and **Figure 1**).
5. **`notebooks/03_Visually_Inspecting_The_Data.ipynb`**: Generates signal quality and channel comparison plots saved in `Visual_Inspection_Notebook3Output/` (generates **Figures 2–3**).
