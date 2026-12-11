# Chapter 04: Basic 5G Service Capabilities and Applications

- **Deskripsi:** Pemahaman Transformasi Industri 5GtoB, Kemampuan Layanan Dasar 5G (Bandwidth Uplink Tinggi, Latensi Rendah, Koneksi Masif, MEC, Network Slicing, Positioning), serta Skenario Aplikasi Dasar 5G (Video Backhaul, Machine Vision, Remote Control, Cloud VR/AR, Data Collection, 5G Live Broadcast & Drone)
- **Program:** Huawei Talent / HCIA-5G V2.0 Official Course
- **Kursus:** 5G Network and Applications

---

## Isi Materi & Narasi Pembelajaran

### Modul: 4.1 Understanding 5GtoB Industry Transformation

While 2G, 3G, and 4G primarily served consumer communications (**ToC — To Consumer**), 5G expands telecom networks into the core production workflows of enterprises (**ToB — To Business**).

#### 1. Core Differences Between 5GtoC and 5GtoB

| Dimension | 5GtoC (Consumer Market) | 5GtoB (Enterprise / Industry Market) |
|---|---|---|
| **Traffic Direction** | **Downlink-dominant** (streaming video, browsing, app downloads — ~80%+ DL) | **Uplink-dominant** (HD surveillance cameras, machine vision, drone feeds, sensor uploads — often 70%+ UL) |
| **SLA & Reliability** | Best-effort service; minor buffering or drops are tolerable | **Deterministic SLA** (guaranteed latency, jitter, packet loss, and up to 99.999% reliability for production lines) |
| **Security & Data Privacy** | Standard public carrier encryption & central internet routing | **Data Never Leaves the Campus**; strict physical/logical isolation (Private 5G, MEC Local Breakout, Hard Slicing) |
| **Service Standardization** | Standardized mass-market consumer tariff plans | Highly customized per vertical industry, integrated with OT (Operational Technology) & enterprise IT systems |
| **Network Deployment** | Nationwide public macro coverage | Hybrid public-private, dedicated enterprise campuses, indoor LAMP/pRRU/Dispersed cells + Edge UPF/MEC |

#### 2. Three Stages of Enterprise 5G Adoption
1. **Auxiliary / Peripheral Operations (eMBB-first):** Security surveillance, office connectivity, smart campus logistics, AR remote guidance — easy deployment, fast ROI.
2. **Production Assistance (eMBB + AI/MEC):** Machine vision quality inspection, AGV/AMR material transport, mobile telemetry & digital twins.
3. **Core Production Control (uRLLC + Hard Slicing + TSN):** Closed-loop wireless PLC control, remote heavy-machinery teleoperation, smart grid differential protection — highest technical complexity and highest business value.

---

### Modul: 4.2 Basic 5G Service Capabilities (Network Capability Matrix)

To serve diverse enterprise workloads, 5G networks expose six fundamental atomic service capabilities:

1. **Ultra-High Bandwidth (especially Large Uplink — eMBB):**
   - Uses wide C-Band channels (100 MHz), flexible TDD uplink-heavy slot configurations (e.g., 1D3U instead of consumer 4D1U), **SUL** (*Supplementary Uplink*), and **UL MIMO** to deliver hundreds of Mbps to >1 Gbps sustained uplink per cell/terminal.
2. **Ultra-Low Latency & Deterministic Jitter (uRLLC):**
   - Achieves air-interface latency down to 1 ms and end-to-end campus latency of **<10–20 ms** via mini-slot scheduling, wider subcarrier spacing (30/60 kHz), **MEC Edge UPF**, and **FlexE** transport hard pipes.
3. **Massive Connectivity (mMTC & RedCap):**
   - Supports dense industrial deployments up to $10^6\text{ devices/km}^2$ combining NB-IoT, RedCap, and 5G NR terminals under unified SIM/eSIM lifecycle management.
4. **High Reliability & Isolation (Network Slicing + Redundancy):**
   - Delivers **99.99% – 99.999%** transmission reliability via packet duplication (PDCP duplication), dual-connectivity, multi-link redundancy, and E2E Network Slicing (**RAN + FlexE/SRv6 + Dedicated UPF**).
5. **Local Offloading & Edge Computing (MEC):**
   - Processes enterprise traffic locally inside the factory/hospital/port campus via **UL CL / Local Breakout**, ensuring low latency, zero backhaul congestion, and regulatory data residency.
6. **High-Precision 5G Positioning:**
   - Integrates 5G NR positioning signals (**PRS/SRS** with TDOA/AoA/RTT algorithms) to provide meter-level to sub-meter indoor/outdoor positioning without requiring separate UWB/Bluetooth beacon infrastructure.

#### 5G Private Network Deployment Models for Enterprises (NPN — Non-Public Network)

| Deployment Model | Architecture Description | Isolation Level | Cost & Complexity | Typical Target Enterprise |
|---|---|---|---|---|
| **Virtual Private Network (Shared RAN + Shared Core + Slicing)** | Uses public operator macro network with dedicated DNN/S-NSSAI logical slice & QoS priority | Medium (Logical) | Lowest | Wide-area logistics, smart city metering, mobile broadcast, SMEs |
| **Hybrid Private Network (Shared/Dedicated RAN + Local Edge UPF/MEC)** | Shared public Control Plane (AMF/SMF) at carrier DC, but dedicated **Edge UPF + MEC** (and optionally dedicated indoor gNodeB) deployed on enterprise premises | High (User plane stays on-site) | Medium | Smart factories, smart ports, hospitals, mines, campuses (**most mainstream 5GtoB model**) |
| **Independent Private Network (SNPN — Standalone NPN)** | Completely independent gNodeB, transport, and dedicated 5GC deployed exclusively on-site (using dedicated spectrum) | Highest (Physical Air-Gap) | Highest | Ultra-sensitive defense, nuclear/power plants, mega industrial complexes |

---

### Modul: 4.3 Basic 5G Service Applications (Six Core Atomic Scenarios)

Almost every vertical industry solution in Chapter 5 is assembled by combining six foundational **Basic 5G Service Applications**:

#### 1. HD Video Backhaul & 4K/8K Live Broadcasting
- **Mechanism:** Cameras, mobile broadcast backpacks, body-cams, or PTZ domes stream uncompressed/low-compression **4K (25–50 Mbps)** or **8K (100+ Mbps)** video directly over 5G uplink to cloud production studios or AI security platforms.
- **5G Requirements:** High sustained uplink bandwidth (≥50–100 Mbps per camera), stable handover during motion.
- **Value:** Eliminates satellite OB vans (SNG) and temporary fiber cabling at stadiums, concerts, news events, and perimeter security zones; reduces broadcast deployment time from days to minutes.

#### 2. Machine Vision (AI Visual Inspection)
- **Mechanism:** High-speed industrial cameras on assembly lines capture high-resolution images/video of moving parts and stream them over 5G to a local **MEC AI inference server** for real-time defect classification, OCR barcode reading, or safety-gear (helmet/vest) compliance detection.
- **5G Requirements:** High uplink throughput (30–200 Mbps per station), low end-to-end latency (<30–50 ms), local MEC data privacy.
- **Value:** Replaces rigid wired industrial Ethernet cameras so production lines can be reconfigured flexibly; increases inspection speed and accuracy (>99%) while cutting manual QA fatigue.

#### 3. Remote Control (Tele-operation)
- **Mechanism:** Operators sit in a comfortable, safe centralized control room and manipulate heavy machinery (port gantry cranes, mining excavators, steel-mill overhead cranes, unmanned vehicles) using multi-angle live HD video feeds and real-time joystick/PLC control commands.
- **5G Requirements:** **Dual-mode demand** — **eMBB uplink** (20–50 Mbps for 4–8 simultaneous HD camera angles per crane/vehicle) + **uRLLC bidirectional control channel** (end-to-end latency **<15–20 ms**, jitter <5 ms, reliability ≥99.99%).
- **Value:** Removes workers from toxic, high-altitude, extreme-heat, or dangerous environments; enables "1 operator controlling multiple machines" (e.g., 1-to-3 or 1-to-4 cranes), raising labor efficiency dramatically.

#### 4. Cloud VR / Cloud AR
- **Mechanism:** Heavy 3D graphics rendering is executed on cloud or **MEC GPU servers** and streamed over 5G downlink to lightweight, wireless VR/AR headsets; user head-tracking/gesture telemetry returns over 5G uplink.
- **5G Requirements:** High downlink bandwidth (**100 Mbps – 1 Gbps** for 4K–8K 360° VR), **Motion-to-Photon (MTP) latency <20 ms** (network RTT <10 ms) to prevent user dizziness/motion sickness.
- **Value:** Enables cable-free interactive education, immersive virtual tourism, digital twin visualization, and **AR Remote Assistance** where field engineers receive live 3D guidance from headquarters experts.

#### 5. Connected Drones (5G Networked UAVs)
- **Mechanism:** Replaces short-range point-to-point unlicensed radio controllers (~1–5 km line-of-sight limit) with ubiquitous cellular 5G connectivity for **BVLOS (*Beyond Visual Line of Sight*)** autonomous flight control and real-time 4K thermal/optical video backhaul.
- **5G Requirements:** Dedicated low-altitude 3D radio coverage (up to 300 m altitude via Massive MIMO vertical beamforming), 20–50 Mbps uplink, <50 ms command latency.
- **Value:** Automates high-voltage power-line inspection, pipeline patrol, disaster rescue mapping, precision agriculture, and express logistics over vast terrains.

#### 6. Massive Industrial Data Collection & AGV/AMR Dispatch
- **Mechanism:** Connects thousands of industrial meters, environmental sensors, PLCs, and autonomous logistics vehicles (**AGV/AMR**) across warehouses and factories to centralized MES/WMS/ERP platforms.
- **5G Requirements:** High connection density (**mMTC**), seamless zero-drop roaming between indoor base stations (crucial because Wi-Fi roaming drops cause AGVs to halt mid-aisle), and low latency (<20–50 ms) for fleet collision avoidance.
- **Value:** Eliminates dead zones and roaming dropouts of industrial Wi-Fi; enables paperless real-time digital factories and continuous telemetry feeds for predictive maintenance.

#### Capability-to-Application Quick Mapping Table

| Basic 5G Application | Primary 5G Pillar | Typical Bandwidth | Typical E2E Latency | Reliability Target | MEC Required? |
|---|---|---|---|---|---|
| **HD Video Backhaul / 4K-8K Live** | eMBB (UL) | 25 – 150 Mbps UL | < 100 ms | 99.9% | Optional (Recommended for AI) |
| **Machine Vision (AOI)** | eMBB (UL) + MEC | 30 – 200 Mbps UL | < 30 – 50 ms | 99.99% | **Yes** |
| **Remote Control (Cranes/Mining)** | uRLLC + eMBB (UL) | 30 – 50 Mbps UL + <5 Mbps Ctrl | **< 15 – 20 ms** | **99.99% – 99.999%** | **Yes** |
| **Cloud VR / AR** | eMBB (DL) + MEC | 100 Mbps – 1 Gbps DL | **< 10 – 20 ms** | 99.9% – 99.99% | **Yes** |
| **5G Connected Drones** | eMBB (UL) + Low-Alt Coverage | 20 – 50 Mbps UL | < 50 ms | 99.9% | Recommended |
| **Massive Data Collection / AGV** | mMTC / uRLLC | kbps (sensors) / 5–20 Mbps (AGV) | < 20 – 50 ms (AGV) | 99.99% | **Yes** (for AGV/Factory) |

---

### Modul: Terminology Summary (Chapter 04)

| Term | Full Name | Technical Definition |
|---|---|---|
| **NPN / SNPN** | Non-Public Network / Standalone NPN | Private enterprise 5G network deployment architectures defined in 3GPP Rel-16. |
| **UL CL** | Uplink Classifier | 5GC UPF traffic-steering mechanism redirecting local enterprise traffic directly to an on-site MEC server. |
| **MTP Latency** | Motion-to-Photon Latency | Total delay between a VR user's head movement and the updated image rendering on screen; must stay <20 ms to avoid motion sickness. |
| **BVLOS** | Beyond Visual Line of Sight | Drone operation beyond the pilot's direct visual range, enabled by cellular 5G command and video backhaul. |
| **AGV / AMR** | Automated Guided Vehicle / Autonomous Mobile Robot | Self-navigating industrial transport robots used in smart factories, warehouses, and smart ports. |
| **DNN / S-NSSAI** | Data Network Name / Single Network Slice Selection Assistance Info | Identifiers routing enterprise terminal sessions to the dedicated private data network and network slice. |

---

### Modul: Chapter 04 Review Exercises

1. **Q:** What is the most fundamental traffic-pattern difference between **5GtoC** and **5GtoB** networks?
   - **A:** 5GtoC is **downlink-dominant** (streaming/browsing), whereas 5GtoB is frequently **uplink-dominant** (HD surveillance backhaul, AI machine vision, drone feeds, sensor telemetry) and requires deterministic SLA guarantees and local data isolation.
2. **Q:** Why is the **Hybrid Private Network (Dedicated/Shared RAN + On-Site Edge UPF/MEC)** the most widely adopted 5GtoB deployment model?
   - **A:** It balances CAPEX/O&M efficiency (sharing the operator's centralized Control Plane) with strict enterprise security and ultra-low latency (keeping user-plane production traffic strictly inside the enterprise campus via **UL CL** local breakout).
3. **Q:** What maximum **Motion-to-Photon (MTP)** latency is generally required for comfortable **Cloud VR** experiences?
   - **A:** **< 20 ms** total MTP latency (requiring network RTT < 10 ms) to avoid user motion sickness.
4. **Q:** Why does **Remote Control** of port cranes or mining machinery require both eMBB and uRLLC simultaneously?
   - **A:** Multiple HD onboard cameras require sustained **eMBB uplink** (30–50 Mbps) for operator visibility, while joystick/PLC commands require **uRLLC** (<15–20 ms latency, ≥99.99% reliability) for safe, synchronized mechanical response.
