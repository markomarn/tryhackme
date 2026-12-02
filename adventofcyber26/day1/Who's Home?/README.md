# 🎄 Day 01: Who's Home? — User Account Forensics

## 📋 Overview
* **Room / Challenge:** Advent of Cyber 2026 - Day 1
* **Topic:** Operating Systems, User Account Management, & Windows Event Logs
* **Difficulty:** Easy
* **Target OS:** ElfOS (Windows-based workstation)

---

## 🎯 Learning Objectives
* Understand the role of an Operating System (OS) in managing hardware and tracking user accounts.
* Differentiate between **Standard Users**, **Administrators**, local groups, and built-in accounts (`Administrator`, `Guest`).
* Audit local accounts and group memberships using **Local Users and Groups**.
* Investigate account creation and login activity via **Event Viewer** (`Event ID 4720` and `4624`).
* Identify and disable unauthorized accounts to secure the workstation.

---

## 🔍 Walkthrough & Investigation

### 1. Auditing Accounts & Privileges
Using **Local Users and Groups** (`lusrmgr.msc`), we inspected the existing accounts and checked the **Administrators** group to see which users held full control ("master key") over the Wareville Workstation.

### 2. Analyzing Windows Event Logs
Next, we opened **Event Viewer** and filtered the **Security** log to track suspicious changes and overnight activity:
* **Account Creations (`Event ID 4720`):** Identified newly provisioned accounts on the system.
* **Successful Logins (`Event ID 4624`):** Filtered for login events occurring between `30/11/2026 18:00` (when Wareville emptied) and `01/12/2026 08:00` (when McSkidy logged in).

### 3. Cross-Referencing Alibis & Remediation
By checking the workstation's **Notice Board** and **Mail**, we verified legitimate reasons for recent account activity (such as onboarding the new intern, **Buzz**, and recognizing **Vihari** as Employee of the Month). 

One account had no valid alibi for its creation/overnight login activity (`betti_dangs`). Opening its properties in **Local Users and Groups** and checking **Account is disabled** locked the intruder out and revealed the flag.

---

## ✅ Task Answers

| Question | Answer |
| :--- | :--- |
| What tells hardware what to do? | `operating system` |
| Which group gives an account full control of a Windows machine? | `Administrators` |
| Which tool shows a record of events on a Windows machine? | `Event Viewer` |
| What Event ID shows a successful login? | `4624` |
| Who is the Employee of the Month? | `Vihari` |
| Who is the new intern? | `Buzz` |
| What is the flag you receive after disabling the imposter's account? | `THM{b3tt1_d4ngs_l0ck3d_0ut}` |

---

## 💡 Key Takeaways
* **Dormant & Built-in Accounts:** Accounts remain on a system even when users leave; unused or built-in accounts should be audited and disabled if unnecessary.
* **Essential Windows Security Event IDs:**
  * `4720`: A user account was created.
  * `4624`: An account was successfully logged on.
* **Disabling vs. Deleting:** Disabling a suspicious account immediately revokes access while preserving the user profile, SID, and logs for further forensic investigation.
