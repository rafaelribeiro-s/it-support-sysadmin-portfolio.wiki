# 📋 Case Study: Software Deployment & Integrity Verification — Safe and Guided Software Installation

---

## 🏢 Enterprise Environment Context

* **Company Name:** NexaCorp Solutions Ltd.
* **Industry:** Cloud Financial Services
* **Ticket ID:** `INC-804512`
* **Department:** Creative & Brand
* **Requester:** Creative & Brand Operations Team

---

## 👤 Employee Profile

* **Full Name:** Olivia Bennett
* **Username:** `o.bennett`
* **Employee ID:** `NX-9134`
* **Job Title:** Graphic Designer
* **Department:** Creative & Brand
* **Assigned Workstation:** `NX-WS-CRT03`

---

## 🛠️ IT Support Assignment

* **Assigned Analyst:** Rafael Ribeiro
* **Role:** IT Support & Systems Administrator

### Software Request

The employee requires an approved image-editing application for legitimate work-related activities.

The requested software must be deployed using a controlled installation process that follows the organization's endpoint security requirements.

The IT Support team must:

* Obtain the installer from an official and trusted software source.
* Verify the identity and version of the software package.
* Validate the installer integrity using SHA-256.
* Perform an additional malware/security scan before installation.
* Review installation scope and privilege requirements.
* Install only the required software components.
* Validate the application after installation.
* Document the deployment and verification evidence.

The software selected for this lab is **GIMP (GNU Image Manipulation Program)**.

---

## 📩 Help Desk Ticket Description

* **Ticket:** `INC-804512`
* **Subject:** Approved Software Installation — GIMP for Creative & Brand

### Request

> The Creative & Brand team has requested the installation of an approved image-editing application on workstation `NX-WS-CRT03` for Olivia Bennett, a Graphic Designer.
>
> The requested application is GIMP (GNU Image Manipulation Program).
>
> In accordance with the organization's software deployment and endpoint security procedures, the installer must be obtained from an official vendor source and verified before installation.
>
> The IT Support team must validate the installer integrity, perform a security scan, review the installation options, and install only the required software components.
>
> The completed deployment must be validated and documented for audit purposes.

---

## 🎯 Key Technical Objectives for the Lab

The purpose of this lab is to demonstrate a controlled and security-conscious software deployment process on a Windows endpoint.

The following objectives must be completed:

1. Obtain the approved GIMP installer from the official GIMP distribution source.
2. Record the installer filename, version, architecture, and file size.
3. Calculate the installer's SHA-256 hash using Windows tooling.
4. Compare the calculated hash against the vendor-published SHA-256 value.
5. Perform an additional malware/security scan of the installer.
6. Review the software installation scope before deployment.
7. Review the software license agreement.
8. Select only the required installation components.
9. Complete the software installation.
10. Verify that the application was installed successfully.
11. Document the security verification and deployment evidence.
12. Record troubleshooting activities and lessons learned.

---

## 🛠️ Implementation & Evidence Documentation

The software deployment was performed on workstation `NX-WS-CRT03` using the standard user account `o.bennett`.

The implementation followed a controlled software deployment workflow:

```text
Workstation & User Validation
        ↓ 
Trusted Software Source
        ↓ 
Installer Acquisition
        ↓ 
SHA-256 Integrity Verification
        ↓ 
Malware Security Screening
        ↓
Installation Scope Review
        ↓
License & Installation Options
        ↓
Component Selection
        ↓
Installation
        ↓
Post-Installation Validation
```
The following evidence documents the implementation from the initial workstation and user validation through successful execution of GIMP 3.2.6.

---

## EV-01 — Workstation and User Identity

The workstation identity and active user session were validated before beginning the software deployment.

The following Windows commands were executed:

```cmd
hostname
whoami
```
Observed results:

```text
hostname
NX-WS-CRT03

whoami
nx-ws-crt-03\o.bennett
```
The results confirm that the lab was performed on workstation `NX-WS-CRT03` using the `o.bennett` account assigned to Olivia Bennett.

**Evidence File:**

<img width="858" height="512" alt="01-baseline-workstation-and-user" src="https://github.com/user-attachments/assets/d1d32f30-c803-497f-b3a7-6e9f5afe25a3" />

**Validation Result:** `PASS`

---

## EV-02 — Test User Account and Local Group Membership

The `o.bennett` account was inspected using:

```cmd
net user o.bennett
```

The command output showed that the account is a member of the local `Users` group.

This established the user context before software installation.

**Evidence File:**

<img width="858" height="512" alt="02-test-user-account" src="https://github.com/user-attachments/assets/66dc3710-3062-40c5-889e-487980af7456" />

**Validation Result:** `PASS`

---

## EV-03 — Administrative Privilege Boundary

The local `Administrators` group was inspected using:

```cmd
net localgroup Administrators
```

The command output showed:

```text
NexaAdmin
```

The `o.bennett` account was not listed as a member of the local `Administrators` group.

This confirms that the software deployment was performed from a standard-user context rather than from a local administrative account.

**Evidence File:**

<img width="858" height="512" alt="03-administrative-privilege-boundary" src="https://github.com/user-attachments/assets/be397be8-6326-4900-a093-b99378c6a108" />

**Validation Result:** `PASS`

---

## EV-04 — Official GIMP Download Source

Microsoft Edge was opened and the official GIMP website was accessed:

`https://www.gimp.org/`

The GIMP Downloads page was the opened:

`https://www.gimp.org/downloads/`

The Windows download section identified GIMP 3.2.6 as the current stable release and provided the official Windows installer for x86_64 and ARM64.

The installer was obtained directly from the official GIMP distribution page rather than from a third-party software repository.

**Evidence File:** 

<img width="858" height="600" alt="04-gimp-official-download-page" src="https://github.com/user-attachments/assets/dd5da8fc-ddeb-4ec9-bfb4-8d3123beb0a3" />

**Validation Result:** `PASS`

---

## EV-05 — Official Windows Installer Selection

From the official GIMP Downloads page, the following Windows download option was selected:

`Download GIMP 3.2.6 for x86_64 and ARM64 directly`

This action initiated the download of the official Windows installer.


**Evidence File:**

<img width="858" height="600" alt="05-gimp-windows-download-selection" src="https://github.com/user-attachments/assets/484d131c-a3f0-483b-bc72-95cd16aa564e" />

**Validation Result:** `PASS`

---

## EV-06 — Installer Download

The download completed successfully in Microsoft Edge.

The downloaded installer was identified as:

`gimp-3.2.6-setup.exe`

The installer was then located in the Windows Downloads folder.

**Evidence Files:**

<img width="784" height="591" alt="06-installer-downloads-folder" src="https://github.com/user-attachments/assets/31d01582-bb4f-4d9b-9f33-224e852134f0" />

**Validation Result:** `PASS`

---

## EV-07 — Vendor-Published SHA-256 Reference

The official GIMP Downloads page publishes the following SHA-256 hash for:

`gimp-3.2.6-setup.exe`

Vendor-published SHA-256:

`9337cccbc01d4098ee7a3dab215b3afbe6ece99c5287c92441d6f12cf541ebca`

This value was used as the reference for local installer integrity verification.

**Evidence File:**

<img width="858" height="600" alt="07-gimp-published-sha256" src="https://github.com/user-attachments/assets/e7d6cf39-bf77-4ba3-b823-71bcafe5ca96" />

**Validation Result:** `DOCUMENTED`

---

## EV-08 — Local SHA-256 Integrity Calculation

PowerShell was opened and the Downloads directory was accessed:

```cmd
cd "$env:USERPROFILE\Downloads"
```

The installer was then confirmed in the directory:

```cmd
Get-ChildItem .\gimp-3.2.6-setup.exe
```

The local SHA-256 value was calculated using the Windows `Get-FileHash` command:

```cmd
Get-FileHash .\gimp-3.2.6-setup.exe -Algorithm SHA256
```

Observed result:

```text
Algorithm       Hash
---------       ----
SHA256          9337CCCBC01D4098EE7A3DAB215B3AFBE6ECE99C5287C92441D6F12CF541EBCA
```

**Evidence File:**

<img width="858" height="498" alt="08-installer-sha256-verification" src="https://github.com/user-attachments/assets/208ae0a4-04d0-4107-b3d7-ded8075c3d8c" />

**Validation Result:** `PASS`

---

## EV-09 — SHA-256 Integrity Comparison

The locally calculated SHA-256 value was compared against the value published by GIMP.

| **Verification Item** | **Result** |
|:---:|:---:|
| Installer | `gimp-3.2.6-setup.exe` |
| Algorithm | SHA-256 |
| Local | `9337cccbc01d4098ee7a3dab215b3afbe6ece99c5287c92441d6f12cf541ebca` |
| Vendor Hash | `9337cccbc01d4098ee7a3dab215b3afbe6ece99c5287c92441d6f12cf541ebca` |
| Comparison | Exact Match |
| Result | `PASS` |

The matching hashes provide evidence that the downloaded installer matched the vendor-published integrity value.

**Validation Result:** `PASS`

---

## EV-10 — VirusTotal Security Screening

As an additional security screening step, the downloaded installer was submitted to **VirusTotal**.

The scan result reported:

```text
0 / 69 detections
```
The VirusTotal result also displayed the hash associated with the submitted file.

This screening was treated as an additional security check rather than as a replacement for the SHA-256 integrity verification.

**Evidence File:**

<img width="858" height="600" alt="09-virustotal-security-screening" src="https://github.com/user-attachments/assets/b4ffc8d2-d0d2-48c1-a582-c3c8d9d803ea" />

**Validation Result:** `PASS — 0/69 detections reported`

---

## EV-11 — Installation Scope Selection

The `gimp-3.2.6-setup.exe` installer was launched from the Downloads folder.

The setup wizard displayed two installation scope options:

```text
Install for me only (recommended)
Install for all users
```

The `Install for me only (recommended)` option was selected.

This was appropriate for the simulated deployment because the requested application was being installed for the specific user `o.bennett`, who does not have local administrative privileges.

**Evidence File:**

<img width="350" height="254" alt="10-installation-scope-selection" src="https://github.com/user-attachments/assets/47787528-ae7b-4281-89b5-6048da0e435d" />

**Validation Result:** `PASS`

---

## EV-12 — Controlled Installation Options

After selecting the per-user installation scope, the GIMP setup wizard displayed:

```text
Customize
Install
Cancel
```

The `Customize` option was selected so that the installation configuration could be reviewed before installation.

This avoided immediately accepting the installation without reviewing the available configuration options.

**Evidence File:**

<img width="580" height="445" alt="11-customize-installation" src="https://github.com/user-attachments/assets/7325b5d4-07b3-490c-8801-5c13534cccdb" />

**Validation Result*:*`PASS`

---

## EV-13 — License Agreement Review

The GIMP setup wizard displayed the License Agreement.

The license information was reviewed and the setup process was continued using `Next`.

**Evidence File:**

<img width="580" height="445" alt="12-license-agreement" src="https://github.com/user-attachments/assets/44aed534-0aa3-4ea3-a348-3af8251859f8" />

**Validation Result:** `DOCUMENTED`

---

## EV-14 — Installation Directory

The setup wizard displayed the destination directory:

```text
C:\Users\o.bennett\AppData\Local\Programs\GIMP 3
```

The default per-user installation directory was retained.

This location is within the `o.bennett` user profile and is consistent with the previously selected `Install for me only` installation scope.

**Evidence File:**

<img width="580" height="445" alt="13-installation-directory" src="https://github.com/user-attachments/assets/23fb11a3-31e8-486d-8979-31ee4098f897" />

**Validation Result:** `PASS`