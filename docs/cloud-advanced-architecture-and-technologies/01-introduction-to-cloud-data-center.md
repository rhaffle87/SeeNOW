# Chapter 01: Introduction to Cloud Data Center

- **Deskripsi:** Overview, Tren, Arsitektur, Skenario, dan Teknologi Kunci Pusat Data Cloud
- **Program:** Seeds for the Future / Huawei Talent Official Course
- **Kursus:** Cloud Advanced: Architecture and Technologies

---

## Isi Materi & Narasi Pembelajaran

### Modul: Overview and Trends of Data Center

Data centers are the critical physical foundation of the digital world. In this section, we explore how data centers have evolved from traditional facilities to modern cloud data centers, and the core trends shaping their future.

A data center is a dedicated physical facility that houses enterprise computing servers, data storage systems, and telecommunications network equipment. It provides the centralized compute and storage power that underpins cloud computing, enterprise applications, and Internet services.

#### 1. Traditional Data Centers vs. Cloud Data Centers
In early IT architectures, organizations deployed **Traditional Data Centers**. Traditional data centers operated under an application-siloed model where dedicated physical servers were procured and configured for specific applications (for instance, one physical machine dedicated to database hosting and another to mail services).

This traditional paradigm suffered from severe structural limitations:
- **Low Resource Utilization:** Average CPU utilization in traditional data centers typically lingered between **10% and 15%**. Peak capacity had to be provisioned for occasional traffic spikes, leaving the majority of computing capacity idle for most of the year while continuously consuming power and floor space.
- **High Total Cost of Ownership (TCO):** Heavy initial capital expenditures (CAPEX) were required for hardware over-provisioning. Ongoing operational expenditures (OPEX) soared due to inefficient cooling systems, physical space rental, and the complexity of maintaining heterogeneous hardware from multiple vendors.
- **Slow Service Deployment Cycles:** Provisioning a new server required procurement, shipping, physical rack mounting, structured cabling, and manual OS installation, often taking weeks or months (*slow lead time*).
- **Complex Operations & Maintenance (O&M):** Tight coupling between software applications and specific physical hardware created vulnerabilities to single points of failure (SPOF) and made disaster recovery complex.

To solve these inefficiencies, the industry transitioned to **Cloud Data Centers (CDC)**. A Cloud Data Center abstracts all underlying physical compute, storage, and networking hardware through software virtualization. Resources are consolidated into unified shared resource pools that can be dynamically provisioned, scaled, and managed on demand via automated software interfaces.

#### 2. Key Industry Trends in Modern Data Centers
- **Green Energy Efficiency and PUE Optimization:** Data center operators actively pursue aggressive reductions in *Power Usage Effectiveness* (PUE). The industry-standard metric is defined as:
  $$PUE = \frac{\text{Total Facility Energy}}{\text{IT Equipment Energy}}$$
  An ideal PUE is 1.0, representing zero overhead energy spent on non-computing functions like lighting and cooling. Traditional data centers frequently registered PUE values above 1.8 to 2.0. Modern cloud data centers leverage intelligent airflow design, liquid cooling, and AI-driven thermal optimization to achieve PUE ratings below 1.15.
- **Prefabricated Modular Data Centers:** Rather than constructing bespoke brick-and-mortar buildings over multiple years, modular data centers are engineered, assembled, and tested as standardized modules in factories. This reduces construction schedules from 18–24 months down to 6–9 months.
- **Heterogeneous AI & Big Data Compute:** Modern data center workloads require massive parallel processing for artificial intelligence foundation models and real-time big data pipelines. Cloud data centers deploy heterogeneous architectures combining general-purpose CPUs (x86 and Kunpeng ARM) with specialized accelerators (GPUs and Huawei Ascend NPUs).

---

### Modul: Architecture and Scenario of Cloud Data Center

Modern cloud data centers require robust physical facilities and optimized logical architectures to support multi-tenant isolation, elastic scaling, and high-throughput inter-server traffic.

#### 1. Physical vs. Logical Architecture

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

#### 2. Network Transformation: Spine-Leaf Fabric
Traditional data centers relied on a 3-tier hierarchical network design (*Core, Aggregation, Access*). This architecture was optimized for **North-South traffic** (client-to-server traffic entering and exiting the data center perimeter).

In cloud computing environments, however, distributed architectures, microservices, database cluster replication, and big data shuffle jobs mean that **over 80% of data traffic is East-West** (server-to-server communication within the data center). The legacy 3-tier architecture introduced severe latency bottlenecks and bandwidth choke points due to port blocking in the Spanning Tree Protocol (STP).

##### Spine-Leaf Architecture (2-Tier Clos Network):
- Every **Leaf Switch** (access switch connected to physical server NICs) is directly interconnected with every **Spine Switch** (backbone routing switch).
- Any two servers in the entire data center communicate over a predictable, non-blocking path with a maximum of two network hops.
- Replaces STP with *Equal-Cost Multi-Path (ECMP)* routing, enabling all physical links to forward traffic concurrently with line-rate throughput and ultra-low deterministic latency.

#### 3. Typical Enterprise Deployment Scenarios
1. **Enterprise Private Cloud:** Large corporations, financial institutions, and government bodies consolidate legacy regional data centers into private clouds for regulatory compliance and complete data sovereignty.
2. **Hybrid Cloud Workload Bursting:** Integrates on-premises private infrastructure with public cloud elastic capacity (Huawei Cloud) to absorb unpredictable traffic surges without permanent capital expenditure.
3. **Active-Active Cross-DC Disaster Recovery:** Dual data centers situated in geographically distinct zones run simultaneous production traffic. If an outage affects one facility, traffic is routed instantly to the surviving site with zero data loss ($RPO = 0, RTO \approx 0$).

---

### Modul: Key Technologies of Cloud Data Center

Cloud data centers achieve extreme agility, reliability, and thermal efficiency through software-defined architectures and advanced hardware engineering.

#### 1. Software-Defined Data Center (SDDC)
SDDC abstracts, pools, and automates the three primary pillars of infrastructure:
- **Software-Defined Compute (SDC):** Uses hypervisor layers to pool thousands of physical CPU cores and terabytes of memory, instantiating virtual machines and containers in seconds.
- **Software-Defined Storage (SDS):** Pools local disks across cluster nodes into shared block, file, and object storage tiers. Data integrity is maintained using distributed erasure coding (EC) and multi-copy replication.
- **Software-Defined Networking (SDN):** Decouples the control plane (routing intelligence and policy) from the data plane (packet forwarding). Central controllers dynamically provision virtual routers, private subnets, security groups, and load balancers via software APIs.

#### 2. Advanced Cooling and Thermal Management
- **Hot / Cold Aisle Containment:** Physically separates chilled air supply streams from heated exhaust air using sealed enclosures, preventing recirculation and improving cooling efficiency by up to 25%.
- **Liquid Cooling Technologies:**
  - *Cold-Plate Liquid Cooling:* Chilled liquid is circulated through conductive cold plates directly attached to high-heat processors (CPUs, GPUs, NPUs), dissipating up to 90% of heat without noisy, power-hungry fans.
  - *Immersion Cooling:* Server boards are submerged directly into non-conductive dielectric fluid, delivering extreme thermal dissipation and driving PUE down toward 1.05.

#### 3. Ultra-Low Latency Networking: RoCE v2
Modern AI training and distributed storage clusters require Remote Direct Memory Access (RDMA) over standard Ethernet networks:
- **RoCE v2 (RDMA over Converged Ethernet):** Enables the network interface controller (NIC) of Server A to read and write directly into the RAM memory space of Server B without invoking the host operating system kernel or CPU TCP copy buffers.
- Eliminates CPU overhead, prevents packet drops using Priority Flow Control (PFC), and slashes end-to-end latency below 1 microsecond ($\le 1\,\mu\text{s}$).

---

### Modul: Terminology

| Istilah | Kepanjangan / Nama Resmi | Definisi Teknis Esensial |
|---|---|---|
| **PUE** | Power Usage Effectiveness | Rasio efisiensi energi data center ($\frac{\text{Total Daya DC}}{\text{Daya IT}}$). Nilai mendekati 1.0 menandakan efisiensi tertinggi. |
| **SDDC** | Software-Defined Data Center | Arsitektur data center di mana komputasi, storage, dan jaringan dikendalikan via software terpusat. |
| **Spine-Leaf** | Spine-Leaf Fabric | Topologi jaringan 2-tier non-blocking untuk melayani dominasi trafik internal East-West. |
| **East-West** | East-West Traffic | Lalu lintas data antar server di dalam data center (>80% dari total trafik cloud). |
| **RoCE v2** | RDMA over Converged Ethernet | Protokol transfer data memori langsung antar host melalui Ethernet tanpa membebani CPU kernel host. |
| **PFC** | Priority Flow Control | Mekanisme kontrol aliran pada Ethernet untuk mencegah packet loss pada jalur trafik sensitif seperti RoCE. |
| **Active-Active** | Active-Active Disaster Recovery | Skenario dua data center yang beroperasi bersamaan melayani beban kerja riil dengan pemulihan instan ($RPO=0$). |
