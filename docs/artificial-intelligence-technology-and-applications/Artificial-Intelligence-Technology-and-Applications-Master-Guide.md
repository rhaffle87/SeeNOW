# Artificial Intelligence Technology and Applications - Master Study Guide

**Kompilasi Materi Lengkap Kursus Resmi Huawei: Artificial Intelligence Technology and Applications**
- **Program:** Seeds for the Future / Huawei Talent Official Course
- **Kursus:** Artificial Intelligence Technology and Applications
- **Status:** 9 Bab Pembelajaran & Lab Guide Lengkap (Final Exam Dikecualikan)
- **Sumber:** https://e.huawei.com/en/talent/outPage/#/sxz-course/home?courseId=xUZHkwmkGMsHrtEMLcoLUszfqcY&pageType=learn&operate=1

---

## Chapter 01: Artificial Intelligence Overview

### Modul: 1. Artificial Intelligence Overview

#### 1. Course Objectives & Outline
Upon completion of this course, you will understand:
- Basic concepts of Artificial Intelligence (AI)
- AI technologies and development history
- Application technologies and fields of AI
- Huawei's AI development strategy
- AI development trends

**Course Contents:**
1. AI Overview
2. Application Fields of AI
3. Huawei's AI Development Strategy
4. Controversies Over AI and Its Future

---

#### 2. Insights from Prominent Computer Scientists
- *"I propose to consider the question, 'Can machines think?'"* — **Alan Turing, 1950**
- *"...making a machine behave in ways that would be called intelligent if a human were so behaving."* — **John McCarthy et al., 1956**
- *"Artificial intelligence is the science of making machines do things that would require intelligence if done by men."* — **Marvin Minsky**

---

#### 3. What Is Intelligence?
According to the **Theory of Multiple Intelligences** proposed by Professor Howard Gardner, human intelligence is manifested through eight core capabilities:
- **Linguistic-verbal intelligence**
- **Logical-mathematical intelligence**
- **Visual-spatial intelligence**
- **Bodily-kinesthetic intelligence**
- **Musical-rhythmic and harmonic intelligence**
- **Interpersonal intelligence**
- **Intrapersonal intelligence**
- **Naturalistic intelligence**

---

#### 4. What Is Artificial Intelligence?
- **"Artificial"** in artificial intelligence (AI) means that it is designed by and created for humans.
- **AI** is a scientific discipline that studies and develops theories, techniques, and application systems used to simulate and extend human intelligence.
- The term was first coined by **John McCarthy in 1956**, who defined it as the *"science and engineering of making intelligent machines, especially intelligent computer programs."*
- The fundamental premise of AI technology is to enable machines to learn from collected data and make human-like decisions. Today, AI is an interdisciplinary field combining computer science, mathematics, neurocomputing, cognitive science, and control theory.

---

#### 5. Relationship Between AI, Machine Learning, and Deep Learning
- **Artificial Intelligence (AI):** The broad scientific discipline dedicated to simulating and extending human intelligence.
- **Machine Learning (ML):** A core subset of AI referring to the ability of computers to learn, simulate, or implement human learning behavior to acquire new knowledge or skills, continuously updating existing knowledge structures to improve performance.
- **Deep Learning (DL):** A specialized research field within ML originating from Artificial Neural Network (ANN) studies (such as Multilayer Perceptrons / MLP). Deep learning derives higher-level features from lower-level features to form hierarchical representations, simulating human brain mechanisms to interpret complex data such as images, voice, and text.

---

#### 6. Major Schools of AI: Symbolism
- **Symbolism** (also called logicism, psychologism, or computerism) refers to symbolic AI derived from mathematical logic.
- It posits that the basic cognitive units of humans are symbols, and human cognition is a reasoning process based on manipulating those symbols. Since both humans and computers act as physical symbol systems, computers can simulate intelligent human behaviors.
- Proposed by **John McCarthy et al. in 1956**, this school coined the term "artificial intelligence" and made foundational contributions to early AI development, particularly the success of **expert systems**.

---

## Chapter 02: Python Programming Basics

### Modul: 2.1 Introduction to Python

#### 1. Installing Python on Linux
Compile from source and create a symbolic link:

```bash
./configure
make && make install
mv /usr/bin/python /usr/bin/python.bak
ln -s /usr/local/bin/python3 /usr/bin/python
```

#### 2. Installing Python on Windows
1. Download the official Python setup program (`python-3.x.exe`) from `python.org`.
2. Double-click the installer to run setup.
3. Add Python to Environment Variables: open **My Computer > Properties > Advanced > Environment Variables**, and append the Python installation path to `Path`.
4. Verify the installation via command prompt:

```bash
C:\Users\user> python
Type "help", "copyright", "credits" or "license" for more information.
>>> print("Hello World")
Hello World
```

On Linux:

```bash
root@linux:~# python3
Type "help", "copyright", "credits" or "license" for more information.
```

#### 3. Executing a Python Program
Three common ways to run Python code:
- Enter Python commands directly in the Linux terminal interactive shell.
- Enter Python commands in the Windows Command Prompt (DOS prompt).
- Save Python statements into a `.py` script file and execute it from the command line:

```bash
python hello.py
# Output: hello world !
```

#### 4. Quick Quiz
1. Python is a dynamic interpretive language. **(A. True / B. False)** — *Answer: A. True*

---

### Modul: 2.2.1 Python Programming Basics-1

#### Course Contents
1. Lists and Tuples
2. Dictionaries
3. Strings
4. Conditional and Looping Statements
5. Functions
6. Object-Oriented Programming
7. Date and Time
8. Regular Expressions
9. File Manipulation

#### 1. Lists
- A **list** is expressed using square brackets `[]`.
- A list is an ordered, mutable collection of elements that you can add to or delete from at any time.
- Elements in a list can have different data types and are accessed by index: forward indexing starts at `0`, and reverse indexing starts at `-1`.

**Common Operations & Methods on Lists:**
- **Operations:** Access by index, slice/interception (`list[start:end]`), concatenate/repeat (`+`, `*`), add (`append`, `insert`), delete (`del`).
- **Methods:** `list.append(obj)`, `list.count(obj)`, `list.extend(seq)`, `list.insert(index, obj)`, `list.pop(obj=list[-1])`, `list.remove(obj)`, `list.sort([func])`.

#### 2. Tuples
- A **tuple** is expressed using parentheses `()`.
- Creating a tuple simply requires placing elements inside parentheses separated by commas.
- Unlike a list, a tuple is **immutable** (cannot be modified once initialized) and does not support `append()`, though it supports the same indexing and slicing methods as a list.
- Because tuples are unchangeable, code using tuples is safer; prefer tuples over lists whenever data should remain constant.

---

### Modul: 2.2.2 Python Programming Basics-2

#### 1. Getting the Current Date and Time
```python
from datetime import datetime
now = datetime.now()
print(now)
print(type(now))  # <class 'datetime.datetime'>
```

#### 2. Converting `datetime` to Timestamp
Epoch time is defined as **January 1, 1970, 00:00:00 UTC+00:00** (recorded as `0`; timestamps before 1970 are negative). The current timestamp is the number of seconds elapsed since epoch time:

```python
from datetime import datetime
dt = datetime(2015, 4, 19, 12, 20)  # Create specified datetime
dt.timestamp()                      # Convert datetime into timestamp
```

#### 3. Converting Timestamp to `datetime`
```python
from datetime import datetime
print(datetime.fromtimestamp(t))     # Local time
print(datetime.utcfromtimestamp(t))  # UTC time
```

#### 4. Converting Local Time to UTC Time
```python
from datetime import datetime, timedelta, timezone
tz_utc_8 = timezone(timedelta(hours=8))  # Create UTC+8:00 timezone
dt = now.replace(tzinfo=tz_utc_8)        # Force timezone to UTC+8:00
```

---

### Modul: 2.2.3 Python Programming Basics-3

#### 1. File Manipulation
```python
# Reading lines from a file
for line in lines:
    print(line)
f.close()
```

**Common File Object Methods:**
- `f.write("a")`: Write string data to the file.
- `f.readline()`: Read a single line from the file.
- `f.read(size)`: Read up to `size` bytes/characters from the file.

#### 2. Batch Renaming Files with `os`
```python
import os

dirName = input("enter specified folder: ")
fileNames = os.listdir(dirName)
os.chdir(dirName)
for name in fileNames:
    os.rename(name, "zhangsan" + name)
```

#### 3. Quick Quiz & Summary
1. Python is an object-oriented programming language. Which of the following are Python objects?
   - **A. Function, B. Module, C. String, D. Number** *(All of them are objects in Python)*
2. Which of the following is **not** a Python file object manipulation method?
   - A. `open` / **B. `delete`** / C. `write` / D. `read` *(Answer: B. `delete`)*

**Summary & References:**
- This module covers Python environment setup, basic syntax, expressions, variables, data structures, control statements, strings, functions, modules, and file I/O.
- Official Site: `https://www.python.org`
- Recommended Books: *Learning Python*, *Python Standard Library*, *Programming Python*.

---

## Chapter 03: Machine Learning Overview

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

---

## Chapter 04: Deep Learning Overview

### Modul: 4.1 Deep Learning

#### 1. Objectives & Contents
Upon completion of this chapter, you will be able to:
- Describe the definition and development history of neural networks.
- Understand the core components of deep neural networks.
- Understand neural network training rules, activation functions, normalization, and optimizers.
- Identify common problems in deep learning engineering and major neural network architectures.

#### 2. Traditional Machine Learning vs. Deep Learning
Deep learning is a learning paradigm based on hierarchical feature learning and unsupervised/supervised representation extraction, offering major advantages in computer vision, speech recognition, and natural language processing (NLP).

| Comparison Aspect | Traditional Machine Learning | Deep Learning |
|---|---|---|
| **Hardware Requirements** | Low; limited computation, GPUs are not strictly required. | High; requires GPUs/NPUs for massive parallel matrix operations. |
| **Data Scalability** | Suitable for small datasets; performance plateaus as data volume grows. | Achieves superior performance with high-dimensional parameters and massive datasets. |
| **Workflow & Feature Engineering** | Features are manually selected and engineered step by step. | End-to-end learning; algorithms automatically extract hierarchical features. |
| **Feature Interpretability** | Strong interpretability. | Weak interpretability ("black box"). |

#### 3. Artificial Neural Networks (ANN) & Perceptrons
- An **Artificial Neural Network (ANN)** is an information-processing system inspired by the microstructure and parallel processing mechanisms of the human brain (learning, association, pattern classification, and memory).
- **Deep Neural Network (DNN):** A multi-layered neural network consisting of an **Input Layer**, multiple **Hidden Layers**, and an **Output Layer**. "Deep" refers to the number of hidden layers.
- **Single-Layer Perceptron:** Uses a linear hyperplane $W^T X = 0$ and sign activation $O = \text{sign}(W^T X)$ to perform binary classification ($+1$ or $-1$).
- **The XOR Problem:** In 1969, Marvin Minsky proved that single-layer perceptrons are linear models incapable of solving non-linearly separable problems like XOR. Introducing **hidden layers (Multilayer Perceptron / FNN)** solved this limitation.
- **Feedforward Neural Network (FNN):** Input nodes pass values forward through unidirectional layers (a Directed Acyclic Graph / DAG) without feedback loops.

---

### Modul: 4.2 Training Rules

#### 1. Forward Propagation & Loss Function
- During **Forward Propagation**, input vectors pass through weighted sums ($z = Wx + b$) and non-linear activation functions layer by layer until generating predictions $\hat{y}$.
- A **Loss Function** quantifies the discrepancy between predicted outputs $\hat{y}$ and ground-truth labels $y$:
  - **Mean Squared Error (MSE):** Commonly used for regression tasks.
  - **Cross-Entropy Loss:** Commonly used for classification tasks.

#### 2. Backpropagation & Gradient Descent
- **Backpropagation (BP):** Applies the **chain rule of calculus** backward from the output layer to compute the gradient of the loss function with respect to every weight and bias ($\frac{\partial L}{\partial W}$).
- **Gradient Descent:** Updates model parameters in the opposite direction of the gradient to minimize loss:
  $$W_{new} = W_{old} - \eta \frac{\partial L}{\partial W}$$
  where $\eta$ is the **learning rate**.
- **Vanishing & Exploding Gradients:** When networks become very deep, repeated multiplication of small derivatives (e.g., Sigmoid derivatives $\le 0.25$) causes gradients to shrink toward zero (**vanishing gradient**), while large weights cause gradients to grow uncontrollably (**exploding gradient**).

---

### Modul: 4.3 Activation Functions

Activation functions introduce **non-linearity** into neural networks; without them, any multi-layer network collapses into a single linear transformation.

| Activation Function | Formula / Behavior | Key Characteristics |
|---|---|---|
| **Sigmoid** | $\sigma(x) = \frac{1}{1 + e^{-x}}$ | Outputs in $(0, 1)$; useful for binary output probabilities, but suffers from vanishing gradients and non-zero-centered outputs. |
| **Tanh** | $\tanh(x) = \frac{e^x - e^{-x}}{e^x + e^{-x}}$ | Outputs in $(-1, 1)$; zero-centered, faster convergence than Sigmoid, but still saturates at extremes. |
| **ReLU** | $f(x) = \max(0, x)$ | Computationally efficient and mitigates vanishing gradient for $x > 0$; standard default for hidden layers. Can suffer from "dying ReLU" for $x \le 0$. |
| **Leaky ReLU / PReLU** | $f(x) = \max(\alpha x, x)$ | Allows a small non-zero gradient when $x < 0$ to prevent dying neurons. |
| **Softmax** | $\text{Softmax}(z_i) = \frac{e^{z_i}}{\sum_j e^{z_j}}$ | Converts logits into a probability distribution summing to $1$; standard for multi-class output layers. |

---

### Modul: 4.4 Normalization & Regularization

#### 1. Overfitting vs. Underfitting
- **Underfitting:** Model is too simple to capture underlying patterns (high training and validation error).
- **Overfitting:** Model memorizes training noise and fails to generalize to unseen data (low training error, high validation error).

#### 2. Common Regularization & Normalization Techniques
- **L1 / L2 Regularization (Weight Decay):** Adds a penalty term ($\lambda \sum |w|$ or $\lambda \sum w^2$) to the loss function to discourage overly large weights.
- **Dropout:** Randomly deactivates a fraction $p$ of neurons during each training iteration, preventing co-adaptation and acting as an ensemble regularizer.
- **Early Stopping:** Halts training when validation loss stops improving.
- **Data Augmentation:** Expands effective training data via random flips, crops, rotations, and color jitter.
- **Batch Normalization (BN):** Normalizes layer inputs across each mini-batch to zero mean and unit variance, followed by learnable scale ($\gamma$) and shift ($\beta$) parameters. Accelerates convergence, stabilizes gradients, and reduces sensitivity to weight initialization.
- **Layer Normalization (LN):** Normalizes across features within a single sample (widely used in RNNs and Transformers).

---

### Modul: 4.5 Optimizers

| Optimizer | Mechanism | Strengths & Use Cases |
|---|---|---|
| **BGD (Batch Gradient Descent)** | Computes gradient over the entire dataset per step. | Stable convergence, but slow and memory-intensive on large datasets. |
| **SGD (Stochastic Gradient Descent)** | Updates weights using one sample or a mini-batch (**Mini-Batch SGD**). | Fast updates and escapes shallow local minima; standard baseline. |
| **Momentum** | Accumulates an exponentially decaying moving average of past gradients ($v_t = \beta v_{t-1} + \nabla L$). | Dampens oscillations in steep directions and accelerates along consistent valleys. |
| **AdaGrad** | Adapts learning rate per parameter inversely proportional to the sum of squared past gradients. | Good for sparse features, though learning rate decays too aggressively over time. |
| **RMSprop** | Uses an exponential moving average of squared gradients instead of cumulative sum. | Resolves AdaGrad's diminishing learning rate; effective for RNNs. |
| **Adam (Adaptive Moment Estimation)** | Combines **Momentum** (first moment) and **RMSprop** (second moment) with bias correction. | Fast, robust convergence with minimal tuning; most widely used default optimizer. |

---

### Modul: 4.6 Neural Network Types

1. **Convolutional Neural Networks (CNN):**
   - Designed for grid-like spatial data (images, video).
   - Core layers: **Convolutional Layer** (local receptive fields & weight sharing via kernels), **Pooling Layer** (max/average downsampling for translation invariance), and **Fully Connected Layer**.
   - Classic architectures: **LeNet, AlexNet, VGG, GoogLeNet, ResNet** (residual skip connections solve degradation in very deep networks).
2. **Recurrent Neural Networks (RNN) & LSTM / GRU:**
   - Designed for sequential data (text, speech, time series) using hidden state recurrence.
   - **LSTM (Long Short-Term Memory)** and **GRU (Gated Recurrent Unit)** introduce gating mechanisms (forget, input, output gates) to capture long-range dependencies and overcome standard RNN vanishing gradients.
3. **Transformer & Attention Mechanisms:**
   - Replaces recurrence with **Self-Attention**, enabling parallel sequence processing and global context modeling across long sequences (foundation of modern LLMs and Vision Transformers).

---

## Chapter 05: AI Development Framework

### Modul: 5.1 AI Framework Development

#### 1. Mainstream AI Frameworks & Compute Hardware
Modern deep learning relies on specialized frameworks running on heterogeneous processors (**CPU, GPU, NPU**):
- **Global Ecosystem:** TensorFlow (Google), PyTorch (Meta), MXNet (Amazon).
- **China Ecosystem:** MindSpore (Huawei), PaddlePaddle (Baidu).

#### 2. PyTorch vs. TensorFlow (1.x & 2.x)

| Framework | Core Execution Model | Key Characteristics |
|---|---|---|
| **PyTorch** | **Dynamic Computation Graph** (Define-by-Run) | Pythonic API, seamless integration with NumPy/SciPy, intuitive debugging during runtime; dominant in academic research and rapid prototyping. |
| **TensorFlow 1.x** | **Static Computation Graph** (Define-and-Run) | Required explicit `Session` management; high deployment performance but steep learning curve and difficult debugging. |
| **TensorFlow 2.x** | **Eager Execution** + `@tf.function` + **Keras** | Removed manual session boilerplate, adopted high-level Keras APIs, supported by TensorFlow Lite and TensorFlow.js for deployment. |

---

### Modul: 5.2 MindSpore Features

**MindSpore** is Huawei's all-scenario open-source AI computing framework designed to unify **cloud, edge, and device** development and unleash the full performance of **Ascend NPU** processors.

#### Key Architectural Advantages:
1. **All-Scenario Collaboration (Device-Edge-Cloud):** Write once and deploy across smartphones/IoT (**MindSpore Lite**), edge servers, and large-scale cloud training clusters.
2. **Unified Dynamic & Static Graphs (PyNative + Graph Mode):**
   - **PyNative Mode:** Dynamic graph execution for effortless Python debugging and prototyping.
   - **Graph Mode:** Static graph compilation via **JIT (Just-In-Time)** with graph-kernel fusion and operator optimization for maximum production throughput. Switching requires just one line (`ms.set_context(mode=ms.GRAPH_MODE)`).
3. **Source-to-Source Automatic Differentiation:** Uses functional automatic differentiation directly on intermediate representations (IR), natively supporting higher-order derivatives and scientific computing.
4. **Native Automatic Parallelism:** Automatically partitions tensors and operators across multi-device clusters (data parallelism, model parallelism, pipeline parallelism) without heavy manual distributed coding.

---

### Modul: 5.3 MindSpore Development Components

MindSpore provides modular Python APIs organized into clean functional layers:
- **`mindspore.Tensor`:** Core multi-dimensional array structure supporting CPU, GPU, and Ascend NPU acceleration.
- **`mindspore.dataset`:** High-performance data loading, shuffling, batching, and parallel augmentation pipelines (`map`, `batch`, `shuffle`).
- **`mindspore.nn`:** Pre-built neural network layers (`nn.Cell`, `nn.Conv2d`, `nn.Dense`, `nn.ReLU`, loss functions like `nn.SoftmaxCrossEntropyWithLogits`) and optimizers (`nn.Momentum`, `nn.Adam`, `nn.SGD`).
- **`mindspore.ops`:** Low-level mathematical and tensor operators.
- **Training & Evaluation:** Supports both high-level `mindspore.Model` (`model.train`, `model.eval`) and custom functional training loops (`mindspore.value_and_grad`).

---

### Modul: 5.4 AI Application Development Process

Standard end-to-end AI application lifecycle using MindSpore:
1. **Define Problem & Prepare Dataset:** Load and preprocess data with `mindspore.dataset`.
2. **Build Neural Network Model:** Subclass `nn.Cell`, define layers in `__init__`, and specify forward computation in `construct()`.
3. **Configure Loss Function & Optimizer:** Select task-appropriate loss and optimizer.
4. **Model Training & Validation:** Run forward pass, compute gradients via automatic differentiation, update weights, and monitor validation metrics.
5. **Model Export & Deployment:** Export trained checkpoints to **MindIR** (MindSpore Intermediate Representation), **AIR**, or **ONNX**, and deploy to cloud inference services or **MindSpore Lite** on edge/mobile devices.

---

## Chapter 06: Introduction to Huawei AI Platforms

### Modul: 6.1 Huawei Ascend Computing Platform

#### 1. AI Processor Definition & Classification
More than 99% of operations in deep learning workloads are **matrix and tensor computations**.
- **AI Processor (Broad Sense):** Any processor handling AI workloads (CPU, GPU, FPGA, ASIC/NPU).
- **AI Accelerator (Narrow Sense):** Specialized hardware architectures optimized for low-precision matrix arithmetic, high concurrency, and novel dataflow (e.g., NPU/TPU).
- **By Workload Type:**
  - **Training Processors:** Designed for massive datasets, complex DNNs, high throughput, and multi-node scalability (e.g., Ascend 910, NVIDIA A100/H100).
  - **Inference Processors:** Designed for deploying trained models with low latency and high energy efficiency (e.g., Ascend 310, mobile NPUs).

#### 2. Deployment Scenarios: Cloud vs. Edge vs. End Devices

| Deployment Tier | Primary Workloads | Key Processor Features | Typical Applications |
|---|---|---|---|
| **Cloud Data Centers** | Large-scale training & high-concurrency cloud inference | High throughput, large HBM/memory, distributed scalability | Cloud AI services, HPC, foundation model training |
| **Edge Computing** | Real-time local inference near data sources | Low power, low latency, small rack footprint, multi-tenant virtualization | Smart manufacturing, smart transportation, smart finance |
| **End Devices (IoT/Mobile)** | Lightweight on-device inference | Ultra-low power consumption, high energy efficiency, cost-sensitive | Smartphones, wearables, smart home, IoT sensors |

#### 3. Comparison of AI Processor Architectures

| Architecture | Programmability | Energy Efficiency | Advantages | Disadvantages | Typical Scenarios |
|---|---|---|---|---|---|
| **GPU** | High (CUDA/OpenCL) | Medium | Universal, mature ecosystem, strong parallel computing for training. | High power consumption; parallel units underutilized in small-batch inference. | Cloud training & general-purpose AI platforms |
| **FPGA** | Medium-High (HDL) | High | Reconfigurable hardware logic, low latency, adaptable to evolving algorithms. | High unit cost for mass production, lower peak FLOPS, long hardware dev cycle. | Specialized telecom & low-latency inference |
| **ASIC (e.g., Ascend NPU)** | Low (Fixed/ISA) | Very High | Maximum performance-per-watt, compact die size, low unit cost at scale. | High initial NRE R&D investment, long tape-out cycle, rigid architecture. | Dedicated large-scale AI training & inference |
| **Brain-Inspired** | Low | Ultra-High | Event-driven spiking communication, ultra-low power. | Still in early research & exploration phase. | Experimental neuromorphic applications |

#### 4. General Computing (CPU) vs. AI Computing (Ascend NPU)
- **CPU (e.g., Huawei Kunpeng):** Over 70% of transistors are dedicated to **caches and control units** (few to dozens of cores). Excels at complex branching logic and general-purpose software.
- **Ascend AI Processor (Da Vinci Architecture):** Integrates three specialized compute units inside each **AI Core**:
  - **Cube Unit:** Performs massive $16 \times 16 \times 16$ matrix multiplications per clock cycle (FP16 / INT8).
  - **Vector Unit:** Handles element-wise vector operations and activation functions.
  - **Scalar Unit:** Acts as a mini-CPU handling loop control, addressing, and scheduling.
- **Product Lineup:**
  - **Ascend 310:** Ultra-low power AI SoC for edge and inference scenarios.
  - **Ascend 910:** High-computing-density AI processor for cloud cluster training.
- **CANN (Compute Architecture for Neural Networks):** Heterogeneous compute architecture bridging upper frameworks (MindSpore, PyTorch, TensorFlow) and Ascend hardware.
- **Huawei Atlas AI Computing Platform:** Full-stack hardware portfolio spanning **Atlas 200** (AI Accelerator Module), **Atlas 300** (Inference/Training Cards), **Atlas 500** (AI Edge Station), **Atlas 800** (AI Inference/Training Servers), and **Atlas 900** (AI Cluster).

---

### Modul: 6.2 Huawei Cloud EI Platform

**Huawei Cloud EI (Enterprise Intelligence)** delivers full-stack cloud AI capabilities:
- **EI Industry Solutions:** Smart City, Smart Manufacturing, Smart Finance, Healthcare, and Transportation.
- **ModelArts (One-Stop AI Development Platform):**
  - Covers the complete AI workflow: **Data Annotation & Management** $\to$ **Notebook / CodeLab Development** $\to$ **Distributed Model Training** $\to$ **Model Management** $\to$ **One-Click Deployment** (Real-time APIs, Batch jobs, Edge deployment).
  - Provides **AutoML / ExeML** for zero-code model training (image classification, object detection, predictive analytics).
- **Pre-Built EI API Services:** OCR, Face Recognition, Image Tagging, Content Moderation, Speech Recognition (ASR), Text-to-Speech (TTS), and NLP.

---

### Modul: 6.3 Huawei Device AI Platforms

Huawei's on-device AI ecosystem enables low-latency, privacy-preserving intelligence directly on smartphones, tablets, wearables, and IoT hardware:
- **HarmonyOS:** Distributed operating system supporting seamless AI collaboration across multi-device "Super Device" ecosystems.
- **HMS Core ML Kit:** Provides ready-to-use mobile AI APIs for text recognition, face/body detection, language translation, and image segmentation.
- **HUAWEI HiAI:** Open mobile AI capability platform consisting of **HiAI Foundation** (chip-level Kirin NPU acceleration), **HiAI Engine** (built-in CV/ASR/NLU capabilities), and **HiAI Service** (atomic service distribution).
- **MindSpore Lite:** Lightweight, ultra-fast inference engine optimized for mobile and IoT devices with minimal memory footprint and hardware NPU/GPU/CPU acceleration.

---

## Chapter 07: Cutting-edge AI Applications

### Modul: 7. Cutting-edge AI Applications

#### Course Objectives & Contents
Upon completion of this chapter, you will understand the core concepts and applications of:
1. **Reinforcement Learning (RL)**
2. **Generative Adversarial Networks (GAN)**
3. **Knowledge Graphs (KG)**
4. **Intelligent Driving**

---

#### 1. Reinforcement Learning (RL)
**Reinforcement Learning** is a branch of machine learning that focuses on how an intelligent **agent** learns to take actions in an **environment** so as to maximize cumulative expected rewards.

##### Core Objects & Elements:
- **Agent:** The decision-making learner interacting with the environment.
- **Environment:** The external world that responds to the agent's actions and emits states and rewards.
- **State ($S_t$):** The current representation/situation of the environment at time $t$.
- **Action ($A_t$):** The move or decision performed by the agent based on the current state.
- **Policy ($\pi$):** The strategy or mapping from states to actions that governs the agent's behavior.
- **Reward ($R_t$):** Scalar feedback signal provided by the environment evaluating the immediate action.
- **Return ($G_t$):** Cumulative (often discounted) sum of rewards collected over time.

##### Classification of RL Algorithms:
- **Direct Solution (Policy-Based Methods):** Directly parameterizes and optimizes the policy function $\pi(a|s)$ through environment interaction.
- **Indirect Solution (Value-Based & Actor-Critic Methods):** Estimates value functions (state-value $V(s)$ or action-value $Q(s,a)$) to deduce the optimal policy, or combines policy and value estimation (**Actor-Critic**).
- **Classic Milestone:** **AlphaGo** modeled Go board positions as states $S_t$, stone placements as actions $A_t$, and game outcomes as rewards $R_t$, combining deep neural networks with Monte Carlo Tree Search.

---

#### 2. Generative Adversarial Networks (GAN)
A **GAN** is a generative modeling framework that trains two neural networks—a **Generator ($G$)** and a **Discriminator ($D$)**—in a zero-sum adversarial game:
- **Generator ($G$):** Takes random noise $z$ and synthesizes realistic "fake" samples designed to resemble real training data.
- **Discriminator ($D$):** Acts as a binary classifier trying to distinguish real dataset samples from fake samples produced by $G$.
- Through iterative adversarial training, $G$ improves until $D$ can no longer reliably tell real from generated outputs.

##### Major GAN Applications:
- **Image Dataset Generation** (synthetic training data)
- **Image-to-Image Translation** (style transfer, resolution enhancement / super-resolution)
- **Text-to-Image Generation** & **Speech Enhancement**

---

#### 3. Knowledge Graph (KG)
- A **Knowledge Graph** represents real-world entities, concepts, and their semantic relationships in a structured graph format of **(Entity, Relation, Entity)** triples.
- **Core Capabilities:** Enables semantic search, intelligent question answering, recommendation systems, and explainable reasoning by linking heterogeneous data sources into a unified knowledge network.

---

#### 4. Intelligent Driving (Autonomous Driving)
- Intelligent driving integrates **perception** (cameras, LiDAR, radar + CNN/3D object detection), **prediction & decision-making** (path planning, RL, multi-agent interaction), and **vehicle control**.
- Levels of driving automation range from **L0 (No Automation)** and **L1–L2 (Assisted/Partial)** through **L3 (Conditional)**, **L4 (High Automation)**, up to **L5 (Full Automation)** under all road and environmental conditions.

---

## Chapter 08: Quantum Computing and Machine Learning

### Modul: 8. Quantum Computing and Machine Learning

#### Course Contents
1. Introduction to Quantum Computing
2. Basic Concepts of Quantum Computing (Qubit, Quantum State, Quantum Gate, Quantum Circuit, Quantum Algorithms)
3. Quantum Machine Learning (QML)
4. Quantum Computing Software

---

#### 1. Classical Physics vs. Quantum Physics

| Property | Classical Physics | Quantum Physics |
|---|---|---|
| **Energy** | Continuous; the system energy can take any arbitrary value. | Quantized; system energy takes discrete values (e.g., harmonic oscillator levels $(n + \frac{1}{2})\hbar\omega$). |
| **State of Motion** | Position and momentum can be determined and predicted simultaneously with certainty. | Governed by Heisenberg's **Uncertainty Principle**; position and momentum cannot both be known with exact precision simultaneously (minimum zero-point energy $\frac{1}{2}\hbar\omega$). |
| **Particle Property** | Microparticles behave strictly as discrete particles. | **Wave-particle duality**: particles exhibit wave superposition and collapse upon measurement. |

---

#### 2. Evolution & Application Scenarios of Quantum Computing
- **Key Milestones:** Quantum mechanics foundations (1935 EPR paradox) $\to$ Feynman's quantum simulation proposal (1980s) $\to$ Shor's factoring algorithm & Grover's search algorithm (1990s) $\to$ Commercial quantum annealers (D-Wave) and NISQ-era superconducting/photonic processors (IBM, Google 53/72-qubit processors, quantum supremacy demonstrations).
- **High-Impact Application Domains:**
  - **Material Simulation & Drug Discovery:** Simulating molecular energy potential surfaces and biological macromolecules with exponential speedup over classical computers.
  - **Cryptography & Security:** Shor's algorithm factors large integers in polynomial time (threatening RSA), while quantum key distribution offers information-theoretic security.
  - **Logistics & Transportation:** **Quantum Approximate Optimization Algorithm (QAOA)** solves combinatorial routing/scheduling problems efficiently.
  - **Fintech & AI:** Quantum optimization accelerates search in exponential parameter spaces using **quantum-classical hybrid architectures** suitable for the **NISQ (Noisy Intermediate-Scale Quantum)** era.

---

#### 3. Basic Concepts of Quantum Computing
- **Qubit (Quantum Bit):** Unlike a classical bit ($0$ or $1$), a qubit exists in a coherent **superposition** of basis states $|0\rangle$ and $|1\rangle$:
  $$|\psi\rangle = \alpha|0\rangle + \beta|1\rangle, \quad |\alpha|^2 + |\beta|^2 = 1$$
  where $|\alpha|^2$ and $|\beta|^2$ are the probabilities of measuring $0$ or $1$.
- **Quantum Entanglement:** Multi-qubit states that cannot be factored into independent single-qubit states; measuring one entangled qubit instantaneously determines the state of its partner.
- **Quantum Gates & Circuits:** Unitary reversible linear transformations acting on qubits:
  - Single-qubit gates: **Pauli-X** (quantum NOT), **Pauli-Y, Pauli-Z**, **Hadamard ($H$)** (creates equal superposition), rotation gates ($R_x, R_y, R_z$).
  - Multi-qubit gates: **CNOT (Controlled-NOT)** for creating entanglement.
- **Quantum Algorithms:**
  - **General-Purpose Algorithms:** Shor's Algorithm (factoring), Grover's Algorithm ($O(\sqrt{N})$ unstructured search).
  - **Variational Quantum Algorithms (VQA):** Hybrid algorithms (**VQE**, **QAOA**) that combine parameterized quantum circuits (ansatz) with classical optimizers for NISQ hardware.

---

#### 4. Quantum Machine Learning (QML) & Software
- **Quantum Machine Learning (QML):** Integrates quantum computing with classical ML by encoding classical data into quantum states (**Quantum Feature Maps**), executing **Parameterized Quantum Circuits (PQC / Quantum Neural Networks)**, and optimizing circuit parameters via classical gradient descent (**Parameter-Shift Rule**).
- **Quantum Computing Software Frameworks:**
  - **MindQuantum** (Huawei's open-source quantum computing framework integrated with **MindSpore** for hybrid quantum-classical neural networks and VQA research).
  - Other ecosystem frameworks include Qiskit, Cirq, and PennyLane.

---

## Chapter 09: Lab Guide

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
