# Chapter 09: Lab Guide

- **Program:** Seeds for the Future / Huawei Talent Official Course
- **Kursus:** Artificial Intelligence Technology and Applications
- **Jumlah Sub-Modul:** 20 (9.1 – 9.5)

---

## Isi Materi & Narasi Pembelajaran

### Modul: 9.1 Experiment Environment Setup Guide

#### 1. Overview & Prerequisites
This lab guide covers three core setup procedures:
1. Lab environment setup on **Windows** (Anaconda, Virtual Environments, MindSpore).
2. Lab environment setup on **Ubuntu** (Anaconda, MindSpore).
3. **Huawei Cloud** usage guide (Account setup, AK/SK generation, ModelArts access).

**Prerequisites:** Basic Python syntax, foundational MindSpore concepts, and familiarity with command-line operations.

#### 2. Environment Setup on Windows & Ubuntu
- **Installing Anaconda:** Download the `Anaconda3` installer from `https://repo.anaconda.com/archive/` (Windows `.exe` or Linux `.sh`). Anaconda bundles Python, `conda`, `pip`, and 250+ scientific packages.
- **Managing Conda Virtual Environments:**

```bash
# Create a virtual environment with Python 3.7/3.9
conda create -n mindspore_env python=3.9 -y

# Activate the virtual environment
conda activate mindspore_env

# List existing environments
conda env list

# Delete a virtual environment if no longer needed
conda remove -n mindspore_env --all
```

- **Installing MindSpore & Third-Party Libraries:**

```bash
# Install MindSpore (CPU version example)
pip install mindspore

# Verify MindSpore installation
python -c "import mindspore; mindspore.run_check()"

# Install common ML/DL packages
pip install numpy pandas matplotlib scikit-learn pymysql jupyter
```

#### 3. Huawei Cloud & ModelArts Setup
1. Register and authenticate a **Huawei Cloud** account.
2. Navigate to **My Credentials > Access Keys** to generate an **Access Key ID (AK)** and **Secret Access Key (SK)** (store the downloaded `.csv` securely).
3. Access **ModelArts** from the Huawei Cloud console and configure **OBS (Object Storage Service)** buckets to store datasets and model outputs.

---

### Modul: 9.2 Python Lab Guides (9.2.1 – 9.2.4)

#### 9.2.1 Data Types & Control Flow Experiments
- **Core Data Types:** Practice creating, indexing, slicing, and mutating Python **Strings**, **Lists (`[]`)**, **Tuples (`()`)**, and **Dictionaries (`{key: value}`)**.
- **Shallow Copy vs. Deep Copy:**
  - `copy.copy()` creates a new outer container referencing the same nested inner objects.
  - `copy.deepcopy()` recursively clones all nested objects independently.
- **Control & Looping Statements:** Conditional branching (`if / elif / else`) and iterative loops (`for`, `while`, `break`, `continue`).

#### 9.2.2 I/O Operations & Database Programming
- **File I/O:** Reading and writing text/binary files safely using context managers (`with open("file.txt", "r+", encoding="utf-8") as f:`).
- **Database Programming (MySQL + PyMySQL):** Install MySQL server, create databases and tables, and execute parameterized SQL CRUD operations (`INSERT`, `SELECT`, `UPDATE`, `DELETE`) using `pymysql`.

```python
import pymysql

conn = pymysql.connect(host="localhost", user="root", password="password", database="ai_lab")
with conn.cursor() as cursor:
    cursor.execute("SELECT VERSION()")
    print(cursor.fetchone())
conn.close()
```

#### 9.2.3 Regular Expressions, Generators, Iterators & Decorators
- **Regular Expressions (`re` module):**
  - `re.match(pattern, string)`: Matches only at the beginning of the string.
  - `re.search(pattern, string)`: Scans the entire string for the first match.
  - `re.findall()` / `re.sub()`: Extracts all matches or replaces matched substrings.
- **Iterators & Generators:** Implement lazy evaluation using `iter()`/`next()` and `yield` functions to process large datasets with minimal memory overhead.
- **Decorators:** Wrap functions cleanly with `@decorator` syntax for logging, timing, or access control without altering core function logic.

#### 9.2.4 Treasury Management System (Capstone Lab)
- **Objective:** Apply Python basic and advanced syntax (OOP, exception handling, control flow) together with **PyMySQL** to build a database-backed Treasury Management System.
- **Core Features:** User login authentication, balance inquiry, deposit, withdrawal, fund transfer (with transaction commit/rollback integrity), and transaction logging.

---

### Modul: 9.3 Machine Learning Lab Guides (9.3.1 – 9.3.9)

#### 9.3.1 Machine Learning Basic Lab Guide (5 Core Exercises)
1. **Linear Regression (scikit-learn):** Fit `LinearRegression()` on continuous data and evaluate MSE/$R^2$.
2. **Linear Regression Expansion (NumPy):** Implement Gradient Descent from scratch using NumPy matrix operations without high-level ML libraries.
3. **Logistic Regression:** Build a binary classification pipeline using `LogisticRegression()` and evaluate confusion matrix / accuracy.
4. **Decision Tree:** Construct and visualize a Decision Tree classifier to predict weather outcomes based on categorical/numerical features.
5. **K-Means Clustering:** Group unlabeled samples into clusters and inspect centroid convergence.

#### 9.3.2 Feature Engineering on Banks' Private Credit Data
- **Objective:** Transform raw banking credit records into high-signal features.
- **Key Steps:**
  - Clean missing values and encode categorical features.
  - Apply **Feature Selection** methods (Filter: variance/correlation, Wrapper: RFE, Embedded: L1/Tree importance).
  - Perform **Polynomial Feature Construction** (`PolynomialFeatures`) to capture non-linear feature interactions.

#### 9.3.3 Real-Time Recommendation Practice for Retail Products
- **Objective:** Build product recommendation engines on e-commerce interaction datasets.
- **Approaches Implemented:**
  1. **Popularity-Based Recommendation:** Ranks top-selling / highest-rated products (baseline for cold-start users).
  2. **Collaborative Filtering:** Computes user-based and item-based cosine/Pearson similarity matrices to generate personalized product recommendations.

#### 9.3.4 Private Credit Default Prediction
- **Objective:** Predict borrower default probability from historical financial profiles.
- **Key Steps:**
  - Split dataset into train/test sets (`train_test_split`).
  - Standardize numerical features (`StandardScaler`).
  - Address **Class Imbalance** (since defaults are rare minority classes) using resampling techniques (e.g., SMOTE / class weights).
  - Train and evaluate classifiers using **Precision, Recall, F1-Score, and ROC-AUC**.

#### 9.3.5 Survival Prediction of the Titanic
- **Objective:** Predict passenger survival outcomes from the classic Titanic dataset.
- **Key Steps:** Import `pandas`/`sklearn`, impute missing `Age`/`Embarked` fields, engineer features (`FamilySize`, `Title`), encode categorical attributes (`Sex`, `Pclass`), and train/compare classification models (Logistic Regression, Decision Tree, Random Forest).

#### 9.3.6 Linear Regression Implementation & Optimization
- **Objective:** Deepen understanding of linear regression by defining custom hypothesis, cost (MSE), and gradient descent functions, observing convergence across varying learning rates, and analyzing residuals.

#### 9.3.7 Flower Category Analysis (Iris Classification)
- **Objective:** Classify Iris flower species (*Setosa, Versicolor, Virginica*) from sepal/petal measurements.
- **Key Steps:** Load dataset, split into train/test sets, compare model accuracy before and after feature preprocessing/scaling using classifiers such as KNN, SVM, and Decision Trees.

#### 9.3.8 E-commerce Website User Group Analysis (Customer Segmentation)
- **Objective:** Segment e-commerce users by purchasing behavior using **K-Means** in `scikit-learn`.
- **Key Steps:** Normalize behavioral metrics (RFM: Recency, Frequency, Monetary), run K-Means across candidate values of $k$, and select the optimal $k$ using the **Elbow Method (SSE)** and **Silhouette Score**.

#### 9.3.9 Emotion Recognition of Customer Evaluations in the Retail Industry
- **Objective:** Perform NLP sentiment/emotion classification on customer product reviews.
- **Key Steps:** Clean text and remove stopwords, tokenize reviews, vectorize text using **Bag-of-Words / TF-IDF**, and train supervised classifiers (Naive Bayes, Logistic Regression, SVM) to classify positive vs. negative customer sentiment.

---

### Modul: 9.4 Deep Learning & AI Framework Lab Guides (9.4.1 – 9.4.5)

All five exercises in this section are implemented using **Huawei MindSpore**:

#### 9.4.1 Exercise 1: MindSpore Basics
- Configure execution context (`GRAPH_MODE` vs. `PYNATIVE_MODE`, target device `CPU`/`GPU`/`Ascend`).
- Create and manipulate `mindspore.Tensor` objects, perform tensor operations (`mindspore.ops`), build custom layers via `nn.Cell`, and compute gradients with automatic differentiation.

#### 9.4.2 Exercise 2: Handwritten Character Recognition (MNIST + LeNet-5)
- Load and preprocess the **MNIST** handwritten digit dataset (`mindspore.dataset.MnistDataset`: resize to $32 \times 32$, rescale/normalize, batch).
- Define the **LeNet-5** convolutional architecture (`Conv2d` $\to$ `ReLU` $\to$ `MaxPool2d` $\to$ `Flatten` $\to$ `Dense`).
- Train with `SoftmaxCrossEntropyWithLogits` and `Momentum` optimizer, save checkpoints (`.ckpt`), and evaluate digit recognition accuracy (>98%).

#### 9.4.3 Exercise 3: MobileNetV2 Image Classification
- Apply **Transfer Learning / Fine-Tuning** using pre-trained **MobileNetV2** (depthwise separable convolutions for lightweight mobile/edge inference) on a flower image dataset.
- Freeze/fine-tune backbone weights, replace the classification head for the target flower classes, train, and evaluate validation accuracy.

#### 9.4.4 Exercise 4: ResNet-50 Image Classification
- Build and train a **ResNet-50** network utilizing **Residual Skip Connections** to overcome deep network degradation on the multi-class flower image dataset.
- Pipeline: Dataset preprocessing & augmentation $\to$ ResNet-50 network definition $\to$ Loss/Optimizer & `Model.train()` $\to$ Evaluation & single-image inference verification.

#### 9.4.5 Exercise 5: TextCNN Sentiment Analysis
- Implement **TextCNN** for sentence-level sentiment analysis:
  1. Preprocess text corpus, build vocabulary mapping, and pad/truncate sequences to fixed length.
  2. Pass token indices through an **Embedding Layer** followed by parallel **1D Convolutional kernels** of multiple window sizes (e.g., 3, 4, 5) to capture n-gram features.
  3. Apply max-over-time pooling, concatenate feature maps, apply **Dropout**, and classify sentiment via a fully connected layer.

---

### Modul: 9.5 ModelArts Lab Guide (ExeML)

#### Exercise: Zero-Code AI Model Development with Huawei Cloud ModelArts ExeML
**ModelArts ExeML** enables developers and beginners to build, train, and deploy production AI models without writing code.

#### End-to-End Lab Workflow:
1. **Prepare Cloud Storage (OBS):** Create an OBS bucket in the same region as ModelArts and upload the labeled/unlabeled dataset folder.
2. **Create an ExeML Project:** Open Huawei Cloud **ModelArts > ExeML**, select a task template (Image Classification, Object Detection, Predictive Analytics, or Sound Classification), and link the OBS dataset path.
3. **Data Labeling:** Review and annotate samples directly in the ModelArts web labeling interface (verify balanced labels across all target classes).
4. **Automated Model Training:** Configure compute specifications and click **Train** — ModelArts automatically performs neural architecture search, hyperparameter tuning, and evaluation.
5. **Deploy & Test Online Service:** Once training finishes, click **Deploy** to publish the model as a real-time REST API endpoint, then upload test samples in the **Prediction** tab to verify live inference confidence scores.
6. **Resource Cleanup:** Stop and delete running real-time services after testing to avoid ongoing cloud billing.
