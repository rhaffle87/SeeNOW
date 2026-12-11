# 5G Network and Applications — Complete Master Study Guide

- **Program:** Huawei Talent / HCIA-5G V2.0 Official Course
- **Sumber:** `https://e.huawei.com/en/talent/outPage/#/sxz-course/home?courseId=bYRaBsrvWZF15dkoCGpMU_MnVGw&operate=1`
- **Cakupan:** Seluruh Kurikulum Resmi (Introduction & Reference Materials + 5 Bab Utama + Chapter Review Exercises + Glosarium Terminologi). *Final Exam dikecualikan.*

---
# Module 00: Introduction and Reference Materials

- **Deskripsi:** Pengantar Kursus, Tujuan Pembelajaran, Struktur Kurikulum Resmi, serta Bahan Referensi Standar (ITU, 3GPP, HCIA-5G V2.0)
- **Program:** Huawei Talent / HCIA-5G V2.0 Official Course
- **Kursus:** 5G Network and Applications

---

## Welcome to 5G Network and Applications

Through this course, you will learn about the basic knowledge of mobile communications networks, 5G development progress and ecosystem, 5G networking scenarios, core network, bearer network, and wireless network architecture and network slicing technologies, 5G air interface technologies, and network security. You will also learn about the convergence of new technologies such as 5G and artificial intelligence, IoT, cloud computing, and Big Data, capabilities and application scenarios of 5G basic services, and 5G solutions in industries such as IoV, smart grid, smart healthcare, education, ports, campus, and smart manufacturing.

Finally, at the end of each chapter, review exercises are provided to help you further master and understand the course.

---

## Course Objectives

Upon completion of this course, learners will be able to:
1. Describe the generational evolution from 1G to 5G, key driving forces, ITU IMT-2020 scenarios/KPIs, 3GPP standardization releases, and the global 5G industry chain.
2. Explain end-to-end 5G network architecture across **Wireless (NG-RAN: AAU/DU/CU)**, **Bearer (FlexE/SRv6)**, and **Core (5GC SBA/CUPS/MEC)**, compare **NSA vs. SA** networking, describe **Network Slicing**, **5G NR Air Interface** technologies, and **5G Network Security**.
3. Articulate how 5G converges with **Cloud Computing, Artificial Intelligence, Big Data, and IoT** to accelerate enterprise digital transformation.
4. Identify **5GtoB** requirements, atomic 5G service capabilities, Non-Public Network (**NPN**) deployment options, and six foundational 5G basic service applications.
5. Design and match end-to-end 5G industry solutions across **IoV, Smart Grid, Smart Healthcare, Smart Manufacturing, Smart Port, Smart Education, and Smart Campus**.

---

## Reference Materials & Official Curriculum Standards

| Category | Reference Document / Standard | Scope & Usage |
|---|---|---|
| **Official Training Material** | *HCIA-5G V2.0 Training Material (H35-660)* — Huawei Technologies Co., Ltd. | Core slide decks covering Chapters 1–5 (5G Development Evolution through 5G Industry Application Solutions) |
| **ITU-R Vision & KPIs** | *ITU-R M.2083 (IMT-2020 Framework)* | Defines eMBB, uRLLC, mMTC usage scenarios and the 8 IMT-2020 performance capabilities |
| **3GPP 5G System Architecture** | *3GPP TS 23.501 / TS 23.502* (Rel-15 / Rel-16 / Rel-17) | System architecture for 5G Core (SBA, AMF, SMF, UPF, Network Slicing, NPN, MEC local breakout) |
| **3GPP 5G NR Radio Interface** | *3GPP TS 38.300* (NR & NG-RAN Overall Description) | gNodeB CU/DU split, Massive MIMO, flexible numerology, LDPC/Polar coding, SUL, and RedCap |
| **3GPP 5G Security** | *3GPP TS 33.501* (Security Architecture and Procedures for 5G System) | SUPI/SUCI identity concealment, 5G-AKA/EAP-AKA', user-plane integrity, OAuth 2.0/TLS 1.3 SBA security, SEPP |
| **Bearer / Transport Standards** | *OIF FlexE IA 2.0* & *IETF RFC 8986 (SRv6 Network Programming)* | Hard-pipe transport slicing (FlexE) and IPv6 segment routing (SRv6) for 5G transport networks |
| **Industry Alliances** | *5GAA (C-V2X)* & *5G-ACIA (Industrial 5G / TSN)* | Vertical industry blueprints for connected vehicles and Industry 4.0 smart manufacturing |

---

# Chapter 01: 5G Development Evolution

- **Deskripsi:** Dasar Komunikasi Seluler (1G–5G), Pendorong Perkembangan 5G, Kemajuan Standardisasi 3GPP & ITU, Rantai Industri & Ekosistem 5G, serta Perkembangan Komersialisasi 5G Global
- **Program:** Huawei Talent / HCIA-5G V2.0 Official Course
- **Kursus:** 5G Network and Applications

---

## Isi Materi & Narasi Pembelajaran

### Modul: 1.1 Basics of Mobile Communications & Evolution (1G to 5G)

Mobile communications have evolved roughly once every decade since the 1980s, transforming from analog voice calls into the ultra-broadband, low-latency, hyper-connected digital infrastructure of the intelligent world.

#### 1. Generational Evolution Overview

| Generation | Launch Era | Core Access Technology | Primary Services | Typical Peak Rate | Key Milestone |
|---|---|---|---|---|---|
| **1G** | 1980s | FDMA (AMPS, TACS, NMT) | Analog voice only | ~2.4 kbps | Birth of mobile cellular voice telephony; poor security, no global roaming, susceptible to interference |
| **2G** | 1990s | TDMA / CDMA (GSM, IS-95, GPRS/EDGE) | Digital voice, SMS, basic mobile data | 9.6 kbps – 384 kbps | Digitization of voice; SIM cards; global roaming via GSM; SMS text messaging |
| **3G** | 2000s | CDMA (WCDMA, CDMA2000, TD-SCDMA) | Mobile multimedia, video calling, early mobile Internet | 2 Mbps – 42 Mbps (HSPA+) | Transition from voice-centric to packet-data-centric mobile broadband |
| **4G** | 2010s | OFDMA / SC-FDMA (LTE, LTE-Advanced) | High-speed mobile Internet, HD video streaming, mobile payments, social media | 100 Mbps – 1 Gbps | All-IP flat network architecture (EPC); proliferation of smartphones and app economy |
| **5G** | 2019+ | NR (CP-OFDM / DFT-s-OFDM), Massive MIMO, Cloud-Native Core | eMBB, uRLLC, mMTC — connecting people, things, and vertical industries | 10 Gbps – 20 Gbps (Peak DL) | Transition from *Internet of People (5GtoC)* to *Internet of Everything & Vertical Industries (5GtoB)* |

#### 2. Key Architectural Shifts Across Generations
- **1G → 2G:** Analog to digital signal processing, enabling encryption, improved spectral efficiency, and SMS.
- **2G → 3G:** Circuit-switched voice supplemented by packet-switched data networks.
- **3G → 4G:** Elimination of the legacy circuit-switched domain in favor of an **all-IP** flat architecture (VoLTE for voice over IP) and OFDMA air interface.
- **4G → 5G:** Native cloudification (**Service-Based Architecture**), separation of Control Plane and User Plane (**CUPS**), end-to-end **Network Slicing**, **Multi-access Edge Computing (MEC)**, and unified air interface (**5G New Radio / NR**) designed simultaneously for broadband, industrial control, and massive IoT.

---

### Modul: 1.2 Driving Forces of 5G Development

5G is not merely a faster 4G; it is driven by three converging structural forces:

1. **Explosive Growth in Mobile Data & Immersive Media (ToC Drivers):**
   - Exponential growth of ultra-high-definition video (**4K/8K**), live streaming, **Cloud VR/AR**, and cloud gaming requires Gbps-class user-experienced throughput and far lower wireless transmission cost per bit.
   - 4G networks face capacity saturation in dense urban hotspots and cannot guarantee consistent low-latency experiences for cloud-rendered immersive media.
2. **Digital Transformation of Vertical Industries (ToB Drivers):**
   - Enterprises in manufacturing, energy, transportation, healthcare, and ports demand wireless connectivity to replace rigid industrial cabling while meeting deterministic requirements: **millisecond-level latency**, **99.999% reliability**, **massive uplink bandwidth**, and **strict data isolation**.
   - Traditional Wi-Fi suffers from unlicensed spectrum interference, weak mobility handover, and limited SLA guarantees; 4G lacks deterministic latency and network slicing.
3. **Massive Internet of Things (IoT) & Ubiquitous Connectivity:**
   - Smart cities, smart metering, logistics tracking, and environmental sensing require up to **1,000,000 connections per square kilometer** ($10^6/\text{km}^2$) with low power consumption and deep indoor coverage.

#### ITU-R IMT-2020 Three Core Application Scenarios & Eight Key Performance Indicators (KPIs)

The International Telecommunication Union (**ITU-R**) defines **IMT-2020** (5G) around three core scenario pillars:

- **eMBB (*Enhanced Mobile Broadband*):** Focuses on ultra-high data rates, high capacity, and seamless wide-area/hotspot coverage (e.g., 4K/8K video, Cloud VR/AR, FWA, 5G live broadcasting).
- **uRLLC (*Ultra-Reliable and Low-Latency Communications*):** Focuses on extreme reliability and millisecond air-interface latency (e.g., autonomous driving/IoV, smart grid differential protection, remote robotic surgery, industrial PLC control).
- **mMTC (*Massive Machine-Type Communications*):** Focuses on ultra-high connection density, low terminal cost, and multi-year battery life for small-packet telemetry (e.g., smart utilities, smart agriculture, smart logistics).

| IMT-2020 Key Capability | 4G (IMT-Advanced) | 5G (IMT-2020) Target | Improvement Factor |
|---|---|---|---|
| **Peak Data Rate** | 1 Gbps | **20 Gbps** (DL) / 10 Gbps (UL) | 20× |
| **User Experienced Data Rate** | 10 Mbps | **100 Mbps – 1 Gbps** | 10× – 100× |
| **Spectrum Efficiency** | 1× baseline | **3× – 5×** IMT-Advanced | 3× – 5× |
| **Mobility** | 350 km/h | **500 km/h** (high-speed rail) | ~1.4× |
| **Air-Interface Latency** | 10 ms | **1 ms** | 10× lower |
| **Connection Density** | $10^5$ devices/$\text{km}^2$ | **$10^6$ devices/$\text{km}^2$** | 10× |
| **Network Energy Efficiency** | 1× baseline | **100×** IMT-Advanced | 100× |
| **Area Traffic Capacity** | 0.1 Mbps/$\text{m}^2$ | **10 Mbps/$\text{m}^2$** | 100× |

---

### Modul: 1.3 5G Standardization Progress (ITU & 3GPP)

Global 5G standards ensure multi-vendor interoperability, global roaming, and economies of scale across chipsets, terminals, and network equipment.

#### 1. Key Standards Organizations
- **ITU (International Telecommunication Union):** Defines the overall 5G vision (**IMT-2020**), allocates global harmonized radio spectrum during **WRC (World Radiocommunication Conferences)**, and evaluates/ratifies candidate radio interface technologies.
- **3GPP (3rd Generation Partnership Project):** Develops the detailed technical specifications for 5G New Radio (**NR**) and 5G Core (**5GC**), organized across three Technical Specification Groups (**TSG RAN**, **TSG SA**, **TSG CT**).
- **Other Contributing Bodies:** ETSI (NFV/MEC standards), IETF (SRv6/IP transport protocols), IEEE (Ethernet/TSN), and GSMA / 5GAA / 5G-ACIA (industry alliances bridging telecom and verticals).

#### 2. 3GPP Release Roadmap

| 3GPP Release | Freeze Milestone | Primary Technical Focus |
|---|---|---|
| **Release 15 (Rel-15)** | 2018 (NSA Dec 2017; SA Jun 2018; Late Drop 2019) | First full set of 5G standards. Primarily targets **eMBB** and foundational **uRLLC**. Defines both **NSA (Non-Standalone)** and **SA (Standalone)** architectures and 5G Core (SBA). |
| **Release 16 (Rel-16)** | July 2020 | **5G Phase 2** — full IMT-2020 compliance. Enhances **uRLLC** (Time-Sensitive Networking / TSN, Industrial IoT), **NR-V2X** (sidelink for IoV), **NR-U** (unlicensed spectrum), **IAB** (Integrated Access and Backhaul), high-precision positioning, and Non-Public Networks (**NPN**). |
| **Release 17 (Rel-17)** | June 2022 | Further expansion into vertical industries: **RedCap** (Reduced Capability NR for mid-tier IoT/wearables/cameras), **NTN** (Non-Terrestrial Networks / satellite 5G), **52.6–71 GHz** spectrum extension, enhanced MIMO, and precision positioning (<20 cm indoors). |
| **Release 18 (Rel-18) & Beyond** | 2024+ | Launch of **5G-Advanced (5.5G)**: AI/ML-native air interface and network management, deterministic 10 Gbps downlink / 1 Gbps uplink, passive IoT, XR enhancements, and Integrated Sensing and Communication (ISAC). |

---

### Modul: 1.4 5G Industry Chain, Spectrum, and Ecosystem

#### 1. 5G Spectrum Allocation (FR1 vs. FR2)
5G operates across three strategic spectrum tiers to balance wide-area coverage and extreme capacity:
- **Low-Band (< 1 GHz, e.g., 700 MHz / 800 MHz / 900 MHz):** Excellent propagation and deep indoor penetration; ideal for wide-area coverage, rural connectivity, and mMTC. Narrower available bandwidth.
- **Mid-Band / Sub-6 GHz (FR1: 410 MHz – 7.125 GHz, especially C-Band 3.3–4.2 GHz & 2.6 GHz / 4.9 GHz):** The "golden band" for 5G commercial deployment, offering the optimal trade-off between wide coverage and contiguous 100 MHz channel bandwidths for eMBB.
- **High-Band / mmWave (FR2: 24.25 GHz – 52.6 GHz, extended to 71 GHz in Rel-17):** Massive contiguous spectrum (400 MHz+ per carrier) enabling multi-Gbps peak rates and ultra-high hotspot capacity, but short transmission range and high attenuation by walls/foliage.

#### 2. End-to-End 5G Industry Chain
1. **Upstream (Core Components & Chipsets):** Baseband modems, RF front-ends, optical modules, FPGAs, and SoCs (e.g., Huawei Balong/Kirin, Qualcomm Snapdragon, MediaTek).
2. **Midstream (Network Equipment & Terminals):**
   - *Network Vendors:* Radio Access Network (AAU/BBU/gNodeB), Bearer/Transport routers, 5G Core cloud platforms, and OSS/BSS management systems.
   - *Terminal Vendors:* 5G smartphones, **CPE (Customer Premises Equipment)**, industrial 5G modules, dongles, AGV/robot embedded modules, and XR headsets.
3. **Downstream (Telecom Operators & Vertical Integrators):**
   - Telecom carriers construct and operate public/private 5G networks, while system integrators, cloud providers, and industry partners develop vertical applications (IoV, Smart Grid, Smart Factory, Smart Healthcare).

#### 3. Global 5G Commercialization Status
- Commercial 5G launches began in **2019** (led by South Korea, China, the US, Switzerland, and the UK) and rapidly achieved the fastest adoption curve in mobile history compared to 3G and 4G.
- Global deployments evolved from early **NSA (Option 3x)** rollouts leveraging existing 4G LTE cores toward full **SA (Option 2)** networks required to unlock Network Slicing, MEC, ultra-low latency, and large-scale **5GtoB** monetization.

---

### Modul: Terminology Summary (Chapter 01)

| Term | Full Name | Technical Definition |
|---|---|---|
| **IMT-2020** | International Mobile Telecommunications-2020 | ITU-R official requirements and framework for 5G systems. |
| **eMBB** | Enhanced Mobile Broadband | 5G usage scenario focused on high throughput, capacity, and seamless broadband experience. |
| **uRLLC** | Ultra-Reliable and Low-Latency Communications | 5G usage scenario targeting 1 ms air-interface latency and 99.999% reliability for mission-critical control. |
| **mMTC** | Massive Machine-Type Communications | 5G usage scenario supporting up to $10^6$ low-power IoT connections per $\text{km}^2$. |
| **3GPP** | 3rd Generation Partnership Project | Global standards alliance producing 3G/4G/5G/5G-Advanced technical specifications. |
| **FR1 / FR2** | Frequency Range 1 / Frequency Range 2 | 5G NR spectrum designations: FR1 is Sub-6 GHz (410 MHz–7.125 GHz); FR2 is mmWave (24.25–52.6 GHz). |
| **5GtoC / 5GtoB** | 5G to Consumer / 5G to Business | Distinction between consumer mobile broadband services and enterprise/vertical industry digital solutions. |
| **CPE** | Customer Premises Equipment | Terminal device that converts 5G wireless signals into local Wi-Fi or wired Ethernet for homes and enterprises. |

---

### Modul: Chapter 01 Review Exercises

1. **Q:** Which three core application scenarios are defined by ITU-R IMT-2020 for 5G?
   - **A:** **eMBB** (*Enhanced Mobile Broadband*), **uRLLC** (*Ultra-Reliable and Low-Latency Communications*), and **mMTC** (*Massive Machine-Type Communications*).
2. **Q:** What are the IMT-2020 target values for 5G peak downlink data rate, air-interface latency, and connection density?
   - **A:** **20 Gbps** peak downlink rate, **1 ms** air-interface latency, and **$10^6$ connections/$\text{km}^2$** connection density.
3. **Q:** Which 3GPP Release froze the first full 5G commercial standard (supporting NSA and SA primarily for eMBB), and which Release introduced RedCap and NTN?
   - **A:** **3GPP Release 15** froze the first 5G standard (eMBB, NSA/SA); **3GPP Release 17** introduced **RedCap** (*Reduced Capability*) and **NTN** (*Non-Terrestrial Networks*).
4. **Q:** Why is Mid-Band C-Band (3.3–4.2 GHz in FR1) considered the primary commercial deployment band for 5G?
   - **A:** It provides the optimal balance between wide-area radio propagation coverage and large contiguous channel bandwidth (100 MHz per carrier), whereas low-band has limited bandwidth and mmWave (FR2) has short range and high obstacle attenuation.

---

# Chapter 02: 5G Network Architecture and Key Technologies

- **Deskripsi:** Skenario Jaringan 5G (NSA vs. SA), Arsitektur Core Network (SBA, CUPS, MEC), Bearer Network (FlexE, SRv6), Wireless Network (CU/DU/AAU), Network Slicing, Teknologi Air Interface 5G NR, dan Keamanan Jaringan 5G
- **Program:** Huawei Talent / HCIA-5G V2.0 Official Course
- **Kursus:** 5G Network and Applications

---

## Isi Materi & Narasi Pembelajaran

### Modul: 2.1 End-to-End 5G Network Architecture & Networking Scenarios (NSA vs. SA)

A complete 5G end-to-end (E2E) mobile network consists of three tightly integrated domains:
1. **5G Radio Access Network (NG-RAN / Wireless Network):** Connects User Equipment (UE) over the 5G NR air interface via **gNodeB**.
2. **5G Bearer / Transport Network:** Provides ultra-high-bandwidth, low-latency, strictly synchronized Fronthaul, Midhaul, and Backhaul transmission.
3. **5G Core Network (5GC):** Cloud-native, service-based control and user plane handling authentication, mobility, session management, routing, and policy enforcement.

```text
+---------------+      NR Air      +-----------------------+     Fronthaul/Midhaul     +------------------+
|  UE / 5G CPE  | <==============> |  5G Wireless (NG-RAN) | <-----------------------> |  5G Bearer Net   |
|  IoT / AGV    |    Interface     |   AAU -> DU -> CU     |     (eCPRI / F1 / NG)     |  (FlexE + SRv6)  |
+---------------+                  +-----------------------+                           +--------+---------+
                                                                                                |
                                                                                           N2 / N3
                                                                                                v
                                   +----------------------------------------------------------------------+
                                   |                     5G Core Network (5GC - SBA)                      |
                                   |  Control Plane: [AMF] [SMF] [AUSF] [UDM] [NRF] [NSSF] [PCF] [NEF]    |
                                   |  User Plane:    [UPF - Central]  <--->  [UPF - Edge / MEC]           |
                                   +----------------------------------------------------------------------+
                                                                     | N6
                                                                     v
                                                    [ Data Network (Internet / Enterprise) ]
```

#### NSA (Non-Standalone) vs. SA (Standalone) Networking Options

To enable smooth migration from 4G LTE to 5G, 3GPP defined two main deployment architectures:

| Dimension | NSA (Non-Standalone — e.g., Option 3x) | SA (Standalone — Option 2) |
|---|---|---|
| **Core Network** | Reuses existing **4G EPC** (Evolved Packet Core) | Uses native **5G Core (5GC)** with SBA |
| **Control Plane Anchor** | Anchored on **4G eNodeB** (EN-DC: E-UTRA-NR Dual Connectivity) | Anchored directly on **5G gNodeB** |
| **Deployment Speed & CAPEX** | Fast initial rollout, lower upfront CAPEX by reusing 4G core | Higher initial investment (requires new 5GC deployment) |
| **Supported Capabilities** | Primarily **eMBB** (boosted download speed via 4G+5G aggregation) | Full **eMBB + uRLLC + mMTC**, **End-to-End Network Slicing**, native **MEC**, low-latency SA services |
| **Strategic Role** | Transitional architecture for rapid early 5G coverage | Target architecture for full 5G evolution and **5GtoB** vertical industries |

*Note on 3GPP Option Numbers:*
- **Option 3 / 3a / 3x (NSA):** 4G EPC + 4G eNodeB (Master) + 5G gNodeB (Secondary). **Option 3x** is the mainstream NSA option because user-plane data splits at the 5G gNodeB, avoiding throughput bottlenecks on legacy 4G eNodeBs.
- **Option 2 (SA):** 5G Core (5GC) + 5G gNodeB independently — the global target SA standard.
- **Option 4 / 7 (NSA with 5GC):** Transitional options connecting both LTE and NR to 5GC.

---

### Modul: 2.2 5G Core Network Architecture (SBA, CUPS, and MEC)

The 5G Core (**5GC**) undergoes a fundamental architectural transformation based on **Cloud-Native** principles (NFV/SDN, containerization, stateless design):

#### 1. Service-Based Architecture (SBA)
- Replaces traditional rigid point-to-point telecom interfaces with modular **Network Functions (NFs)** that expose and consume services over standardized **HTTP/2 + RESTful JSON APIs** (via a shared Service-Based Interface bus).
- **Key Core Network Functions (NFs):**
  - **AMF (*Access and Mobility Management Function*):** Handles registration, connection management, reachability, and mobility (evolved from 4G MME mobility plane).
  - **SMF (*Session Management Function*):** Manages PDU session establishment/modification/release, IP address allocation, and UPF selection/control (evolved from 4G MME session plane + SGW-C/PGW-C).
  - **UPF (*User Plane Function*):** Performs packet routing/forwarding, QoS enforcement, traffic usage reporting, and local traffic breakout to MEC (evolved from 4G SGW-U/PGW-U).
  - **AUSF (*Authentication Server Function*):** Performs 5G-AKA / EAP-AKA' authentication for 3GPP and non-3GPP access.
  - **UDM (*Unified Data Management*):** Stores subscriber profiles, subscription data, and authentication credentials (evolved from 4G HSS).
  - **NRF (*Network Repository Function*):** Acts as the central service registry and discovery hub so NFs can dynamically register and discover each other.
  - **NSSF (*Network Slice Selection Function*):** Selects the appropriate Network Slice instance (S-NSSAI) for a UE.
  - **PCF (*Policy Control Function*):** Provides unified QoS and charging policy rules.
  - **NEF (*Network Exposure Function*):** Securely exposes 5G network capabilities and events via APIs to external third-party/enterprise applications.

#### 2. Control and User Plane Separation (CUPS)
- **Control Plane (AMF, SMF, UDM, etc.):** Deployed centrally in regional cloud data centers for simplified unified O&M, policy governance, and elastic scaling.
- **User Plane (UPF):** Lightweight, high-throughput packet forwarding plane that can be distributed flexibly down to aggregation sites or directly inside an enterprise campus (**Edge UPF**).

#### 3. Multi-Access Edge Computing (MEC)
- Places computing, storage, and **Edge UPF** capabilities physically close to the radio access site or enterprise premises.
- **Core Benefits for 5GtoB:**
  1. **Ultra-Low Latency:** Data is processed locally without backhauling hundreds of kilometers to a central core DC.
  2. **Backhaul Bandwidth Savings:** Massive local uplink streams (e.g., 4K factory inspection cameras) terminate locally instead of saturating operator transport networks.
  3. **Data Localization & Security ("Data Never Leaves the Campus"):** Sensitive enterprise production or medical data stays strictly inside the campus perimeter via local traffic offloading (**UL CL — Uplink Classifier** or **IPv6 Multi-homing**).

---

### Modul: 2.3 5G Wireless Network Architecture (NG-RAN: AAU, DU, CU)

In 4G LTE, a base station typically consisted of **BBU** (Baseband Unit) + **RRU** (Remote Radio Unit) + passive **Antenna** connected via CPRI fiber. Because 5G Massive MIMO (e.g., 64T64R) would require hundreds of Gbps over legacy CPRI, 5G reconstructs the base station (**gNodeB**) into three logical/physical components:

1. **AAU (*Active Antenna Unit*):**
   - Integrates the passive antenna array and the RF/RRU electronics (plus lower-PHY beamforming processing) into a single tower-mounted active unit.
   - Replaces legacy CPRI with **eCPRI** (*enhanced CPRI*), cutting fronthaul bandwidth requirements dramatically (e.g., from >100 Gbps down to ~10–25 Gbps).
2. **DU (*Distributed Unit*):**
   - Processes real-time lower-layer baseband functions: **High-PHY, MAC, and RLC**.
   - Typically deployed close to the cell site to satisfy strict real-time scheduling and low-latency requirements.
3. **CU (*Centralized Unit*):**
   - Processes non-real-time upper-layer functions: **RRC, SDAP, and PDCP**.
   - Can be virtualized/cloudified in a central aggregation pool to coordinate multiple DUs, optimize mobility, and lower site hardware footprints.

#### Transport Segmentation in NG-RAN
- **Fronthaul:** Connects **AAU ↔ DU** (ultra-low latency, high-precision synchronization, eCPRI).
- **Midhaul:** Connects **DU ↔ CU** (via **F1** interface).
- **Backhaul:** Connects **CU ↔ 5GC** (via **NG** interface: N2 to AMF, N3 to UPF).

---

### Modul: 2.4 5G Bearer (Transport) Network Technologies

5G imposes stringent requirements on the transport network: **10× bandwidth** (10GE/25GE/50GE at access, 100GE/400GE at core), **millisecond latency**, **hard service isolation for slices**, and **nanosecond-level clock synchronization** (TDD 5G requires ±1.5 µs phase sync; high-precision collaboration requires even tighter sync via IEEE 1588v2 PTP + SyncE).

#### Key Bearer Technologies
1. **FlexE (*Flexible Ethernet*):**
   - Inserts a lightweight **FlexE Shim** layer between the Ethernet MAC and PHY layers using Time Division Multiplexing (TDM) calendar slots (5 Gbps granularity).
   - Enables **Bundling** (combining multiple physical links), **Sub-rating**, and **Channelization (Hard Slicing)**.
   - Provides **physical-level hard isolation (Hard Pipe)** so traffic bursts in an eMBB consumer slice cannot induce jitter or packet loss in a mission-critical uRLLC power grid or factory control slice.
2. **SRv6 (*Segment Routing over IPv6*):**
   - Simplifies legacy MPLS/RSVP-TE/LDP transport stacks by encoding the explicit forwarding path directly into an IPv6 **Segment Routing Header (SRH)** as a list of 128-bit Segment Identifiers (SIDs).
   - Eliminates complex per-flow state in intermediate transit routers, supports **TI-LFA** (<50 ms fast reroute), natively integrates with SDN controllers (e.g., Huawei iMaster NCE), and enables rapid automated VPN/slice path provisioning across domains.

---

### Modul: 2.5 End-to-End Network Slicing

**Network Slicing** partitions a single shared physical 5G infrastructure into multiple logically independent, isolated virtual end-to-end networks ("slices"), each customized with distinct topology, security, bandwidth, and latency SLAs.

- **True E2E Coordination Across Three Domains:**
  1. **RAN Slice (Wireless):** Dedicated or prioritized PRB (*Physical Resource Block*) scheduling and QoS policies per slice.
  2. **Transport Slice (Bearer):** Hard isolation via **FlexE** timeslots combined with flexible soft-routing paths via **SRv6**.
  3. **Core Slice (5GC):** Dedicated or shared virtualized network functions (e.g., dedicated SMF/UPF for a smart grid slice, shared AMF/UDM for cost efficiency), identified by **S-NSSAI** (*Single Network Slice Selection Assistance Information* = **SST** [Slice/Service Type] + **SD** [Slice Differentiator]).
- **Lifecycle Management:** Managed automatically by **CSMF** (Communication Service Management Function), **NSMF** (Network Slice Management Function), and **NSSMF** (Network Slice Subnet Management Function) for design, instantiation, monitoring, scaling, and termination.

---

### Modul: 2.6 Key 5G Air Interface Technologies (5G NR)

To achieve 20 Gbps peak throughput, 1 ms air-interface latency, and massive capacity, 5G New Radio (**NR**) introduces six foundational physical-layer innovations:

1. **Flexible Numerology (Subcarrier Spacing — SCS) & New Waveform (F-OFDM):**
   - Unlike 4G LTE's fixed 15 kHz subcarrier spacing, 5G NR supports scalable numerologies: $\Delta f = 15 \times 2^{\mu}\text{ kHz}$ where $\mu \in \{0,1,2,3,4\}$ (**15, 30, 60, 120, 240 kHz**).
   - Wider SCS (e.g., 30/60/120 kHz) shortens OFDM symbol duration and Transmission Time Interval (TTI), directly slashing air-interface latency and increasing tolerance to phase noise in mmWave bands.
   - **Filtered-OFDM (F-OFDM)** / sub-band filtering allows different numerologies and services (eMBB, uRLLC, mMTC) to coexist efficiently within the same carrier with minimal guard bands.
2. **Massive MIMO & 3D Beamforming:**
   - Scales base station antenna arrays from 4G's 2T2R/4T4R/8T8R up to **32T32R** and **64T64R** (and 128+ elements in mmWave).
   - Uses **3D Beamforming** to focus narrow, steerable radio beams dynamically toward individual users horizontally and vertically, improving cell-edge SNR, overcoming high-frequency path loss (C-band/mmWave), and multiplying spatial multiplexing capacity (**MU-MIMO**).
3. **New Channel Coding (LDPC & Polar Codes):**
   - **LDPC (*Low-Density Parity-Check*) Codes:** Adopted for **5G NR Data Channels** (replacing 4G Turbo codes) due to superior high-throughput decoding parallelism and lower hardware complexity at multi-Gbps rates.
   - **Polar Codes:** Adopted for **5G NR Control Channels** (replacing 4G TBCC) due to optimal error-correction performance on short control packets and theoretical channel capacity attainment.
4. **Uplink and Downlink Decoupling (SUL — Supplementary Uplink):**
   - Because C-Band (3.5 GHz) has higher propagation loss than 1.8 GHz LTE—and user terminals have much lower transmit power than base stations—C-Band uplink coverage shrinks earlier than downlink coverage.
   - **UL/DL Decoupling** pairs high-capacity C-Band (3.5 GHz) for **downlink** with a lower-frequency band (e.g., 1.8 GHz / 700 MHz) for **uplink**, enabling 5G C-Band sites to match existing 4G site grids without dense new tower construction.
5. **Full-Duplex / Flexible Dynamic TDD & Mini-Slot Scheduling:**
   - Supports dynamic uplink/downlink slot ratios (crucial for uplink-heavy 5GtoB video backhaul) and **Mini-Slot** scheduling (2, 4, or 7 symbols instead of waiting for a full 14-symbol slot) to enable instant **uRLLC** preemption and <1 ms air latency.
6. **Higher-Order Modulation (256QAM / 1024QAM) & Carrier Aggregation (CA):**
   - Increases spectral bits per symbol (8 bits/symbol for 256QAM) and aggregates up to 16 component carriers for extreme peak rates.

---

### Modul: 2.7 5G Network Security

5G security evolves from perimeter-focused telecom defense to an end-to-end **Zero-Trust, Defense-in-Depth** architecture aligned with 3GPP **TS 33.501**:

1. **Enhanced User Identity Privacy (SUPI / SUCI):**
   - In 2G/3G/4G, the subscriber's permanent IMSI was transmitted in plaintext during initial attach, making it vulnerable to IMSI catchers (rogue base stations).
   - In 5G, the permanent **SUPI** (*Subscription Permanent Identifier*) is **never sent in plaintext over the air**. The UE encrypts it using the home operator's public key into a randomized **SUCI** (*Subscription Concealed Identifier*).
2. **Unified Mutual Authentication & Home Network Control:**
   - Supports unified authentication frameworks (**5G-AKA** and **EAP-AKA'**) across both 3GPP and non-3GPP access (e.g., Wi-Fi).
   - Ensures the **Home Network** (AUSF/UDM) retains final verification authority even when a user is roaming abroad.
3. **User-Plane Integrity Protection:**
   - Adds mandatory support for **user-plane integrity protection** (not just encryption) over the air interface to prevent packet tampering in critical industrial uRLLC control commands.
4. **SBA & Inter-Operator Security:**
   - Internal SBA communication between NFs uses **TLS 1.3** and **OAuth 2.0** token-based authorization via the NRF.
   - Inter-PLMN roaming traffic is protected end-to-end by **SEPP (*Security Edge Protection Proxy*)**, eliminating legacy SS7/Diameter roaming vulnerabilities.
5. **Network Slice & MEC Isolation:**
   - Enforces strict slice-specific secondary authentication (**NSSAA**), hardware/hypervisor isolation, and encrypted data planes so a compromise in one vertical slice cannot propagate horizontally to other slices or the core network.

---

### Modul: Terminology Summary (Chapter 02)

| Term | Full Name | Technical Definition |
|---|---|---|
| **NSA / SA** | Non-Standalone / Standalone | 5G deployment modes: NSA anchors on 4G EPC/eNodeB; SA runs independently on 5G Core (5GC) and gNodeB. |
| **SBA** | Service-Based Architecture | Cloud-native 5GC design where network functions communicate via standardized HTTP/2 REST APIs. |
| **CUPS** | Control and User Plane Separation | Decoupling centralized control functions (AMF/SMF) from distributed forwarding functions (UPF). |
| **MEC** | Multi-Access Edge Computing | Deploying compute and Edge UPF close to users/enterprises for ultra-low latency and local data security. |
| **AAU / DU / CU** | Active Antenna / Distributed / Centralized Unit | Functional split architecture of the 5G gNodeB radio access network. |
| **FlexE** | Flexible Ethernet | Transport technology enabling TDM-based physical hard slicing (Hard Pipe) over Ethernet. |
| **SRv6** | Segment Routing over IPv6 | Source-routing transport protocol using IPv6 extension headers for simplified, programmable traffic steering. |
| **LDPC / Polar** | Low-Density Parity-Check / Polar Codes | 5G NR channel coding schemes for high-speed data channels (LDPC) and short control channels (Polar). |
| **SUL** | Supplementary Uplink | UL/DL decoupling technique pairing C-band downlink with sub-3GHz uplink to expand coverage. |
| **SUPI / SUCI** | Subscription Permanent / Concealed Identifier | 5G subscriber privacy mechanism encrypting permanent user identity over the radio air interface. |
| **SEPP** | Security Edge Protection Proxy | Security boundary proxy protecting inter-PLMN roaming control-plane signaling in 5G. |

---

### Modul: Chapter 02 Review Exercises

1. **Q:** Which 5G networking architecture is required to unlock full End-to-End Network Slicing and native uRLLC capabilities?
   - **A:** **SA (Standalone — Option 2)** with a native **5G Core (5GC)** and 5G gNodeB. NSA (Option 3x) relies on the 4G EPC and mainly delivers eMBB speed boosts.
2. **Q:** Match the 5GC Network Functions **AMF, SMF, UPF, and NRF** to their primary roles.
   - **A:** **AMF** manages access and mobility; **SMF** manages PDU sessions and controls the user plane; **UPF** handles packet forwarding, QoS, and MEC local breakout; **NRF** provides dynamic service registration and discovery across SBA.
3. **Q:** Which channel coding schemes replace 4G Turbo and TBCC codes in 5G NR?
   - **A:** **LDPC** codes are used for **5G NR data channels**, and **Polar** codes are used for **5G NR control channels**.
4. **Q:** How does Uplink/Downlink Decoupling (SUL) improve C-Band 5G deployment economics?
   - **A:** By pairing high-capacity C-Band (3.5 GHz) for downlink with a lower-frequency band (e.g., 1.8 GHz) for uplink, expanding uplink cell coverage so 5G sites can be co-sited directly on existing 4G towers.
5. **Q:** How does 5G prevent IMSI-catcher identity interception over the radio interface?
   - **A:** The permanent subscriber ID (**SUPI**) is encrypted on the UE into a concealed identifier (**SUCI**) before transmission over the air interface.

---

# Chapter 03: 5G+ New Technologies Converged and Innovative Applications

- **Deskripsi:** Konvergensi Teknologi ICT untuk Ekonomi Digital, Integrasi 5G dengan Cloud Computing, Big Data, Artificial Intelligence (AI), dan Internet of Things (IoT), serta Studi Kasus Konvergensi Lintas Industri
- **Program:** Huawei Talent / HCIA-5G V2.0 Official Course
- **Kursus:** 5G Network and Applications

---

## Isi Materi & Narasi Pembelajaran

### Modul: 3.1 ICT Technology Convergence Drives the Digital Economy

5G alone provides high-speed, low-latency, ubiquitous connectivity—but connectivity by itself does not create complete business value. True industry digital transformation emerges from the **Fission Effect (Convergence)** of five foundational ICT technologies (**5G + Cloud + AI + Big Data + IoT**):

```text
   +------------------------------------------------------------------------+
   |                  INTELLIGENT VERTICAL INDUSTRY APPLICATIONS            |
   |  (Smart Factory, Smart Grid, IoV, Smart Healthcare, Smart Port, etc.)  |
   +-----------------------------------+------------------------------------+
                                       ^
                                       |  Actionable Intelligence & Control
   +-------------------+       +-------+-------+       +--------------------+
   | Artificial Intel. | <---> |   Big Data    | <---> |  Cloud Computing   |
   | (Decision Brain)  |       | (Value Mine)  |       | (Compute Engine)   |
   +---------+---------+       +-------+-------+       +---------+----------+
             ^                         ^                         ^
             +-------------------------+-------------------------+
                                       |
             +-------------------------v-------------------------+
             |          5G Network + MEC (High-Speed Nerves)     |
             |      eMBB (Bandwidth) | uRLLC (Speed) | mMTC      |
             +-------------------------^-------------------------+
                                       |
             +-------------------------v-------------------------+
             |        IoT / Sensors / Terminals (Senses)         |
             |   Cameras, PLCs, Drones, Vehicles, Meters, XR     |
             +---------------------------------------------------+
```

#### Functional Metaphor of the Intelligent Digital World
- **IoT / Terminals = Sensory Organs:** Continuously perceive the physical world (video, temperature, vibration, location, telemetry).
- **5G + Edge (MEC) = Nervous System:** Transmits massive sensory data upstream with ultra-low latency and delivers real-time control commands downstream without bottlenecks.
- **Cloud Computing = Muscle & Computing Engine:** Provides elastic, pooled compute and storage resources across central cloud and edge nodes.
- **Big Data = Memory & Fuel:** Stores, cleans, aggregates, and correlates massive multi-source structured and unstructured datasets.
- **Artificial Intelligence (AI) = Brain:** Learns patterns from Big Data to execute real-time visual inspection, predictive maintenance, autonomous path planning, and intelligent decision-making.

---

### Modul: 3.2 Characteristics & Synergy of 5G with Emerging Technologies

#### 1. 5G + Cloud Computing (Cloud-Network Synergy & Cloud X)
- **Characteristics of Cloud Computing:** On-demand self-service, resource pooling, rapid elasticity, ubiquitous access, and measured service across IaaS, PaaS, and SaaS models.
- **How 5G Empowers Cloud ("Cloud X"):**
  - Traditional cloud applications were constrained by access-network bandwidth and unpredictable latency, forcing heavy rendering and logic onto expensive local terminals.
  - With 5G's Gbps throughput and millisecond latency (especially coupled with **MEC**), computing workloads shift seamlessly to the cloud, birthing **Cloud X** services:
    - **Cloud VR / Cloud AR:** Heavy 3D GPU rendering runs on cloud/MEC servers; lightweight untethered headsets receive high-frame-rate interactive video streams over 5G, eliminating cabling and cutting terminal costs.
    - **Cloud Gaming & Cloud PC:** Thin clients and smartphones execute AAA games or CAD workstations hosted in cloud GPUs with near-zero perceptible lag.
    - **Cloud Robotics & Cloud Drones:** Offloads SLAM navigation and AI inference from onboard drone/robot batteries to edge clouds, extending flight/operating time and reducing unit cost.
- **How Cloud Empowers 5G:**
  - The 5G Core (**5GC**) and **CU/DU** are natively built on cloud infrastructure (NFV/containers), enabling automated network slice creation, elastic scaling during traffic spikes, and unified cloud-network management.

#### 2. 5G + Artificial Intelligence (AI)
- **Characteristics of AI:** Computer Vision (CV), Natural Language Processing (NLP), Machine Learning / Deep Learning, and autonomous decision-making driven by three pillars: **Data, Algorithms, and Computing Power**.
- **Bidirectional Empowerment (5G for AI & AI for 5G):**
  - **5G for AI (Ubiquitous Real-Time AI):**
    - Enables real-time streaming of high-definition multi-channel video and sensor telemetry from factories, drones, and vehicles directly to centralized/edge AI inference clusters.
    - Breaks the limitation of weak onboard terminal compute, allowing real-time AI quality inspection, facial/behavior recognition, and V2X perception fusion.
  - **AI for 5G (Autonomous Driving Network — ADN):**
    - 5G networks are vastly more complex than 4G (Massive MIMO beams, thousands of parameters, multi-band interference, dynamic slices).
    - AI optimizes radio resource scheduling, automates fault prediction and root-cause analysis, dynamically manages energy-saving shutdown of idle base station carriers at night (reducing power consumption by 15%–30%), and optimizes end-to-end network slice SLAs automatically.

#### 3. 5G + Big Data
- **Characteristics of Big Data (The 4Vs / 5Vs):** **Volume** (massive scale in TB/PB/EB), **Velocity** (real-time streaming ingestion), **Variety** (video, logs, IoT telemetry, transactions), **Veracity** (data quality/trust), and **Value** (low value density requiring analytics to extract insights).
- **Synergy with 5G:**
  - 5G eliminates the "last-mile data collection bottleneck," expanding Big Data sources from human-generated web/app clicks to real-time industrial machinery, vehicles, environmental sensors, and HD video feeds.
  - Edge preprocessing (MEC) filters redundant raw data locally and transmits structured high-value metadata to central Big Data lakes, improving analytics timeliness from batch processing (hours/days) to stream processing (milliseconds/seconds).
  - Conversely, telecom Big Data analytics helps operators perform precision 5G network planning, hotspot prediction, and customer experience management.

#### 4. 5G + Internet of Things (IoT)
- **Characteristics of IoT:** Four-layer architecture consisting of **Perception Layer** (sensors/RFID/actuators), **Network Layer** (connectivity), **Platform Layer** (device management & data enablement), and **Application Layer** (vertical business apps).
- **Complementarity of 5G with IoT Connectivity Tiers:**
  - 5G does not replace all prior IoT protocols overnight; instead, 3GPP creates a full-spectrum cellular IoT hierarchy:
    - **Low-Rate / Low-Power (mMTC):** **NB-IoT** and **eMTC** (officially absorbed into ITU IMT-2020 5G mMTC standards) serve smart water/gas meters, smart parking, and environmental trackers needing 10-year battery life and deep coverage.
    - **Medium-Rate Industrial IoT:** **5G RedCap (Rel-17)** bridges the gap between NB-IoT and full eMBB/uRLLC for industrial sensors, wearables, and mid-tier surveillance cameras.
    - **High-Rate / Ultra-Low-Latency IoT:** **5G NR (eMBB + uRLLC)** powers industrial robots, AGVs, autonomous vehicles (C-V2X), HD machine vision, and connected drones that legacy IoT technologies (Zigbee, LoRa, Wi-Fi, 4G) cannot support.

---

### Modul: 3.3 Use Cases of 5G+ Converged Technologies in Vertical Industries

| Converged Stack | Typical Industry Use Case | How Each Technology Contributes |
|---|---|---|
| **5G + AI + Cloud Vision** | **Automated Optical Quality Inspection (AOI)** in Electronics/Auto Manufacturing | Industrial 4K/8K cameras capture product defects → **5G** uploads raw frames in real time to **MEC Cloud** → **AI CV models** classify sub-millimeter defects in <50 ms → rejects defective parts automatically, boosting accuracy >99% while cutting manual labor. |
| **5G + Cloud + XR** | **Remote AR Expert Maintenance & VR Safety Training** | On-site technician wears lightweight AR glasses → **5G** streams HD POV video to remote expert and receives 3D CAD overlays rendered on **Cloud/MEC** → halves equipment downtime (MTTR) and eliminates specialist travel. |
| **5G + IoT + Big Data + AI** | **Predictive Maintenance in Smart Grids & Factories** | Thousands of **IoT** vibration/thermal/acoustic sensors transmit telemetry via **5G mMTC/MEC** → **Big Data** platform aggregates historical equipment profiles → **AI** predicts bearing/transformer failure days before breakdown. |
| **5G + Cloud + AI + V2X** | **Intelligent Connected Vehicles & Unmanned Mining/Ports** | Vehicles & roadside units share radar/LiDAR perception via **5G uRLLC/C-V2X** → **MEC** fuses global blind-spot maps with **AI** → coordinates autonomous fleet dispatch safely in hazardous mines or container terminals. |

---

### Modul: Terminology Summary (Chapter 03)

| Term | Full Name | Technical Definition |
|---|---|---|
| **Cloud X** | Cloud-Enabled X Services | Paradigm offloading heavy terminal computing (VR, AR, Gaming, PC, Robotics) to cloud/edge servers via 5G. |
| **ADN** | Autonomous Driving Network | AI-driven automated telecom network O&M architecture enabling self-configuring, self-healing, and self-optimizing 5G networks. |
| **NB-IoT** | Narrowband Internet of Things | 3GPP LPWA cellular IoT technology standardized as part of 5G mMTC for massive low-power, wide-coverage sensors. |
| **RedCap** | Reduced Capability (NR-Light) | 3GPP Rel-17 5G NR tier tailored for mid-speed industrial sensors, cameras, and wearables with lower terminal cost and power. |
| **4Vs / 5Vs** | Volume, Velocity, Variety, Veracity, Value | Core defining characteristics of Big Data systems. |
| **AOI** | Automated Optical Inspection | Machine-vision quality inspection combining HD cameras, 5G uplink, and edge AI models. |

---

### Modul: Chapter 03 Review Exercises

1. **Q:** In the convergence framework of **5G + Cloud + AI + Big Data + IoT**, what functional role does each technology play?
   - **A:** **IoT** acts as the sensory organs; **5G + MEC** serves as the high-speed, low-latency nervous system; **Cloud** provides elastic compute/storage; **Big Data** supplies structured/unstructured fuel; and **AI** serves as the intelligent decision-making brain.
2. **Q:** What is the concept of **Cloud X**, and what enables it in the 5G era?
   - **A:** **Cloud X** (Cloud VR/AR, Cloud Gaming, Cloud PC, Cloud Robotics) offloads heavy GPU rendering and AI processing from local terminals to Cloud/MEC servers, enabled by 5G's Gbps throughput and millisecond latency.
3. **Q:** Give one example of *5G for AI* and one example of *AI for 5G*.
   - **A:** *5G for AI:* Real-time 4K video upload from factory cameras to edge AI servers for Automated Optical Inspection (AOI). *AI for 5G:* Autonomous Driving Network (ADN) using AI for Massive MIMO beam optimization, fault prediction, and automated off-peak base station power saving.
4. **Q:** Which cellular IoT technologies complement full 5G NR to serve massive low-power sensors and mid-rate industrial devices?
   - **A:** **NB-IoT / eMTC** (part of IMT-2020 mMTC) for low-power/low-rate sensors, and **5G RedCap (Rel-17)** for mid-rate industrial sensors, wearables, and surveillance cameras.

---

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

---

# Chapter 05: 5G Industry Application Solution

- **Deskripsi:** Tren Aplikasi Industri 5G dan Solusi End-to-End 5G pada 7 Sektor Vertikal Utama: Internet of Vehicles (IoV), Smart Grid, Smart Healthcare, Smart Education, Smart Port, Smart Campus, dan Smart Manufacturing
- **Program:** Huawei Talent / HCIA-5G V2.0 Official Course
- **Kursus:** 5G Network and Applications

---

## Isi Materi & Narasi Pembelajaran

### Modul: 5.1 5G Industrial Applications & Development Trends

5G has evolved from pilot demonstrations into large-scale commercial replication across core vertical industries. Rather than selling generic SIM connectivity, operators and ICT vendors deliver complete **E2E 5GtoB Industry Solutions** combining:
- **Industry-Adapted Terminals:** Industrial 5G CPEs, explosion-proof modules, vehicle OBUs, medical gateways.
- **Customized 5G Private/Sliced Networks:** Dedicated indoor/outdoor radio coverage, uplink-enhanced TDD slots, FlexE hard pipes, and on-site **MEC/Edge UPF**.
- **Industry Application Platforms:** Integration with SCADA (Power), MES/PLC (Manufacturing), TOS (Ports), HIS/PACS (Healthcare), and V2X Cloud (Transportation).

---

### Modul: 5.2 5G + Internet of Vehicles (IoV) Solution

#### 1. Industry Pain Points
- Standalone autonomous driving relies solely on onboard sensors (LiDAR, cameras, radar), which suffer from **line-of-sight blind spots**, severe weather degradation, high per-vehicle sensor costs, and inability to coordinate across intersections.
- Legacy DSRC (Wi-Fi-based 802.11p) offers limited range, weak non-line-of-sight reliability, and no evolution path toward 5G cellular infrastructure.

#### 2. 5G C-V2X Technical Architecture
**C-V2X (*Cellular Vehicle-to-Everything*)** integrates four communication modes across two interfaces:
- **PC5 Interface (Direct Sidelink — short-range, <10 ms latency, works even without base station coverage):**
  - **V2V (*Vehicle-to-Vehicle*):** Collision warning, emergency braking alerts, cooperative lane change, and high-speed **Vehicle Platooning**.
  - **V2I (*Vehicle-to-Infrastructure*):** Communication with Roadside Units (**RSU**), smart traffic lights (GLOSA — Green Light Optimal Speed Advisory), and road hazard alerts.
  - **V2P (*Vehicle-to-Pedestrian*):** Alerts between vehicles and vulnerable road users (pedestrians/cyclists).
- **Uu Interface (Cellular Network via 5G gNodeB + MEC):**
  - **V2N (*Vehicle-to-Network*):** HD 3D map real-time updates, cloud route optimization, tele-operated remote driving takeover, and in-vehicle infotainment.

#### 3. Typical 5G IoV Application Scenarios
1. **Assisted Driving & Cooperative Perception:** Roadside cameras/radars upload intersection blind-spot data to **MEC**; MEC broadcasts unified perception warnings via 5G/RSU in <20 ms.
2. **Vehicle Platooning (Trucks/Logistics):** Multiple freight trucks travel closely spaced (10–15 m) with synchronized electronic braking over 5G uRLLC/PC5, saving 10%–15% fuel and reducing driver fatigue.
3. **Remote Driving / Teleoperation:** Safety drivers in a control center take remote command of autonomous shuttles, mining trucks, or unmanned delivery vehicles during abnormal edge cases (requires ≥20–30 Mbps UL video + <20 ms control latency).
4. **Autonomous Valet Parking (AVP) & Closed-Zone Unmanned Driving:** Deployed first in controlled zones such as ports, mines, airports, and industrial parks.

---

### Modul: 5.3 5G + Smart Grid (Electric Power) Solution

#### 1. Industry Pain Points
- Power distribution networks span vast urban/rural areas across thousands of substations and distribution transformers.
- Deploying dedicated optical fiber to every secondary distribution switch for real-time grid protection is prohibitively expensive and slow (often blocked by civil-works permits).
- Power grids enforce strict **regulatory security isolation** (Production Control Zone I/II vs. Management Information Zone III/IV).

#### 2. 5G Smart Grid Solution Architecture
- Utilizes **End-to-End 5G Network Slicing (Hard Isolation via FlexE + Dedicated UPF/MEC)**, high-precision timing (**IEEE 1588v2 / 5G uRLLC time sync**), and hardened industrial 5G power CPEs.
- Segregates grid services into distinct slices according to security zone and SLA criticality:
  - **Control Slice (uRLLC Hard Slice):** Dedicated strictly to Production Control Zone I/II with end-to-end encryption, dedicated FlexE pipe, and <15 ms latency.
  - **Collection / Inspection Slice (mMTC + eMBB):** Serves Zone III/IV smart meters, patrol robots, and UAV line inspection.

#### 3. Typical 5G Smart Grid Scenarios
1. **Distribution Network Differential Protection (*Paling Kritis*):**
   - Continuously compares electrical current phase/magnitude at both ends of a power feeder line. If a short-circuit fault occurs, relays trip and isolate **only the faulted segment within milliseconds**, preventing wide-area blackouts.
   - *5G SLA:* End-to-end latency **≤12–15 ms**, reliability **≥99.999%**, clock synchronization error **≤10 µs**, hard slice isolation.
2. **Precision Load Control:** Dynamically sheds non-critical commercial/industrial loads within milliseconds during grid frequency drops to stabilize the bulk power system.
3. **Distribution Automation ("Three Remotes" — Telemetry, Telesignaling, Telecontrol):** Replaces fiber/4G links to distribution switches (DTU/FTU) with sliced 5G for rapid fault location and remote switching.
4. **Unmanned Substation Patrol & Drone Transmission-Line Inspection:** 5G inspection robots and BVLOS drones stream 4K visible + infrared thermal imagery to AI servers to spot hot-spot insulators and foreign objects automatically.
5. **Massive Smart Metering (AMI):** Collects real-time power consumption data from millions of smart meters via 5G mMTC/NB-IoT.

---

### Modul: 5.4 5G + Smart Healthcare Solution

#### 1. Industry Pain Points
- Severe imbalance of top medical specialists between Tier-1 urban hospitals and rural/county clinics.
- Traditional wired hospital carts and Wi-Fi networks suffer from mobility dead zones, slow transfer of gigabyte-scale DICOM imaging (CT/MRI), and insufficient latency guarantees for remote procedural guidance.

#### 2. Typical 5G Smart Healthcare Scenarios
1. **5G Emergency Ambulance (Pre-Hospital Resuscitation):**
   - Connects ambulance ECG monitors, ultrasound, vital signs, and 4K panoramic video over 5G to the receiving hospital's ER specialists in real time.
   - *"Boarding the ambulance equals entering the hospital"* — ER doctors prepare the operating theater and direct paramedics before arrival, drastically cutting golden-hour mortality for stroke and trauma patients.
2. **Remote Ultrasound & Remote Robotic Telesurgery:**
   - Specialist manipulates a haptic robotic master console at a central hospital while a 5G uRLLC link (<10–20 ms latency, 99.999% reliability) drives a remote ultrasound probe or surgical robot arm with synchronized 4K 3D endoscopic video.
3. **Remote Multidisciplinary Consultation (MDT) & Tele-Imaging:**
   - High-speed 5G transmission enables seamless sharing of massive 3D CT/MRI/pathology slides and 4K/VR tele-teaching across regional medical alliances.
4. **Smart Hospital Ward (Mobile Nursing, IoT Asset Tracking & Disinfection Robots):**
   - Indoor 5G private network (with local MEC keeping patient medical records strictly inside the hospital intranet) powers mobile nursing PDA rounds, continuous wearable vital-sign monitoring, smart infusion pumps, and autonomous medicine-delivery/disinfection robots.

---

### Modul: 5.5 5G + Smart Manufacturing (Smart Factory) Solution

#### 1. Industry Pain Points
- Traditional factories rely on rigid copper/fiber industrial fieldbuses (PROFINET, Modbus, EtherCAT); reconfiguring a production line for flexible/customized manufacturing is costly and time-consuming.
- Wi-Fi fails in metallic, RF-noisy factory floors due to interference and packet loss during AGV handover between access points.

#### 2. 5G Smart Factory Solution Architecture
- **Dedicated Indoor 5G Coverage (LampSite / pRRU)** paired with **On-Premises MEC + Edge UPF** ("data stays inside the factory") and **5G + TSN (*Time-Sensitive Networking*)** integration for deterministic industrial Ethernet traffic.

#### 3. Typical 5G Smart Manufacturing Scenarios
1. **5G + AI Machine Vision Quality Inspection:** 4K/8K cameras stream high-speed assembly images over 5G uplink to local MEC AI servers for micron-level PCB, automotive, or textile defect detection.
2. **5G + AGV / AMR Smart Logistics & Warehousing:** Eliminates Wi-Fi roaming interruptions, enabling fleet-wide cloud scheduling of hundreds of autonomous transport robots linking warehouses to assembly lines.
3. **5G + AR Remote Assembly Guidance & Equipment Maintenance:** Technicians wear AR glasses to receive live step-by-step SOP overlays and remote specialist troubleshooting.
4. **Wireless PLC & Cloudified Motion Control:** Replaces wired control cables between distributed PLCs, robotic arms, and industrial controllers using 5G uRLLC + TSN (<10 ms deterministic latency, 99.999% reliability), enabling truly reconfigurable modular production lines.
5. **Digital Twin & Predictive Maintenance:** Massive sensor telemetry feeds real-time 3D factory digital twins to optimize yield and prevent unplanned machine downtime.

---

### Modul: 5.6 5G + Smart Port Solution

#### 1. Industry Pain Points
- Port crane operators traditionally sit in cramped cabins 30–50 meters above the ground for 8-hour shifts looking straight down, causing occupational health issues and safety risks.
- Laying optical fiber cables to mobile **RTG (*Rubber-Tyred Gantry*)** cranes is impossible (diesel/cable-reel wear is huge), and Wi-Fi degrades rapidly across expansive steel container stacks due to multipath interference and rain/salt-fog corrosion.

#### 2. Typical 5G Smart Port Scenarios
1. **Remote Control of Quay Cranes (QC) & RTG Cranes:**
   - Each crane mounts 6–12 HD cameras streaming ~30–50 Mbps over 5G uplink plus a <15 ms uRLLC PLC control link to a central air-conditioned office.
   - Enables **1 operator to manage 3–6 cranes simultaneously**, boosting container-handling efficiency by >20% and drastically improving worker safety.
2. **5G Autonomous Horizontal Transport (IGV / Unmanned Container Trucks):**
   - Coordinates autonomous terminal trucks via 5G V2X + MEC + high-precision GNSS/5G positioning between berths and container yards, eliminating the high civil cost of embedding magnetic nails in the concrete (required by traditional AGVs).
3. **AI Intelligent Tallying & Container Code Recognition:**
   - 5G HD cameras automatically capture container numbers, seal integrity, and damage photos during lifting and push structured records directly into the **TOS (*Terminal Operating System*)**.

---

### Modul: 5.7 5G + Smart Education & Smart Campus Solutions

#### A. 5G + Smart Education
- **Holographic & 4K/8K Interactive Remote Classrooms:** Connects master teachers in flagship campuses with multiple remote/rural schools simultaneously with zero-lag two-way UHD audio/video, promoting educational equity.
- **5G + Cloud VR/AR Immersive Labs:** Allows students to perform high-risk, expensive, or physically impossible experiments (chemical reactions, surgical anatomy, high-voltage electrical repair, historical/space exploration) using lightweight Cloud VR headsets without costly local PC rigs.
- **Smart Campus Examinations & AI Classroom Analytics:** High-density 5G connectivity supports large-scale online proctoring, automated attendance, and real-time teaching quality feedback.

#### B. 5G + Smart Campus (Industrial Parks, Office Complexes, Universities)
- **Unified Campus Connectivity:** Replaces fragmented Wi-Fi, wired CCTV, access control, and intercom silos with a converged **5G Private/Hybrid Network + Local MEC** serving both public visitors (routed to internet) and internal staff/devices (routed locally to campus intranet via UL CL).
- **AI Smart Security & Perimeter Defense:** Wireless 4K AI cameras, autonomous patrol robots, and security drones detect intrusions, fires, or unauthorized access in real time.
- **Smart Energy, Parking & Asset Management:** 5G mMTC sensors automate HVAC/lighting control, environmental monitoring, smart parking guidance, and unmanned logistics shuttles across the campus.

---

### Summary Matrix: 7 Vertical Industry Solutions & 5G Technical Mapping

| Vertical Industry | Flagship Scenarios | Dominant 5G Pillars | Critical Network Enablers |
|---|---|---|---|
| **1. IoV (Transportation)** | C-V2X assisted driving, platooning, remote driving, AVP | uRLLC + eMBB | PC5 Sidelink + Uu, MEC roadside fusion, <20 ms latency |
| **2. Smart Grid (Power)** | Differential protection, precision load control, UAV patrol, AMI | uRLLC + mMTC | **FlexE Hard Slicing**, ≤15 ms latency, ≤10 µs sync, strict security isolation |
| **3. Smart Healthcare** | 5G ambulance, remote ultrasound/surgery, MDT, smart ward | eMBB + uRLLC | Indoor 5G + Local MEC (patient privacy), 4K/8K UL + <20 ms haptic control |
| **4. Smart Manufacturing** | AI machine vision, AGV/AMR, AR maintenance, wireless PLC | eMBB (UL) + uRLLC | Indoor LampSite, On-Site MEC/UPF, **5G + TSN**, zero-drop handover |
| **5. Smart Port** | Remote QC/RTG crane control, unmanned container trucks, AI tallying | eMBB (UL) + uRLLC | High UL throughput (30–50 Mbps/crane), <15 ms PLC control, rugged outdoor coverage |
| **6. Smart Education** | 4K/8K interactive remote teaching, Cloud VR/AR virtual labs | eMBB (DL/UL) + MEC | High bandwidth + <20 ms MTP latency for Cloud VR rendering |
| **7. Smart Campus** | AI security, patrol drones/robots, smart energy & unified intranet | eMBB + mMTC | Hybrid Private 5G + UL CL Local Breakout (dual public/intranet access) |

---

### Modul: Terminology Summary (Chapter 05)

| Term | Full Name | Technical Definition |
|---|---|---|
| **C-V2X** | Cellular Vehicle-to-Everything | 3GPP cellular vehicular communication standard covering V2V, V2I, V2P (via PC5) and V2N (via Uu). |
| **OBU / RSU** | On-Board Unit / Roadside Unit | In-vehicle and roadside C-V2X communication terminals enabling cooperative intelligent transport. |
| **Differential Protection** | Feeder Differential Protection | Ultra-fast power grid fault isolation mechanism comparing current vectors at both line ends via 5G uRLLC hard slices. |
| **TSN** | Time-Sensitive Networking | IEEE 802.1 deterministic Ethernet standard integrated with 5G Rel-16/17 for industrial PLC motion control. |
| **RTG / QC** | Rubber-Tyred Gantry / Quay Crane | Heavy port container cranes retrofitted with 5G HD video backhaul and remote PLC control. |
| **TOS** | Terminal Operating System | Core port logistics software managing container inventory, crane dispatch, and vessel loading. |
| **MDT** | Multi-Disciplinary Team Consultation | Cross-hospital remote specialist medical collaboration enabled by 5G UHD video and rapid medical imaging transfer. |

---

### Modul: Chapter 05 Review Exercises

1. **Q:** What are the two communication interfaces in **5G C-V2X**, and what roles do they play?
   - **A:** **PC5 (Direct Sidelink)** handles direct short-range, ultra-low-latency **V2V, V2I, and V2P** safety communications even without base station coverage; **Uu** connects vehicles to the cellular network and MEC for **V2N** HD maps, cloud coordination, and remote driving.
2. **Q:** Why is **Distribution Network Differential Protection** considered the most demanding 5G Smart Grid use case?
   - **A:** It requires deterministic end-to-end latency (**≤12–15 ms**), **≥99.999% reliability**, **≤10 µs time synchronization**, and **hard network slice isolation (FlexE + Dedicated UPF)** to isolate feeder faults in milliseconds without deploying costly optical fiber everywhere.
3. **Q:** How does 5G transform **Port Crane (QC/RTG)** operations compared to traditional manual operation or Wi-Fi?
   - **A:** 5G overcomes metallic multipath interference and mobility constraints, enabling high-uplink multi-camera feeds plus <15 ms remote PLC control so **1 operator can safely control 3–6 cranes** from a central office.
4. **Q:** Which 5G + IEEE technology combination enables deterministic wireless PLC and industrial motion control in **Smart Manufacturing**?
   - **A:** **5G uRLLC integrated with TSN (*Time-Sensitive Networking*)** paired with on-premises **MEC/Edge UPF** and indoor LampSite coverage.

---
