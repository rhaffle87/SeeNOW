# Chapter 06: Introduction to Huawei AI Platforms

- **Program:** Seeds for the Future / Huawei Talent Official Course
- **Kursus:** Artificial Intelligence Technology and Applications
- **Jumlah Sub-Modul:** 3 (6.1 – 6.3)

---

## Isi Materi & Narasi Pembelajaran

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
