# MSCS 634: Deliverable 3 - Classification, Clustering, and Pattern Mining

## Project Overview
This project applies predictive classification models, unsupervised customer clustering, and transaction association rule mining to extract actionable consumer behavioral insights from synthesized transaction datasets.

---

## Key Findings & Performance Summary

### 1. Classification & Hyperparameter Tuning
* **Models Evaluated:** Decision Tree Classifier & Random Forest Classifier.
* **Optimization Technique:** Applied `GridSearchCV` across parameters (`max_depth`, `criterion`, `min_samples_split`, `min_samples_leaf`) using 5-Fold Cross Validation.
* **Model Comparison:** 
  * Baseline Decision Tree showed hyper-parameter overfitting on unconstrained tree growth.
  * Hyperparameter tuning optimized decision boundaries, boosting generalizability across testing metrics (Accuracy, F1-Score, and AUC ROC metrics).

### 2. Clustering Segmentation Analysis
Using the Elbow Method, optimal groups were identified ($K=3$):
* **Cluster 0 (High Earners / High Spenders):** Premium target market for premium service upselling.
* **Cluster 1 (Budget Conscious):** Value-sensitive customers responsive to promotional deals.
* **Cluster 2 (Passive Accounts):** Older demographics with low recency activity; prime targets for re-engagement initiatives.

### 3. Association Rule Mining Insights
* High income strongly correlates with high spending behavior ($\text{Lift} > 1.2$).
* Discovered patterns reveal targeted marketing entry points, such as bundling products for younger demographic profiles.

---

## Practical Applications & Real-World Value
1. **Targeted Campaigns:** Direct high-value promotions strictly toward identified premium spending clusters to lower customer acquisition cost (CAC).
2. **Churn Prevention:** Trigger automatic re-engagement incentives when high-value customers enter high-recency dormancy windows.
3. **Cross-Selling Strategies:** Structure product layout and bundle offerings using association rule lift metrics.

---

## Technical Challenges & Solutions
* **Challenge:** Overfitting in baseline decision trees.
  * **Solution:** Standardized max depth boundaries and leaf constraints via `GridSearchCV`.
* **Challenge:** High dimensionality complicating cluster visualization.
  * **Solution:** Used Principal Component Analysis (PCA) to project high-dimensional feature spaces onto 2D axes without significant information loss.