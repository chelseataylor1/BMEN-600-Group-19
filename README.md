# BMEN 600 Project — Group 19
**Authors:** Chelsea Taylor, Gillian Twible, Jerold Lukaszuk, Michael Cuch  
**Date:** November 26, 2026

## Research Question
How do longitudinal changes in the median frequency of uterine EHG signals between ~23 and 31 weeks of gestation differ among pregnancies resulting in induced labour, cesarean delivery, or both, and which recording channels (S1–S4) show the greatest differences between groups?

## Dataset & Access
We used & downloaded the open-access **Icelandic 16-electrode Electrohysterogram Database (`icehg-ds`, v1.0.1)** from PhysioNet: https://www.physionet.org/content/icehg-ds/1.0.1/

## Repository Structure
```text
BMEN-600-Group-19/
├── Visual_Inspection_Notebook3Output/
│   ├── EHG_Visual_Inspection_S1.zip
│   ├── EHG_Visual_Inspection_S2.zip
│   ├── EHG_Visual_Inspection_S3.zip
│   └── EHG_Visual_Inspection_S4.zip
├── data/processed
│   ├── OutputFromNotebook4_EHG_Dataset/
│   │   ├── Notebook4a.csv
│   │   ├── Notebook4b.csv
│   │   └── Notebook4c.csv
│   ├── OutputFromNotebook1_EHG_Dataset.zip
│   └── OutputFromNotebook2_EHG_Dataset.zip
├── notebooks/
│   ├── 04_Notebook_Group/
│   │   ├── 04a_Cesarean_medfreq.ipynb
│   │   ├── 04b_Induced_cesarean_medfreq.ipynb
│   │   └── 04c_Induced_medfreq.ipynb
│   ├── 00_DatasetExploration.ipynb
│   ├── 01_Matched_Pregnancy_Selection_and_Dataset_Preparation.ipynb
│   ├── 02_Creating_S4_and_Trimming_EHG_Recordings-2.ipynb
│   ├── 03_Visually_Inspecting_The_Data.ipynb
│   └── 05_Calculated Changes and Comparing Delivery Groups.ipynb
└── README.md
```

## Software & Setup
* **Platform:** Google Colab (Python 3.10+)
  We uploaded the folder to Google Drive at `/content/drive/MyDrive/BMEN 600/EHG Dataset/files/icehg-ds/1.0.1`.
  **`notebooks/00_DatasetExploration.ipynb`**: This Google Colab notebook loads the EHG dataset from Google Drive, inspects delivery metadata tables, and uses the `wfdb` library to extract and visualize raw and filtered uterine electrical signals over time to verify data quality.
* **Packages:** `numpy`, `pandas`, `wfdb`, `scipy`, `matplotlib`
  Colab sufficiently & clearly explained our requirements and processes.

## Analysis Steps & Expected Outputs
1. **`notebooks/01_Matched_Pregnancy_Selection_and_Dataset_Preparation.ipynb`**: This Colab notebook installs `wfdb` and downloads the ICEHG Dataset **(`icehg-ds`, v1.0.1)** - no longer requiring manual download from PhysioNet to Drive - then selects matched pregnancies with 2 EHG recordings, filters, and trims the signals, while exporting the prepared dataset for downstream analysis in `data/processed/OutputFromNotebook1_EHG_Dataset.zip`.
2. **`notebooks/02_Creating_S4_and_Trimming_EHG_Recordings-2.ipynb`**: This Colab notebook loads 35 matched pregnancies (70 EHG recordings) from GitHub repository, computes the filtered **S4** signal (`S1 - S2 + S3`), trims the first and last 2.5 minutes of each recording, then packages the processed dataset in (`.zip`) archives to `data/processed/OutputFromNotebook2_EHG_Dataset.zip`.
3. **`notebooks/03_Visually_Inspecting_The_Data.ipynb`**: This notebook loads the 70 trimmed EHG recordings (`.csv`) from 35 matched pregnancies, generating 280 labeled plots across four channels (`S1 - S4`) and packages each channel's plots with a CSV inspection signal quality checklist into 4 downloadable ZIP archives (`EHG_Visual_Inspection_S1-S4.zip`) in (`.png`) format to `Visual_Inspection_Notebook3Output/`.
4. **`notebooks/04_Notebook_Group/`**: These notebooks (`04a_Cesarean_medfreq.ipynb - 04c_Induced_medfreq.ipynb`) compute longitudinal median frequency (`23-31 weeks`) changes across 4 channels (`S1 - S4`) for matched **Cesarean, Induced_cesarean, & Induced** and exports CSV results into the updated dataset archive `data/processed/OutputFromNotebook4_EHG_Dataset/`.
5. **`notebooks/05_Calculated Changes and Comparing Delivery Groups.ipynb`**: This notebook analyzes longitudinal changes in median frequency across the 4 channels (`S1 - S4`) and uses descriptive statistics, visualizations, and non-parametric tests (`Kruskal-Wallis and Mann-Whitney U`) to compare these changes across different delivery outcomes (cesarean, induced, & both).
