# Wine Quality Classification

This project is a classical machine-learning analysis on the Wine Quality dataset.

The goal was to test whether physicochemical measurements can predict wine-quality categories with reasonable accuracy, and to compare a few standard models under the same preprocessing logic.

This project should be read together with my MLP version of the same problem, where I tested whether a neural-network approach improves the result.

I treated this as a full ML workflow:

```text
data cleaning
-> target transformation
-> class balancing
-> model comparison
-> tuning
-> evaluation
-> feature interpretation
```

---

## What I was trying to answer

The basic question was:

```text
Can chemical properties such as alcohol, sulphates, acidity, and density help classify wine quality?
```

A second more practical question was:

```text
Which model gives the best balance between performance and interpretability for this dataset?
```

This is why I did not only train one model. I compared multiple classical methods first, then focused on the best-performing one.

---

## Dataset

The dataset contains red and white wine samples with physicochemical measurements.

The features are:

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

The original quality score was transformed into four categories:

| Class | Meaning | Score range |
|---:|---|---|
| 0 | Poor | 0-5 |
| 1 | Average | 5-6 |
| 2 | Good | 6-7 |
| 3 | Excellent | 7-9 |

This transformation makes the problem easier to interpret, but it also removes some detail from the original score. That is a trade-off.

---

## Preprocessing

The preprocessing included:

- Handling missing values
- Removing duplicate rows
- Checking the class distribution
- Reclassifying the target variable
- Removing weak or irrelevant features where needed
- Applying SMOTE to reduce class imbalance

Class imbalance matters here because wine-quality scores are not evenly distributed. Without balancing, a model can look better than it really is by learning the dominant classes.

---

## Models tested

I tested four classical classifiers:

- Random Forest
- Support Vector Machine
- K-Nearest Neighbors
- Decision Tree

The purpose was not to use the most complicated model. The purpose was to establish which model works best for this dataset after the same preprocessing steps.

---

## Results

| Model | Precision | Recall | F1 score | Accuracy |
|---|---:|---:|---:|---:|
| Random Forest | 0.73 | 0.74 | 0.73 | 74.45% |
| SVM | 0.45 | 0.48 | 0.45 | 47.88% |
| KNN | 0.64 | 0.65 | 0.64 | 65.31% |
| Decision Tree | 0.63 | 0.63 | 0.63 | 63.47% |

Random Forest performed best overall.

The selected Random Forest parameters were:

```text
n_estimators = 200
max_depth = 30
min_samples_split = 2
min_samples_leaf = 1
max_features = auto
```

---

## Interpretation

The most important features were:

1. Alcohol
2. Sulphates
3. Citric acid

This result makes sense: these variables are more directly connected with the chemical profile of the wine.

The weaker part of the model is the separation between Poor and Average wines. Their feature distributions overlap, so the model struggles more there. That is important because a single accuracy number can hide this kind of weakness.

---

## Visuals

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

## Files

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

Clone the repository:

```bash
git clone https://github.com/ekitsoulis/Wine-Quality-Classification.git
cd Wine-Quality-Classification
```

Create a virtual environment:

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

Install the dependencies:

```bash
pip install -r requirements.txt
```

Run the notebook:

```bash
jupyter notebook Project_COS_624.ipynb
```

---

## Limitations

This is a useful project, but it has limits.

The main limitations are:

- The dataset is relatively small.
- Wine quality is partly subjective, while the model only uses chemical measurements.
- The target transformation simplifies the original quality score.
- SMOTE helps with imbalance, but synthetic samples are not the same as real observations.
- Accuracy alone is not enough; class-level performance matters.

---

## What I would improve next

If I continued this project, I would improve it in these ways:

1. Add cross-validation.
2. Add confusion matrices for every model.
3. Report macro-F1 and weighted-F1 more clearly.
4. Compare the Random Forest project directly with the MLP version.
5. Refactor the notebook into a cleaner Python pipeline.
6. Add a simple Streamlit app where a user can enter wine measurements and get a prediction.

---

## Main takeaway

Random Forest gave the strongest result in this experiment, but the more important lesson is that preprocessing and target definition matter a lot.

The model does not “understand wine quality.” It learns patterns from chemical measurements. That is useful, but it should not be overstated.
