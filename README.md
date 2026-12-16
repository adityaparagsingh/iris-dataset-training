# Iris Species Classification with Random Forest

A machine learning project that classifies iris flowers into three species (**Setosa**, **Versicolor**, and **Virginica**) using a Random Forest Classifier trained on the classic Iris dataset.

## Overview

* **Dataset:** Iris Flower Dataset (150 samples, 4 features: sepal length, sepal width, petal length, and petal width)
* **Algorithm:** Random Forest Classifier (`scikit-learn`)
* **Task:** Multi-class Classification

## Prerequisites

Make sure you have Python installed along with the required libraries:

```bash
pip install scikit-learn pandas numpy
```

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com
   cd your-repo-name
   ```

2. Run the training script:
   ```bash
   python main.py
   ```

## Model Workflow

1. **Data Loading:** Loaded the Iris dataset and split features (`X`) from target species labels (`y`).
2. **Train-Test Split:** Divided the data into training (80%) and testing (20%) sets.
3. **Training:** Fitted a `RandomForestClassifier` on the training data.
4. **Evaluation:** Evaluated model performance on the test set using accuracy score, confusion matrix, and classification report.

## Results

* **Test Accuracy:** ~96.7% *(Update with your actual score after running `main.py`)*
