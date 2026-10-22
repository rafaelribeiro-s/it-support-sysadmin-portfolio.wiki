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

---

## 🛠️ Troubleshooting

he troubleshooting process for this lab focused on identifying the correct removable storage device, validating the available disk capacity, managing the existing volume, and confirming that the resulting storage layout matched the intended configuration.

The documented workflow emphasized data-protection precautions, verification of the target disk before destructive operations, and the distinction between volume visibility and full storage validation.

### 1. Reconciling the Advertised and Windows-Reported Storage Capacity

**Issue:** The SanDisk Ultra USB 3.0 flash drive was advertised as a 32 GB device, while Windows Disk Management reported approximately 28.64 GB. During partition creation, the New Simple Volume Wizard displayed a maximum available size of 29,326 MB.

**Investigation:** The storage capacity was reviewed at different stages of the workflow. The advertised capacity, the disk capacity reported by Disk Management, and the maximum size available in the volume creation wizard were recorded as separate measurements.

Storage manufacturers generally advertise capacity using decimal units, whereas Windows interfaces may display capacity using different unit conventions and rounding. The wizard's maximum available size may also reflect the particular unallocated extent available for partition creation.

**Resolution:** The partition plan was based on the maximum available capacity displayed by the volume creation wizard rather than assuming that the advertised 32 GB would be available for allocation. The proposed volumes were assigned separate sizes for media, application-related files, and documentation.

**Result:** The partitioning workflow proceeded using the capacity reported as available by Windows. The final disk and volume sizes should be compared against the actual Disk Management and File Explorer evidence to confirm the resulting allocation.

**Technical Significance:** Understanding capacity reporting helps prevent partition plans from exceeding the available storage. It also improves documentation accuracy by distinguishing manufacturer-advertised capacity from Windows-reported capacity and allocated volume size.

**Related Evidence:** `EV-02`, `EV-04`, `EV-05`, `EV-06`

**Resolution Status:** `CAPACITY BASIS DOCUMENTED`

### 2. Preventing Accidental Modification of the Wrong Disk

**Issue:** Disk Management displayed multiple storage devices, including the workstation's internal system drive, a virtual optical drive, and the designated removable USB flash drive. Selecting the wrong disk during a destructive operation could result in unintended data loss.

**Investigation:** The target device was identified using its removable-device classification, reported capacity, disk number, existing volume label, drive letter, and initial partition configuration. File Explorer was also used to review the storage devices and available capacity before the existing volume was deleted.

**Resolution:** The designated SanDisk Ultra USB 3.0 flash drive was identified as Disk 1, with the initial volume FLASH_DISK (E:). The documented workflow included checking the device identity and confirming that the existing contents did not need to be retained before deleting the volume.

**Result:** The existing volume was deleted from the designated USB device, and Disk Management subsequently displayed 28.64 GB Unallocated, according to the documented observation.

**Security Significance:** Disk numbers and drive letters are not sufficient identifiers on their own because they can change as devices are connected or disconnected. Cross-checking the device characteristics and visible volume information reduces the risk of modifying the wrong storage device.

**Related Evidence:** `EV-02`, `EV-03`, `EV-04`

**Resolution Status:** `TARGET IDENTIFICATION AND PRE-MODIFICATION CHECK DOCUMENTED`

### 3. Managing the Transition from an Existing Volume to Unallocated Space

**Issue:** The USB flash drive initially contained a single FAT32 primary partition labeled FLASH_DISK and assigned the drive letter `E:`. The existing layout did not provide separate volumes for the requested data categories.

**Investigation:** The initial partition configuration was inspected in Disk Management. Before proceeding, the documented workflow accounted for the requester's confirmation that the existing files did not need to be preserved.

**Resolution:** The existing volume was deleted from the verified target device. Disk Management was then inspected to confirm that the previous volume had been removed and that the available space was displayed as unallocated.

**Result:** The documented result was an unallocated storage area of approximately 28.64 GB, ready for the creation of the planned volumes.

**Technical Significance:** Unallocated space provides the basis for creating a new partition layout. Verifying this intermediate state helps distinguish successful volume removal from an incomplete or incorrectly targeted operation.

Deleting a volume is destructive and must not be treated as a routine cleanup step without authorization and appropriate data-preservation checks.

**Related Evidence:** `EV-02`, `EV-03`, `EV-04`

**Resolution Status:** `UNALLOCATED SPACE OBSERVED`

### 4. Allocating Capacity Across Three Volumes

**Issue:** The available USB capacity had to be divided among three separate storage categories without exceeding the space available in the New Simple Volume Wizard.

**Investigation:** A partition plan was developed for MEDIA, APPLICATIONS, and DOCUMENTS. The plan allocated the largest share to media files, followed by application-related files and technical documentation.

**Resolution:** The documented target layout was:

| **Volume** | **Intended Purpose** | **Planned Sized** | **File System** |
|:---:|:---:|:---:|:---:|
| MEDIA (M:) | Images, videos, and screen recordings | 14.32 GB | exFAT |
| APPLICATIONS (A:) | Installers, portable utilities, and diagnostic tools | 9.84 GB | NTFS |
| DOCUMENTS (F:) | PDFs, office files, and technical reports | 4.48 GB | NTFS |

The New Simple Volume Wizard was used to configure the volumes according to the documented implementation process.

**Result:** The implementation documentation describes the creation of three volumes and the subsequent inspection of the resulting storage locations in File Explorer. The final file systems, drive letters, and sizes should be considered verified only to the extent that they are visible in the captured evidence.

**Technical Significance:** Partition planning requires balancing the intended workloads against available capacity. Separate volumes improve organizational clarity, although they do not increase the device's total capacity or independently protect files against physical device failure.

**Related Evidence:** `EV-05`, `EV-06`

**Resolution Status:** `THREE-VOLUME LAYOUT DOCUMENTED`

### 5. Validating Volume Visibility and Configuration

**Issue:** Creating partitions and formatting volumes does not, by itself, establish that every final configuration requirement has been verified.

**Investigation:** File Explorer was opened at This PC to inspect the storage volumes associated with the USB flash drive. The documented checks included the volume labels, drive letters, and displayed capacities.

**Resolution:** The resulting storage locations were reviewed in File Explorer to assess whether Windows presented the three intended categories as separate volumes. Disk Management or volume properties can provide additional confirmation of the underlying partition configuration and file systems.

**Technical Significance:** Validation should distinguish between three separate outcomes:

* **Visibility:** Windows displays the expected volumes.
* **Configuration:** The labels, drive letters, capacities, and file systems match the plan.
* **Accessibility:** The volumes can be opened and used for their intended file operations.

These outcomes are related but are not interchangeable. A volume can appear in File Explorer while still requiring additional checks before its complete configuration can be considered verified.

**Related Evidence:** `EV-05`, `EV-06`

**Resolution Status: `VOLUME VISIBILITY DOCUMENTED; FULL CONFIGURATION VALIDATION DEPENDS ON CAPTURED DETAILS`

### Troubleshooting Summary

The documented workflow addressed the main operational risks associated with removable-storage partitioning: interpreting capacity information, identifying the correct physical device, confirming the data-preservation requirements, managing the existing volume, allocating available space, and inspecting the resulting storage locations.

The key lesson is that successful partition creation and complete configuration validation are different milestones. A reliable storage-management procedure requires both the correct implementation and sufficient evidence to demonstrate that the resulting configuration meets the requirements.

---

## 🧠 Lessons Learned

This lab reinforced several practical concepts related to Windows 11 storage administration, partition planning, file-system selection, removable-media management, and configuration validation.

###  1. Correct Device Identification Must Precede Destructive Operations

Deleting a volume or reconfiguring partitions can make existing data inaccessible. Consequently, device identification must be completed before making storage changes.

In this lab, the target device was identified using its reported capacity, removable-device classification, disk number, volume label, and drive letter. Reviewing these characteristics together provided a stronger basis for identifying the intended USB flash drive than relying on a single identifier.

The requester’s confirmation that existing files did not need to be retained was also an important prerequisite.

**Key takeaway:** Verify the target device and data-preservation requirements immediately before destructive operations, not just at the beginning of the procedure.

### 2. Storage Capacity Must Be Interpreted Correctly

The manufacturer's advertised capacity of 32 GB and Windows' reported capacity of approximately 28.64 GB are not necessarily contradictory.

Manufacturers generally express capacity in decimal gigabytes, while operating-system interfaces can use different unit conventions and display rounded values. In addition, the amount of space available for a new volume depends on the actual unallocated extent.

The New Simple Volume Wizard displayed a maximum available size of 29,326 MB. Recording this value separately from the advertised capacity and Disk Management overview helped establish the basis for the partition plan.

**Key takeaway:** Use the capacity available during implementation as the allocation reference, and document the units and measurement source to avoid misleading comparisons.

### 3. Partition Planning Should Reflect the Intended Workload

Dividing a removable storage device into dedicated volumes can make files easier to organize and identify.

The planned MEDIA volume received the largest allocation because video files and screen recordings can consume substantial storage. APPLICATIONS was intended for installers and utilities, while DOCUMENTS was reserved for technical references and office files.

The allocation represents a practical starting point for the simulated requirements. Actual usage should be monitored because the distribution of files may change over time.

**Key takeaway:** Partition sizes should reflect expected workloads, available capacity, and anticipated future use rather than arbitrary equal divisions.

### 4. File-System Selection Depends on Compatibility and Requirements

The lab selected exFAT for media storage and NTFS for application-related files and documents.

exFAT is useful for removable storage that may be accessed by different operating systems and supports large files. NTFS provides Windows-oriented features, including permissions and other file-system capabilities, that may be relevant to particular administrative workflows.

However, a dedicated NTFS volume does not automatically make an application portable or guarantee that it will run from a USB drive. Software compatibility, dependencies, permissions, and execution requirements must also be considered.

Similarly, using NTFS for documents does not replace a backup strategy or automatically protect against physical device failure.

**Key takeaway:** Choose a file system according to the intended workload, interoperability requirements, and features actually needed.

### 5. Separate Volumes Improve Organization but Do Not Create Additional Capacity

The three-volume layout separates media, application-related files, and documents into identifiable storage locations.

This arrangement can make file placement more predictable and help users recognize the intended purpose of each volume. However, all three volumes still depend on the same physical USB flash drive.

If the device fails or is lost, all three volumes may become unavailable simultaneously. Partitioning therefore provides logical organization, not physical redundancy or an independent backup.

**Key takeaway:** Use partitions for logical separation, and use appropriate backups when data availability and recovery are important.

### 6. Drive Letters and Labels Improve Usability but Can Change

Descriptive volume labels such as MEDIA, APPLICATIONS, and DOCUMENTS make the storage layout easier to understand than a generic label.

Drive letters also provide convenient access paths in Windows. However, Windows may assign different letters when removable devices are connected to another computer or when letter conflicts occur.

For this reason, descriptive labels should be used alongside other identification methods, and documentation should distinguish the intended drive letters from those actually observed during validation.

Key takeaway: Treat volume labels as useful organizational identifiers and drive letters as potentially changeable access assignments.

### 7. Implementation Evidence Must Match the Claims Being Made

The evidence in this lab documents the initial storage configuration, the deletion of the original volume, the unallocated disk state, the volume-creation workflow, and the resulting File Explorer view.

These stages provide a useful implementation record. However, different tools expose different information. File Explorer is useful for confirming volume visibility and displayed capacity, while Disk Management and volume properties are more appropriate for checking partition layout and file-system details.

If the final evidence does not clearly show all required properties, additional validation should be performed rather than assuming that the configuration matches the plan.

**Key takeaway:** A technical claim should be supported by evidence that directly demonstrates the property being claimed.

### 8. Capacity Allocation Should Be Reconciled Before Declaring Success

The three planned sizes are documented as 14.32 GB, 9.84 GB, and 4.48 GB. These rounded figures total 28.64 GB, but the New Simple Volume Wizard reported 29,326 MB as its maximum available space.

These figures should not be assumed to describe exactly the same measurement basis. The final volume sizes should be taken from the actual Windows results, with units and rounding handled consistently.

If the displayed final values differ from the plan, the discrepancy should be documented and explained.

**Key takeaway:** Reconcile planned allocations with actual results before reporting that all capacity requirements have been met.

### Key Takeaway

Effective disk management involves more than creating partitions. It requires accurate device identification, safe handling of existing data, deliberate capacity allocation, appropriate file-system selection, and validation supported by observable evidence.

---

## ✅ Final Result

The Disk Management & Storage Partitioning lab documented the reconfiguration of a SanDisk Ultra USB 3.0 flash drive on a Windows 11 workstation.

The original storage layout consisted of a single FAT32 primary partition labeled FLASH_DISK and assigned the drive letter `E:`. The documented implementation process removed the original volume, confirmed the resulting unallocated storage area, and used Windows Disk Management to create a planned three-volume layout for media files, application-related files, and technical documentation.

### Storage Configuration Summary

| **Requirement** | **Documented Result** | **Status** |
|:---:|:---:|:---:|
| Target USB identification | SanDisk Ultra USB 3.0 identified as Disk 1 | `PASS` |
| Initial storage assessment | Original FAT32 volume and capacity documented | `PASS` |
| Data-preservation assessment | Existing data preservation requirements addressed before deletion | `PASS` |
| Existing volume removal | Original FLASH_DISK (E:) volume deleted | `PASS`|
| Unallocated space verification | Unallocated storage displayed in Disk Management | `PASS` |
| Three-volume partition layout | Three partitions displayed in Disk Management | `PASS` |
| File-system configuration | exFAT and NTFS displayed in Disk Management | `PASS` |
| Volume labels and drive letters | Final volume names and assigned letters displayed | `PASS` |
| Volume visibility | Three separate volumes displayed in File Explorer | `PASS` |
| Storage capacity validation | Final displayed capacities documented in the screenshots | `PASS` |

### Final Assessment

The documented workflow demonstrates the principal stages of a removable-storage reconfiguration task: inspecting the initial device, assessing data-preservation requirements, deleting the existing volume, reviewing unallocated space, planning a new partition layout, and inspecting the resulting volumes.

The intended final configuration consists of three logical volumes:

* **MEDIA (M:)** — photographs, videos, screen recordings, and visual evidence.
* **APPLICATIONS (A:)** — application installers, portable utilities, and diagnostic tools.
* **DOCUMENTS (F:)** — technical references, PDFs, office documents, and reports.

The written evidence indicates that the three-volume layout was presented in File Explorer. To substantiate a complete pass against all technical objectives, the final Disk Management view or the individual volume properties should also confirm the actual sizes, drive letters, labels, file systems, and reported health status.

This distinction preserves the integrity of the lab documentation: the implementation steps can be documented as completed where supported by the recorded observations, while properties that are not independently established remain identified as requiring verification.

### Overall Lab Status

`DISK MANAGEMENT AND THREE-VOLUME PARTITIONING — IMPLEMENTATION DOCUMENTED; FINAL CONFIGURATION VALIDATION REQUIRED`

The lab demonstrates a structured Windows storage-management workflow and highlights the importance of data protection, deliberate partition planning, appropriate file-system selection, and evidence-based validation.