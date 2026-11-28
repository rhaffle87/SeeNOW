# Cloud Advanced: Architecture and Technologies - Master Study Guide

**Kompilasi Buku Panduan Lengkap Kursus Resmi Huawei: Cloud Advanced: Architecture and Technologies**  
- **Program:** Seeds for the Future / Huawei Talent Official Course  
- **Target Pembaca:** Mahasiswa, Praktisi Cloud, & Calon Peserta Sertifikasi Huawei Cloud  
- **Status Kursus:** 2 Modul Pembelajaran Lengkap & Transkrip Verbatim (Bagian Ujian/Final Exam Dikecualikan untuk Dikerjakan Mandiri)  
- **Sumber Kurikulum:** `https://e.huawei.com/en/talent/outPage/#/sxz-course/home?courseId=Se1I614YHgqqGiacs4WLZCkvGGM&pageType=learn&operate=1`

---

## Daftar Isi Master Handbook
1. [Chapter 01: Introduction to Cloud Data Center](#chapter-01-introduction-to-cloud-data-center)
   - [Overview and Trends of Data Center](#overview-and-trends-of-data-center)
   - [Architecture and Scenario of Cloud Data Center](#architecture-and-scenario-of-cloud-data-center)
   - [Key Technologies of Cloud Data Center](#key-technologies-of-cloud-data-center)
   - [Data Center Terminology](#data-center-terminology)
2. [Chapter 02: Introduction to Compute Virtualization](#chapter-02-introduction-to-compute-virtualization)
   - [Compute Virtualization Concepts and Hypervisors](#compute-virtualization-concepts-and-hypervisors)
   - [CPU, Memory, and I/O Virtualization Mechanisms](#cpu-memory-and-io-virtualization-mechanisms)
   - [Advanced Virtualization Features and Resource Scheduling](#advanced-virtualization-features-and-resource-scheduling)
   - [Compute & Virtualization Terminology](#compute--virtualization-terminology)
3. [Final Exam Readiness Checklist](#final-exam-readiness-checklist)

---

# Chapter 01: Introduction to Cloud Data Center

## Overview and Trends of Data Center

Data centers are the critical physical foundation of the digital world. In this section, we explore how data centers have evolved from traditional facilities to modern cloud data centers, and the core trends shaping their future.

A data center is a dedicated physical facility that houses enterprise computing servers, data storage systems, and telecommunications network equipment. It provides the centralized compute and storage power that underpins cloud computing, enterprise applications, and Internet services.

### 1. Traditional Data Centers vs. Cloud Data Centers
In early IT architectures, organizations deployed **Traditional Data Centers**. Traditional data centers operated under an application-siloed model where dedicated physical servers were procured and configured for specific applications (for instance, one physical machine dedicated to database hosting and another to mail services).

This traditional paradigm suffered from severe structural limitations:
- **Low Resource Utilization:** Average CPU utilization in traditional data centers typically lingered between **10% and 15%**. Peak capacity had to be provisioned for occasional traffic spikes, leaving the majority of computing capacity idle for most of the year while continuously consuming power and floor space.
- **High Total Cost of Ownership (TCO):** Heavy initial capital expenditures (CAPEX) were required for hardware over-provisioning. Ongoing operational expenditures (OPEX) soared due to inefficient cooling systems, physical space rental, and the complexity of maintaining heterogeneous hardware from multiple vendors.
- **Slow Service Deployment Cycles:** Provisioning a new server required procurement, shipping, physical rack mounting, structured cabling, and manual OS installation, often taking weeks or months (*slow lead time*).
- **Complex Operations & Maintenance (O&M):** Tight coupling between software applications and specific physical hardware created vulnerabilities to single points of failure (SPOF) and made disaster recovery complex.

To solve these inefficiencies, the industry transitioned to **Cloud Data Centers (CDC)**. A Cloud Data Center abstracts all underlying physical compute, storage, and networking hardware through software virtualization. Resources are consolidated into unified shared resource pools that can be dynamically provisioned, scaled, and managed on demand via automated software interfaces.

### 2. Key Industry Trends in Modern Data Centers
- **Green Energy Efficiency and PUE Optimization:** Data center operators actively pursue aggressive reductions in *Power Usage Effectiveness* (PUE). The industry-standard metric is defined as:
  $$PUE = \frac{\text{Total Facility Energy}}{\text{IT Equipment Energy}}$$
  An ideal PUE is 1.0, representing zero overhead energy spent on non-computing functions like lighting and cooling. Traditional data centers frequently registered PUE values above 1.8 to 2.0. Modern cloud data centers leverage intelligent airflow design, liquid cooling, and AI-driven thermal optimization to achieve PUE ratings below 1.15.
- **Prefabricated Modular Data Centers:** Rather than constructing bespoke brick-and-mortar buildings over multiple years, modular data centers are engineered, assembled, and tested as standardized modules in factories. This reduces construction schedules from 18–24 months down to 6–9 months.
- **Heterogeneous AI & Big Data Compute:** Modern data center workloads require massive parallel processing for artificial intelligence foundation models and real-time big data pipelines. Cloud data centers deploy heterogeneous architectures combining general-purpose CPUs (x86 and Kunpeng ARM) with specialized accelerators (GPUs and Huawei Ascend NPUs).

---

## Architecture and Scenario of Cloud Data Center

Modern cloud data centers require robust physical facilities and optimized logical architectures to support multi-tenant isolation, elastic scaling, and high-throughput inter-server traffic.

### 1. Physical vs. Logical Architecture

```
+-------------------------------------------------------------+
|                 Cloud Service Portal & Catalog              |
|        (ECS, BMS, EVS, OBS, VPC, ELB, Security Services)    |
+-------------------------------------------------------------+
                               |
+-------------------------------------------------------------+
|                 Cloud Management & Orchestration            |
|       (Huawei ManageOne / FusionSphere OpenStack APIs)      |
+-------------------------------------------------------------+
                               |
+-------------------------------------------------------------+
|                     Virtualization Layer                    |
|   (Compute: KVM/FusionCompute | Storage: SDS | Network: SDN)|
+-------------------------------------------------------------+
                               |
+-------------------------------------------------------------+
|                 Physical Infrastructure Layer               |
|  - Compute: x86 / Kunpeng ARM Server Nodes                  |
|  - Storage: OceanStor Enterprise Storage & Distributed SAN  |
|  - Network: High-Density Spine-Leaf Switch Fabric           |
|  - Facility: Modular Enclosures, Precision Cooling, UPS 2N  |
+-------------------------------------------------------------+
```

- **Physical Facility Domain:** Houses structural racks, dual-bus uninterruptible power supply (UPS 2N redundancy), backup diesel generators, environmentally responsible fire suppression systems (inert gas), and climate control equipment.
- **Logical Management Domain:** Coordinates hardware abstraction, automated lifecycle scheduling, tenant quota enforcement, and real-time telemetry.

### 2. Network Transformation: Spine-Leaf Fabric
Traditional data centers relied on a 3-tier hierarchical network design (*Core, Aggregation, Access*). This architecture was optimized for **North-South traffic** (client-to-server traffic entering and exiting the data center perimeter).

In cloud computing environments, however, distributed architectures, microservices, database cluster replication, and big data shuffle jobs mean that **over 80% of data traffic is East-West** (server-to-server communication within the data center). The legacy 3-tier architecture introduced severe latency bottlenecks and bandwidth choke points due to port blocking in the Spanning Tree Protocol (STP).

#### Spine-Leaf Architecture (2-Tier Clos Network):
- Every **Leaf Switch** (access switch connected to physical server NICs) is directly interconnected with every **Spine Switch** (backbone routing switch).
- Any two servers in the entire data center communicate over a predictable, non-blocking path with a maximum of two network hops.
- Replaces STP with *Equal-Cost Multi-Path (ECMP)* routing, enabling all physical links to forward traffic concurrently with line-rate throughput and ultra-low deterministic latency.

### 3. Typical Enterprise Deployment Scenarios
1. **Enterprise Private Cloud:** Large corporations, financial institutions, and government bodies consolidate legacy regional data centers into private clouds for regulatory compliance and complete data sovereignty.
2. **Hybrid Cloud Workload Bursting:** Integrates on-premises private infrastructure with public cloud elastic capacity (Huawei Cloud) to absorb unpredictable traffic surges without permanent capital expenditure.
3. **Active-Active Cross-DC Disaster Recovery:** Dual data centers situated in geographically distinct zones run simultaneous production traffic. If an outage affects one facility, traffic is routed instantly to the surviving site with zero data loss ($RPO = 0, RTO \approx 0$).

---

## Key Technologies of Cloud Data Center

Cloud data centers achieve extreme agility, reliability, and thermal efficiency through software-defined architectures and advanced hardware engineering.

### 1. Software-Defined Data Center (SDDC)
SDDC abstracts, pools, and automates the three primary pillars of infrastructure:
- **Software-Defined Compute (SDC):** Uses hypervisor layers to pool thousands of physical CPU cores and terabytes of memory, instantiating virtual machines and containers in seconds.
- **Software-Defined Storage (SDS):** Pools local disks across cluster nodes into shared block, file, and object storage tiers. Data integrity is maintained using distributed erasure coding (EC) and multi-copy replication.
- **Software-Defined Networking (SDN):** Decouples the control plane (routing intelligence and policy) from the data plane (packet forwarding). Central controllers dynamically provision virtual routers, private subnets, security groups, and load balancers via software APIs.

### 2. Advanced Cooling and Thermal Management
- **Hot / Cold Aisle Containment:** Physically separates chilled air supply streams from heated exhaust air using sealed enclosures, preventing recirculation and improving cooling efficiency by up to 25%.
- **Liquid Cooling Technologies:**
  - *Cold-Plate Liquid Cooling:* Chilled liquid is circulated through conductive cold plates directly attached to high-heat processors (CPUs, GPUs, NPUs), dissipating up to 90% of heat without noisy, power-hungry fans.
  - *Immersion Cooling:* Server boards are submerged directly into non-conductive dielectric fluid, delivering extreme thermal dissipation and driving PUE down toward 1.05.

### 3. Ultra-Low Latency Networking: RoCE v2
Modern AI training and distributed storage clusters require Remote Direct Memory Access (RDMA) over standard Ethernet networks:
- **RoCE v2 (RDMA over Converged Ethernet):** Enables the network interface controller (NIC) of Server A to read and write directly into the RAM memory space of Server B without invoking the host operating system kernel or CPU TCP copy buffers.
- Eliminates CPU overhead, prevents packet drops using Priority Flow Control (PFC), and slashes end-to-end latency below 1 microsecond ($\le 1\,\mu\text{s}$).

---

## Data Center Terminology

| Istilah | Kepanjangan / Nama Resmi | Definisi Teknis Esensial |
|---|---|---|
| **PUE** | Power Usage Effectiveness | Rasio efisiensi energi data center ($\frac{\text{Total Daya DC}}{\text{Daya IT}}$). Nilai mendekati 1.0 menandakan efisiensi tertinggi. |
| **SDDC** | Software-Defined Data Center | Arsitektur data center di mana komputasi, storage, dan jaringan dikendalikan via software terpusat. |
| **Spine-Leaf** | Spine-Leaf Fabric | Topologi jaringan 2-tier non-blocking untuk melayani dominasi trafik internal East-West. |
| **East-West** | East-West Traffic | Lalu lintas data antar server di dalam data center (>80% dari total trafik cloud). |
| **RoCE v2** | RDMA over Converged Ethernet | Protokol transfer data memori langsung antar host melalui Ethernet tanpa membebani CPU kernel host. |
| **PFC** | Priority Flow Control | Mekanisme kontrol aliran pada Ethernet untuk mencegah packet loss pada jalur trafik sensitif seperti RoCE. |
| **Active-Active** | Active-Active Disaster Recovery | Skenario dua data center yang beroperasi bersamaan melayani beban kerja riil dengan pemulihan instan ($RPO=0$). |

---

# Chapter 02: Introduction to Compute Virtualization

## Compute Virtualization Concepts and Hypervisors

Compute virtualization is the core foundational technology of cloud computing. It abstracts physical computer hardware into multiple isolated logical execution environments known as **Virtual Machines (VM)**.

First developed by IBM in the 1960s for mainframe time-sharing systems (CP-40 and System/360-67), virtualization was reintroduced to commodity x86 architectures in the early 2000s to solve the rampant inefficiency of dedicated physical servers.

### 1. Hypervisor Architecture (Type 1 vs. Type 2)
The software layer responsible for abstracting hardware and arbitrating access among multiple virtual machines is known as the **Hypervisor** or **Virtual Machine Monitor (VMM)**.

```
       Type 1 Hypervisor (Bare-Metal)                Type 2 Hypervisor (Hosted)
+------------------------------------------+  +------------------------------------------+
|  VM 1 (App+OS)  |  VM 2 (App+OS)  | ...  |  |  VM 1 (App+OS)  |  VM 2 (App+OS)  | ...  |
+-----------------+-----------------+------+  +-----------------+-----------------+------+
|         Hypervisor / VMM Layer           |  |         Hypervisor / VMM Layer           |
+------------------------------------------+  +------------------------------------------+
|            Physical Server Hardware      |  |              Host Operating System       |
|            (CPU, Memory, Disk, NIC)      |  +------------------------------------------+
|                                          |  |            Physical Server Hardware      |
+------------------------------------------+  +------------------------------------------+
```

| Aspek Komparasi | Type 1 Hypervisor (Bare-Metal) | Type 2 Hypervisor (Hosted) |
|---|---|---|
| **Posisi Instalasi** | Berjalan langsung di atas perangkat keras kosong (*bare-metal*). | Berjalan sebagai aplikasi di atas sistem operasi induk (Windows, Linux, macOS). |
| **Ketergantungan OS** | Mandiri, memiliki microkernel khusus yang teroptimasi. | Sangat bergantung pada kernel dan scheduler OS induk. |
| **Overhead Performa** | Sangat rendah ($\le 1-2\%$), mendekati kecepatan fisik asli. | Lebih lambat karena terjadi penjadwalan berulang (*double scheduling*). |
| **Keamanan & Isolasi** | Sangat tinggi, *attack surface* minimal. | Terpengaruh celah keamanan dan stabilitas OS induk. |
| **Penerapan Utama** | **Cloud Data Center Enterprise, Telekomunikasi, Public Cloud.** | Desktop pengembang, pengujian aplikasi, laboratorium edukasi. |
| **Contoh Perangkat Lunak** | **Huawei FusionCompute CNA, KVM, VMware ESXi, Xen.** | VMware Workstation, Oracle VirtualBox. |

### 2. The 4 Essential Characteristics of Virtualization
Every enterprise virtualization platform must satisfy four fundamental properties:
1. **Partitioning (Pembagian Sumber Daya):** Multiple virtual machines with diverse operating systems and varying resource allocations (vCPU, RAM, storage) can execute concurrently on a single physical host.
2. **Isolation (Isolasi Mutlak):** Virtual machines running on the same hardware are strictly isolated from one another. A crash, blue screen, memory leak, or security breach within one VM has zero impact on neighboring VMs.
3. **Encapsulation (Enkapsulasi Status):** The complete state of a virtual machine—including its virtual BIOS, OS, installed applications, configuration, and data disks—is packaged into standardized files (such as `.qcow2` or `.vmdk`). Moving or copying a VM is as straightforward as moving a data file.
4. **Hardware Independence (Kemandirian Perangkat Keras):** Virtual machines interact with virtualized, standardized hardware devices presented by the hypervisor. A VM configured on an Intel processor platform can migrate and run seamlessly on AMD hardware without requiring OS re-installation or hardware driver modifications.

---

## CPU, Memory, and I/O Virtualization Mechanisms

### 1. CPU Virtualization
In the standard x86 architecture, four privilege rings dictate operational authority:
- **Ring 0 (Most Privileged):** Reserved exclusively for the Operating System Kernel to execute privileged hardware instructions.
- **Ring 1 & 2:** Historically used by device drivers (rarely used in modern OS design).
- **Ring 3 (Least Privileged):** Used by standard user-space applications.

Early attempts at x86 virtualization encountered the classic **x86 Virtualization Hole**, where certain sensitive OS instructions failed silently without generating a trap when executed outside of Ring 0.

#### Hardware-Assisted Virtualization (Intel VT-x / AMD-V):
Silicon manufacturers introduced hardware extensions that define two operational modes directly in the CPU microcode:
- **VMX Root Operation:** Where the hypervisor executes with unrestricted hardware access.
- **VMX Non-Root Operation:** Where guest operating systems execute. Sensitive instructions automatically trigger a **VM-Exit**, returning control safely to the hypervisor, which emulates the operation before issuing a **VM-Entry** back to the guest. This eliminated complex binary translation and delivers near-native CPU speeds.

### 2. Memory Virtualization
Traditional operating systems assume contiguous, unshared access to physical memory starting from address zero. When multiple VMs share memory, a two-level address translation is required:

$$\text{GVA (Guest Virtual Address)} \xrightarrow{\text{Guest OS Page Table}} \text{GPA (Guest Physical Address)} \xrightarrow{\text{Hypervisor EPT}} \text{HPA (Host Physical Address)}$$

- **Extended Page Tables (EPT / NPT):** Implemented in CPU hardware Memory Management Units (MMU) to perform the second-stage translation (GPA to HPA) entirely at wire speed without software traps.

#### Memory Overcommitment Technologies:
Allows total memory allocated across all VMs to exceed the physical RAM installed on the host:
- **Memory Ballooning:** A pseudo-driver installed within the guest OS expands (*inflates*) to reclaim idle memory from one VM and release it to the host pool, or shrinks (*deflates*) when the guest needs more RAM.
- **Transparent Page Sharing (TPS):** The hypervisor identifies identical memory pages across different VMs (such as common OS kernel libraries) and merges them into a single physical page backed by Copy-on-Write (CoW).
- **Memory Swapping:** In situations of sudden host-wide memory exhaustion, the hypervisor swaps infrequently accessed VM memory blocks out to SSD storage.

### 3. I/O Virtualization
- **Software Emulation:** The hypervisor models legacy hardware chipsets (e.g., Realtek NIC or IDE controller). It offers 100% compatibility across legacy guest OSs, but suffers from high CPU interrupt overhead.
- **Paravirtualization (VirtIO):** Standardized lightweight drivers (**virtio-net, virtio-blk**) installed inside the guest OS interact directly with the hypervisor via shared ring buffers. **This is the industry standard for cloud production.**
- **Hardware Direct Assignment (SR-IOV / PCIe Pass-Through):** Single Root I/O Virtualization partitions a single physical NIC into multiple *Virtual Functions (VF)* that map directly into VM memory space, bypassing the hypervisor to achieve line-rate throughput and sub-microsecond packet latency.

---

## Advanced Virtualization Features and Resource Scheduling

### 1. VM Live Migration (Pre-Copy Algorithm)
Live migration transfers a running virtual machine from one physical host to another with zero visible service downtime.

#### Key Requirements:
- Source and destination hosts must share access to the same centralized **Shared Storage** (SAN/NAS/Distributed SDS).
- Both hosts must reside within the same Layer-2 network broadcast domain so the VM retains its IP address.

#### Step-by-Step Mechanism:
1. **Initial Memory Copy:** The hypervisor transfers the complete RAM footprint of the VM to the target server while the VM remains actively running on the source server.
2. **Dirty Page Tracking:** While memory is transferring, the VM continues to modify memory pages (*dirty pages*). The hypervisor logs these modifications in a memory bitmap.
3. **Iterative Sync Rounds:** The hypervisor sends only the modified dirty pages to the target host in successive rounds.
4. **Final Cutover (<100 ms):** When the remaining dirty pages are small enough, the source VM is briefly paused. The final delta is copied, CPU register states are transferred, and a *Gratuitous ARP (GARP)* broadcast is issued to update network switch MAC tables. The VM resumes execution on the destination host seamlessly.

### 2. High Availability (HA) vs. Live Migration
- **Live Migration:** Planned, proactive maintenance while the physical server is healthy. Downtime is zero.
- **High Availability (HA):** Unplanned emergency recovery when a physical host suffers hardware failure. The management cluster detects missing heartbeats and automatically reboots affected VMs on surviving healthy nodes.

### 3. Distributed Resource Scheduler (DRS) & Dynamic Power Management (DPM)
- **DRS:** Automatically balances compute workloads across host clusters. If one server experiences elevated CPU or RAM thresholds, DRS calculates the optimal re-balancing plan and triggers automated live migrations.
- **DPM:** Optimizes power consumption. During off-peak periods (such as overnight), DPM consolidates all active VMs onto a minimal subset of servers, safely powering down idle hosts. When demand surges, it uses Wake-on-LAN (WoL) to power hosts back on.

### 4. Virtual Machine Snapshot vs. Backup
- **Snapshot:** Captures the virtual machine state (memory, CPU registers, and disk delta) at a specific instant using redirect-on-write or copy-on-write. Ideal for quick rollback before system updates, but **not a true backup** because it depends on the base disk.
- **Backup:** An independent, complete copy of virtual machine disk images stored on distinct physical backup media, capable of full restoration after disaster events.

---

## Compute & Virtualization Terminology

| Istilah | Kepanjangan / Nama Resmi | Definisi Teknis Esensial |
|---|---|---|
| **Hypervisor** | Virtual Machine Monitor (VMM) | Lapisan software/firmware yang mengabstraksikan hardware fisik dan mengelola siklus hidup VM. |
| **Type-1** | Bare-Metal Hypervisor | Hypervisor yang berjalan langsung di atas hardware kosong (contoh: FusionCompute CNA, KVM). |
| **Type-2** | Hosted Hypervisor | Hypervisor yang berjalan di atas operating system umum (contoh: VirtualBox, VMware Workstation). |
| **vCPU** | Virtual CPU | Unit pemrosesan virtual yang dijadwalkan oleh hypervisor ke core/thread CPU fisik. |
| **VT-x / AMD-V** | Hardware-Assisted Virtualization | Ekstensi instruksi silikon hardware prosesor untuk mengeliminasi batasan *x86 virtualization hole*. |
| **EPT / NPT** | Extended / Nested Page Tables | Akselerasi hardware MMU untuk menerjemahkan alamat memori Guest Physical Address (GPA) ke Host Physical Address (HPA). |
| **VirtIO** | Virtual I/O Framework | Standar driver paravirtualisasi efisien untuk meminimalkan CPU interrupt overhead pada disk dan jaringan. |
| **SR-IOV** | Single Root I/O Virtualization | Pemisahan kartu jaringan fisik menjadi beberapa fungsi virtual mandiri untuk akses langsung berkecepatan kawat. |
| **Live Migration** | VM Live Migration | Pemindahan mesin virtual yang sedang beroperasi antar server fisik tanpa pemutusan koneksi pengguna. |
| **HA** | High Availability | Otomatisasi restart VM pada server sehat ketika server fisik aslinya mati mendadak. |
| **DRS** | Distributed Resource Scheduler | Penyeimbang beban komputasi cluster secara otomatis via algoritma penjadwalan dan live migration. |
| **DPM** | Dynamic Power Management | Konsolidasi VM dan pemadaman host fisik kosong untuk efisiensi energi hijau di luar jam sibuk. |

---

# Final Exam Readiness Checklist

- **Karakteristik Virtualisasi:** 4 pilar mutlak adalah **Partitioning, Isolation, Encapsulation, dan Hardware Independence**.
- **Kategori Hypervisor:** Produksi Cloud Data Center selalu menggunakan **Type-1 Hypervisor** (bukan Type-2) demi performa dan isolasi keamanan tinggi.
- **Model Storage:**
  - Database transaksional berlatensi rendah $\to$ **EVS (Block Storage)**.
  - Berbagi file antar ribuan server via NFS $\to$ **SFS (File Storage)**.
  - Video streaming, arsip dokumen, backup data lake $\to$ **OBS (Object Storage)**.
- **Komputasi:**
  - Jika membutuhkan elastisitas cepat dan biaya efisien $\to$ **ECS**.
  - Jika membutuhkan performa 100% tanpa overhead virtualisasi untuk database besar $\to$ **BMS**.
- **Jaringan Data Center:** Menggunakan topologi **Spine-Leaf** untuk melayani dominasi **East-West traffic**.
