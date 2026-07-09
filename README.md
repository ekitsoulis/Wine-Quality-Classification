# Wine Quality Classification with Classical Machine Learning

A supervised machine-learning project that predicts wine quality categories from physicochemical measurements. The project compares several classical classifiers and uses model evaluation plus feature-importance analysis to understand which chemical properties are most associated with wine-quality prediction.

---

## Project objective

The goal is not only to train a classifier, but to answer a practical analytics question:

> Can measurable physicochemical properties help classify wine quality in a way that supports quality-control, product evaluation, or inventory decision-making?

This project demonstrates a complete classical machine-learning workflow:

1. Data cleaning
2. Feature analysis
3. Class rebalancing
4. Model comparison
5. Hyperparameter tuning
6. Performance evaluation
7. Feature-importance interpretation

---

## Dataset

- **Dataset:** Wine Quality Dataset from Kaggle
- **Observations:** Red and white wine samples
- **Features:** 11 physicochemical variables
- **Target:** Wine quality score, reclassified into four categories

### Features used

- Fixed acidity
- Volatile acidity
- Citric acid
- Residual sugar
- Chlorides
- Free sulfur dioxide
- Total sulfur dioxide
- Density
- pH
- Sulphates
- Alcohol

### Target transformation

The original wine-quality score is transformed into four classes:

| Class | Meaning | Score range |
|---:|---|---|
| 0 | Poor | 0-5 |
| 1 | Average | 5-6 |
| 2 | Good | 6-7 |
| 3 | Excellent | 7-9 |

---

## Methodology

### 1. Data preprocessing

The preprocessing pipeline includes:

- Handling missing values
- Removing duplicate rows
- Inspecting class distribution
- Encoding the target variable into quality classes
- Removing weak or irrelevant features where appropriate
- Preparing the dataset for supervised classification

### 2. Class balancing

The dataset contains imbalanced quality classes. SMOTE is used to create a more balanced training set, reducing the risk that the model simply learns the majority class.

### 3. Model comparison

The project compares four classical machine-learning classifiers:

- Random Forest
- Support Vector Machine
- K-Nearest Neighbors
- Decision Tree

### 4. Hyperparameter tuning

The best-performing model is optimized through hyperparameter tuning. The selected Random Forest configuration uses:

```text
n_estimators = 200
max_depth = 30
min_samples_split = 2
min_samples_leaf = 1
max_features = auto
```

---

## Results

| Classifier | Precision | Recall | F1 Score | Accuracy |
|---|---:|---:|---:|---:|
| Random Forest | 0.73 | 0.74 | 0.73 | 74.45% |
| SVM | 0.45 | 0.48 | 0.45 | 47.88% |
| K-Nearest Neighbors | 0.64 | 0.65 | 0.64 | 65.31% |
| Decision Tree | 0.63 | 0.63 | 0.63 | 63.47% |

### Main finding

Random Forest produced the strongest overall performance, achieving **74.45% accuracy** and outperforming the other tested classifiers.

---

## Interpretation

The most influential features were:

1. Alcohol
2. Sulphates
3. Citric acid

These features were more informative for classification than several lower-impact physicochemical variables.

The model performed better on clearly separated quality groups, while Poor and Average wines were harder to distinguish because their chemical profiles overlap more strongly.

---

## Visual outputs

### Quality distribution before preprocessing

![Quality Distribution Before](Image/Quality_Score_Distribution_Before.png)

### Quality distribution after SMOTE

![Quality Distribution After](Image/Quality_Score_Distribution_After.png)

### Correlation heatmap

![Correlation Heatmap](Image/Correlation_Heatmap.png)

### Feature importance

![Feature Importance](Image/Feature_Importance_Chart.png)

### Multi-class ROC curve

![ROC Curve](Image/Multi_Class_ROC_Curve.png)

---

## Repository structure

```text
.
├── Project_COS_624.ipynb
├── Image/
│   ├── Correlation_Heatmap.png
│   ├── Feature_Importance_Chart.png
│   ├── Multi_Class_ROC_Curve.png
│   ├── Quality_Score_Distribution_After.png
│   └── Quality_Score_Distribution_Before.png
├── README.md
└── requirements.txt
```

---

## How to run

### 1. Clone the repository

```bash
git clone https://github.com/ekitsoulis/Wine-Quality-Classification.git
cd Wine-Quality-Classification
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it:

```bash
# Windows
.venv\Scripts\activate

# macOS/Linux
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the notebook

```bash
jupyter notebook Project_COS_624.ipynb
```

---

## Limitations

- The dataset is relatively small and structured, so the project is best viewed as a classical ML workflow demonstration.
- Wine quality is partly subjective, while the model only uses physicochemical measurements.
- The four-class target transformation simplifies the original score distribution.
- SMOTE helps with imbalance but can also create synthetic samples that may not fully represent real-world wine profiles.

---

## Future improvements

- Add cross-validation results.
- Add confusion matrices per model.
- Compare macro-F1 and weighted-F1 more explicitly.
- Add a cleaner `src/` pipeline instead of notebook-only execution.
- Build a small Streamlit demo for interactive prediction.
- Merge this project conceptually with the MLP version to compare classical ML vs neural-network performance.

---

## Portfolio relevance

This project demonstrates:

- Data preprocessing
- Feature engineering
- Class-imbalance handling
- Model comparison
- Hyperparameter tuning
- Model interpretation
- Clear communication of machine-learning results

It is suitable as a supporting portfolio project for data analyst, BI analyst, and junior machine-learning roles.
