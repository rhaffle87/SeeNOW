# Chapter 02: Introduction to Compute Virtualization

- **Deskripsi:** Konsep, Arsitektur Hypervisor, Mekanisme CPU/Memori/IO, dan Fitur Lanjutan Virtualisasi Komputasi
- **Program:** Seeds for the Future / Huawei Talent Official Course
- **Kursus:** Cloud Advanced: Architecture and Technologies

---

## Isi Materi & Narasi Pembelajaran

### Modul: Compute Virtualization Concepts and Hypervisors

Compute virtualization is the core foundational technology of cloud computing. It abstracts physical computer hardware into multiple isolated logical execution environments known as **Virtual Machines (VM)**.

First developed by IBM in the 1960s for mainframe time-sharing systems (CP-40 and System/360-67), virtualization was reintroduced to commodity x86 architectures in the early 2000s to solve the rampant inefficiency of dedicated physical servers.

#### 1. Hypervisor Architecture (Type 1 vs. Type 2)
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

#### 2. The 4 Essential Characteristics of Virtualization
Every enterprise virtualization platform must satisfy four fundamental properties:
1. **Partitioning (Pembagian Sumber Daya):** Multiple virtual machines with diverse operating systems and varying resource allocations (vCPU, RAM, storage) can execute concurrently on a single physical host.
2. **Isolation (Isolasi Mutlak):** Virtual machines running on the same hardware are strictly isolated from one another. A crash, blue screen, memory leak, or security breach within one VM has zero impact on neighboring VMs.
3. **Encapsulation (Enkapsulasi Status):** The complete state of a virtual machine—including its virtual BIOS, OS, installed applications, configuration, and data disks—is packaged into standardized files (such as `.qcow2` or `.vmdk`). Moving or copying a VM is as straightforward as moving a data file.
4. **Hardware Independence (Kemandirian Perangkat Keras):** Virtual machines interact with virtualized, standardized hardware devices presented by the hypervisor. A VM configured on an Intel processor platform can migrate and run seamlessly on AMD hardware without requiring OS re-installation or hardware driver modifications.

---

### Modul: CPU, Memory, and I/O Virtualization Mechanisms

#### 1. CPU Virtualization
In the standard x86 architecture, four privilege rings dictate operational authority:
- **Ring 0 (Most Privileged):** Reserved exclusively for the Operating System Kernel to execute privileged hardware instructions.
- **Ring 1 & 2:** Historically used by device drivers (rarely used in modern OS design).
- **Ring 3 (Least Privileged):** Used by standard user-space applications.

Early attempts at x86 virtualization encountered the classic **x86 Virtualization Hole**, where certain sensitive OS instructions failed silently without generating a trap when executed outside of Ring 0.

##### Hardware-Assisted Virtualization (Intel VT-x / AMD-V):
Silicon manufacturers introduced hardware extensions that define two operational modes directly in the CPU microcode:
- **VMX Root Operation:** Where the hypervisor executes with unrestricted hardware access.
- **VMX Non-Root Operation:** Where guest operating systems execute. Sensitive instructions automatically trigger a **VM-Exit**, returning control safely to the hypervisor, which emulates the operation before issuing a **VM-Entry** back to the guest. This eliminated complex binary translation and delivers near-native CPU speeds.

#### 2. Memory Virtualization
Traditional operating systems assume contiguous, unshared access to physical memory starting from address zero. When multiple VMs share memory, a two-level address translation is required:

$$\text{GVA (Guest Virtual Address)} \xrightarrow{\text{Guest OS Page Table}} \text{GPA (Guest Physical Address)} \xrightarrow{\text{Hypervisor EPT}} \text{HPA (Host Physical Address)}$$

- **Extended Page Tables (EPT / NPT):** Implemented in CPU hardware Memory Management Units (MMU) to perform the second-stage translation (GPA to HPA) entirely at wire speed without software traps.

##### Memory Overcommitment Technologies:
Allows total memory allocated across all VMs to exceed the physical RAM installed on the host:
- **Memory Ballooning:** A pseudo-driver installed within the guest OS expands (*inflates*) to reclaim idle memory from one VM and release it to the host pool, or shrinks (*deflates*) when the guest needs more RAM.
- **Transparent Page Sharing (TPS):** The hypervisor identifies identical memory pages across different VMs (such as common OS kernel libraries) and merges them into a single physical page backed by Copy-on-Write (CoW).
- **Memory Swapping:** In situations of sudden host-wide memory exhaustion, the hypervisor swaps infrequently accessed VM memory blocks out to SSD storage.

#### 3. I/O Virtualization
- **Software Emulation:** The hypervisor models legacy hardware chipsets (e.g., Realtek NIC or IDE controller). It offers 100% compatibility across legacy guest OSs, but suffers from high CPU interrupt overhead.
- **Paravirtualization (VirtIO):** Standardized lightweight drivers (**virtio-net, virtio-blk**) installed inside the guest OS interact directly with the hypervisor via shared ring buffers. **This is the industry standard for cloud production.**
- **Hardware Direct Assignment (SR-IOV / PCIe Pass-Through):** Single Root I/O Virtualization partitions a single physical NIC into multiple *Virtual Functions (VF)* that map directly into VM memory space, bypassing the hypervisor to achieve line-rate throughput and sub-microsecond packet latency.

---

### Modul: Advanced Virtualization Features and Resource Scheduling

#### 1. VM Live Migration (Pre-Copy Algorithm)
Live migration transfers a running virtual machine from one physical host to another with zero visible service downtime.

##### Key Requirements:
- Source and destination hosts must share access to the same centralized **Shared Storage** (SAN/NAS/Distributed SDS).
- Both hosts must reside within the same Layer-2 network broadcast domain so the VM retains its IP address.

##### Step-by-Step Mechanism:
1. **Initial Memory Copy:** The hypervisor transfers the complete RAM footprint of the VM to the target server while the VM remains actively running on the source server.
2. **Dirty Page Tracking:** While memory is transferring, the VM continues to modify memory pages (*dirty pages*). The hypervisor logs these modifications in a memory bitmap.
3. **Iterative Sync Rounds:** The hypervisor sends only the modified dirty pages to the target host in successive rounds.
4. **Final Cutover (<100 ms):** When the remaining dirty pages are small enough, the source VM is briefly paused. The final delta is copied, CPU register states are transferred, and a *Gratuitous ARP (GARP)* broadcast is issued to update network switch MAC tables. The VM resumes execution on the destination host seamlessly.

#### 2. High Availability (HA) vs. Live Migration
- **Live Migration:** Planned, proactive maintenance while the physical server is healthy. Downtime is zero.
- **High Availability (HA):** Unplanned emergency recovery when a physical host suffers hardware failure. The management cluster detects missing heartbeats and automatically reboots affected VMs on surviving healthy nodes.

#### 3. Distributed Resource Scheduler (DRS) & Dynamic Power Management (DPM)
- **DRS:** Automatically balances compute workloads across host clusters. If one server experiences elevated CPU or RAM thresholds, DRS calculates the optimal re-balancing plan and triggers automated live migrations.
- **DPM:** Optimizes power consumption. During off-peak periods (such as overnight), DPM consolidates all active VMs onto a minimal subset of servers, safely powering down idle hosts. When demand surges, it uses Wake-on-LAN (WoL) to power hosts back on.

#### 4. Virtual Machine Snapshot vs. Backup
- **Snapshot:** Captures the virtual machine state (memory, CPU registers, and disk delta) at a specific instant using redirect-on-write or copy-on-write. Ideal for quick rollback before system updates, but **not a true backup** because it depends on the base disk.
- **Backup:** An independent, complete copy of virtual machine disk images stored on distinct physical backup media, capable of full restoration after disaster events.

---

### Modul: Terminology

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
