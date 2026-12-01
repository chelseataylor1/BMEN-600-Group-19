# BMEN 600 Project — Group 19
**Authors:** Chelsea Taylor, Gillian Twible, Jerold Lukaszuk, Michael Cuch  
**Date:** November 26, 2026

## Research Question
How do longitudinal changes in the median frequency of uterine EHG signals between ~23 and 31 weeks of gestation differ among pregnancies resulting in induced labour, cesarean delivery, or both, and which recording channels (S1–S4) show the greatest differences between groups?

## Dataset & Access
This project uses the open-access *Icelandic 16-electrode Electrohysterogram Database (`icehg-ds`, v1.0.1)* from PhysioNet:  
https://www.physionet.org/content/icehg-ds/1.0.1/

No manual download is required to run the main pipeline-Notebook `01` pulls the records directly via `wfdb`.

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
* **Packages:** `numpy`, `pandas`, `wfdb`, `scipy`, `matplotlib`
* **Path notes:** Notebook `00` (initial exploration) reads from Google Drive (`/content/drive/MyDrive/BMEN 600/EHG Dataset/files/icehg-ds/1.0.1`). Notebooks `01`–`05` run self-contained using PhysioNet/GitHub data and packaged `.zip`/`.csv` outputs.

## Analysis Steps & Expected Outputs
1. **`notebooks/01_Matched_Pregnancy_Selection_and_Dataset_Preparation.ipynb`**: Downloads  **(`icehg-ds`, v1.0.1)** via `wfdb`, filters for matched pregnancies with 2 longitudinal recordings (`~23 and ~31 weeks`), preprocessing signals and exports `data/processed/OutputFromNotebook1_EHG_Dataset.zip`.
2. **`notebooks/02_Creating_S4_and_Trimming_EHG_Recordings-2.ipynb`**: Loads the 35 matched pregnancies (70 recordings), derives filtered channel **S4** (`S1 - S2 + S3`), trims the first and last 2.5 minutes of each recording, and saves `data/processed/OutputFromNotebook2_EHG_Dataset.zip`.
3. **`notebooks/03_Visually_Inspecting_The_Data.ipynb`**: Generates 280 signal plots across `S1 - S4` and after signal-quality checklists retained 34 paired pregnancies (68 recordings) in `Visual_Inspection_Notebook3Output/EHG_Visual_Inspection_S1[to]S4.zip`.
4. **`notebooks/04_Notebook_Group/ (04a, 04b, 04c)`**: Computes longitudinal median frequency changes (`~23 to ~31 weeks`) across `S1 - S4` for the **Cesarean, Induced-Cesarean, & Induced** cohorts, exporting `Notebook4a.csv`, `Notebook4b.csv`, & `Notebook4c.csv` to `data/processed/OutputFromNotebook4_EHG_Dataset/`.
5. **`notebooks/05_Calculated Changes and Comparing Delivery Groups.ipynb`**: **Primary analysis & report outputs.** Combines Notebook 04's CSVs, runs descriptive statistics, generates group comparison (Table 3), and executes Kruskal-Wallis and Mann-Whitney U tests across delivery groups (Table 4).

## Submitted Version
* **Current commit:** on `main` is ***.
