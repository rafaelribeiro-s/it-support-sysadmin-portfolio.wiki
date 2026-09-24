# 📋 Case Study: Identity & Access Management (IAM) — Local User Provisioning & Least Privilege

--- 

## 🏢 Enterprise Environment Context
* **Company Name:** NexaCorp Solutions Ltd.
* **Industry:** Cloud Financial Services
* **Ticket ID:** ``INC-804291``
* **Department:** Marketing & Growth
* **Requester:** HR Operations Team

---

## 👤 Employee Profile
* **Full Name:** Sarah Jenkins
* **Username:** ``s.jenkins``
* **Employee ID:** ``NX-7742``
* **Job Title:** Senior Digital Marketing Specialist
* **Department:** Marketing & Growth
* **Direct Supervisor:** Operational Marketing Lead

---

## 🛠️ IT Support Assignment
* **Assigned Analyst:** Rafael Ribeiro
* **Role:** IT Support & Systems Administrator

### Security Objectives

The workstation must follow the organization's least-privilege requirements.

Sarah **requires** access to:

* Standard Windows applications
* Work-related files
* Approved marketing applications
* Her local user profile

Sarah **does not** require:

* Local administrator privileges
* System configuration privileges
* Installation of unauthorized software
* Access to administrative system functions

---

## 📩 Help Desk Ticket Description (Original Request)
* **Ticket:** ``INC-804291``
* **Subject:** New Employee Onboarding — Sarah Jenkins

Request:
> HR Operations has requested the provisioning of a Windows workstation for Sarah Jenkins, a new Senior Digital Marketing Specialist joining the Marketing & Growth department.
>
> The employee requires access to standard Windows applications, work-related files, and approved marketing software.
>
> In accordance with the organization's least-privilege policy, Sarah must not receive local administrator privileges.
>
> The workstation must be configured with a dedicated local Windows user account and the minimum privileges required to perform her job responsibilities.

---

## 🎯 Key Technical Objectives for the Lab
The purpose of this lab is to demonstrate the provisioning of a local Windows user account while applying the principle of least privilege.

The following objectives must be completed:

1. Create a local Windows user account named ``s.jenkins``.
2. Configure the user's display name as Sarah Jenkins.
3. Configure the account as a **Standard User**.
4. Ensure the account is not a member of the local Administrators group.
5. Configure an appropriate password for the local user account according to the lab's credential requirementst.
6. Review Windows privacy and application permissions.
7. Verify that administrative operations require appropriate elevation.
8. Document the configuration and verification evidence.

---

## 🧪 Lab Environment
* **Virtualization Platform:** Oracle VirtualBox
* **Guest Operating System:** Windows 11 Enterprise
* **Workstation Name:** ``NX-WS-MKT04``

---