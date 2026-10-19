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