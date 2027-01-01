# ATG_Iris_Classification

Task 1 submission for the **AI Tech Gen Technologies** Data Science Internship: classifying Iris flower species (*setosa*, *versicolor*, *virginica*) from sepal and petal measurements.

## Dataset
Uses the classic Iris dataset (150 samples, 4 numeric features, 3 classes) loaded via `scikit-learn`'s `load_iris(as_frame=True)` with an optional `data/iris.csv` fallback/export. If your batch portal provides a custom CSV, place it at `data/iris.csv` before running.

## Project Structure
- `iris_classification.py` — End-to-end data check, stratified train/test split, Logistic Regression vs. Random Forest training, evaluation, plots, and sample predictions.
- `requirements.txt` — Python dependencies.
- `data/iris.csv` — Optional exported/local dataset copy.
- `outputs/` — Generated confusion matrix and feature importance charts.

## How to Run
```bash
pip install -r requirements.txt
python iris_classification.py
