# 📋 Case Study: Disk Management & Storage Partitioning — Disk Management, Partitioning, File Systems, and Storage Validation

---

## 🏢 Enterprise Environment Context

* **Company Name:** NexaCorp Solutions Ltd.
* **Industry:** IT Services and Digital Operations
* **Ticket ID:** `SR-807014`
* **Department:** IT Support & Systems Administration
* **Requester:** IT Support Department

### Business Context

NexaCorp Solutions Ltd. requires a standardized approach to managing removable storage devices used by its IT Support and Systems Administration team. A single USB flash drive currently stores multiple categories of files in one undifferentiated volume, making storage organization, file identification, and capacity management less convenient.

To improve organization and simplify routine support activities, the IT Support department has requested that the existing USB flash drive be reorganized into separate volumes dedicated to images and videos, application-related files, and documents.

The storage configuration must provide clearly identifiable volumes, appropriate file systems, and a logical allocation of the available capacity. The implementation must also follow basic data-protection practices to prevent accidental modification of the wrong storage device or unintended data loss.

This case study represents a simulated enterprise IT support assignment created for educational and portfolio purposes. It does not represent an actual production change or a real corporate service request.

---

## 👤 Employee Profile

* **Full Name:** Rafael Ribeiro
* **Username:** `r.ribeiro`
* **Employee ID:** Not assigned
* **Job Title:**  IT Support & Systems Administrator
* **Department:** IT Support & System Administration
* **Assigned Workstation:** Windows 11 workstation

---

## 🛠️ IT Support Assignment

* **Asigned Analyst:** Rafael Ribeiro
* **Role:** IT Support & Systems Administrator
* **Assignment Type:** Removable Storage Configuration and Validation
* **Ticket Reference:** `SR-80715`

### Assignment Description

The assigned technician must inspect the existing USB flash drive, verify its identity and reported capacity, and assess its current partition and volume configuration before making any changes.

The existing storage layout consists of a single **FAT32** volume assigned the drive letter **E:** and labeled `FLASH_DISK`. The device is identified as a **SanDisk Ultra USB 3.0 flash drive** with an advertised capacity of **32 GB** and a Windows-reported capacity of **28.64 GB**.

The technician is responsible for developing and implementing a three-volume storage layout that separates the following categories:

* Images and videos.
* Application installers and related application files.
* Documents and technical reference materials.

The assignment includes the following responsibilities:

1. Verify the physical device model, disk number, reported capacity, and current online status.
2. Inspect the existing partition, volume label, drive letter, file system, and reported health status.
3. Confirm that the requester has authorized the reconfiguration and that no existing files need to be retained.
4. Determine an appropriate partition layout based on the available capacity and the intended file categories.
5. Select suitable file systems and document the technical reasoning behind each choice.
6. Create the planned partitions and format the resulting volumes using Windows storage-management tools.
7. Assign descriptive volume labels and verify drive-letter assignments.
8. Confirm that the resulting volumes are visible and accessible through Windows.
9. Validate the reported capacities, file systems, partition status, and final disk configuration.
10. Capture and organize evidence documenting the initial assessment, implementation process, and final state.

All destructive operations must be preceded by a final verification of the target device. The technician must not rely solely on a disk number or drive letter because these identifiers can change when storage devices are connected or disconnected.

The implementation must be limited to the designated removable USB device. The workstation's internal system disk and any other connected storage devices must remain unaffected.

---

## 📩 Help Desk Ticket Description

* **Ticket:** `SR-807014`
* **Subject:** torage Configuration — Removable Media Partitioning and Volume Validation
* **Priority:** Normal

### Request

> The IT Support department requires the reconfiguration of a removable USB flash drive currently used to store miscellaneous technical files.
> 
> The existing storage volume must be reorganized into three separate volumes dedicated to images and videos, application-related files, and documents. Each volume must have a descriptive label and a file system appropriate for its intended purpose.
> 
> IT Support must inspect the existing storage configuration, confirm the available capacity, and prepare a partitioning plan before modifying the device.
> 
> The technician must verify that the existing contents do not require preservation, implement the approved storage layout, and validate the resulting volumes using Windows storage-management tools.
> 
> The procedure must include data-protection precautions, capacity and file-system validation, and evidence documenting the initial state, implementation steps, and final configuration.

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

The storage reconfiguration will be performed on the designated SanDisk Ultra USB 3.0 flash drive using Windows Disk Management. The implementation must follow a controlled sequence that begins with device identification and initial-state verification and ends with validation of the resulting volumes.

The procedure is designed to ensure that storage modifications are performed only on the intended device and that the final configuration can be verified against the original requirements.

---

## EV-01 — Accessing Windows Disk Management

**Action Performed:** Opened the Windows Run dialog using `Win + R` and launched **Disk Management** using the appropriate Windows command. The Disk Management console was then opened to inspect the storage devices connected to the Windows 11 workstation.

**Observed Result:** The Run dialog was used to initiate the storage-management utility, and the Disk Management console opened successfully. The console provides the interface required to inspect the connected disks, partitions, volumes, and their reported storage configuration.

**Technical Significance:** This step establishes access to the built-in Windows storage-management interface before any changes are made. It provides the starting point for identifying the designated USB flash drive, reviewing its initial configuration, and planning the subsequent partitioning operations.

**Evidence Files:**

<img width="858" height="644" alt="01-run-dialog-disk-management" src="https://github.com/user-attachments/assets/979894a7-c75a-4674-baf4-c1188e583a65" />


<img width="629" height="499" alt="02-disk-management-initial-overview" src="https://github.com/user-attachments/assets/b01ad425-450b-4bfb-a2f1-14c5359310c6" />

---

## EV 02 — USB Device Identification and Initial Storage Assessment

**Action Performed:** Inspected the connected storage devices in Windows Disk Management and identified the SanDisk Ultra USB 3.0 flash drive by its removable-device classification, reported capacity, disk number, and existing volume configuration.

**Observed Result:** The target USB flash drive was identified with the following initial configuration:

* **Disk Number:** Disk 1
* **Device Type:** Removable
* **Reported Capacity:** 28.64 GB
* **Disk Status:** Online
* **Volume Label:** FLASH_DISK
* **Drive Letter:** E:
* **File System:** FAT32
* **Volume Capacity:** 28.64 GB
* **Volume Status:** Healthy
* **Partition Type:** Primary Partition

The device is currently configured with a single `FAT32` primary partition occupying the reported disk capacity.

**Technical Significance:** Identifying the correct physical storage device and documenting its initial configuration establishes the baseline for the planned partitioning operation. Confirming the disk number, removable-device classification, reported capacity, and existing volume details helps reduce the risk of accidentally modifying the workstation's internal storage or another connected device.

The reported capacity of 28.64 GB will be used as the preliminary reference for partition planning. The target device must be verified again immediately before any destructive storage operation.

**Evidence File:**

<img width="750" height="260" alt="03-usb-device-identification-initial-state" src="https://github.com/user-attachments/assets/d1efe9a0-6fc2-4e71-a5ae-1fc610044b3a" />

---

## EV 03: Data Preservation and Pre-Modification Safety Verification

**Action Performed:** Opened File Explorer and inspected the storage devices listed under `This PC` to assess the available capacity of the designated USB flash drive before modifying its existing partition configuration.

**Observed Result:** The following storage devices were displayed:

* **Local Disk (C:):** 47.9 GB free of 78.9 GB.
* **CD Drive (D:):** CENA_X64FREE_EN-US_DV9, with 0 bytes free of 6.60 GB.
* **FLASH_DISK (E:):** 28.6 GB free of 28.6 GB.

The USB volume reports its entire displayed capacity as free space, indicating that no storage space is currently occupied by files according to File Explorer.

**Technical Significance:** This check provides supporting evidence that the USB volume has no reported space usage before the planned reconfiguration. It also helps distinguish the removable USB volume from the workstation's system drive and the virtual optical drive.

The capacity display alone does not prove that the device contains no hidden or otherwise inaccessible data. The requester’s confirmation that no files need to be retained, together with the target-device verification in Disk Management, must therefore remain part of the pre-modification safety assessment.

**Evidence File:**

<img width="784" height="591" alt="04-this-pc-usb-storage-capacity-verification" src="https://github.com/user-attachments/assets/6e6a89b6-365f-427d-99be-818f20a3d400" />

---

## EV 04 — Existing Volume Deletion and Unallocated Space Verification

**Action Performed:** Opened Windows Disk Management, selected the existing volume on the verified SanDisk Ultra USB 3.0 flash drive (Disk 1), and initiated the **Delete Volume** operation. Reviewed the confirmation dialog before proceeding with the deletion.

**Observed Result:** The existing `FLASH_DISK (E:)` volume was successfully deleted. Windows Disk Management subsequently displayed `Disk 1` with `28.64 GB Unallocated`, confirming that the previously allocated partition space was released and is available for the planned partitioning operation.

**Technical Significance:** Removing the existing volume establishes an unallocated storage area from which the new partition layout can be created. Verifying the resulting disk state confirms that the previous volume is no longer present and that the expected capacity is available for the next implementation phase.

The operation was performed on the designated removable USB device. The disk identity and capacity must continue to be verified before subsequent storage modifications.

**Evidence Files:**

<img width="752" height="595" alt="05-delete-volume-context-menu" src="https://github.com/user-attachments/assets/f2024fa1-a938-42d4-9475-2d8c1930fda4" />

<img width="752" height="595" alt="06-delete-simple-volume-confirmation" src="https://github.com/user-attachments/assets/9107f93e-9aba-4939-826d-ede5b7525808" />

<img width="752" height="595" alt="07-disk-1-unallocated-space" src="https://github.com/user-attachments/assets/b4fbf247-9c3f-4cc4-b59a-dbb60333c448" />

---

## EV 05: Partition Planning and New Simple Volume Creation

**Action Performed:** Developed a three-volume partitioning plan for the SanDisk Ultra USB 3.0 flash drive based on its advertised capacity of 32 GB and the storage capacity reported by Windows. Although Windows displays a capacity of 28.64 GB, the New Simple Volume Wizard indicates a maximum available disk space of 29,326 MB. The partitioning plan was therefore adjusted to reflect the capacity available during volume creation, resulting in three dedicated volumes for media files, application-related files, and technical documentation.

### Planned Storage Configuration:

| **Volume** | **Intended Purpose** | **Allocation** | **Approximate Size** | **File System** |
|:---:|:---:|:---:|:---:|:---:|
| Images & Videos | Photographs, videos, screen recordings, and visual evidence | 50% | 14.32 GB | exFAT |
| Applications | Installers, portable utilities, diagnostic tools, and software packages | 31.25% | 9.84 GB | NTFS |
| Documents | PDFs, office documents, spreadsheets, presentations, and technical reports | 18.75% | 4.48 GB | NTFS |
| **Total** | **Three-volume storage configuration** | **100%** | **28.64 GB** | **—** |

**Technical Significance:** Dividing the USB storage into three dedicated volumes provides a structured approach to removable-media organization. The `MEDIA (M:)` volume is allocated the largest share of storage to accommodate potentially large video files, photographs, and screen recordings. The `APPLICATIONS (A:)` volume provides dedicated space for software installers, portable utilities, and diagnostic tools, while the `DOCUMENTS (F:)` volume is intended for technical references, reports, and office files.

The selected file systems reflect the intended Windows-oriented workflow. exFAT supports large files and cross-platform removable-storage use, making it suitable for the MEDIA volume. NTFS provides Windows-specific file-system features suitable for the APPLICATIONS and DOCUMENTS volumes.

The partition sizes were adjusted according to the maximum disk space reported by the New Simple Volume Wizard, which displays 29,326 MB, rather than relying solely on the capacity displayed in the Disk Management overview. The resulting allocation consists of 14.32 GB for **MEDIA (M:)**, 9.84 GB for **APPLICATIONS (A:)**, and 4.48 GB for **DOCUMENTS (F:)**. Minor differences between displayed capacities and calculated sizes may result from unit conversion, partition alignment, file-system overhead, and the way Windows reports storage capacity.

**Evidence File:**

<img width="752" height="595" alt="08-new-simple-context-menu" src="https://github.com/user-attachments/assets/ed6df502-210f-414a-9a44-8941d6a857f7" />

<img width="497" height="391" alt="09-new-simple-volume-partition" src="https://github.com/user-attachments/assets/3532e17a-c306-4ef4-acf3-9b033a5e8a42" />

<img width="497" height="391" alt="10-new-simple-volume-drive-letter" src="https://github.com/user-attachments/assets/d06a18de-5e4a-4231-a024-5b2cc3a08b19" />

<img width="497" height="391" alt="11-new-simple-volume-format-partition" src="https://github.com/user-attachments/assets/7fd23c4f-f909-4b0e-b297-d3dd60cd7398" />

<img width="497" height="391" alt="12-completing-new-simple-volume" src="https://github.com/user-attachments/assets/102ce6ce-c9d7-48be-b273-7379ed14db33" />

<img width="752" height="595" alt="13-disk-management-disk1-partition" src="https://github.com/user-attachments/assets/6d47d215-0443-47cc-9778-aa1b9d611f01" />

---

## EV 06: Partition Verification in File Explorer

**Action Performed:** Opened File Explorer in Windows 11 and accessed `This PC` to inspect the storage volumes listed under `Devices and drives`. The USB flash drive was examined to verify that the three volumes created during the partitioning process were displayed and accessible through File Explorer.

**Observed Result:** The `Devices and drives` section displayed the available storage volumes associated with the USB flash drive. The partition labels, drive letters, and reported capacities were visually inspected to confirm that the device reflected the intended three-volume configuration:

- **MEDIA:** Dedicated to photographs, videos, screen recordings, and visual evidence.
- **APPLICATIONS:** Dedicated to software installers, portable utilities, diagnostic tools, and related application files.
- **DOCUMENTS:** Dedicated to technical documentation, PDFs, office files, spreadsheets, and reports.

The displayed volume information provides visual confirmation of the partition configuration presented by Windows. The actual drive letters and capacity values correspond to those visible in the captured screenshot.

**Technical Significance:** This verification provides supporting evidence that the three volumes created during the partitioning process are recognized by Windows 11 and are visible in File Explorer under `This PC`. It confirms that the volumes are presented as separate storage locations, facilitating access to and organization of files according to their intended purposes.

Although File Explorer confirms the visibility of the volumes and displays their reported capacities, it does not independently verify the underlying partition boundaries or confirm that each volume uses its intended file system. These details can be further validated through Disk Management or the volume properties, if required.

**Evidence File:**

<img width="784" height="591" alt="14-thispc-devices-and-drives-partition" src="https://github.com/user-attachments/assets/d627a364-5077-41e7-b14f-2008b796c243" />

