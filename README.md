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

📸 `screenshots/01-ou-structure.png`

---

## 👥 2. Users & Groups

**Security groups** (Global, Security) in `_HOMELAB/Groups`:

| Group | Purpose |
|---|---|
| `IT-Support` | IT staff |
| `HR` | Human Resources, access to the HR share |
| `Sales` | Sales staff |

**Users** were assigned to groups by job role (**least privilege**). For example, Joe Rogers (`j.rogers`) is in `IT-Support` and Kevin Patel (`k.patel`) is in `HR`.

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

📸 `screenshots/02-users-created.png`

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

📸 `screenshots/03-welcome-to-domain.png`
📸 `screenshots/04-whoami.png`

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

📸 `screenshots/05-login-banner.png`

### 📂 HR Drive Map
Configured under **User Configuration → Preferences → Windows Settings → Drive Maps**, with **item-level targeting** so only members of `HOMELAB\HR` receive the drive.

### 🔒 Screen Lock
Locks the workstation after a period of inactivity. It was tested at 60 seconds, then set to a production value (DoD STIGs require 15 minutes or less).

### 🔍 Verification
```cmd
gpresult /r /scope computer
```
```
Applied Group Policy Objects
-----------------------------
    Screen Lock
    Login Banner
    Default Domain Policy
```

📸 `screenshots/06-gpresult.png`

---

## 🧪 6. Access Testing (Least Privilege)

| Test | User | Group | Expected | Result |
|---|---|---|---|---|
| H: drive appears + can create a file | Kevin Patel | HR | ✅ Access | ✅ Pass |
| No H: drive + `\\DC01\HR` blocked | Joe Rogers | IT-Support | 🚫 Access Denied | ✅ Pass |

📸 `screenshots/07-hr-share-access.png`
📸 `screenshots/08-access-denied.png`

---

## 🛠️ Troubleshooting Log

Real problems I hit and how I solved them:

| Problem | Root Cause | Fix |
|---|---|---|
| Domain join failed: *"user name or password is incorrect"* | Used the **local** account password; domain joins are approved by the DC | Used domain admin credentials (`HOMELAB\Administrator`) |
| User's forced password change kept failing | New password contained part of the user's **name** (complexity rule) | Chose a password without the user's name |
| Password change still blocked after an admin reset | **Minimum password age** (1 day) from Default Domain Policy | Lowered `MinPasswordAge` to 0 **for the lab only** |
| *"To sign in remotely, you need the right to sign in through Remote Desktop Services"* | Hyper-V **Enhanced Session** uses RDP; standard users lack that right | Switched the VM to **Basic Session** |
| `New-ADUser` created a blank name | Ran the line **outside** the `foreach` loop, so `$u` was empty | Ran the full loop |
| `icacls` *"Invalid parameter"* | Typos: `inhertitance`, plus a space in `"SYSTEM: (OI)(CI)F"` | Corrected the syntax; read the error position |
| `gpresult /r` showed no computer GPOs | Standard users can only see user-scope results | Ran elevated with `/scope computer` |

**Tools used:** `dcdiag`, `whoami`, `gpresult`, `Get-ADUser`, `Get-ADGroupMember`, `Get-ADDefaultDomainPasswordPolicy`, `Unlock-ADAccount`, `net user`, `runas`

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

- [ ] **Audit policy GPO:** enable detailed logon and account-management logging
- [ ] **Event Viewer hunt:** find failed logons (**4625**), successful logons (**4624**), and password resets (**4724**)
- [ ] Deploy **LAPS** for unique local admin passwords
- [ ] Forward logs to a **SIEM** (e.g., Wazuh / Splunk) for detection practice
- [ ] Build an isolated **attack/detect** segment

---

## 🔐 Security Note

All passwords are excluded from this repository. Lab credentials are stored in a password manager. This is an isolated home lab for learning purposes.
