# 📋 Case Study: Hardware Provisioning & Video Editing Workstation — Workstation Requirements and Hardware Selection

---

## 🏢 Enterprise Environment Context

* **Company Name:** NexaCorp Solutions Ltd.
* **Industry:** Cloud Financial Services
* **Ticket ID:** `SR-805217`
* **Department:** Marketing & Growth
* **Requester:** Marketing & Growth Department
* **Request Type:** Hardware Provisioning / Workstation Specification

---

## 👤 Employee Profile

Full Name: John Mitchell
Username: `j.mitchell`
Employee ID: `NX-9052`
Job Title: Video Editor
Department: Marketing & Growth
Assigned Workstation: `NX-WS-MKT05`
Reporting Manager: Anita Roberts

---

## 🛠️ IT Support Assignment

* **Assigned Analyst:** Rafael Ribeiro
* **Role:** IT Support & Systems Administrator

### Video Editing Workstation Requirements Assessment

The Marketing & Growth department requires a dedicated workstation for 4K video editing, high-resolution graphics, and campaign content production using Adobe Premiere Pro.

IT Support has been assigned to assess the workload and document a hardware configuration appropriate for the employee's requirements.

The workstation specification must address:

* Review Adobe Premiere Pro's published hardware and storage requirements.
* Identify suitable CPU, GPU, memory, motherboard, and storage specifications.
* Select sufficient local NVMe storage for active media projects.
* Separate operating system storage from the active media workload.
* Estimate storage capacity based on approximately 500 GB of incoming media per week.
* Evaluate 10 Gigabit Ethernet requirements for shared 4K media workflows.
* Select a suitable Windows 11 Pro workstation platform.
* Consider cooling, power delivery, physical component compatibility, and expansion.
* Document project transfer, file verification, retention, and backup considerations.
* Define procurement checks and future deployment acceptance criteria.
* Collect official manufacturer documentation as supporting evidence.

The proposed workstation is designed around **Adobe Premiere Pro**, **Windows 11 Pro**, and a workload involving 4K video and high-resolution graphics. HDR editing is not required.

The project is a requirements-based hardware recommendation. It does not claim that the workstation has been assembled, deployed, or benchmarked.

---

## 📩 Help Desk Ticket Description

* **Ticket:** `SR-805217`
* **Subject:** Hardware Provisioning — 4K Video Editing Workstation Specification

### Request

> The Marketing & Growth department requires a dedicated workstation for John Mitchell to support 4K video editing, high-resolution graphics, and campaign content production using Adobe Premiere Pro.
>
> Incoming media is estimated at approximately 500 GB per week. Active projects may remain in progress for several days or up to approximately two weeks.
>
> IT Support must review the application requirements and recommend a workstation configuration with suitable processing capacity, GPU memory, RAM, local media storage, and network connectivity.
>
> The proposed configuration must support an operational workflow in which active projects are edited on local high-speed storage and approved project packages are transferred to the designated company NAS or file server.
>
> The final documentation must include the hardware recommendation, technical justification, storage capacity calculations, compatibility considerations, project management workflow, supporting vendor references, and future acceptance criteria.

_This ticket represents a simulated enterprise IT support assignment created for educational and portfolio purposes. It does not represent an actual hardware procurement or workstation deployment._

---

## 🎯 Key Technical Objectives for the Lab

The purpose of this lab is to demonstrate a structured hardware provisioning and specification process for a demanding Windows-based video editing workstation.

The following objectives must be addressed:

1. Document the employee's role, workload, and business requirements.
2. Review Adobe Premiere Pro's published requirements for 4K video editing.
3. Review Windows 11 hardware compatibility and processor support.
4. Select a suitable CPU and discrete GPU.
5. Specify sufficient RAM for the intended editing workload.
6. Select separate system and active media storage devices.
7. Calculate expected source-media accumulation based on 500 GB per week.
8. Evaluate the workstation's shared-storage networking requirements.
9. Define an operational workflow for active editing, project approval, and revisions.
10. Establish transfer verification requirements before eligible local copies are removed.
11. Document backup, retention, and recovery considerations.
12. Identify component compatibility and procurement checks.
13. Define future deployment and acceptance testing requirements.
14. Collect official manufacturer documentation to support the design decision.

The lab follows a requirements-based provisioning workflow:

```text
Business Requirements Assessment
        ↓
Workload and Application Requirements
        ↓
Windows Compatibility Review
        ↓
CPU, GPU, and Memory Selection
        ↓
System and Media Storage Design
        ↓
Storage Capacity Planning
        ↓
Network and Shared Storage Requirements
        ↓
Hardware Compatibility Review
        ↓
Project Workflow and Data Protection
        ↓
Official Vendor Evidence Collection
        ↓
Procurement Recommendation
        ↓
Future Deployment and Acceptance Testing
```

The primary technical distinction in this lab is that the workstation is selected based on the documented workload and published technical requirements, rather than on an arbitrary list of high-performance components.

The design must also distinguish between local working storage, approved shared deliverables, and organizational backups. A NAS transfer alone does not establish that the data is backed up.

---

## 🧪 Lab Environment

This lab uses a requirements-based workstation design rather than a virtual machine or simulated hardware environment.

The proposed configuration represents a dedicated corporate workstation assigned to the Marketing & Growth department of NexaCorp Solutions Ltd.

| **Component** | **Proposed Configuration** |
|:---:|:---:|
| Workstation Name | `NX-WS-MKT05` |
| Employee | John Mitchell |
| Username | `j.mitchell` |
| Employee Role | Video Editor |
| Operating System | Windoows 11 Pro |
| Primary Application | Adobe Premiere Pro |
| Workload | 4K video editing and high-resolution graphics |
| CPU | Intel Core Ultra 7 265K |
| GPU | NVIDIA GeForce RTX 5070 12 GB |
| Memory | 64 GB DDR5, 2 x 32 GB |
| Motherboard | ASUS TUF GAMING Z890-PLUS WIFI | 
| System Storage | Samsung 990 PRO 1 TB NVMe SSD |
| Media Storage | Samsung 990 PRO 4 TB NVMe SSD |
| Power Supply | Corsair RM850e 850 W.ATX 3.1 |
| CPU Cooling | ARTIC Liquid Freezer III 360 |
| Case | Corsair 5000D Airflow |
| Network | Compatible PCIe 10 GbE RJ45 adapter |
| Display | 27-inch IPS, 2560 x 1440 |
| Incoming Media | Approximately 500 GB per week |
| HDR Requirement | Not required |
| Shared Storage | Company NAS or file server |
| Configuration Status | Proposed hardware recommendation |

The component list represents the selected design baseline. No physical assembly, operating system installation, application benchmark, or production acceptance test is claimed as completed in this lab.

---

## 🛠️ Implementation & Evidence Documentation

The workstation provisioning assessment is organized around requirements gathering, official specification review, hardware selection, storage planning, and operational workflow design.

The proposed configuration uses an Intel Core Ultra 7 265K processor, an NVIDIA GeForce RTX 5070 with 12 GB of GPU memory, 64 GB DDR5 RAM, and separate system and media NVMe SSDs.

The storage design assigns a 1 TB SSD to Windows and applications and a 4 TB SSD to active media projects. A compatible 10 GbE network adapter is included because the selected motherboard's integrated Ethernet interface is 2.5 GbE.

The following evidence items are intended to document the reasoning behind the hardware recommendation. Official documentation screenshots should be captured during the research process and stored in the repository.

The evidence below supports a design recommendation; it does not substitute for physical deployment or acceptance testing.

---

## EV-01 — Business Requirements and Workload Assessment

**Action Performed:** Documented the employee's role, intended application, source-media volume, typical project duration, and required editing workload.

**Expected Evidence:** A requirements summary showing the need for 4K editing, high-resolution graphics, approximately 500 GB of incoming media per week, and local high-speed storage for active projects.

**Technical Significance:** Hardware selection should begin with business requirements. Understanding the workload provides a basis for choosing processing capacity, GPU memory, RAM, storage capacity, and network connectivity.

**Evidence File:**

<img width="858" height="468" alt="01-workload-requirements" src="https://github.com/user-attachments/assets/30dca255-f9e4-4562-9e35-4bce6235c1c1" />

---

## EV-02 — Adobe Premiere Pro Technical Requirements

**Action Performed:** Reviewed Adobe's official Premiere Pro technical requirements page and identified the recommendations relevant to 4K editing.

**Official Source:**

[Adobe Premiere Pro — Technical Requirements](https://helpx.adobe.com/premiere/desktop/get-started/technical-requirements/adobe-premiere-pro-technical-requirements.html)

**Key Requirements Relevant to This Design:**

Key Requirements Relevant to This Design:

* 32 GB RAM or more for 4K and higher-resolution work.
* 8 GB GPU memory.
* Fast internal SSD storage for the application and cache.
* Additional high-speed storage for media.
* A display resolution of 1920 × 1080 or higher.
* 10 Gigabit Ethernet for 4K shared-storage workflows.

**Technical Significance:** These recommendations establish a reference point for selecting components that meet or exceed the software vendor's guidance for the intended workload.

**Evidence File:**

<img width="590" height="828" alt="02-adobe-premiere-requirements" src="https://github.com/user-attachments/assets/94007e0b-bd27-4273-9d17-a7abee240b35" />

---

## EV-03 — Adobe Storage Recommendations

**Action Performed:** Reviewed Adobe's official storage recommendations to evaluate the separation of application storage, media cache, and active media.

**Official Source:**

[Adobe Premiere — Storage Recommendations](https://helpx.adobe.com/premiere/desktop/get-started/technical-requirements/storage-recommendations.html)

Proposed Storage Design:

| **Storage Component** | **Intended Use** |
|:---:|:---:|
| 1 TB system SSD | Windows, applications, and supporting software |
| 4 TB media SSD | Active source media, project files, and working assets |
| Local media cache | Temporary editing and cache data |
| Company NAS or file server | Approved project packages and shared deliverables |
| Organizational backup platform | Recoverable copies managed under backup and retention policies |

**Technical Significance:** Separating the operating system from active media creates a clearer storage design and supports the use of high-speed local storage for editing. Cache placement and available free space must also be managed as part of the operational workflow.

**Evidence File:**

<img width="844" height="892" alt="03-adobe-storage-recommendations" src="https://github.com/user-attachments/assets/06a38024-c5a4-4c3c-9845-d6b9befe3b33" />

---

## EV-04 — Windows 11 Processor Compatibility

**Action Performed:** Reviewed Microsoft's supported processor documentation for Windows 11 version 25H2 to assess the proposed Intel Core Ultra processor family.

**Official Source:**

[Microsoft Learn — Supported Intel Processors for Windows 11 Version 25H2](https://learn.microsoft.com/en-us/windows-hardware/design/minimum/supported/windows-11-25h2-supported-intel-processors)

**Proposed Configuration:** Intel Core Ultra 7 265K.

**Technical Significance:** Processor support must be considered alongside the operating system release and the motherboard platform. The exact processor model and selected Windows release must be checked against Microsoft's current support information before procurement.

**Evidence File:**

<img width="697" height="881" alt="04-windows-11-processor-support" src="https://github.com/user-attachments/assets/f3130ddf-9cd8-4483-845d-c6faccec1a6a" />

---

## EV-05 — CPU and Motherboard Selection

**Action Performed:** Selected an Intel Core Ultra 7 265K processor and ASUS TUF GAMING Z890-PLUS WIFI motherboard as the proposed platform.

**Official Sources:**

[Intel Core Ultra Desktop Processors](https://www.intel.com/content/www/us/en/products/sku/241063/intel-core-ultra-7-processor-265k-30m-cache-up-to-5-50-ghz/specifications.html)

[ASUS TUF GAMING Z890-PLUS WIFI — Official Specifications](https://www.asus.com/motherboards-components/motherboards/tuf-gaming/tuf-gaming-z890-plus-wifi/techspec/)

**Proposed Configuration:**

* CPU: Intel Core Ultra 7 265K.
* Motherboard: ASUS TUF GAMING Z890-PLUS WIFI.
* Memory: 64 GB DDR5.
* Storage expansion: M.2 NVMe SSDs.

**Technical Significance:** The selected platform is intended to provide modern desktop processing capability, memory capacity, and storage expansion for a dedicated editing workstation.

The motherboard's specifications must be checked for processor support, firmware requirements, memory compatibility, M.2 allocation, PCIe expansion, and physical component clearance before purchase.

**Evidence File:**

<img width="542" height="785" alt="05a-cpu-motherboard-specifications" src="https://github.com/user-attachments/assets/cb8365bc-1720-4f57-80b8-d28ab5036dc5" />

<img width="609" height="867" alt="05-cpu-motherboard-specifications" src="https://github.com/user-attachments/assets/f5d24516-5fd6-4dbd-bd6f-9c26e0674589" />

---

## EV-06 — GPU and Memory Selection

**Action Performed:** Selected an NVIDIA GeForce RTX 5070 12 GB graphics card and 64 GB DDR5 RAM for the proposed workstation.

Official Source:

[NVIDIA GeForce RTX 5070 Family](https://www.nvidia.com/en-us/geforce/graphics-cards/50-series/rtx-5070-family/)

**Proposed Configuration:**

* GPU: NVIDIA GeForce RTX 5070, 12 GB.

* Memory: 64 GB DDR5, configured as 2 × 32 GB.

**Technical Significance:** The GPU's 12 GB memory capacity exceeds Adobe's published 8 GB recommendation for 4K and higher-resolution work.

The selected 64 GB RAM configuration exceeds Adobe's published recommendation of 32 GB or more for 4K work. This provides additional memory capacity for demanding projects and multitasking.

The exact graphics card model and memory kit must be selected according to physical dimensions, power requirements, motherboard compatibility, and manufacturer specifications.

**Evidence File:**

<img width="858" height="706" alt="06-gpu-memory-specifications" src="https://github.com/user-attachments/assets/d8896ffb-761c-4bb3-80e7-b23337029b2b" />

---

## EV-07 — Storage Capacity Planning

**Action Performed:** Calculated estimated incoming source-media accumulation using the business requirement of approximately 500 GB per week.

**Calculation: **

```text
Estimated Incoming Media = Weekly Media Volume × Number of Weeks
```

| 
