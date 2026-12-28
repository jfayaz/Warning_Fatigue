# Notebooks for "Does the apparent cry-wolf effect of storm warnings reflect learning or place?"

Please download the repository from the following Dropbox link:

    https://www.dropbox.com/scl/fo/8tb0bnnzf1b78azhl92bn/AEaqRbmXyL1E27IU9LiBsV4?rlkey=d5etko4g4ir2suoqa4p9of6ce&dl=0

Each notebook recreates one figure or table of the paper, or a few that share the same models. It holds all the code that it uses and runs on its own, in any order. `00_data_exploration.ipynb` shows the data before any model is fitted.

## Folders

| Folder | Content |
|---|---|
| this folder | notebooks that run on the sample of the original dataset|
| `Sample_Data` | the sample, with a description of every file |
| `Paper-Version` | the same notebooks for the complete data, which recreate the figures and tables of the paper |

## Notebooks

| Notebook | Recreates | Content | Sample | Paper version |
|---|---|---|---|---|
| `00_data_exploration.ipynb` | none | Data exploration | 6 s, 1 GB | 10 s, 4 GB |
| `01_Fig1.ipynb` | Fig. 1 | Framework of the study | 6 s, 1 GB | 5 s, 1 GB |
| `02_Fig2_ED_Table1.ipynb` | Fig. 2, Extended Data Table 1 | Response of traffic to warnings | 22 s, 3 GB | 79 s, 12 GB |
| `03_Fig3_Fig4_ED_Table3.ipynb` | Fig. 3, Fig. 4, Extended Data Table 3 | False alarms before and after the current warning, and their sources | 7 min, 14 GB | 21 min, 57 GB |
| `04_Fig5_ED_Table4.ipynb` | Fig. 5, Extended Data Table 4 | Casualties and false alarms before and after the event | 10 s, 1 GB | 22 s, 1 GB |
| `05_Fig6_ED_Table8_ED_Table5.ipynb` | Fig. 6, Extended Data Table 8, Extended Data Table 5 | Flash floods by record | 11 min, 12 GB | 43 min, 46 GB |
| `06_Fig7.ipynb` | Fig. 7 | Measurement error in warning histories | 2 min, 13 GB | 9 min, 54 GB |
| `07_ED_Table2.ipynb` | Extended Data Table 2 | Response and slopes by comparison | 2 min, 5 GB | 12 min, 19 GB |
| `08_ED_Table7_ED_Table6.ipynb` | Extended Data Table 7, Extended Data Table 6 | Hypotheses and further tests | 2 min, 6 GB | 7 min, 25 GB |
| `09_Table1.ipynb` | Table 1 | Within-station effects of false and verified warnings | 72 s, 8 GB | 5 min, 29 GB |

The last two columns give the time and the memory of a run with six threads.

## How to run

1. Install Python 3.13 and the packages: `pip install -r requirements.txt`.
2. Open a notebook in this folder and run all cells. The figures are written to `Sample_Data/figures`.
3. For the complete data, open the notebook in `Paper-Version` and set `DATA` in its first code cell to the data folder. The figures are written to the folder in `FIGURES`.
