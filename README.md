# Employee Computer Requirements Evaluation – Video Editing Workstation

## Project Overview

This repository documents the full technology requirements evaluation for **John**, a video editor at a marketing company. The goal is to define all **hardware, software, networking, and supporting requirements** John needs to create and deliver **high‑resolution 4K promotional media** for online and print use.

---

## Employee Details

- **Employee name**: John  
- **Department / Role**: Video editing  
- **Required by**: 02/02/2026  
- **Employee duties**: Video editor required to create high‑resolution visual content, including 4K video formats for online and print, with precise color grading and smooth playback.  

---

## Step 1 – Hardware Requirements

| Type | Reasoning |
| ---- | --------- |
| **High‑performance CPU (desktop or mobile workstation‑class, at least 8 cores, base clock ≥ 3.5 GHz, turbo ≥ 4.5 GHz)** | 4K video editing, color grading, and export involve intensive processing; the CPU executes the fetch–decode–execute cycle and all video rendering logic, so multiple cores and high clock speed are required for smooth playback and fast renders. |
| **Discrete GPU with at least 8 GB VRAM (modern workstation card, for example NVIDIA RTX‑class or equivalent)** | GPUs are specialized processors for graphics; they perform parallel geometry processing, rasterization, and pixel shading and are widely used for video editing, creative content production, and real‑time 2D/3D rendering. A discrete GPU with dedicated RAM is essential for 4K timelines, effects, and GPU‑accelerated encodes. |
| **32 GB DDR4/DDR5 RAM (minimum 16 GB, preferably 32 GB)** | RAM is volatile short‑term memory that holds active data and programs; larger RAM enables processing large video projects and multiple apps in parallel without excessive disk paging, which improves responsiveness when editing and exporting 4K footage. |
| **Fast primary storage: 1–2 TB NVMe SSD** | SSDs provide non‑volatile, high‑speed storage with much better latency and throughput than HDDs; video workflows require rapid read/write of large media files and project caches, so an NVMe SSD minimizes bottlenecks during editing and rendering. |
| **Secondary storage: 4–8 TB HDD or additional SSD (internal or external)** | Long‑term storage is required for raw footage, project archives, and deliverables; HDDs or secondary SSDs provide cost‑effective non‑volatile storage for large media libraries, complementing the faster primary SSD. |
| **High‑resolution monitor (at least 27", 4K 3840×2160, 10‑bit color, IPS/LED, calibrated)** | The monitor is the main output device; higher resolution and greater color depth (8‑bit/10‑bit) provide sharper visuals and more accurate color reproduction, which is critical for precise color grading and evaluating 4K content. |
| **Secondary reference or UI monitor (1080p or 1440p)** | A second display improves productivity by separating timelines, bins, scopes, and preview windows so John can work more efficiently on complex edits. |
| **Quality input devices: full‑size keyboard and precise mouse or pen tablet** | Keyboards and mice are core input devices; accurate pointing and comfortable text entry are important for fine timeline adjustments, keyframing, and long editing sessions. |
| **Professional audio output (monitor speakers or reference headphones)** | Video editors must accurately monitor audio; high‑quality speakers or headphones allow precise assessment of dialogue, music, and sound effects during editing. |
| **Operating system: Windows 11 Pro or macOS (current supported version)** | The OS manages hardware access, user interface, and files/applications; modern Windows 11 or macOS versions provide better resource management, driver support, and security, and remain fully supported by creative and security tools used in enterprises. |
| **Reliable power supply and surge protection / UPS** | Desktops require hundreds of watts of stable power; a quality PSU and surge‑protected power path reduce the risk of data loss or hardware damage during renders and long sessions. |

---

## Step 2 – Software Requirements

| Type | Reasoning |
| ---- | --------- |
| **Operating system (Windows 11 Pro / latest macOS)** | System software manages CPU, memory, storage, and devices, and provides the GUI/CLI environment; a current OS ensures compatibility with modern GPUs, drivers, and video applications, and is necessary for security updates and support. |
| **Professional video editing suite (for example, Adobe Premiere Pro, DaVinci Resolve, or equivalent)** | Application software is used to perform user‑level tasks; a non‑linear editor provides 4K timeline editing, color grading, transitions, effects, and export workflows that match John’s job requirements. |
| **Motion graphics and compositing software (for example, After Effects, Fusion, or equivalent)** | These tools enable advanced titles, animations, and visual effects, integrating with the NLE to produce finished promotional media for online and print. |
| **Image editing software (for example, Adobe Photoshop or similar)** | Image editors support raster graphics manipulation, retouching, and asset creation for thumbnails, posters, and still campaign elements that accompany video content. |
| **Office/productivity suite (for example, Microsoft 365: Word, Excel, PowerPoint, Outlook, Teams)** | Word and PowerPoint assist with briefs, storyboards, and presentations; Excel can track project budgets; Outlook and Teams enable communication and collaboration with marketing, clients, and other stakeholders. |
| **Color calibration and monitoring utilities** | Utility software optimizes system performance and accuracy; color calibration tools help ensure the monitor’s color reproduction matches expected output for web and print delivery. |
| **Backup and sync tools (for example, OneDrive for Business desktop client)** | Utility and application software such as backup tools protect against data loss by synchronizing project files and assets to cloud storage, supporting recovery and collaboration. |
| **Antivirus and endpoint protection agent** | Utility software like antivirus protects against malware by scanning files and processes and enforcing security policies on John’s workstation, which is essential for a business environment. |

---

## Step 3 – Networking Requirements

| Type | Reasoning |
| ---- | --------- |
| **Wired Ethernet connection (1 Gbps or higher)** | High‑bitrate 4K media and large project files require fast, stable throughput; wired Ethernet reduces latency and packet loss compared with Wi‑Fi, which is important for uploads, downloads, and accessing shared storage. |
| **Business‑grade Wi‑Fi (Wi‑Fi 6/6E) as secondary connectivity** | Modern Wi‑Fi provides flexibility for meetings and remote work; higher standards support greater throughput and better performance for cloud services and collaboration tools when Ethernet is not available. |
| **Access to corporate file servers / NAS or Azure Files / SharePoint / OneDrive libraries** | Enterprise storage (file servers or cloud storage like OneDrive and SharePoint) allows John to store, share, and retrieve large assets securely, supporting collaboration and versioning while offloading long‑term storage from the local SSD. |
| **Sufficient internet bandwidth (for example, ≥ 100 Mbps down / 40 Mbps up per editor)** | Uploading 4K videos to cloud storage, review platforms, or social channels requires substantial bandwidth; adequate WAN capacity ensures smooth workflows and reduces waiting time for transfers. |
| **VPN client for secure remote access** | When working off‑site, John may need to access internal storage or services; a VPN secures traffic over the internet and allows connection to on‑prem resources as if local. |
| **Properly configured network OS / directory integration (for example, AD/Entra ID)** | A network operating environment manages users, groups, and security; integrating John’s device into the domain allows centralized authentication, policy enforcement, and access control to shared resources. |

---

## Step 4 – Other Requirements / Bringing It All Together

| Type | Reasoning |
| ---- | --------- |
| **Storage workflow design (local SSD for active projects, secondary drive for near‑term archives, cloud or NAS for long‑term storage)** | The ISPO cycle (input, store, process, output) for 4K editing depends on fast local storage for active timelines and reliable secondary storage for raw footage and deliverables; enterprise storage and cloud services provide durable, scalable locations for collaboration and backup beyond the workstation. |
| **Supported and current drivers for GPU, storage, and peripherals** | Device drivers are system software that let the OS communicate with GPUs, NICs, and storage devices; correct and current drivers are required for stable performance and full hardware acceleration features in the editing apps. |
| **OS and application update/patch schedule** | Software and OS updates introduce security patches and stability improvements; keeping John’s system up to date reduces vulnerabilities and bugs that could disrupt editing or compromise media assets. |
| **Adequate cooling and physical ergonomics (case airflow, monitor placement, chair/desk)** | High‑performance CPUs and GPUs generate heat; proper cooling protects hardware and prevents throttling, while ergonomic setup helps John sustain long editing sessions comfortably and safely. |

---

## Narrative Summary

To edit and produce high‑resolution 4K graphics and videos, John needs a **workstation‑class computer** with a multi‑core, high‑clock‑speed CPU, a discrete GPU with ample VRAM, at least 32 GB of RAM, and fast NVMe SSD storage for projects and caches, plus additional capacity for raw footage and exports. A calibrated 4K monitor (with accurate color and sufficient resolution) and quality audio output ensure he can perform precise color grading and sound work, while a second display, keyboard, and mouse/pen tablet help him manage timelines, effects, and previews efficiently.  

On the software side, a modern operating system, a professional video editor, motion graphics and image‑editing tools, office apps, backup utilities, and endpoint protection together provide the environment needed to cut, grade, composite, and deliver media securely. Networking requirements—wired Ethernet, robust Wi‑Fi, access to enterprise storage (OneDrive/SharePoint or file servers), sufficient internet bandwidth, and VPN—allow John to move large assets, collaborate with teammates, and store work safely in line with enterprise practices.

---

## How to Use This Repository

- Use this README as a **template** for documenting workstation requirements for other roles.  
- Duplicate the structure and adjust **hardware, software, networking, and “bringing it all together”** sections for each new employee profile.  
- Store completed evaluation forms (PDF/Markdown) alongside this README to build a reusable catalog of role‑based endpoint designs.
