# Chapter 03: Machine Learning Overview

- **Program:** Seeds for the Future / Huawei Talent Official Course
- **Kursus:** Artificial Intelligence Technology and Applications
- **Jumlah Sub-Modul:** 7 (3.1 – 3.3.4)

---

## Isi Materi & Narasi Pembelajaran

### Modul: 3.1 Machine Learning Algorithms

#### 1. Objectives & Contents
Upon completion of this chapter, you will understand:
- Learning algorithm definitions and the end-to-end machine learning process.
- Core concepts including hyperparameters, gradient descent, overfitting/underfitting, and cross-validation.
- Common supervised, unsupervised, and ensemble machine learning algorithms.

#### 2. Definition & Rule-Based vs. Machine Learning Methods
- **Tom Mitchell's Definition:** A computer program is said to learn from experience $E$ with respect to some class of tasks $T$ and performance measure $P$, if its performance at tasks in $T$, as measured by $P$, improves with experience $E$.
- **Rule-Based Systems:** Require explicit human-programmed rules; suitable only when rules are deterministic and static.
- **Machine Learning:** Learns a hypothesis function $g$ from historical training data to approximate an unknown target function $f$ ($g \approx f$). Essential when:
  - Decision rules are too complex or impossible to write manually (e.g., speech recognition, computer vision).
  - Task rules evolve over time (e.g., NLP part-of-speech tagging with new slang/vocabulary).
  - Data distributions shift continuously (e.g., e-commerce sales forecasting).

#### 3. Types of Machine Learning & Core Tasks
- **Main ML Tasks:**
  - **Classification:** Predicts discrete class labels (e.g., spam vs. non-spam).
  - **Regression:** Predicts continuous numerical values ($f: \mathbb{R}^n \to \mathbb{R}$, e.g., housing prices or insurance premiums).
  - **Clustering:** Groups unlabeled data into clusters by internal similarity (e.g., customer segmentation, image search).
- **4 Learning Paradigms:**
  1. **Supervised Learning:** Trains on labeled samples $(x_i, y_i)$ to map inputs to known outputs.
  2. **Unsupervised Learning:** Discovers hidden patterns or clusters from unlabeled data.
  3. **Semi-Supervised Learning:** Combines a small amount of labeled data with a large pool of unlabeled data.
  4. **Reinforcement Learning:** Learns optimal action policies via scalar reward signals from environment interaction.
  *(Modern extensions also include self-supervised learning, contrastive learning, and generative learning.)*

---

### Modul: 3.2.1 & 3.2.2 Machine Learning Process & Key Concepts

#### 1. Standard Machine Learning Workflow
1. **Data Collection:** Gather raw data from databases, logs, sensors, or APIs.
2. **Data Preprocessing & Cleaning:** Handle missing values, remove duplicates/outliers, encode categorical variables (**One-Hot Encoding**, **Label Encoding**), and perform **Feature Scaling** (**Min-Max Normalization** $[0,1]$ or **Z-Score Standardization** $\mu=0, \sigma=1$).
3. **Feature Engineering & Selection:** Extract domain-relevant features and apply dimensionality reduction (e.g., **PCA**) or **Filter / Wrapper / Embedded** selection methods to eliminate redundant features.
4. **Dataset Splitting:** Partition into **Training Set** (model parameter fitting), **Validation Set** (hyperparameter tuning), and **Test Set** (unbiased final evaluation).
5. **Model Training & Optimization:** Minimize loss functions using optimization algorithms such as **Gradient Descent** (BGD, SGD, Mini-Batch GD).
6. **Model Evaluation & Tuning:** Use **$k$-Fold Cross-Validation** and **Grid Search / Random Search** to tune hyperparameters (parameters set before training, such as learning rate $\eta$, regularization $\lambda$, tree depth, or $k$ in KNN).
7. **Deployment & Monitoring:** Export model to production and monitor for data drift.

#### 2. Bias-Variance Tradeoff & Model Evaluation Metrics
- **Underfitting (High Bias):** Model is too simple; high error on both training and test sets.
- **Overfitting (High Variance):** Model memorizes training noise; near-zero training error but poor test generalization.
- **Classification Metrics (Confusion Matrix: TP, FP, TN, FN):**
  - $\text{Accuracy} = \frac{TP + TN}{TP + TN + FP + FN}$
  - $\text{Precision} = \frac{TP}{TP + FP}$ | $\text{Recall} = \frac{TP}{TP + FN}$
  - $\text{F1-Score} = 2 \cdot \frac{\text{Precision} \cdot \text{Recall}}{\text{Precision} + \text{Recall}}$
  - **ROC Curve & AUC:** Plots True Positive Rate vs. False Positive Rate across thresholds.
- **Regression Metrics:** **MAE**, **MSE**, **RMSE**, and **$R^2$ (Coefficient of Determination)**.

---

### Modul: 3.3.1 – 3.3.4 Common Machine Learning Algorithms

#### 1. Linear Regression & Regularization
- Models linear relationship $\hat{y} = w^T x + b$ by minimizing **Mean Squared Error (MSE)** via closed-form Normal Equation or Gradient Descent.
- **Regularization:** **Lasso (L1)** encourages sparse weights (feature selection), while **Ridge (L2)** shrinks weights smoothly to prevent overfitting.

#### 2. Logistic Regression
- Despite its name, used for **binary/multi-class classification**.
- Passes linear output $z = w^T x + b$ through the **Sigmoid function** $\sigma(z) = \frac{1}{1 + e^{-z}}$ to output class probability $P(y=1|x) \in (0,1)$, trained via **Log-Loss (Binary Cross-Entropy)**.

#### 3. Decision Trees & Ensemble Learning
- **Decision Trees (ID3, C4.5, CART):** Recursively partition feature space using impurity criteria: **Information Gain**, **Gain Ratio**, or **Gini Index**. Highly interpretable, but single trees prone to overfitting (mitigated by pre/post-pruning).
- **Ensemble Learning:** Combines multiple weak learners into a strong learner:
  - **Bagging (e.g., Random Forest):** Trains independent trees in parallel on bootstrap samples + random feature subsets; reduces **variance**.
  - **Boosting (e.g., AdaBoost, GBDT, XGBoost):** Trains trees sequentially where each tree corrects the residual errors of prior trees; reduces **bias**.

#### 4. Support Vector Machine (SVM)
- Finds the optimal **maximum-margin hyperplane** separating classes using critical boundary samples (**Support Vectors**).
- Uses the **Kernel Trick** (**Linear, Polynomial, RBF/Gaussian**) to project non-linearly separable data into higher-dimensional feature spaces.

#### 5. K-Nearest Neighbors (KNN) & Naive Bayes
- **KNN:** Non-parametric, instance-based lazy learner; classifies a query point by majority vote of its $K$ closest neighbors using Euclidean/Manhattan distance (sensitive to feature scaling).
- **Naive Bayes:** Probabilistic classifier based on **Bayes' Theorem** assuming conditional independence among features ($P(y|x) \propto P(y)\prod P(x_i|y)$); fast and effective for text/spam classification.

#### 6. Unsupervised Learning: K-Means Clustering
- Partitions unlabeled data into $K$ clusters by iteratively:
  1. Assigning each point to the nearest cluster centroid.
  2. Recomputing centroids as the mean of assigned points until convergence.
- Optimal $K$ is commonly chosen using the **Elbow Method** or **Silhouette Coefficient**.
