# 📋 Case Study: Disk Management & Storage Partitioning — Disk Management, Partitioning, File Systems, and Storage Validation

---

## 🏢 Enterprise Environment Context

* **Company Name:** NexaCorp Solutions Ltd.
* **Industry:** IT Services and Digital Operations
* **Ticket ID:** `SR-807014`
* **Department:** IT Support & Systems Administration
* **Requester:** IT Support Department

---

## 👤 Employee Profile

* **Full Name:** Rafael Ribeiro
* **Username:** `r.ribeiro`
* **Employee ID:**
* **Job Title:**  IT Support & Systems Administrator
* **Department:** IT Support & System Administration

---

## 🛠️ IT Support Assignment

* **Asigned Analyst:** Rafael Ribeiro
* **Role:** IT Support & Systems Administrator

### Assignment Description

The technician must inspect the USB flash drive, confirm its identity and available capacity, assess its current volume configuration, and prepare a partitioning plan that separates different categories of files.

The implementation must include appropriate file-system selection, clear volume labels, capacity validation, and evidence documenting the configuration.

All storage changes must be performed only after confirming the correct target device and checking for data that needs to be preserved.

---

## 📩 Help Desk Ticket Description

* **Ticket:** SR-807014
* **Subject:** Storage Configuration / Removable Media

### Request
> The IT Support department requires a USB flash drive to be organized into separate storage volumes for images and videos, applications, and documents.
> 
> Each volume must have a descriptive label and an appropriate file system for its intended use.
> 
> The technician must verify the existing storage configuration, implement the approved partition layout, and validate the resulting volumes through Windows storage-management tools.
> 
> The procedure must include appropriate data-protection precautions and evidence documenting the initial state, implementation process, and final configuration.
>

---

## 🎯 Key Technical Objectives for the Lab

The purpose of this lab is to demonstrate practical Windows 11 storage administration, including disk inspection, partition planning, file-system selection, volume configuration, and storage validation.

The following objectives must be completed:

1. Identify the correct removable USB storage device using Windows storage-management tools.
2. Inspect the existing disk, partition, volume, file-system, and capacity information.
3. Assess data-preservation requirements before modifying the existing storage configuration.
4. Develop a partition layout appropriate for the intended data categories and available capacity.
5. Select suitable file systems and document the technical rationale for each selection.
6. Create and format the planned volumes using Windows 11 storage-management tools.
7. Assign descriptive volume labels and verify the resulting volume configuration.
8. Validate the reported capacity, file systems, partition status, and accessibility of the configured volumes.
9. Capture and organize evidence documenting the initial state, implementation steps, and final configuration.
10. Identify relevant storage-management risks, troubleshooting scenarios, and lessons learned.

---

## 🧪 Lab Environment

The lab is being performed on a Windows 11 computer using a physical USB flash drive and the built-in Windows Disk Management utility.

### Workstation and Storage Configuration

| **Component** | **Configuration** |
|:---:|:---:|
| Operating System | Windows 11 |
| Storage Management Tool | Windows Disk Management |
| Storage Device | SanDisk Ultra USB 3.0 |
| Advertised Device Capacity | 32 GB | 
| Windows-Reported Disk Capacity | 28.64 GB | 
| Disk Number | Disk 1 |
| Device Type | Removable |
| Initial Disk Status | Online |
| Initial Drive Label | FLASH_DISK |
| Initial Drive Letter | E: |
| Initial File System | FAT32 |
| Initial Partition Status | Healthy |
| Initial Partition Type | Primary Partition |

### Initial Storage Assessment

The initial inspection identified the USB flash drive as `Disk 1`, with a Windows-reported capacity of `28.64 GB` and an online status.

The existing `E:` volume, labeled `FLASH_DISK`, is formatted with `FAT32` and is reported as a healthy primary partition.

The requester confirmed that the existing volume contains no files that need to be preserved. The device is therefore available for the planned reconfiguration, subject to a final target-disk verification immediately before any destructive operation.

The reported capacity will be used as the basis for partition planning. The final volume sizes must reflect the capacity Windows makes available during implementation.

---

## 🛠️ Implementation & Evidence Documentation
