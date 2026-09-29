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

---

## EV-01 — Workstation and User Identity

The workstation identity and active user session were validated using Command Prompt.

```cmd
hostname
NX-WS-FIN02
```

```cmd
whoami
nx-ws-fin02\d.carter
```

The results confirm that the test was performed on workstation `NX-WS-FIN02` using the `d.carter` user account

<img width="858" height="526" alt="01-baseline-workstation-and-user" src="https://github.com/user-attachments/assets/c27baab2-251f-468f-a2a0-a5bb1f5d8ef8" />

**Validation Result:** `PASS`


## EV-02 — Test User Account

The `d.carter` account was inspected using the Windows `net user` command.

```cmd
net user d.carter
```

The command output was used to verify the local account configuration and confirm that the test account was available for the endpoint security validation.

<img width="858" height="526" alt="02-test-user-privilege-validation-01" src="https://github.com/user-attachments/assets/ee1f913b-f79c-47da-9528-7b05e9296115" />

**Validation Result:** `PASS`

## EV-03 — Local Administrator Group

The local `Administrators` group was inspected using:

```cmd
net localgroup Administrators
```

The command output confirmed that the `d.carter` account is **not a member of the local** `Administrator` **group**.

This confirms that the test account operates without local administrative privileges during the endpoint security validation.

<img width="858" height="526" alt="02-test-user-privilege-validation-02" src="https://github.com/user-attachments/assets/b3b12005-a9b2-469f-b9ad-7939e5d7fb3f" />

**Validation Result:** `PASS`

## EV-04 — Windows Lock Screen

**Location:** `Settings > Personalization > Lock screen`

This evidence documents the Windows Lock screen configuration area before applying the endpoint security control.

The Lock screen settings were reviewed as part of the initial workstation configuration assessment.

<img width="800" height="632" alt="03-windows-lock-screen-settings" src="https://github.com/user-attachments/assets/0c0494c2-352a-42b3-a159-672fded724f5" />

**Purpose:** Establish the Windows Lock screen configuration context before configuring the automatic screen saver control.

**Validation Result:** `PASS`

## EV-05 — Screen Saver Configuration Access

**Location:** `Personalization > Lock screen > Screen saver`

This evidence documents access to the Windows **Screen Saver Settings** interface used to configure the workstation inactivity control.

The screen saver configuration interface was accessed before making the required security changes.

<img width="800" height="632" alt="04-screen-saver-settings-access" src="https://github.com/user-attachments/assets/874234db-27e9-4f4e-89da-f56755f1d46b" />

**Purpose:** Identify the Windows configuration interface used to implement the automatic screen lock control.

**Validation Result:** `PASS`


## EV-06 — Screen Saver Configuration Baseline

**Configuration State:**

* **Screen saver:** `None`
* **Settings:** Disabled
* **Preview:** Disabled
* **Wait:** Disabled
* **On resume, display logon screen:** Unchecked

This evidence  captures the workstation's screen saver configuration before the security control was implemented.

No screen saver was configured at the beginning of the lab, and the inactivity timeout and authentication-on-resume options were therefore not active.

<img width="800" height="632" alt="06-screen-saver-configuration-baseline" src="https://github.com/user-attachments/assets/aec084fe-764a-4613-8d9a-d2142f7a35d1" />

**Purpose**: Document the initial configuration state and provide a before-and-after comparison for the security control.

**Validation Result:** `BASELINE`

## EV-07 — Automatic Screen Lock Configuration

**Configuration State:**

* **Screen saver:** `Blank`
* **Wait**: `1 minute`
* **On resume, display logon screen:** Enabled

The workstation was configured to activate the `Blank` screen saver after one minute of user inactivity.

The **On resume, display logon screen** option was enabled to require user authentication before the existing session could be accessed again.

<img width="800" height="632" alt="07-screen-lock-configuration" src="https://github.com/user-attachments/assets/2e330e6a-4bbe-446b-9107-ba899f6f8e3f" />

**Purpose:** Implement the endpoint security requirement for automatic protection of an unattended workstation.

**Validation Result:** `PASS`

## EV-08 — Automatic Screen Saver Activation

The workstation was left inactive for the configured one-minute period.

After the inactivity timeout elapsed, the workstation automatically activated the `Blank` screen saver.

This confirmed that the configured inactivity timeout was being enforced through actual workstation behavior.

<img width="858" height="705" alt="08-automatic-screen-saver-activation" src="https://github.com/user-attachments/assets/fecf4579-26b2-42ab-b0fd-72d930119338" />

**Expected Result:** The screen saver should activate automatically after one minute of inactivity.

**Observed Result:** The `Blank` screen saver activated automatically after the configured inactivity period.

**Validation Result:** `PASS`

## EV-09 — Authentication Required on Resume

After the screen saver was activated, the **Enter** key was pressed to resume interaction with the workstation.

Windows displayed the `d.carter` user profile and requested a password before allowing access to the existing session.

This confirmed that the workstation did not return directly to the active desktop and that authentication was required after the inactivity protection was triggered.

<img width="858" height="705" alt="09-authentication-required-on-resume" src="https://github.com/user-attachments/assets/1b0f6b1f-3567-4073-bc3e-19a8d6ee22f8" />

<img width="858" height="705" alt="09-authentication-required-on-resume-1" src="https://github.com/user-attachments/assets/ff2ff78f-45de-489c-933c-efb66ddda43b" />

<img width="858" height="705" alt="09-authentication-required-on-resume-2" src="https://github.com/user-attachments/assets/a902f8d2-1bb2-4f34-b99e-42ae8269289e" />

**Expected Result:** User authentication should be required, before the existing session can be accessed.

**Observed Result:** Windows displayed the `d.carter` authentication prompt and required a password.

**Validation Result:** `PASS`

## EV-10 — Existing User Session Restored

The `d.carter` password was entered successfully, and the workstation returned to the existing user session.

The session was restored without starting a new user session.

This confirmed that the configured control protected the unattended workstation while preserving the existing user session after successful authentication.

**Expected Result:** Successful authentication should restore the existing user session.

**Observed Result:** The `d.carter` session was successfully restored after authentication.

**Validation Result:** `PASS`

---

## 🔐 Security Validation

The configured endpoint security control was validated through a controlled inactivity test on workstation `NX-WS-FIN02`.

The validation focused on confirming both the configuration state and the actual security behavior of the workstation.

### 1. Screen Saver Configuration Validation

The workstation was configured with the following settings:

* **Screen saver:** `Blank`
* **Wait:** `1 minute`
* **On resume, display logon screen:** Enabled

The configuration was saved successfully before performing the behaviorial test.

**Evidence**: