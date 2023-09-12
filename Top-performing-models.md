Evaluation results of the best [scikit-learn](https://scikit-learn.org/stable/) classifiers - see the [research release](https://github.com/michal-kapala/dubRE/releases/tag/dubRE-research) for full results.

The below classifiers were tested in plugin-simulating pipeline (function name classifier selects input for cross-reference paths classifier).

No hyperparameter tuning was applied.

# Function names 

Top 3 best performing function name classifiers:
* binary classification
* balanced training and testing datasets
* +118,000 total samples
* 1 fastText-vectorized text feature
* training/test split ratio 4:1

| # | Classifier | Accuracy | Precision | Recall | F1 |
| --- | --- | --- | --- | --- | --- |
| 1 | [Gaussian Naive Bayes](https://scikit-learn.org/stable/modules/generated/sklearn.naive_bayes.GaussianNB.html) | 0.61856 | 0.58144 | 0.85549 | 0.692 |
| 2 | [AdaBoost](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.AdaBoostClassifier.html) | 0.61873 | 0.58926 | 0.79217 | 0.676 |
| 3 | [Multi-Layer Perceptron](https://scikit-learn.org/stable/modules/generated/sklearn.neural_network.MLPClassifier.html) | 0.61835 | 0.59018 | 0.78285 | 0.673 |

# Cross-reference paths

Top 3 best performing cross-reference path classifiers (accuracy was excluded due to extreme class imbalance in the dataset):
* binary classification
* highly negative-biased training and testing datasets
* +825,000 total samples, 2,000 positives
* 7 features, including 1 fastText-vectorized text feature
* training/test split ratio 4:1

| # | Classifier | Precision | Recall | F1 |
| --- | --- | --- | --- | --- |
| 1 | [Random Forest](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html) | 0.899 | 0.580 | 0.705 |
| 2 | [Decision Tree](https://scikit-learn.org/stable/modules/generated/sklearn.tree.DecisionTreeClassifier.html) | 0.646 | 0.630 | 0.638 |
| 3 | [1-Nearest Neighbors](https://scikit-learn.org/stable/modules/generated/sklearn.neighbors.KNeighborsClassifier.html) | 0.649 | 0.593 | 0.620 |