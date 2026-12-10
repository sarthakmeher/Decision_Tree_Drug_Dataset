
# Drug Classification Using Decision Tree

## Project Overview
This project uses a Decision Tree Classifier to predict drug categories based on patient attributes such as age, gender, blood pressure, cholesterol level, and sodium-to-potassium ratio.

**Note:** This is an educational machine learning project, not a medical recommendation system.

## Dataset
**File:** `drug_medicine.csv`

The dataset contains 200 records and 6 columns.

| Feature | Description |
|---|---|
| Age | Patient age |
| Sex | Gender |
| BP | Blood pressure |
| Cholesterol | Cholesterol level |
| Na_to_K | Sodium-to-potassium ratio |
| Drug | Drug category (Target) |

## Technologies Used
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project Workflow
1. Data loading and exploration
2. Data preprocessing
3. Handling categorical variables
4. Exploratory Data Analysis (EDA)
5. Feature selection
6. Train-test splitting
7. Decision Tree model training
8. Model evaluation
9. Decision Tree visualization
10. Sample prediction

## Machine Learning Algorithm
**Decision Tree Classifier**

The Decision Tree algorithm makes predictions by splitting data into smaller groups based on feature conditions. It uses the Gini criterion to determine the best splits.

### Model Configuration

```python
DecisionTreeClassifier(
    criterion="gini",
    splitter="best",
    max_depth=5,
    min_samples_split=2,
    min_samples_leaf=1
)
```

## Model Evaluation

| Metric | Score |
|---|---:|
| Accuracy | 100% |
| Weighted Precision | 100% |
| Weighted Recall | 100% |
| Weighted F1-Score | 100% |

## Target Classes
- `drugA`
- `drugB`
- `drugC`
- `drugX`
- `drugY`

## Example Prediction
The notebook tests a sample patient with the following attributes:

- Age: 51
- Gender: Male
- Blood Pressure: High
- Cholesterol: Normal
- Na_to_K: 10

**Recorded Prediction:** drugB

This is only a model output for an educational example and must not be used to make medication decisions.

## Project Structure

```text
Drug-Classification-Decision-Tree/
│
├── Decision_Tree_Drug_Dataset.ipynb
├── drug_medicine.csv
└── README.md
```

## Installation

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```


