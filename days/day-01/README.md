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

## Tools Used

- **Local Users and Groups** (`lusrmgr.msc` / Desktop shortcut)
- **Windows Event Viewer** (`eventvwr.msc` → `Windows Logs` → `Security`)

---

## Walkthrough

### 1. Enumerate Local Users & Groups

Opened **Local Users and Groups** to inspect all accounts on the machine and check membership in the **`Administrators`** group.

- Checked standard vs. privileged accounts to see who had full control over the workstation.
- Cross-referenced the workstation's **Notice Board** / internal mail to verify legitimate staff (noting **Vihari** as Employee of the Month) and spotted an unexpected account: **`Betti`**, which had been granted unauthorized administrator privileges.

### 2. Trace Activity in Event Viewer

Opened **Event Viewer** → **Windows Logs** → **Security** and filtered for key authentication and account-management events:

- **Event ID `4720`** (*A user account was created*) — confirmed when the rogue account was provisioned.
- **Event ID `4624`** (*An account was successfully logged on*) — traced overnight/suspicious logons (including remote logon activity such as Logon Type `10`) tied to `Betti`.

### 3. Containment

1. In **Local Users and Groups**, right-clicked the rogue **`Betti`** account → **Properties**.
2. Checked **Account is disabled** and applied the change.
3. Disabling the imposter's account completed containment and revealed the completion flag.

---

## Challenge Questions & Answers

1. **What tells hardware what to do?**
   - **Answer:** `operating system`

2. **Which group gives an account full control of a Windows machine?**
   - **Answer:** `Administrators`

3. **Which tool shows a record of events on a Windows machine?**
   - **Answer:** `Event Viewer`

4. **What Event ID shows a successful login?**
   - **Answer:** `4624`

5. **Who is the Employee of the Month?**
   - **Answer:** `Vihari`

6. **Who is the new intern / uninvited guest?**
   - **Answer:** `Betti`

7. **What is the flag you receive after disabling the imposter's account?**
   - **Answer:** `THM{...}` *(insert your instance flag here if needed)*

---

## Key Takeaways

- Always audit `Administrators` group membership during initial host triage—unexpected local admins are a classic persistence indicator.
- Pairing **Event ID `4720`** (account creation) with **Event ID `4624`** (logon events + Logon Type) quickly establishes who created an account, when it was used, and how they accessed the host.
- Disabling rather than immediately deleting a rogue account preserves forensic artifacts and SID mappings while stopping active access.
