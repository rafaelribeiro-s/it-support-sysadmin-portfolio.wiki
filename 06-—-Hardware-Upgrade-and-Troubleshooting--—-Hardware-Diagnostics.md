# 📋 Case Study: Workstation Performance Optimization — Hardware Diagnostics, Memory Upgrade & System Maintenance

---

## 🏢 Enterprise Environment Context

* **Company Name:** NexaLog Logistics
* **Industry:** Logistics and Supply Chain Operations
* **Department:** Operations
* **Ticket ID:** `INC-2026-8942`
* **Request Type:** Hardware Diagnostics / Performance Optimization / Multitasking
* **Ticket Priority:** `HIGH`
* **SLA Target:** 4 Hours
* **Ticket Status:** `RESOLVED` / `CLOSED`

---

## 👤 Employee Profile

* **Full Name:** Ricardo Mendes
* **Job Title:** Operations and Process Analyst
* **Department:** Operations
* **Assigned Workstation:** Existing employee workstation
* **Primary Applications:** Microsoft Excel, Microsoft Teams, and Microsoft Edge

The employee's workstation is used for daily operational reporting, spreadsheet analysis, browser-based workflows, and audio/video meetings.

The reported performance problems occur primarily when multiple applications are used simultaneously, particularly when large Microsoft Excel reports are open during Microsoft Teams meetings while multiple browser tabs are active.

---

## 🛠️ IT Support Assignment

* **Assigned Analyst:** IT Support / Help Desk Analyst
* **Role:** IT Support and Hardware Troubleshooting

### Workstation Performance Assessment

Workstation Performance Assessment

IT Support was assigned to investigate severe system slowness and frequent application freezes affecting the employee's daily operational activities.

The assessment focused on identifying hardware limitations, reviewing system resource utilization, performing basic software maintenance, and determining whether a hardware upgrade was necessary.

The investigation addressed the following objectives:

* Collect CPU, RAM, storage, and operating system information.
* Review the workstation's hardware configuration.
* Identify the primary cause of performance degradation during multitasking.
* Compare the available hardware resources with Microsoft 365 and Microsoft Teams requirements.
* Examine RAM and CPU utilization during the reported workload.
* Inspect temporary system directories before maintenance.
* Perform temporary-file and cache cleanup using PowerShell.
* Increase physical RAM capacity to improve multitasking performance.
* Validate resource utilization after the upgrade.
* Compare pre-service and post-service performance indicators.
* Document preventive recommendations for the employee.

The primary technical objective was to distinguish between insufficient hardware resources and unnecessary temporary-file accumulation.

The investigation identified insufficient physical memory as the principal performance constraint. The processor and available storage capacity were not identified as the primary causes of the reported symptoms.

The lab documents a completed troubleshooting and maintenance scenario, including a physical memory upgrade and post-service validation.

---

## 📩 Help Desk Ticket Description

* **Ticket:** `INC-2026-8942`
* **Subject:** Workstation Performance Degradation — RAM Saturation and Application Freezes
* **Priority:** `HIGH`
* **SLA:** 4 Hours
* **Opened:** September 4, 2026 — 09:15
* **Closed:** September 4, 2026 — 11:30

### Reported Issue

> Ricardo Mendes reported severe workstation slowness and frequent system freezes during his daily operational activities.
>
> The issue was particularly noticeable when handling large Microsoft Excel reports while participating in Microsoft Teams audio/video calls and browsing with multiple tabs open in Microsoft Edge.
> 
> IT Support was requested to investigate the workstation's hardware resources, identify the underlying performance limitation, perform appropriate maintenance, and determine whether a hardware upgrade was required.

### Initial Symptoms

* Significant delays when switching between applications.
* Frequent interface freezes during multitasking.
* High physical memory utilization.
* CPU utilization spikes during periods of system instability.
* Reduced responsiveness while Excel, Teams, and Edge were running simultaneously.

### Resolution Summary

The investigation identified a workstation equipped with 4 GB of RAM, which was insufficient for the employee's simultaneous application workload.

IT Support performed temporary-file cleanup and upgraded the installed physical memory from 4 GB to 8 GB.

Post-service observations documented lower RAM utilization relative to installed capacity, more available memory, and improved system responsiveness.

_This ticket represents a simulated enterprise IT support case created for educational and portfolio purposes._

---

## 🎯 Key Technical Objectives for the Lab

The purpose of this lab is to demonstrate a structured IT support workflow for diagnosing and resolving workstation performance issues caused by resource limitations.

The following objectives must be addressed:

1. Document the reported symptoms and business impact.
2. Collect the workstation's CPU, RAM, storage, and operating system information.
3. Compare the installed hardware with the intended application workload.
4. Identify memory saturation as the primary performance constraint.
5. Document the evidence collected through Windows system tools.
6. Inspect temporary directories before performing maintenance.
7. Execute controlled cleanup commands using PowerShell.
8. Upgrade physical RAM from 4 GB to 8 GB.
9. Compare system resource utilization before and after the upgrade.
10. Validate the workstation's responsiveness under the intended multitasking workload.
11. Document preventive recommendations for the employee.
12. Record the final resolution and ticket closure status.

The lab follows a structured troubleshooting workflow:

```text
Incident Report
      ↓
Initial Hardware Inventory
      ↓
Operating System and Application Requirements Review
      ↓
Resource Utilization Analysis
      ↓
Root Cause Identification
      ↓
Temporary File and Cache Maintenance
      ↓
Physical RAM Upgrade
      ↓
Post-Service Validation
      ↓
Before-and-After Performance Comparison
      ↓
Preventive Recommendations
      ↓
Ticket Resolution and Closure
```

The primary technical distinction in this lab is that system maintenance and hardware remediation address different issues.

Temporary-file cleanup supports routine maintenance, but it does not replace additional physical memory when the workload consistently exceeds available RAM.

---

## 🧪 Lab Environment

This lab documents a Windows workstation before and after a performance optimization procedure.

| **Component** | **Initial Configuration** |
|:---:|:---:|
| Company | NexaLog Logistics |
| Ticket ID | `INC-2026-8942` |
| Employee | Ricardo Mendes |
| Job Title | Operations and Process Analyst |
| Operating System | Microsoft Windows 10 Home, Build 19045, 64-bit |
| CPU | AMD Ryzen 7 1700X Eight-Core Processor |
| Reported CPU Configuration | 2 vCPUs at 3.40 GHz |
| Installed RAM | 4.096 MB (4 GB) |
| Storage | 80 GB Virtual SSD |
| Free Space on C: | 71.9 GB |
| Primary Applications | Microsoft Excel, Microsoft Teams, Microsoft Edge |
| Primary Workload | Large spreadsheets, video calls, and multiple browser tabs |
| Initial RAM Utilization | Approximately 3.5 GB (87%–90%) |
| Corrective Hardware Action | RAM upgrade to 8 GB |
| Software Maintenance | Temporary-file and prefetch cleanup |
| Final Ticket Status | `RESOLVED` / `CLOSED` |

### Post-Service Configuration

| **Component** | **Post-Service Configuration** |
|:---:|:---:|
| Operating System | Microsoft Windows 10 Home, Build 19045, 64-bit |
| CPU | AMD Ryzen 7 1700X |
| Installed RAM | 8,192 MB (8 GB) |
| Storage | 80 GB Virtual SSD | 
| Free Space on C: | Initial inventory reported 71,9 GB |
| Primary Applications | Microsoft Excel, Microsoft Teams, Microsoft Edge |
| Observed RAM Usage During Multitasking | Approximately 4.4 GB (55%)
| Observed Available Memory | Approximately 3.6 GB |
| Reported Outcome | Improved responsiveness and elimination of the observed interface freezes |

---

## 🛠️ Implementation & Evidence Documentation

The troubleshooting procedure is organized around hardware inventory, resource utilization analysis, software maintenance, physical memory expansion, and post-service validation.

The initial configuration contained 4 GB of RAM. During the reported multitasking workload, approximately 3.5 GB was in use, leaving limited headroom for additional applications and background processes.

The corrective procedure consisted of two actions:

1. Performing temporary-file and prefetch cleanup using PowerShell.
2. Upgrading physical RAM from 4 GB to 8 GB.

The evidence items below document the inventory, performance symptoms, maintenance procedure, and reported post-service result.

---

## EV-01 — Initial CPU Inventory

**Action Performed:** Collected processor information through the terminal, including the reported CPU model, processor configuration, and clock speed.

**Command:** 

```cmd
wmic cpu get Name, NumberOfCores, MaxClockSpeed
```

**Expected Evidence:** Terminal output showing the processor identification and available processor information.

**Technical Significance:** CPU inventory establishes the processor baseline and helps determine whether processing capacity is a likely contributor to the reported symptoms.

The reported AMD Ryzen 7 1700X at 3.40 GHz was not identified as the primary performance constraint. However, the reported two-vCPU configuration should be verified against the actual environment.

**Evidence File:**

<img width="858" height="449" alt="img-01" src="https://github.com/user-attachments/assets/dd05a632-fe30-48e8-8922-bd21430cdbf0" />

---

## EV-02 — Physical Memory Inventory

**Action Performed:** Collected information about the total amount of installed physical RAM.

**Command:**

```cmd
systeminfo | findstr /C:"Total Physical Memory"
```

**Expected Evidence:** Terminal output showing the workstation's initial installed memory capacity.

**Initial Result:** 4,096 MB (4 GB).

**Technical Significance:** Installed memory capacity was a central diagnostic indicator. Four gigabytes provided limited capacity for simultaneous spreadsheet processing, video conferencing, and browser activity.

The initial memory inventory supported the need to examine actual RAM utilization under the employee's workload.

**Evidence File:**

<img width="858" height="449" alt="img-02" src="https://github.com/user-attachments/assets/baed36b6-7384-4662-b81d-053484d1bc26" />

---

## EV-03 — Logical Drive Capacity and Free Space

**Action Performed:** Collected information about the workstation's logical drives, total capacity, and available free space.

**Command:**

```cmd
wmic logicaldisk get Caption, Size, FreeSpace
```

**Initial Result:**

* Virtual storage capacity: 80 GB.
* Available free space on C:: 71.9 GB.

**Technical Significance:** The reported free space indicates that the system partition was not close to being full at the time of inventory collection.

Although disk capacity alone does not establish storage performance, the available space makes insufficient free capacity an unlikely primary explanation for the reported freezes.

**Evidence File:**

<img width="858" height="449" alt="img-03" src="https://github.com/user-attachments/assets/74da2d04-f734-4223-9be4-a872d881d6fc" />

---

## EV-04 — Physical Storage Device Inventory

**Action Performed:** Collected information about the available physical storage devices, including device identifiers, media type, and reported capacity.

**Command:**

```cmd
powershell "Get-PhysicalDisk | Select-Object DeviceId, MediaType, Size"
````

**Expected Evidence:** Terminal output identifying the available storage devices and their reported characteristics.

**Technical Significance:** Identifying the storage device helps distinguish capacity limitations from potential storage-related bottlenecks.

The recorded environment describes an 80 GB virtual SSD. Because the device is presented as virtual storage, its underlying physical storage characteristics and actual performance cannot be conclusively established from capacity information alone.

**Evidence File:**

<img width="858" height="449" alt="img-04" src="https://github.com/user-attachments/assets/91211bfc-e266-400e-8a24-ecd6ca07f975" />

---

## EV-05 — Operating System Inventory

**Action Performed:** Collected the operating system name and version installed on the workstation.

**Command:**

```cmd
systeminfo | findstr /B /C:"OS Name" /C:"OS Version"
```

**Action Performed:** Collected the operating system name and version installed on the workstation.

**Initial Result:** Microsoft Windows 10 Home, Build 19045, 64-bit.

**Technical Significance:** Operating system identification establishes the software baseline for compatibility checks, maintenance procedures, and support documentation.

Windows 10 Home Build 19045 corresponds to Windows 10 version 22H2. Standard Windows 10 support ended on October 14, 2025, so the operating system's lifecycle and any applicable extended security arrangements should be reviewed separately from the performance incident.

**Evidence File:**

<img width="858" height="449" alt="img-05" src="https://github.com/user-attachments/assets/8ec06005-32d1-484f-9a25-7bf454fdc962" />

---

## EV-06 — Task Manager Resource Utilization

Comparing the data extracted from the terminal with [Microsoft's official documentation for Microsoft 365 and Microsofft Teams](https://support.microsoft.com/en-us/office/system-requirements/system-requirements-for-microsoft-365-for-business-education-and-government-use)

* **Processor and Storage:** The CPU (Ryzen 7 at 3.40 GHz) and available disk space (71.9 GB free) are well above the minimum requirements, ruling out these components as primary causes of the system slowness.

* **RAM:** The system has 4 G of RAM, which is exactly the minimum requirement for running Windows 10 and Microsoft 365 independently. When video calls in Teams are performed simultaneously with spreadsheets and the Microsoft Edge browser, physical memory reaches 100% utilization, forcing the system to rely on disk paging and resulting in system freezes.

**Action Performed:** Examined Windows Task Manager while the workstation was experiencing the reported multitasking workload.

**Observed Conditions:**

* Installed RAM: 4.0 GB.
* Memory consumption: approximately 3.5 GB.
* Reported memory utilization: approximately 87%–90%.
* Workload: approximately 10 browser tabs and multiple running applications.
* CPU utilization: intermittent spikes during periods of reduced responsiveness.

**Technical Significance:** High memory utilization left limited capacity for additional application allocations and background processes.

When available physical memory becomes insufficient, Windows may need to retrieve memory pages from storage more frequently. This can increase latency and contribute to reduced responsiveness.

The screenshots support the conclusion that memory pressure was present. They do not, by themselves, establish that paging was the sole cause of every CPU spike or interface freeze.

**Evidence Files:**

<img width="858" height="644" alt="img-06" src="https://github.com/user-attachments/assets/5d093201-8e3e-4f96-85db-62a538af075e" />

<img width="858" height="644" alt="img-07" src="https://github.com/user-attachments/assets/f68371a3-0112-4b4f-bd7e-5346f13e68c9" />
