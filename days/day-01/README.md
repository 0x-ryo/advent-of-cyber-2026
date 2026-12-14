# Day 01: Who's Home?

- **Event:** TryHackMe Advent of Cyber 2026
- **Category / Topic:** `Blue Team / Windows Forensics`
- **Difficulty:** `Easy`
- **Date Completed:** `2026-12-15`

---

## Scenario

Wareville is supposed to be empty for December, yet Cybellr McSkidy spots signs of unexpected activity on the network. The goal is to investigate a Windows workstation (`ElfOS`), audit local accounts and privileges, trace the intrusion through Windows Security Event Logs, and disable the rogue account.

## Learning Objectives

- Understand how an operating system manages user accounts and privilege boundaries (standard users vs. `Administrators`).
- Enumerate local users and security groups on Windows.
- Investigate Windows Security Event Logs in **Event Viewer** (`4720` for account creation, `4624` for successful logons).
- Contain an unauthorized account by disabling it.

## Tools & Commands Used

- **Local Users and Groups** (`lusrmgr.msc` / Desktop shortcut)
- **Windows Event Viewer** (`eventvwr.msc` → `Windows Logs` → `Security`)
- **CLI Equivalents (CMD / PowerShell):**
  ```powershell
  net user
  net localgroup Administrators
  Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4720,4624} -MaxEvents 20
  ```

---

## Walkthrough

### 1. Enumerate Local Users & Groups

Opened **Local Users and Groups** (`lusrmgr.msc`) to inspect all accounts on the machine and check membership in the **`Administrators`** group.

- Checked standard vs. privileged accounts to see who had full control over the workstation.
- Cross-referenced the workstation's **Notice Board** / internal mail to verify legitimate staff (noting **Vihari** as Employee of the Month) and spotted an unexpected account: **`buzz`**, which had been granted unauthorized administrator privileges.

```powershell
# CLI equivalent to list local users and Administrators group members
net user
net localgroup Administrators
```

### 2. Trace Activity in Event Viewer

Opened **Event Viewer** (`eventvwr.msc`) → **Windows Logs** → **Security** and filtered for key authentication and account-management events:

- **Event ID `4720`** (*A user account was created*) — confirmed when the rogue account was provisioned.
- **Event ID `4624`** (*An account was successfully logged on*) — traced overnight/suspicious logons (including remote logon activity such as Logon Type `10`) tied to `buzz`.

```powershell
# PowerShell equivalent to query account creation (4720) and logon (4624) events
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4720,4624} | Select-Object TimeCreated, Id, Message -First 15
```

### 3. Containment

1. In **Local Users and Groups**, right-clicked the rogue **`buzz`** account → **Properties**.
2. Checked **Account is disabled** and clicked **OK** / **Apply**.
3. Disabling the imposter's account completed containment and displayed the completion flag.

```powershell
# CLI equivalent to disable the rogue account
net user buzz /active:no
# or in PowerShell:
Disable-LocalUser -Name "buzz"
```

---

## Challenge Tasks & Answers

### Task 4: Setting the Scene

- **What tells hardware what to do?**
  - **Answer:** `operating system`
  - **How we found it:** Covered in the Task 4 briefing on how an OS sits between hardware and applications to manage resources and permissions.

---

### Task 5: Keys to the Workshop

- **Which group gives an account full control of a Windows machine?**
  - **Answer:** `Administrators`
  - **How we found it:** Checked **Local Users and Groups** (`lusrmgr.msc`) → **Groups** (or `net localgroup Administrators`), where `Administrators` holds full system privileges.

- **Which tool shows a record of events on a Windows machine?**
  - **Answer:** `Event Viewer`
  - **How we found it:** Opened `eventvwr.msc` from the desktop/Start menu to inspect Windows logs.

- **What Event ID shows a successful login?**
  - **Answer:** `4624`
  - **How we found it:** In **Event Viewer** → **Windows Logs** → **Security**, filtered/inspected logon entries—Event ID `4624` corresponds to *An account was successfully logged on*.

---

### Task 6: The Uninvited Guest

- **Who is the Employee of the Month?**
  - **Answer:** `Vihari`
  - **How we found it:** Checked the **Notice Board** / internal files on the `ElfOS` desktop to verify legitimate employees and find who was recognized as Employee of the Month.

- **Who is the new intern / uninvited guest?**
  - **Answer:** `buzz`
  - **How we found it:** Listed all local accounts in **Local Users and Groups** (`lusrmgr.msc` → **Users**, or `net user`) and cross-checked **Administrators** group membership + **Security** logs (**Event ID `4720`** / **`4624`**) in **Event Viewer**, revealing `buzz` as the unauthorized account with admin privileges and suspicious logins.

- **What is the flag you receive after disabling the imposter's account?**
  - **Answer:** `THM{b3tt1_d4ngs_l0ck3d_0ut}`
  - **How we found it:** In **Local Users and Groups** → **Users**, right-clicked **`buzz`** → **Properties** → checked **Account is disabled** and applied the change (CLI equivalent: `net user buzz /active:no`). The flag popped up immediately after disabling the account.

---

## Key Takeaways

- Always audit `Administrators` group membership during initial host triage—unexpected local admins are a classic persistence indicator.
- Pairing **Event ID `4720`** (account creation) with **Event ID `4624`** (logon events + Logon Type) quickly establishes who created an account, when it was used, and how they accessed the host.
- Disabling rather than immediately deleting a rogue account preserves forensic artifacts and SID mappings while stopping active access.
