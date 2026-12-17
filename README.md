# M515 Project Copy 2: Default of Credit Card Clients

## Included folders

- `main_notebook/M515P_cp2.ipynb`: completed notebook with executed cell outputs saved inside.
- `main_notebook/M515P_cp2.html`: HTML export with code and results.
- `data/default of credit card clients.xls`: original UCI Excel dataset supplied for this project.
- `data/default_of_credit_card_clients.csv`: offline-ready CSV converted from the supplied Excel dataset.
- `outputs/`: saved comparison tables and charts.
- `requirements.txt`: Python package list.

## Dataset source

UCI Machine Learning Repository, Default of Credit Card Clients:
https://archive.ics.uci.edu/dataset/350/default+of+credit+card+clients

Dataset citation: Yeh, I. (2009). Default of Credit Card Clients [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C55S3H

## Run in VS Code or Jupyter

Extract the ZIP and keep the three folders together. Install the required packages:

`pip install pandas numpy matplotlib scikit-learn jupyter nbconvert`

Open `main_notebook/M515P_cp2.ipynb` and run all cells. The notebook reads the CSV from the `data` folder and saves charts and tables to `outputs`. It does not need internet access or an Excel reader.

## Run in Google Colab

Upload and open `M515P_cp2.ipynb`. If the project folder is not mounted, upload `default_of_credit_card_clients.csv` from the ZIP when the notebook asks for the dataset.

## Notes

The model is a teaching and audit example, not a production credit decision tool. The dataset represents 2005 clients from a Taiwanese bank. Fairness results are specific to the test split. Sex and age are excluded from model predictors but retained for group auditing. The notebook uses default Matplotlib font settings and does not request Times New Roman or DejaVu Serif.
