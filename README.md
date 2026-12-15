# Customer Churn Prediction
This project studies whether customer account information can help a telecom company identify customers who may leave. It compares four classification algorithms and a dummy baseline using cross-validation, then evaluates the selected model on unseen data.

## Dataset and Setup

This project uses the IBM Telco Customer Churn dataset.
The dataset is included in the project folder as
`Telco-Customer-Churn.csv`.

No additional dataset download is required. Follow the
execution instructions provided below to run the project.

Dataset source:
https://www.kaggle.com/datasets/blastchar/telco-customer-churn


## Results

Gradient Boosting achieved the best cross-validation
performance among the tested models.

- Selected Model: Gradient Boosting
- Accuracy: 80.70%
- ROC-AUC Score: 0.8456
- Cross-Validation Average Precision: 0.6700
- Correctly Identified Churn Customers: 194
- Missed Churn Customers: 180

The important features identified were tenure,
contract type and total charges.


## Limitations
A public snapshot cannot establish future performance or causal relationships. A controlled pilot and later-period validation are needed before deployment.

## References

- IBM Telco Customer Churn Dataset
- Scikit-learn Documentation

These resources were used as references for understanding
the dataset, developing machine learning models and
evaluating their performance.



# Instructions for Project Verification and Execution


This project can be reviewed directly on GitHub or executed on a local computer to verify the results.

### Option 1: View the Project Without Running the Code

1. Open the GitHub repository.
2. Click on the customer_churn.ipynb file.
3. The Python code, explanations, graphs and model results can be viewed directly on GitHub.
4. Alternatively, download the customer_churn.html file and open it in a web browser.

No software installation is required for this option.

### Option 2: Run the Project on a Local Computer

#### Prerequisites

Please ensure that the following software is installed:

- Python 3
- Visual Studio Code or Jupyter Notebook
- Git (required only for cloning the repository)

#### Step 1: Download the Project

Open the GitHub repository, click the green Code button and select Download ZIP.

Extract the downloaded ZIP file.

#### Step 2: Open the Project

Open Visual Studio Code.

Go to File > Open Folder and select the extracted project folder.

#### Step 3: Open the Terminal

In Visual Studio Code, select Terminal > New Terminal.

Make sure the terminal is opened inside the project folder.

#### Step 4: Install the Required Libraries

Run the following command in the terminal:

```bash
python -m pip install -r requirements.txt
```

Wait until all the required libraries are installed.
If the python command is not recognised, use python3 instead.

#### Step 5: Open the Notebook

Open the customer_churn.ipynb file in Visual Studio Code.
Install the Python and Jupyter extensions if prompted.

```bash
python -m pip install notebook
```

```bash
python -m jupyter notebook
```

Select the Python kernel where the required libraries were installed.

#### Step 6: Execute the Notebook

Click Run All at the top of the notebook.
The notebook will display the data analysis, visualisations, model comparison, evaluation results and final observations.

### Expected Results

- Selected Model: Gradient Boosting
- Accuracy: 80.70%
- ROC-AUC Score: 0.8456
- Cross-Validation Average Precision: 0.6700
- Correctly Predicted Churn Customers: 194
- Precision: 67.83%
- Recall: 51.87%
- F1-score: 58.79%
- Test Average Precision: 0.6636

These results are expected when using the same dataset, model settings and compatible library versions.

### Important Notes

- The dataset is already included in the project folder.
- Keep the dataset and notebook in the same folder.
- No separate dataset download is required.
- No API key or database connection is required.
- Run the notebook cells in order to reproduce the results.
