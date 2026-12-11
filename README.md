# High-Performance HomeLab: Integrated Infrastructure, Storage & Intelligent Security

Enterprise-grade bare-metal virtualization server built from a **Dell Precision** workstation, integrating **Proxmox VE**, **ZFS** storage on **OpenMediaVault**, local Edge AI compute with an **NVIDIA Quadro P620**, and dedicated router-level network security via **Raspberry Pi 4B** running **AdGuard Home**.

---

## 📌 Tech Stack

- **Hypervisor:** Proxmox VE (Bare-Metal)
- **Virtualization & Containers:** Debian LXC Containers, Linux VMs, Docker
- **Storage & NAS:** OpenMediaVault (OMV), ZFS Pools, WD Red Plus Enterprise Drives
- **Edge AI & GPU:** NVIDIA Quadro P620 (PCIe Passthrough)
- **Network Security (ARM Node):** Raspberry Pi 4B + AdGuard Home (DNS Sinkhole)
- **Self-Hosted Services:** Immich (Photo & Media Hub), Home Assistant
- **Telemetry & Monitoring:** `btop`

---

## 🏗️ Infrastructure Architecture

Hybrid **x86 workstation + ARM embedded node** architecture delivering isolated virtualization, redundant ZFS storage, and always-on network-wide DNS filtering.

```mermaid
flowchart TB
    subgraph NET["Network & Security Layer (ARM Node)"]
        RPI["Raspberry Pi 4B"]
        AGH["AdGuard Home (Router-Level DNS Sinkhole)"]
        RPI --> AGH
    end

    subgraph HOST["Bare-Metal Hypervisor (Dell Precision Workstation)"]
        PVE["Proxmox VE"]
        GPU["NVIDIA Quadro P620 (GPU Passthrough)"]
        ZFS["ZFS Storage Pools (WD Red Plus)"]

        subgraph WORKLOADS["VMs & LXC Containers"]
            OMV["OpenMediaVault NAS (ZFS Shares & Snapshots)"]
            AI["Edge AI Inference Workload"]
            DOC["Docker Host (Immich & Home Assistant)"]
        end

        PVE --> OMV
        PVE --> AI
        PVE --> DOC
        GPU -.->|PCIe Passthrough| AI
        ZFS --> OMV
    end

    NET <-->|LAN / DNS| HOST
```

### Core Subsystems

1. **Virtualization & Hypervisor**
   - **Hypervisor:** Bare-metal **Proxmox VE** running on a Dell Precision workstation.
   - **Workloads:** Isolated Debian LXC containers and Linux VMs for self-hosted microservices.
   - **Monitoring:** Real-time CPU, memory, disk, and network telemetry via `btop`.

2. **Storage & Edge AI**
   - **ZFS NAS:** **OpenMediaVault** with enterprise **WD Red Plus** drives in ZFS pools with automated snapshots and scrub routines.
   - **Edge AI GPU:** Dedicated **NVIDIA Quadro P620** with custom Linux driver passthrough for local AI inference.

3. **ARM Security & Self-Hosted Apps**
   - **DNS Sinkhole:** Independent **Raspberry Pi 4B** running **AdGuard Home** at the router level.
   - **Self-Hosted Suite:** Docker-orchestrated **Immich** photo backup and **Home Assistant**.

---

## 📸 System Showcase

| Physical Workstation & Pi Node | Proxmox VE Hypervisor |
| :---: | :---: |
| ![Physical Workstation & Pi Node](images/PHYSICAL_HOMELAB.jpeg) | ![Proxmox VE Hypervisor](images/PROXMOX_DASHBOARD.png) |
| *Dell Precision server workstation running Proxmox VE paired with a Raspberry Pi 4B network security node.* | *Web GUI showing the status of the bare-metal hypervisor, virtual machines (VMs), and LXC containers.* |

| Resource Monitoring (`btop`) | OpenMediaVault ZFS NAS |
| :---: | :---: |
| ![Resource Monitoring btop](images/PROXMOX_BTOP.png) | ![OpenMediaVault ZFS NAS](images/OPENMEDIAVAULT_DASHBOARD.png) |
| *Terminal resource monitor displaying CPU, memory, disks, processes, and network traffic.* | *Network Attached Storage (NAS) management interface handling filesystems, shares, and ZFS disk arrays.* |

| AdGuard Home Security | Self-Hosted Photo Hub (Immich) |
| :---: | :---: |
| ![AdGuard Home Security](images/PI_ADGUARD_DASHBOARD.png) | ![Self-Hosted Photo Hub Immich](images/IMMICH_DASHBOARD.png) |
| *Network-wide DNS sinkhole blocking ads, tracking, and telemetry at the router level.* | *High-performance backup service managing media files locally with web and mobile app sync.* |

---

## 🛠️ Engineering Challenges & Solutions

### 1. NVIDIA Quadro P620 Passthrough & Linux Secure Boot
Resolved NVIDIA driver signing and Linux Secure Boot conflicts to enable reliable GPU passthrough for accelerated local AI inference workloads.

### 2. ZFS Data Integrity & Automated Maintenance
Configured ZFS storage pools on WD Red Plus drives with scheduled scrubs and automated snapshots to protect self-hosted media and backups.

### 3. Hybrid x86 + ARM Network Isolation
Decoupled DNS filtering onto a dedicated Raspberry Pi 4B running AdGuard Home so network-wide ad/telemetry blocking remains online even during hypervisor maintenance.

---

## 👤 Author

**Jose Pablo Morales Tirado**  
- Portfolio: [GitHub-Portfolio](https://github.com/Pableraz)
