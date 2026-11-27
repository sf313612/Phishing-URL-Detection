# Phishing URL Detection: Data Quality and Model Reliability Analysis

An analysis of phishing URL detection focused on data quality, feature reliability, model comparison, and model generalization to previously unseen domains.

## Project Overview

Phishing detection models can achieve high evaluation scores, but these results do not always reflect their ability to identify previously unseen threats.

This project investigates how dataset characteristics and feature selection affect phishing URL classification. It compares several machine learning models and evaluates their performance under different data splitting strategies.

The main objectives are:
- Investigate dataset quality and identify potential inconsistencies.
- Review feature sources and identify potentially unreliable features.
- Compare machine learning models using different feature sets.
- Evaluate model generalization to previously unseen domains.
- Analyze classification errors and model limitations.

## Dataset

**PhiUSIIL Phishing URL (Website) Dataset**

- Source: [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/967/phiusiil+phishing+url+dataset)
- Dataset ID: 967
- License: CC BY 4.0
- Records: 235,795
- Features: 54
- Target: Binary classification

The original target labels were mapped as follows:

| Label | Meaning |
|---|---|
| 1 | Phishing |
| 0 | Legitimate |

## Project Structure

```text
phishing-url-detection/
│
├── notebooks/
│   ├── 01_data_investigation.ipynb
│   ├── 02_feature_provenance_and_leakage.ipynb
│   ├── 03_model_comparison.ipynb
│   └── 04_reliability_evaluation.ipynb
│
├── results/
│   └── figures/
│
├── README.md
└── requirements.txt
```

## Analysis Workflow

### 1. Data Investigation

Examined the dataset structure, data types, class distribution, missing values, duplicate records, and URL-related inconsistencies.

Key observations:
- No missing values or exact duplicate rows.
- Repeated URLs with inconsistent feature values were identified.
- Some domains appeared with multiple target labels.
- Many records had mismatches between the stored and actual URL lengths.

### 2. Feature and Leakage Analysis

Investigated the available feature descriptions and grouped features according to their possible data sources.

Particular attention was given to `URLSimilarityIndex`, which demonstrated unusually strong predictive performance when used independently. In result, features with uncertain provenance or prediction-time availability were excluded from the main model feature sets.

Three feature configurations were prepared:
- **URL-only:** direct URL-related features.
- **URL + derived:** URL features and additional derived characteristics.
- **Extended:** a broader set of URL and webpage-related features.

### 3. Model Comparison

Compared three classification algorithms:
- Logistic Regression
- Decision Tree
- Random Forest

Models were evaluated using Accuracy, Precision, Recall, F1-score, and ROC-AUC.

A preprocessing pipeline was used for numerical and categorical features to ensure that transformations were fitted only on the training data.

### 4. Reliability Evaluation

Evaluated model generalization using domain-based data splitting. `StratifiedGroupKFold` was used to create training, validation, and test sets while keeping records from the same domain within a single split.

This approach helped assess performance on domains not encountered during training. The best-performing configuration was selected using validation results and then evaluated on the held-out test set.

## Results

### Final Model Performance

The selected configuration was **Random Forest with the Extended feature set**.

| Metric | Test Result |
|---|---:|
| Accuracy | 99.96% |
| Precision | 100.00% |
| Recall | 99.92% |
| F1-score | 99.96% |
| ROC-AUC | 100.00% |

### Confusion Matrix

| | Predicted Legitimate | Predicted Phishing |
|---|---:|---:|
| Actual Legitimate | 19,381 | 0 |
| Actual Phishing | 12 | 14,560 |

The model produced no false positives and missed 12 phishing URLs in the test set.

![Confusion Matrix](results/figures/Confusion%20Matrix.png)

### Evaluation Strategy Comparison

Random and domain-based splitting produced similarly high evaluation scores.

| Evaluation Strategy | Accuracy | F1-score | ROC-AUC |
|---|---:|---:|---:|
| Random Split | 99.99% | 99.99% | 100.00% |
| Domain-based Split | 99.96% | 99.96% | 100.00% |

![Evaluation Strategy Comparison](results/figures/Evaluation%20Strategy%20Comparison.pngg)

The small difference suggests that the model maintained high performance under domain-based evaluation. However, these results should be interpreted in the context of the dataset and the evaluation methodology.

## Limitations

Despite the high evaluation scores, several limitations remain:

- The dataset may contain dataset-specific patterns that influence model performance.
- The provenance and prediction-time availability of some webpage-derived features are not fully established.
- The evaluation does not include temporal testing or independent external datasets.
- High performance on this dataset does not guarantee equivalent results on real-world phishing traffic.

The project therefore focuses not only on classification performance but also on data quality, feature reliability, and evaluation design.

## Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab
- Jupyter Notebook

## How to Run

1. Clone the repository:

```bash
git clone https://github.com/sf313612/Phishing-URL-Detection-Data-Quality-and-Model-Reliability-Analysis.git
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Download the dataset from the [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/967/phiusiil+phishing+url+dataset).

4. Open the notebooks in the `notebooks/` directory and run them in numerical order.

**Note:** The dataset is not included in this repository. Update the dataset path in the notebooks if necessary.

## License

The dataset is distributed under the CC BY 4.0 license. This project is an independent educational study.