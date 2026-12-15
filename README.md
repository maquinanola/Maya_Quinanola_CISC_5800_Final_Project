[README.md](https://github.com/user-attachments/files/36357322/README.md)
# Predicting dropout in substance use treatment

Maya Quinanola | Fordham University | Machine Learning, Fall 2026

[Notebook](TEDS_D.ipynb) · [Report](report/TEDS_D_Report.pdf) · [Data instructions](data/README.md)

Can admission records help predict whether a treatment episode will end in completion or dropout? I used the 2023 SAMHSA Treatment Episode Data Set for Discharges (TEDS-D). Of 1,474,025 discharges, 627,897 ended in completion and 324,461 in dropout. I excluded transfers and all other outcomes. A person can have more than one episode.

## Results

Both models used the same eight admission variables and the same 190,472 test episodes. I counted dropout as the positive class and used a probability threshold of 0.50.

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic regression | 0.7359 | 0.6472 | 0.4942 | 0.5604 | 0.7856 |
| Gradient-boosted trees | 0.7467 | 0.6657 | 0.5152 | 0.5809 | 0.8131 |

The trees identified 1,365 more dropouts overall and made 693 fewer false alarms than logistic regression. They still missed 31,460 of the 64,892 dropouts. Recall varied widely by treatment setting.

![Recall by treatment setting for both models](teds-dropout/figures/setting_recall.png)

## What helped?

I started with age at admission, primary substance, prior treatment episodes and service type. Adding frequency of use, referral source, employment and living arrangements raised validation recall from 38.22% to 50.16% for logistic regression.

Even when I replaced the four new variables with indicators of missing responses, recall reached 44.33%. That raises a question about how well these results would carry over to programs that collect information differently. L2 regularization had little effect. With eight variables, both logistic models had a validation ROC-AUC of 0.7883.

## Run the analysis

Download and extract the [2023 TEDS-D CSV](data/README.md). The raw file is excluded from Git.

### Google Colab

Open [Google Colab](https://colab.research.google.com/), upload `TEDS_D.ipynb`, then upload `tedsd_puf_2023.csv` in the Files panel. Wait for the upload to finish and select **Runtime → Run all**. If Colab asks for a restart after the first cell, restart and run all cells again. The cross-validation cell fits 36 models plus three refits and can take several minutes.

### Local Python

Put the CSV in `data/`. From the project folder on macOS or Linux, run the following commands with Python 3.12.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python analysis.py
python check_results.py
```

The notebook runs independently of the script. Both use seed 42 and write tables to [results](results/) and plots to [figures](figures/). The check compares the saved results with the reported scores and verifies that the notebook and script contain the same analysis. Run it after the analysis finishes.

The [LaTeX source](report/main.tex) uses the plots in PDF format. Run `pdflatex main.tex` twice from `report/` to rebuild the paper.
