# Measuring and Mitigating Dataset Shift in European Peer-to-Peer Credit Scoring

This repository holds the code and results for my MSc Data Science, AI and Digital Business dissertation at Gisma University of Applied Sciences (2026), *Measuring and Mitigating Dataset Shift in European Peer-to-Peer Credit Scoring: Adversarial Validation on Bondora Loans*.

The study replicates and extends Qian et al. (2022) on the public Bondora loan file. I measure how far loans issued after March 2018 differ from the loans used for training, using adversarial validation. I then look at what that shift costs in AUC and calibration, and whether Qian et al.'s three methods and four comparators reduce the damage. A leakage audit and an embargo (training stops in March 2018) come before every experiment.

## Repository layout

| Path | Content |
|---|---|
| `notebooks/01_full_pipeline_executed.ipynb` | The full pipeline with its saved outputs, sections 1 to 14. Section 13a holds the like-for-like and concept-shift checks. The notebook states research questions RQ1 to RQ5. |
| `results/` | CSV result tables written by the notebook. Every table in the thesis comes from these files. |
| `data/` | Folder for the Bondora file, which Git does not track. See the Data section below. |
| `requirements.txt` | Library versions used for the executed run. |
| `LICENSE` | MIT licence for the code. |

## Notebook sections

| Section | Content |
|---|---|
| 1 | Problem statement, research questions and design |
| 2 to 4 | Setup, utility functions and exploratory analysis |
| 4a | Random-split baseline |
| 4b | Leakage audit (T1 to T5) and embargo |
| 5 | Model families and specification |
| 6, 7 | Main experiment (adversarial AUC, accuracy cost, calibration, remedies) and plots |
| 8 | Run without the previous-repayments field |
| 9 | Time-gap analysis (adversarial AUC, model AUC, PSI) |
| 10 | Groups by test-likeness inside each test block |
| 11 | Default windows of 6 and 24 months |
| 12 | Decision rules R1 to R3 |
| 13 | Second window, training to March 2020 |
| 13a | Like-for-like gap and concept-shift checks |
| 14 | Limitations |

## Data

The Bondora loan file is not stored in this repository. The public loan data come from Bondora's public reports page (https://www.bondora.com/en/public-reports). To run the notebook, I create a folder called `data` in the repository folder and save the file there as `data/LoanData.csv`. If that page no longer works, the dataset is also on my Google Drive at https://drive.google.com/drive/folders/1TTYW_4AxXz9XgKhaDtkkQSk2KaZTFbN_.

| Item | Detail |
|---|---|
| Source | Bondora public loan data (peer-to-peer consumer loans) |
| Snapshot used | 22 August 2024 (latest recorded payment date) |
| Rows | 409,951 loans issued from 28 February 2009 to 22 August 2024 |
| Countries | Finland 189,507; Estonia 177,010; Spain 31,111; Netherlands 12,027; Slovakia 296 |
| Default label | Default within 12 months of issue. Only loans with a complete 12-month window are used (322,646 loans) |
| Fields used | Loan amount, duration, age, income, new customer, education, number and amount of previous loans, previous repayments, verification type, language, home ownership and country |
| Fields never loaded | Bondora's rating, interest rate, ProbabilityOfDefault, ExpectedLoss, gender, debt-to-income, free cash, liabilities and occupation. Most of these leak the outcome. |
| Training and test periods | Training February 2009 to March 2018; calibration April to June 2018; tests July 2019 to 22 August 2023 |

Bondora refreshes the file daily, so a later download holds more loans and gives slightly different numbers.

## Reproducing the results

The saved outputs were produced with Python 3.13 and the library versions in `requirements.txt`. I installed those first and then opened `notebooks/01_full_pipeline_executed.ipynb` in Jupyter and used Run All. The notebook looks for the Bondora file at `data/LoanData.csv`.

```
pip install -r requirements.txt
jupyter notebook
```

The same run can be done without opening the notebook.

```
jupyter nbconvert --to notebook --execute notebooks/01_full_pipeline_executed.ipynb --output-dir out
```

The environment variables `DATA_PATH` (default `data/LoanData.csv`) and `OUT_DIR` (default `results`) change the file locations. Seeds are fixed, with a master generator seeded at 42, three seeds in the main run and two in the sensitivity runs. A full run is slow on a laptop. Setting `SMOKE=1` gives a reduced run for a quick check, and its numbers differ from those in the thesis.

## Limitations

- The study covers a single platform, Bondora only. Nothing establishes that the same magnitudes hold on Lending Club, Prosper or other platforms.
- The 2020 to 2022 window includes pandemic-era regime shocks, including temporary lending halts in Finland and Spain and a late-2020 restart in Finland (Bondora, 2021). Later deterioration combines gradual drift with sudden disruptions.
- Adversarial AUC evaluates input features only and cannot detect concept shift by construction.
- Results reflect one default definition and one main model family.

## Citation

Opoku-Pare, E.A. (2026) *Measuring and Mitigating Dataset Shift in European Peer-to-Peer Credit Scoring: Adversarial Validation on Bondora Loans*. MSc dissertation, Gisma University of Applied Sciences.
