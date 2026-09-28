# 📋 Case Study: Endpoint Security — Automatic Screen Lock & Inactivity Policy

---

## 🏢 Enterprise Environment Context

* **Company Name:** NexaCorp Solutions Ltd.
* **Industry:** Cloud Financial Services
* **Ticket ID:** `INC-804367`
* **Department:** Finance Operations
* **Requester:** Finance Operations Team

---

## 👤 Employee Profile

* **Full Name:** Daniel Carter
* **Username:** `d.carter`
* **Employee ID:** `NX-8821`
* **Job Title:** Financial Operations Analyst
* **Department:** Finance Operations
* **Assigned Workstation:** `NX-WS-FIN02`

---

## 🛠️ IT Support Assignment

* **Assigned Analyst:** Rafael Ribeiro
* **Role:** IT Support & Systems Administrator

### Security Requirements

The workstation must follow the organization's endpoint security requirements for unattended devices.

The workstation must:

* Automatically enter a protected state after one minute of inactivity.
* Require user authentication when the session is resumed.
* Preserve the existing user session after successful authentication.
* Reduce the risk of unauthorized access when the workstation is left unattended.

The workstation must not allow an unattended active session to remain accessible without authentication.

---

## 📩 Help Desk Ticket Description

* **Ticket:** `INC-804367`
* **Subject:** Endpoint Security Configuration — Automatic Workstation Lock

### Request

> The Finance Operations team has requested the configuration of workstation `NX-WS-FIN02` for Daniel Carter, a Financial Operations Analyst.
>
> Because the workstation may be used to access corporate and financial information, the workstation must automatically enter a protected state after a defined period of user inactivity.
>
> Corporate endpoint security requirements specify that unattended workstations must automatically lock after one minute of inactivity and require user authentication before access to the existing session is restored.
>
> The configuration must be tested and documented as part of the workstation security baseline.

---

## 🎯 Key Technical Objectives for the Lab

The purpose of this lab is to implement and validate an automatic workstation lock control on a Windows endpoint.

The following objectives must be completed:

1. Configure the workstation to activate a screen saver after one minute of inactivity.
2. Configure Windows to require authentication when the session is resumed.
3. Validate that the workstation enters the protected state after the configured inactivity period.
4. Verify that returning to the workstation requires user authentication.
5. Confirm that the existing user session is restored after successful authentication.
6. Document the configuration and verification evidence.
7. Record troubleshooting activities and lessons learned.
