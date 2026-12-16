# Project 01: Implementing MFA within Microsoft Entra ID

![Platform](https://img.shields.io/badge/platform-Microsoft%20Entra%20ID-0078D4)
![Licence](https://img.shields.io/badge/licence%20required-none%20(Free)-brightgreen)
![Level](https://img.shields.io/badge/level-beginner-blue)
![Time](https://img.shields.io/badge/time-30%20minutes-lightgrey)

> **One-line summary:** create a test user, sign in as that user, and use the sign-in logs to prove that multifactor authentication (MFA) is enforced within Microsoft Entra ID.

---

## Table of contents
1. [Why this matters](#1-why-this-matters)
2. [How it works](#2-how-it-works)
3. [Prerequisites](#3-prerequisites)
4. [Lab steps](#4-lab-steps)
5. [How to read the logs](#5-how-to-read-the-logs)
6. [Findings](#6-findings)
7. [Security value](#7-security-value)
8. [Limitations](#8-limitations)
9. [Troubleshooting](#9-troubleshooting)
10. [Cleanup](#10-cleanup)
11. [Screenshot index](#11-screenshot-index)
12. [What I learned](#12-what-i-learned)

---

## 1. Why this matters
Passwords get stolen, guessed, reused and phished. If a password is the only thing protecting an account, whoever has the password has the account.

MFA adds a second proof (for example, an authenticator app). A stolen password on its own is then no longer enough.

Microsoft Entra ID includes a free, built-in way to require MFA across a tenant. This lab shows it working and shows how to prove it from the logs.

## 2. How it works

### 2.1 Lab workflow

```mermaid
flowchart LR
    A["1. Create<br/>test user"] --> B["2. Sign in from a<br/>private window"]
    B --> C["3. Observe the<br/>MFA prompt"]
    C --> D["4. Check the<br/>sign-in logs"]
    D --> E["5. Document<br/>the finding"]
```

### 2.2 What happens at sign-in

```mermaid
flowchart TD
    A["User enters username<br/>and password"] --> B{"Password<br/>correct?"}
    B -- No --> C["Sign-in log:<br/>Failure"]
    B -- Yes --> D{"MFA enforced<br/>in the tenant?"}
    D -- No --> E["Access granted<br/>with password only"]
    D -- Yes --> F{"User registered<br/>for MFA?"}
    F -- No --> G["Prompt: register MFA<br/>Sign-in log: Interrupted"]
    F -- Yes --> H["Prompt: approve<br/>second factor"]
    H --> I["Access granted"]
```

### 2.3 Sequence of events in this lab

```mermaid
sequenceDiagram
    actor U as Test user
    participant E as Entra ID sign-in
    participant P as Tenant MFA policy
    participant L as Sign-in log
    U->>E: Username and wrong password
    E->>L: Failure (invalid credentials)
    U->>E: Username and correct password
    E->>P: Evaluate requirements
    P-->>E: MFA registration required
    E->>L: Interrupted (MfaRegistration)
    E-->>U: "Let's keep your account secure"
```

## 3. Prerequisites
| Requirement | Detail |
|---|---|
| Tenant | A Microsoft Entra tenant where you are Global Administrator |
| Licence | None. Entra ID Free is enough |
| MFA enforcement | Enabled for the tenant. Check: Entra ID → Overview → Properties → *Manage* (the tenant protection setting) and confirm it shows **Enabled** |
| Browser | A second window in private/incognito mode |

> *Tenant MFA setting enabled**
>
> <img width="432" height="374" alt="Screenshot 2026-12-16 at 21 32 03" src="https://github.com/user-attachments/assets/7bf19b60-4582-44c6-992a-ae16513c4e7c" /> <img width="437" height="376" alt="mages:06-mfa-setting-enabled" src="https://github.com/user-attachments/assets/2c36e4c6-0f77-417d-8676-a40d6d986b2f" />




## 4. Lab steps

### Step 1: Create a test user
1. Open <https://entra.microsoft.com>.
2. Go to **Identity → Users → All users → New user → Create new user**.
3. User principal name: `testuser1`, and choose your `.onmicrosoft.com` domain.
4. Display name: `Test User 1`.
5. Enter a password and save it in your notes.
6. Select **Review + create**, then **Create**.

**Expected result:** `Test User 1` appears in the user list.

> Always test on a dedicated test user. Never test security changes on your own admin account.

<img width="787" height="96" alt="images:06-mfa-setting-enabled" src="https://github.com/user-attachments/assets/36325db9-fd28-47b7-a3c4-5319abec9f9f" />


### Step 2: Sign in as the test user
1. Open a **private window** so the admin session stays separate.
2. Go to <https://myaccount.microsoft.com>.
3. Sign in as `testuser1`.
4. When prompted, set a new password.

**Expected result:** the page **"Let's keep your account secure"** appears, asking the user to set up Microsoft Authenticator.

> Do not complete the registration. Close the window.
> 
> <img width="442" height="437" alt="images:02-mfa-registration-prompt" src="https://github.com/user-attachments/assets/9478208f-d881-471a-9568-22881395e51e" />


### Step 3: Verify in the sign-in logs
1. In the admin window, go to **Monitoring & health → Sign-in logs**.
2. Wait 2 to 5 minutes, then select **Refresh**.
3. Open the newest `testuser1` entry.
4. Open the **Authentication details** tab.
5. Open the **Conditional access** tab.

><img width="730" height="397" alt="images:03-signin-log-overview" src="https://github.com/user-attachments/assets/42a9cba7-25f1-4234-8542-c7d23fd2c6eb" />


> <img width="534" height="193" alt="images:04-authentication-details" src="https://github.com/user-attachments/assets/07942e53-7f7e-4bde-a1a3-314511295fbe" />

>
> <img width="539" height="194" alt="images:05-conditional-access-tab" src="https://github.com/user-attachments/assets/fcaf49c3-ecf0-495f-b138-17a19c663af0" />


**Expected results**

| Where | What you should see |
|---|---|
| Status column | `Interrupted` |
| Authentication details | Password step: **Succeeded: Yes**, "Correct password". Next step: **Succeeded: No** |
| Conditional access tab | The tenant's built-in MFA policy, grant control `MfaRegistration` |

## 5. How to read the logs

| Log value | Meaning |
|---|---|
| `Failure` | Wrong password. Normal if you mistyped it. |
| `Interrupted` | Password was correct, but sign-in stopped because a requirement (MFA) was not yet met. |
| `MfaRegistration` | The control that applied: the user must register for MFA. |
| `Success` | Sign-in completed (the admin rows in the log). |

In the Conditional access tab, a "Failure" result next to the MFA policy means "requirement not yet satisfied", not "something broke".

## 6. Findings
- Two failed attempts were caused by a mistyped password.
- The third attempt had a correct password but was **interrupted** and required MFA registration.
- The log attributed the requirement to the tenant's built-in MFA policy (`MfaRegistration`). No custom Conditional Access policy was involved.

## 7. Security value
| Risk | How this control reduces it |
|---|---|
| Stolen or guessed passwords | A password alone no longer grants access |
| Credential phishing | A phished password is not enough without the second factor |
| Password reuse across sites | A leaked password from another site is not enough to sign in |

## 8. Limitations
| Limitation | Consequence |
|---|---|
| Applies to **all users** | Can't target by group, location or device |
| No exclusions | No exception for emergency (break-glass) accounts |
| No report-only mode | You can't test its effect before enforcing it |

**Conditional Access** removes these limits but requires Microsoft Entra ID P1 or P2, so it is covered in a separate lab.

```mermaid
flowchart LR
    A["Built-in tenant MFA<br/>Free, all-or-nothing"] -->|"Need targeting,<br/>exclusions, report-only"| B["Conditional Access<br/>Requires P1 or P2"]
```

## 9. Troubleshooting
| Problem | Likely cause | Fix |
|---|---|---|
| "Account or password is incorrect" | Typo or old password | **Users → Test User 1 → Reset password**, then copy and paste the temporary password |
| Sign-in is missing from the log | Log delay | Wait 5 minutes and refresh |
| No MFA prompt | MFA enforcement is not enabled for the tenant | Enable it, then repeat Step 2 |
| "User not found" | Wrong username or domain | Copy the user principal name from the Users page |

## 10. Cleanup
1. Go to **Users → All users**.
2. Select `Test User 1` and choose **Delete**.

## 11. Screenshot index
All images live in the `images/` folder. Blur usernames, IP addresses and request IDs before publishing.

| File | Shows | Used in |
|---|---|---|
| `01-test-user-created.png` | The test user in the user list | Step 1 |
| `02-mfa-registration-prompt.png` | "Let's keep your account secure" | Step 2 |
| `03-signin-log-overview.png` | Failure, Failure, Interrupted entries | Step 3 |
| `04-authentication-details.png` | Password succeeded, next step not completed | Step 3 |
| `05-conditional-access-tab.png` | MFA policy applied, `MfaRegistration` | Step 3 |
| `06-mfa-setting-enabled.png` | Tenant MFA setting enabled | Prerequisites |

## 12. What I learned
- How to trace a security control back to its source in the sign-in logs.
- The difference between `Failure` (wrong password) and `Interrupted` (a requirement not yet met).
- Why a built-in baseline is a good start, but Conditional Access is needed for targeted control.

---
*Environment: personal Azure project tenant (Entra ID Free). No production data. All identifiers removed or blurred.*
