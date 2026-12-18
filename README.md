# Machine Learning in Python

Machine learning projects completed for the **Machine Learning** course (KTU, 2026): regression,
probabilistic classifiers, decision trees, SVMs, a shallow neural network and a final project on
late-delivery prediction. Every notebook is fully executed, so all results and plots are visible
directly on GitHub.

![Python](https://img.shields.io/badge/Python-3.14-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.9-F7931E?logo=scikitlearn&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-2.14-EE4C2C?logo=pytorch&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-3.1-150458?logo=pandas&logoColor=white)

## Projects

| # | Project | Problem | Methods |
|---|---------|---------|---------|
| 01 | [Regression and classification](01-regression-and-classification/regression_and_classification.ipynb) | Bike-sharing demand and satellite soil classes | Linear regression, polynomial & interaction terms, logistic regression, LDA, QDA, ROC / AUC, threshold tuning |
| 02 | [Network traffic classification](02-network-traffic-classification/network_traffic_classification.ipynb) | Detecting cyberattacks in network connections (5 classes) | Decision trees, GridSearchCV, cost-complexity pruning, linear & RBF SVM, class weights, PyTorch neural network |
| 03 | [Olist late-delivery prediction](03-olist-late-delivery-prediction/olist_late_delivery_prediction.ipynb) | Which e-commerce orders are likely to arrive late? | Random forest, k-nearest neighbours, top-10 % ranking evaluation, error analysis |

### 01 · Regression and classification (weeks 2–6)
- **Bike-sharing demand:** chronological train / validation / test split, separate models for casual and
  registered riders (baseline, linear, curved and interaction models). On the unseen winter test period the
  chosen models reach R² ≈ 0.50 (casual) and 0.49 (registered), clearly beating the mean baseline.
- **From regression to classification:** predicting high-share hours with logistic regression and showing the
  accuracy paradox against an "always no" baseline.
- **Satellite data:** logistic regression vs LDA vs QDA (validation AUC ≈ 0.91), then decision-threshold selection
  with Youden's J, F1 and a cost function (5 · FN + FP), and the effect of a smaller training set.

<img src="images/satellite_roc_curves.png" alt="Validation ROC curves for logistic regression, LDA and QDA" width="480">

### 02 · Network traffic classification (weeks 8–11)
Classifying 145k network connections into normal traffic and four attack types (`dos`, `probe`, `r2l`, `u2r`),
where the rare classes matter most.

| Model | Test balanced accuracy | Test macro F1 |
|-------|------------------------|---------------|
| Decision tree (GridSearchCV) | 0.925 | 0.935 |
| Pruned decision tree (cost-complexity) | **0.952** | **0.952** |
| Linear SVM (scaled) | 0.861 | 0.896 |
| RBF SVM | 0.860 | 0.897 |
| RBF SVM, balanced class weights | 0.967 | 0.773 |

The notebook also compares scaling effects on trees vs SVMs, the trade-off between catching rare attacks
and false alarms, and eight shallow neural-network configurations (hidden size × learning rate × activation)
built in PyTorch.

<img src="images/traffic_confusion_matrix.png" alt="Test confusion matrix of the pruned decision tree" width="480">

### 03 · Olist late-delivery prediction (team project, my part)
Which orders from the Brazilian Olist marketplace will arrive late? Models rank orders by predicted late
probability, and the top 10 % are flagged for attention.

- **Random forest** (`min_samples_leaf = 100`) flags **495** late orders in the top 10 % of validation orders,
  against 466 for tuned KNN and 180.7 for random flagging; on test: 88 vs 75 vs 67.0.
- **Error analysis:** short delivery promises are 1.1 % of training orders but 16.8 % of test orders, a
  distribution shift that explains most missed late orders.

<img src="images/olist_late_rate_by_promise.png" alt="Late rate by promised delivery days, training vs test" width="480">

## How to run

```bash
git clone https://github.com/MykolasL/machine-learning.git
cd machine-learning
python -m venv .venv
.venv\Scripts\activate        # Windows  (macOS/Linux: source .venv/bin/activate)
pip install -r requirements.txt
jupyter notebook
```

Each notebook reads its data from its own folder. Run the cells from top to bottom.

## Repository structure

```
machine-learning/
├── 01-regression-and-classification/     # notebook + bikes.csv, satellite_train.csv
├── 02-network-traffic-classification/    # notebook + traffic.csv
├── 03-olist-late-delivery-prediction/    # notebook + olist_orders.csv
├── images/
└── requirements.txt
```

## Data

| File | Source |
|------|--------|
| `bikes.csv` | [UCI Bike Sharing Dataset](https://archive.ics.uci.edu/dataset/275/bike+sharing+dataset) (CC BY 4.0) |
| `satellite_train.csv` | [UCI Statlog (Landsat Satellite)](https://archive.ics.uci.edu/dataset/146/statlog+landsat+satellite) (CC BY 4.0) |
| `traffic.csv` | Course-provided sample of KDD Cup 1999 network intrusion data |
| `olist_orders.csv` | Prepared from the [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (CC BY-NC-SA 4.0) |

## License

Code is released under the [MIT License](LICENSE). Datasets remain under their original licenses.

---
**Author:** Mykolas Logminas · [GitHub](https://github.com/MykolasL)
