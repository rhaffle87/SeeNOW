# Chapter 04: Deep Learning Overview

- **Program:** Seeds for the Future / Huawei Talent Official Course
- **Kursus:** Artificial Intelligence Technology and Applications
- **Jumlah Sub-Modul:** 6 (4.1 – 4.6)

---

## Isi Materi & Narasi Pembelajaran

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
