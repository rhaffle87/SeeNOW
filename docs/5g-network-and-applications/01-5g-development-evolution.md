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
