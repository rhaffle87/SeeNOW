# Chapter 05: AI Development Framework

- **Program:** Seeds for the Future / Huawei Talent Official Course
- **Kursus:** Artificial Intelligence Technology and Applications
- **Jumlah Sub-Modul:** 4 (5.1 – 5.4)

---

## Isi Materi & Narasi Pembelajaran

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
