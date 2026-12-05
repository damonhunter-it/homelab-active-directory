# 🏰 Active Directory Home Lab — homelab.local

A hands-on Windows domain built from scratch on Hyper-V to practice system administration, help desk troubleshooting, and blue-team fundamentals.

> **Goal:** build real-world Active Directory skills on the path to a SOC / blue-team role.

---

## 🧰 Lab Environment

| Component | Details |
|---|---|
| **Host** | Dell OptiPlex 7040 (i5-6600, 16 GB DDR4, 500 GB SSD), Windows Pro with Hyper-V |
| **Virtual switch** | `LAB-EXT` (External) |
| **Domain** | `homelab.local` (NetBIOS: `HOMELAB`) |

| VM | OS | Role | Specs | Network |
|---|---|---|---|---|
| **DC01** | Windows Server 2025 (Eval) | Domain Controller, DNS, File Server | Gen 2, 4 GB RAM, 2 vCPU, 60 GB | Static `192.168.1.20` |
| **CLIENT01** | Windows 11 Enterprise (Eval) | Domain-joined workstation | Gen 2, 4 GB RAM (static), 2 vCPU, 64 GB, vTPM | DNS → `192.168.1.20` |

---

## 🗺️ What I Built

1. Promoted **DC01** as the first domain controller of a new forest (`homelab.local`)
2. Designed an **OU structure** for users, groups, computers, and admins
3. Created **security groups** by department and assigned users by role
4. **Bulk-created users with PowerShell**
5. Built a **Windows 11 client** and joined it to the domain
6. Created a **departmental file share** with share + NTFS permissions
7. Deployed **three Group Policy Objects** (login banner, drive mapping, screen lock)
8. Verified everything with `whoami`, `gpresult`, and access tests

---

## 📁 1. OU Structure

Custom OUs were created instead of using the default `Users` container, because **GPOs can't be linked to the default containers**.

```
homelab.local
└── _HOMELAB
    ├── Admins
    ├── Computers
    ├── Groups
    └── Users
```

```powershell
New-ADOrganizationalUnit -Name "_HOMELAB" -Path "DC=homelab,DC=local"
"Admins","Computers","Groups","Users" | ForEach-Object {
    New-ADOrganizationalUnit -Name $_ -Path "OU=_HOMELAB,DC=homelab,DC=local"
}
```

![ou-structure](Screenshots/01-ou-structure.png)

*Left: the `_HOMELAB` OU tree in Active Directory Users and Computers. Right: DC01 in Server Manager (Windows Server 2025, static IP `192.168.1.20`).*

---

## 👥 2. Users & Groups

**Security groups** (Global, Security) in `_HOMELAB/Groups`:

| Group | Purpose |
|---|---|
| `IT-Support` | IT staff |
| `HR` | Human Resources, access to the HR share |
| `Sales` | Sales staff |

**Users** were assigned to groups by job role (**least privilege**). The domain has **7 users**: three created by hand in ADUC (Joe Rogers, Sarah Johnson, Marcus Lee) and four created with the PowerShell script below. For example, Joe Rogers (`j.rogers`) is in `IT-Support` and Kevin Patel (`k.patel`) is in `HR`.

### ⚡ Bulk user creation with PowerShell

```powershell
# Prompt for the temporary password instead of hard-coding it
$pw = Read-Host "Temporary password" -AsSecureString
$ou = "OU=Users,OU=_HOMELAB,DC=homelab,DC=local"

$users = @(
    @{First="Tanya"; Last="Brooks"; Sam="t.brooks"; Group="IT-Support"},
    @{First="Kevin"; Last="Patel";  Sam="k.patel";  Group="HR"},
    @{First="Lisa";  Last="Nguyen"; Sam="l.nguyen"; Group="Sales"},
    @{First="Chris"; Last="Ward";   Sam="c.ward";   Group="Sales"}
)

foreach ($u in $users) {
    New-ADUser -Name "$($u.First) $($u.Last)" -GivenName $u.First -Surname $u.Last `
        -SamAccountName $u.Sam -UserPrincipalName "$($u.Sam)@homelab.local" `
        -Path $ou -AccountPassword $pw -ChangePasswordAtLogon $true -Enabled $true
    Add-ADGroupMember -Identity $u.Group -Members $u.Sam
    Write-Host "Created $($u.Sam) -> $($u.Group)"
}
```

**Verify:**
```powershell
Get-ADUser -Filter * -SearchBase $ou | Select Name, SamAccountName
Get-ADGroupMember "Sales" | Select Name
```

![users-created](Screenshots/02-users-created.png)

*The first run failed on a typo (`&u` instead of `$u`). The corrected loop created all four users, and `Get-ADUser` / `Get-ADGroupMember` verified the results.*

---

## 💻 3. Windows 11 Client & Domain Join

- Built **CLIENT01** (Gen 2 VM with a **virtual TPM**, which Windows 11 requires)
- Pointed the client's **DNS to DC01** (`192.168.1.20`), which a domain join needs
- Joined `homelab.local` with **domain admin credentials**
- Moved the computer object into `_HOMELAB/Computers` so computer GPOs apply
- Logged in as a domain user and verified:

```cmd
whoami
homelab\j.rogers
```

![domain-joined](Screenshots/03-domain-joined.png)

<!-- ![whoami](Screenshots/04-whoami.png) -->

---

## 📂 4. HR File Share (Share + NTFS Permissions)

```powershell
New-Item -Path C:\Shares\HR -ItemType Directory

New-SmbShare -Name HR -Path C:\Shares\HR `
    -FullAccess "HOMELAB\Domain Admins" -ChangeAccess "HOMELAB\HR"

icacls C:\Shares\HR /inheritance:r /grant `
    "HOMELAB\HR:(OI)(CI)M" "HOMELAB\Domain Admins:(OI)(CI)F" "SYSTEM:(OI)(CI)F"
```

| Layer | HR | Domain Admins | Everyone else |
|---|---|---|---|
| **Share** | Change | Full | No access |
| **NTFS** | Modify | Full | No access (inheritance removed) |

> A user must pass **both** permission layers. The most restrictive one wins.

![hr-share-setup](Screenshots/hr-share-setup.png)

*Note the two `icacls` typos (`inhertitance`, and a space in `"SYSTEM: (OI)(CI)F"`) before the successful run.*

---

## 📜 5. Group Policy Objects

| GPO | Linked To | Type | Setting |
|---|---|---|---|
| **Login Banner** | `_HOMELAB/Computers` | Computer | Interactive logon message title + text |
| **HR Drive Map** | `_HOMELAB/Users` | User | Maps `H:` → `\\DC01\HR` (item-level targeting: HR group only) |
| **Screen Lock** | `_HOMELAB/Computers` | Computer | Interactive logon: Machine inactivity limit |

### 🎖️ Login Banner
A DoD-style consent banner shown before every login:
> **HOMELAB AUTHORIZED USE ONLY**
> This system is for authorized users only. All activity is monitored and logged.

![login-banner](Screenshots/05-login-banner.png)

### 📂 HR Drive Map
Configured under **User Configuration → Preferences → Windows Settings → Drive Maps**, with **item-level targeting** so only members of `HOMELAB\HR` receive the drive.

### 🔒 Screen Lock
Locks the workstation after a period of inactivity. It was tested at 60 seconds, then set to a production value (DoD STIGs require 15 minutes or less).

### 🔍 Verification
```cmd
gpresult /r /scope computer
```
Run elevated on CLIENT01. This confirmed the computer object is in `_HOMELAB/Computers`, that policy came from `DC01.homelab.local`, and that **Login Banner** applied:

![gpresult-computer](Screenshots/06a-gpresult-computer.png)

![gpresult-gpos](Screenshots/06b-gpresult-gpos.png)

*These were captured before the Screen Lock GPO was created; a re-run now also lists **Screen Lock**.*

---

## 🧪 6. Access Testing (Least Privilege)

| Test | User | Group | Expected | Result |
|---|---|---|---|---|
| H: drive appears + can create a file | Kevin Patel | HR | ✅ Access | ✅ Pass |
| No H: drive + `\\DC01\HR` blocked | Joe Rogers | IT-Support | 🚫 Access Denied | ✅ Pass |

**HR user (Kevin): the GPO mapped the H: drive automatically**

![hr-drive-mapped](Screenshots/07a-hr-drive-mapped.png)

**HR user can write to the share**

![hr-share-write](Screenshots/07b-hr-share-write.png)

**Non-HR user (Joe): access denied**

![access-denied](Screenshots/08-access-denied.png)

---

## 🛡️ 7. Audit Logging & Event Hunting

### 📜 Audit Policy GPO
Linked at the **domain level** (`homelab.local`) so it applies to both DC01 and CLIENT01.
Configured under **Computer Configuration → Policies → Windows Settings → Security Settings → Advanced Audit Policy Configuration → Audit Policies**:

| Category | Subcategory | Auditing |
|---|---|---|
| Account Logon | Credential Validation | Success, Failure |
| Account Management | User Account Management | Success, Failure |
| Account Management | Security Group Management | Success, Failure |
| Logon/Logoff | Logon | Success, Failure |
| Logon/Logoff | Account Lockout | Failure |
| Object Access | File Share | Failure |

Verified with `auditpol` after `gpupdate /force` on each machine:

![auditpol-client01](Screenshots/09a-auditpol-client01.png)

![auditpol-dc01](Screenshots/09b-auditpol-dc01.png)

### 🕵️ Simulated Activity → Detection

I generated activity on purpose, then found each action in the **Security** log (Event Viewer → Filter Current Log by Event ID).

| Event ID | Action | Logged On | Who | Target | Time |
|---|---|---|---|---|---|
| **4724** | Password reset | DC01 | `HOMELAB\Administrator` | `m.lee` | 3:53:30 PM |
| **4728** | Member added to global group | DC01 | `HOMELAB\Administrator` | `m.lee` → `IT-Support` | 3:54:24 PM |
| **4625** | Failed logon (Logon Type 10) | CLIENT01 | — | `j.rogers` | 3:50:02 PM |
| **4729** | Member removed from global group | DC01 | `HOMELAB\Administrator` | `m.lee` ✕ `IT-Support` | 4:40:02 PM |

#### 🔑 4724: Password reset
![event-4724-subject](Screenshots/10a-event-4724-subject.png)
![event-4724-target](Screenshots/10b-event-4724-target.png)

#### 👥 4728: User added to a group
![event-4728-subject](Screenshots/10c-event-4728-subject.png)
![event-4728-member](Screenshots/10d-event-4728-member.png)

#### ❌ 4625: Failed logon
![event-4625](Screenshots/10e-event-4625.png)

**Finding:** the Failure Reason was *"The user has not been granted the requested logon type at this machine"* (status `0xC000015B`) with **Logon Type 10** (Remote Desktop). Joe's password was correct. Hyper-V **Enhanced Session** connects over RDP, and standard users don't have the *Allow log on through Remote Desktop Services* right. This confirmed from the logs the root cause of the sign-in error I'd hit earlier: a **permissions issue, not an attack**.

Useful 4625 status codes:

| Status | Meaning |
|---|---|
| `0xC000006A` | Wrong password |
| `0xC0000064` | User name doesn't exist |
| `0xC000015B` | Logon type not granted |
| `0xC0000234` | Account locked out |

#### ➖ 4729: User removed from a group
![event-4729-subject](Screenshots/10f-event-4729-subject.png)
![event-4729-member](Screenshots/10g-event-4729-member.png)

### 🔗 Correlation
- The **4728** (add) and **4729** (remove) events share **Logon ID `0x5D362`**, which proves the same admin session made both changes. Marcus held IT-Support membership for about **46 minutes**.
- The **4724** reset came from a different session (`0x1EFE4D`). In an investigation, the Logon ID is how you pull together everything one session did.
- Filtering 4728 also surfaced older events from **11/17** (the PowerShell bulk-user script adding users to groups) and **11/20** (Joe's password resets). Domain controllers record some account-management events by default, so earlier lab work was already in the log.

**SOC takeaway:** a 4728 on a privileged group such as **Domain Admins** is a common high-priority alert, and many 4625s with Logon Type 10 from one source is the classic RDP brute-force pattern.

---

## 🛠️ Troubleshooting Log

Real problems I hit and how I solved them:

| Problem | Root Cause | Fix |
|---|---|---|
| Domain join failed: *"user name or password is incorrect"* | Used the **local** account password; domain joins are approved by the DC | Used domain admin credentials (`HOMELAB\Administrator`) |
| User's forced password change kept failing | New password contained part of the user's **name** (complexity rule) | Chose a password without the user's name |
| Password change still blocked after an admin reset | **Minimum password age** (1 day) from Default Domain Policy | Lowered `MinPasswordAge` to 0 **for the lab only** |
| *"To sign in remotely, you need the right to sign in through Remote Desktop Services"* | Hyper-V **Enhanced Session** uses RDP; standard users lack that right | Switched the VM to **Basic Session** |
| `foreach` failed: *"Missing variable name after foreach"* | Typed `&u` instead of `$u` | Fixed the variable name and re-ran |
| `New-ADUser` created a blank name | Ran the line **outside** the `foreach` loop, so `$u` was empty | Ran the full loop |
| `icacls` *"Invalid parameter"* | Typos: `inhertitance`, plus a space in `"SYSTEM: (OI)(CI)F"` | Corrected the syntax; read the error position |
| Event Viewer: *"Access is denied"* on the Security log | Standard users can't read the Security log | Ran Event Viewer as administrator |
| `gpresult /r` showed no computer GPOs | Standard users can only see user-scope results | Ran elevated with `/scope computer` |

![troubleshoot-password-policy](Screenshots/troubleshoot-password-policy.png)

*`LockoutThreshold: 0` ruled out an account lockout; `MinPasswordAge: 1.00:00:00` was the real blocker.*

**Tools used:** `whoami`, `gpresult`, `Get-ADUser`, `Get-ADGroupMember`, `Get-ADDefaultDomainPasswordPolicy`, `Unlock-ADAccount`, `net user`, `runas`, `auditpol`, Event Viewer

---

## 🧠 Key Concepts Learned

- **Local vs. domain accounts** (SAM vs. Active Directory)
- **OUs vs. containers:** GPOs can only link to OUs, sites, and domains
- **Computer vs. user policies:** computer policies apply at startup, user policies at logon
- **Share + NTFS permissions:** most restrictive wins
- **Item-level targeting** in Group Policy Preferences
- **Password policy:** complexity (no username), minimum age, history, lockout
- **Least privilege:** access by group, separate admin accounts
- **Machine accounts** (`CLIENT01$`) and how they appear in logs
- **Domain admins are local admins** on every domain-joined machine

---

## 🔜 Next Steps

- [x] **Audit policy GPO:** enable detailed logon and account-management logging
- [x] **Event Viewer hunt:** password reset (**4724**), group changes (**4728/4729**), failed logons (**4625**)
- [ ] Deploy **LAPS** for unique local admin passwords
- [ ] Forward logs to a **SIEM** (e.g., Wazuh / Splunk) for detection practice
- [ ] Build an isolated **attack/detect** segment

---

## 🔐 Security Note

All passwords are excluded from this repository. Lab credentials are stored in a password manager. This is an isolated home lab for learning purposes.
