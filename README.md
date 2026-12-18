# Customer Churn Prediction

## Project Overview

This project explores how machine learning can identify telecom customers who are likely to discontinue their services. It covers data exploration, preprocessing, feature engineering, model training and performance evaluation.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Project Features

- Customer data exploration and visualisation
- Missing value handling
- Feature engineering
- Classification model comparison
- Hyperparameter tuning
- Cross-validation
- Model performance evaluation
- Feature importance analysis
- Decision threshold analysis
- Customer retention planning

## How to Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/bharath951511-crypto/customer-churn-prediction.git
```

### 2. Open the project folder

```bash
cd customer-churn-prediction
```

### 3. Create a virtual environment

```bash
python3 -m venv .venv
```

### 4. Activate the virtual environment

For macOS and Linux:

```bash
source .venv/bin/activate
```

For Windows:

```bash
.venv\Scripts\activate
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

### 6. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `customer_churn.ipynb` and run all cells to view the analysis, graphs and model results.

### 7. Generate the HTML report

```bash
python -m jupyter nbconvert --to html customer_churn.ipynb
```

## Project Files

| File | Description |
|---|---|
| customer_churn.ipynb | Main machine learning notebook |
| customer_churn.html | Exported project report |
| Telco-Customer-Churn.csv | Dataset used for analysis |
| requirements.txt | Required Python libraries |
| README.md | Project documentation |
| .gitignore | Excludes unnecessary local files |
