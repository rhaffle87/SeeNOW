# Chapter 07: Cutting-edge AI Applications

- **Program:** Seeds for the Future / Huawei Talent Official Course
- **Kursus:** Artificial Intelligence Technology and Applications
- **Jumlah Sub-Modul:** 1

---

## Isi Materi & Narasi Pembelajaran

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
