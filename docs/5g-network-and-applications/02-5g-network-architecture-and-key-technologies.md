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
