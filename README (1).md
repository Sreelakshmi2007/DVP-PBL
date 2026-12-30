# Banking Management System Using Python

## Project Details
Data Visualization Using Python – PBL, II Year I Semester.
Geethanjali College of Engineering and Technology (Autonomous).
Prepared by G. Sree Lakshmi (25R11A6215) and G. Praneetha (25R11A6222).
Guide: Ms. G. Sri Lavanya.

## Objective
Analyze sample banking transactions using Pandas and NumPy and visualize them using Matplotlib and Seaborn. This is an educational prototype, not a real banking application.

## Requirements
Python 3.9 or later, pandas, numpy, matplotlib, seaborn.

## Installation
```bash
python -m pip install pandas numpy matplotlib seaborn
```

## Run
Open a terminal in the project folder and run:
```bash
python banking_analysis.py
```
Outputs are saved automatically in the outputs folder.

## Files
- banking_analysis.py: Python source code
- banking_transactions.csv: sample input
- outputs/summary.txt: calculated summary
- outputs/transaction_pie.png: transaction distribution
- outputs/account_bar.png: account comparison
- outputs/weekly_trend.png: weekly trend
- outputs/deposit_withdrawal.png: deposit and withdrawal comparison

## Dataset
Columns: Date, Account, Type, Amount. Use YYYY-MM-DD dates and positive numeric amounts. Duplicate and invalid rows are removed.

## Note
This package uses the seven sample records explicitly shown in the project report (including one Transfer). Its calculated outputs therefore differ from the illustrative 30-transaction results in the report. Replace the CSV with your full dataset to reproduce full-dataset results. Transfers are included in total transaction value but excluded from deposit-minus-withdrawal net flow.
