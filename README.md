# Home Lab: Active Directory + Microsoft Entra ID Hybrid Identity

A hybrid identity lab that connects on-premises Active Directory to Microsoft Entra ID. I built it in phases, and each phase has a step-by-step record with screenshots as evidence and a log of the problems I hit and how I fixed them.

## About this lab

I'm an IT Technician and Systems Administrator with 10+ years of experience running Windows environments (200+ workstations, AD, DNS, DHCP, GPO, virtualization, backup, PowerShell automation, L2/L3 support).

I built this lab to take that on-premises experience into hybrid cloud identity. It covers syncing users to Microsoft Entra ID, Hybrid Join, Conditional Access, passwordless MFA and Self-Service Password Reset with writeback. It is also my hands-on preparation for **AZ-104: Microsoft Azure Administrator**.

**Certifications**
- Microsoft Certified: Azure Fundamentals (AZ-900)
- Microsoft Applied Skills: Administer Active Directory Domain Services
- Microsoft Applied Skills: Get Started with Azure Management Tasks
- AZ-104: Microsoft Azure Administrator (in progress)

**Connect:** [LinkedIn](https://www.linkedin.com/in/rainier-isambert-2318021aa)

## Skills demonstrated

| Area | What I did in this lab | Phase |
|------|------------------------|-------|
| Active Directory | Built a 2-DC domain (Server 2016 + 2022), DNS, OU design, UPN suffix migration | 1, 3, 9 |
| AD health | Checked replication and FSMO with `dcdiag`, `repadmin`, `netdom` | 2, 8 |
| Hybrid identity | Entra Connect Sync with Password Hash Sync, OU-based sync scope | 4, 9 |
| Device identity | Hybrid Microsoft Entra Join of a Windows 11 client | 5 |
| Authentication | Authentication Methods Policy, Microsoft Authenticator, Temporary Access Pass, FIDO2, number matching, passwordless phone sign-in | 6 |
| Zero Trust access | Conditional Access: MFA for all users, block legacy auth, admin MFA, require a hybrid joined device, break glass account, Report-only testing | 7 |
| Self-service | SSPR with Password Writeback to on-prem AD, checked in the audit logs | 8 |
| Troubleshooting | Fixed `error_missing_device`, `SSPR_0011` and `SSPR_0029` (AdminSDHolder / `adminCount`) | 5, 8 |
| Automation | PowerShell: `ADSync` cmdlets, `Set-ADUser`, sync cycles | 4, 5, 8 |

## Architecture

```text
                Microsoft Entra ID (cloud tenant)
                              │
         Password Hash Sync + Password Writeback + Hybrid Join
                              │
                   Microsoft Entra Connect (VS2)
                              │
                 On-premises Active Directory
                 mercedesrainier.com (CloudSync OU in scope)
                              │
            ┌─────────────────┴─────────────────┐
            │                                   │
  SV1 (Windows Server 2016)  ◄─ replication ─►  VS2 (Windows Server 2022)
  DC + DNS + FSMO                               DC + GC + Entra Connect
                              │
                    USER1 (Windows 11)
                 Domain joined + Hybrid joined
```

## Infrastructure

| Server | OS | Role | IP |
|--------|----|------|----|
| SV1 | Windows Server 2016 | Domain Controller, DNS, FSMO | 192.168.0.10 |
| VS2 | Windows Server 2022 | Domain Controller, Global Catalog, Entra Connect | 192.168.0.3 |
| USER1 | Windows 11 | Domain joined, Hybrid Microsoft Entra joined | DHCP |

**Domain:** mercedesrainier.com  
**NetBIOS:** MERCEDESRAINIER  
**Tenant:** [Redacted].onmicrosoft.com  
**Hypervisor:** Oracle VirtualBox  
**Licensing:** Microsoft 365 E5

## Troubleshooting index

| Phase | Symptom | Root cause | Fix |
|-------|---------|-----------|-----|
| 5 | Hybrid Join fails with `error_missing_device` | The computer's OU (`Workstations`) was outside the Entra Connect sync scope | Added the OU to scope, ran `Start-ADSyncSyncCycle -PolicyType Initial` |
| 8 | `SSPR_0011`: no password reset policy | The SSPR policy and licensing were not in place | Assigned an M365 E5 license, verified the methods and the SSPR config |
| 8 | `SSPR_0029`: on-prem config not set up | The user still had `adminCount = 1` and ACL inheritance turned off (AdminSDHolder), so the sync account couldn't write the password | Cleared `adminCount`, restored inheritance, verified MSOL permissions, ran a delta sync |

## Lab phases

Click a phase to see its steps and evidence.


<details>
<summary><strong>Phase 1 – Active Directory + DNS</strong></summary>

- AD DS installed
- DNS configured
- Client joined to domain

**Evidence:**  
![Domain Controllers](screenshots/Domain-Controllers.png)
---

</details>

<details>
<summary><strong>Phase 2 – Replication + FSMO</strong></summary>

- `dcdiag /q` clean
- `repadmin /replsummary` clean
- FSMO roles verified

**Evidence:**  
![Replication](screenshots/repadmin%20replsummary.png)  
![FSMO](screenshots/netdom%20query%20fsmo.png)

---

</details>

<details>
<summary><strong>Phase 3 – UPN + Tenant</strong></summary>

- All UPNs changed from `.local` to `.com`
- Tenant and Global Admin validated

**Evidence:**  
![OU Users](screenshots/OU%20users.png)

---

</details>

<details>
<summary><strong>Phase 4 – Microsoft Entra Connect</strong></summary>

- Method: Password Hash Synchronization (PHS)
- Source anchor: Azure managed
- All users synchronized successfully

**Evidence:**  
![Entra Connect Complete](screenshots/Microsoft%20Entra%20Connect%20-%20Configuration%20Complete.png)  
![Users synchronized in Entra ID](screenshots/Users%20synchronized%20in%20Entra%20ID.png)  
![Hybrid Identity](screenshots/Hybrid%20Identity.png)

---

</details>

<details>
<summary><strong>Phase 5 – Hybrid Microsoft Entra Join</strong></summary>

### Problem found
USER1 was in `OU=Workstations`, but that OU was **not** included in Entra Connect scope.  
Error: `error_missing_device`

### Solution
1. Included the Workstations OU in Entra Connect
2. Ran `Start-ADSyncSyncCycle -PolicyType Initial`

### Result
AzureAdJoined : YES
DomainJoined  : YES
USER1 appears correctly in Microsoft Entra → Devices

**Evidence:**  
![Workstations OU](screenshots/Workstations-OU.png)  
![Hybrid Join Ready](screenshots/HybridJoin-ReadyToConfigure.png)  
![Hybrid Join Complete](screenshots/HybridJoin-ConfigurationComplete.png)  
![USER1 in Entra](screenshots/EntraDevices-USER1.png)  
![Hybrid Join Success](screenshots/HybridJoin-Success.png)


---
<br>

</details>

<details>
<summary><strong>Phase 6 – Multi-Factor Authentication (MFA) & Passwordless Authentication</strong></summary>

### Objectives

- Configure Authentication Methods Policy
- Configure Temporary Access Pass (TAP)
- Register Microsoft Authenticator
- Enable Registration Campaign
- Enable Passwordless Phone Sign-in
- Validate Passwordless Authentication

<br>

### Authentication Methods Policy

Configured authentication methods:

| Method | Status |
|----------|----------|
| Microsoft Authenticator | Enabled |
| Temporary Access Pass (TAP) | Enabled |
| Passkey (FIDO2) | Enabled |
| Software OATH | Enabled |
| SMS | Disabled |
| Voice Call | Disabled |

<br>

**Evidence:**  

### Authentication Methods Policy

**Authentication Methods Policies**

![Authentication Methods Policies](screenshots/AuthenticationMethods-Policies.png)

**Microsoft Authenticator Policy**

![Microsoft Authenticator Policy](screenshots/MicrosoftAuthenticator-Policy.png)

**Microsoft Authenticator Advanced Settings**

![Microsoft Authenticator Advanced Settings](screenshots/MicrosoftAuthenticator-AdvancedSettings.png)
<br>

### Temporary Access Pass (TAP)

Configured TAP policy:

- One-time use enabled
- Length: 8 characters
- Default lifetime: 1 hour
- Minimum lifetime: 1 hour
- Maximum lifetime: 8 hours

A Temporary Access Pass was successfully generated for the test user account and used as a bootstrap authentication method.

<br>

**Evidence:**  

### Temporary Access Pass (TAP)

**Temporary Access Pass Policy**

![Temporary Access Pass Policy](screenshots/TemporaryAccessPass-Policy.png)

**Temporary Access Pass Configuration**

![Temporary Access Pass Configuration](screenshots/TemporaryAccessPass-Configuration.png)

**Temporary Access Pass Created**

![Temporary Access Pass Created](screenshots/TemporaryAccessPass-Created.png)

**Temporary Access Pass Authentication Request**

![Temporary Access Pass Authentication Request](screenshots/tap%20requested.png)

<br>

### Microsoft Authenticator Registration

Microsoft Authenticator was successfully registered on:

```text
motorolamoto g15
```

Default authentication method automatically changed to:

```text
Microsoft Authenticator notification
```

<br>

**Evidence:**  

### Microsoft Authenticator Registration

**Microsoft Authenticator Successfully Registered**

![Microsoft Authenticator Registered](screenshots/MicrosoftAuthenticator-Registered.png)

### Registration Campaign

Registration campaign configured with:

```text
State: Enabled
Authentication Method: Microsoft Authenticator
Included Users: All users
Excluded Users: None
```

<br>

**Evidence:**  

**Registration Campaign Configuration**

![Registration Campaign Configuration](screenshots/RegistrationCampaign-Configured.png)

<br>

### Passwordless Authentication

Passwordless Phone Sign-in enabled for:

```text
[Redacted].onmicrosoft.com
```

Verification completed successfully:

- MFA Capable = Yes
- Passwordless Capable = Yes
- Default MFA Method = Microsoft Authenticator

<br>

**Evidence:**  

**Passwordless Authentication Capability**

![Passwordless Authentication Capability](screenshots/Passwordless-Capable.png)


<br>

### Validation

A Passwordless Authentication test was performed from USER1.

Result:

- Username entered
- Microsoft Authenticator Number Matching challenge received
- No password required
- Authentication completed through Microsoft Authenticator

Passwordless sign-in validated successfully.

<br>

**Evidence:**  

**Passwordless Authentication Validation**

![Passwordless Authentication Validation](screenshots/Passwordless-Validation.png)

<br>

### Result

✅ Microsoft Authenticator deployed

✅ Temporary Access Pass configured

✅ Registration Campaign enabled

✅ Passwordless Phone Sign-in enabled

✅ Number Matching enabled

✅ Multi-Factor Authentication validated

✅ Passwordless Authentication validated

<br>

</details>

<details>
<summary><strong>Phase 7 – Conditional Access Policies</strong></summary>

## Objectives

Implement and validate Microsoft Entra ID Conditional Access policies to strengthen identity protection, enforce multi-factor authentication (MFA), block legacy authentication protocols, and ensure secure access from trusted devices.

---

## Implemented Policies

### Policy 1 - Require MFA for All Users

Configured a Conditional Access policy requiring multi-factor authentication for all user sign-ins using modern authentication protocols.

![Require MFA for All Users](screenshots/conditional-access-mfa-enforced.png)

---

### Policy 2 - Block Legacy Authentication

Created a policy to block legacy authentication protocols that do not support modern security controls such as MFA.

![Block Legacy Authentication](screenshots/block-legacy-authentication.png)

---

### Policy 3 - Require MFA for Administrative Roles

Configured a dedicated Conditional Access policy requiring MFA for privileged administrative accounts.

![Administrative MFA Policy](screenshots/Conditional%20Access%20Admin%20MFA%20Policy.png)

---

### Policy 4 - Require Hybrid Joined Device

Implemented device-based access controls requiring Microsoft Entra Hybrid Joined devices for selected resources.

![Hybrid Device Requirement](screenshots/Conditional%20Access%20Hybrid%20Device%20Requirement.png)

---

## Additional Configuration

### Disable Security Defaults

Disabled Security Defaults before implementing custom Conditional Access policies.

![Security Defaults Disabled](screenshots/security-defaults-disabled.png)

### Break Glass Account

Created an emergency access (Break Glass) account to ensure administrative access during Conditional Access or MFA outages.

![Break Glass Account](screenshots/break-glass-account-created.png)

---

## Validation

### Verified Policy Assignment

Confirmed all Conditional Access policies were assigned to the intended users, groups, and administrative roles.

### Verified Report-Only Results

Validated policy behavior using Report-only mode before enforcement.

### Verified Conditional Access Evaluation

Reviewed sign-in logs and Conditional Access results to confirm policy evaluation and application.

### Verified Successful User Sign-In

Tested user sign-ins to verify expected MFA prompts and device compliance requirements.

---

## Results

- All modern authentication requests are evaluated through Conditional Access.
- Legacy authentication is blocked.
- Privileged accounts are protected with MFA.
- Hybrid identity and device-based access controls are validated.
- Emergency administrative access is available through a Break Glass account.

 </details>

<details>
<summary><strong>Phase 8 - Self Service Password Reset (SSPR)</strong></summary>

# Implementation Steps

## Step 1 - Verify Entra Connect Health

Validated Microsoft Entra Connect synchronization health.

### PowerShell

```powershell
Get-ADSyncScheduler
```

### Result

- SyncCycleEnabled = True

### Screenshot

![Entra Connect Healthy](screenshots/Entra-Connect-Healthy.png)

---

## Step 2 - Open Microsoft Entra Connect

Opened Microsoft Entra Connect and launched the configuration wizard.

### Screenshot

![Entra Connect Configure](screenshots/Entra-Connect-Configure.png)

---

## Step 3 - Enable Password Writeback

Enabled Password Writeback in Microsoft Entra Connect.

### Configuration

- Password Hash Synchronization
- Password Writeback

### Screenshot

![Password Writeback Enabled](screenshots/Password-Writeback-Enabled.png)

---

## Step 4 - Configure Authentication Methods

Configured authentication methods required for Self-Service Password Reset.

### Enabled Methods

- Microsoft Authenticator
- Temporary Access Pass

### Screenshot

![Authentication Methods](screenshots/Authentication-Methods.png)

---

## Step 5 - Enable Self-Service Password Reset

Configured SSPR for users.

### Screenshot

![SSPR Enabled](screenshots/SSPR-Enabled.png)

---

## Step 6 - Configure SSPR Methods

Configured password reset requirements.

### Settings

- Two authentication methods required
- Security Questions disabled

### Screenshot

![SSPR Methods](screenshots/SSPR-Methods.png)

---

## Step 7 - Register User Security Information

Registered authentication methods for the synchronized user account.

### Registered Methods

- Microsoft Authenticator
- Mobile Phone

### Screenshot

![User Security Information](screenshots/User-Security-Info.png)

---

## Step 8 - Run Delta Synchronization

Forced synchronization between Active Directory and Microsoft Entra ID.

### PowerShell

```powershell
Start-ADSyncSyncCycle -PolicyType Delta
```

### Result

- Success

### Screenshot

![Delta Sync Success](screenshots/Delta-Sync-Success.png)

---

## Step 9 - Verify SSPR Workflow

Validated that the user successfully entered the Self-Service Password Reset process.

### Screenshot

![SSPR Verification Step](screenshots/SSPR-Verification-Step.png)

---

## Step 10 - Complete Password Reset

Successfully completed the reset process through Microsoft Entra ID.

### Result

- Password successfully reset

### Screenshot

![SSPR Success](screenshots/SSPR-Success.png)

---

## Step 11 - Validate Password Writeback

Verified that the password reset performed in Microsoft Entra ID was written back to the on-premises Active Directory account.

### Validation

- Password accepted by Microsoft 365
- Password accepted by Microsoft Entra ID
- Password accepted by Windows sign-in

### Screenshot

![Password Writeback Validated](screenshots/Password-Writeback-Validated.png)

---

## Step 12 - Review Audit Logs

Reviewed Microsoft Entra Audit Logs and confirmed that the Self-Service Password Reset activity was successfully recorded.

### Verification

- Self-service password reset flow activity progress
- Status: Success
- User successfully reset password

### Screenshot

![Audit Logs Password Reset](screenshots/Audit-Logs-Password-Reset.png)

---

## Step 13 - Final Replication Health Check

Validated Active Directory replication health.

### PowerShell

```powershell
repadmin /replsummary
```

### Result

- No replication failures detected

### Screenshot

![Replication Healthy](screenshots/Replication-Healthy.png)

---

# Troubleshooting

## Issue 1: SSPR_0011

### Error

```text
Your organization hasn't set up a password reset policy
```

### Resolution

- Assigned Microsoft 365 E5 license
- Verified authentication methods
- Confirmed SSPR configuration

---

## Issue 2: SSPR_0029

### Error

```text
Your organization hasn't properly set up the on-premises configuration for password reset
```

### Root Cause

The user account retained residual administrative protection:

- adminCount = 1
- ACL inheritance disabled

### Resolution

```powershell
Set-ADUser [Redacted] -Clear adminCount
```

- Removed administrative group membership
- Restored ACL inheritance
- Verified MSOL account permissions
- Executed Delta Synchronization

After remediation, Password Writeback functioned successfully.

---

# Results

✅ Active Directory synchronized with Microsoft Entra ID

✅ Password Hash Synchronization configured

✅ Password Writeback configured and validated

✅ Self-Service Password Reset fully operational

✅ Audit Logs successfully recorded reset activity

✅ Active Directory replication healthy

✅ Hybrid identity workflow successfully validated

---

# Key Technologies

- Active Directory Domain Services
- Microsoft Entra ID
- Microsoft Entra Connect Sync
- Password Hash Synchronization
- Password Writeback
- Self-Service Password Reset (SSPR)
- Microsoft Authenticator
- Microsoft 365 E5
- PowerShell

<br>

</details>

<details>
<summary><strong>Phase 9 - Configure OU-Based Synchronization Scope</strong></summary>


## Objective

Configure Microsoft Entra Connect to synchronize only a dedicated Organizational Unit (OU) structure. This limits synchronization to required users and groups while excluding unnecessary Active Directory objects.

---

## Step 1: Review Current Synchronization Scope

On **VS2**, Microsoft Entra Connect was opened and the current synchronization scope was reviewed through the **Domain and OU Filtering** configuration page.

### Evidence

#### Current Synchronization Scope

![DomainAndOUFiltering](screenshots/DomainAndOUFiltering.png)

---

## Step 2: Create Dedicated Synchronization OUs

A dedicated synchronization structure was created in Active Directory Users and Computers.

### OU Structure

```text
MERCEDESRAINIER
└── CloudSync
    ├── Users
    └── Groups
```

### Evidence

#### CloudSync OU Structure

![CloudSyncOUStructure](screenshots/CloudSyncOUStructure.png)

---

## Step 3: Move Required Objects

Only objects required for synchronization were moved into the new synchronization scope.

### Moved Objects

- Test users
- Lab administrator accounts
- Groups required for later phases

### Excluded Objects

- Domain Controllers
- Service Accounts
- Server Objects

### Evidence

#### Users Moved to Synchronization Scope

![CloudSyncUsers](screenshots/CloudSyncUsers.png)

#### Groups Moved to Synchronization Scope

![CloudSyncGroups](screenshots/CloudSyncGroups.png)

---

## Step 4: Configure OU Filtering

Microsoft Entra Connect was reconfigured to synchronize only the dedicated CloudSync OU.

### Selected OUs

```text
CloudSync
├── Users
└── Groups
```

All other OUs were excluded from synchronization.

### Evidence

#### OU Filtering Configuration

![CloudSyncOUFiltering](screenshots/CloudSyncOUFiltering.png)

#### Configuration Successfully Applied

![OUFilteringApplied](screenshots/OUFilteringApplied.png)

---

## Step 5: Run Synchronization

A synchronization cycle was executed to apply the new OU filtering configuration and update Microsoft Entra ID.

---

## Step 6: Verify Synchronization in Microsoft Entra Admin Center

Verification was performed to confirm:

- Users remain synchronized
- Groups remain synchronized
- Excluded OUs are no longer synchronized
- No synchronization errors exist

### Evidence

#### Synchronized Users

![SyncedUsers](screenshots/SyncedUsers.png)

#### Synchronized Groups

![SyncedGroups](screenshots/SyncedGroups.png)

#### Synchronization Health

![SynchronizationHealth](screenshots/SynchronizationHealth.png)

---

## Result

The Microsoft Entra Connect synchronization scope was successfully reduced to a dedicated OU structure.

Only objects located within the following scope are synchronized:

```text
CloudSync
├── Users
└── Groups
```

The synchronization service reports a healthy status with no active alerts, and synchronized users and groups are successfully present in Microsoft Entra ID.

</details>

<br>

## Completed ✅

- [x] Deploy Windows Server 2016 Domain Controller (SV1)
- [x] Deploy Windows Server 2022 Domain Controller (VS2)
- [x] Configure Active Directory Domain Services (AD DS)
- [x] Configure DNS
- [x] Verify AD Replication
- [x] Verify FSMO Roles
- [x] Configure Microsoft Entra Connect
- [x] Configure Password Hash Synchronization (PHS)
- [x] Configure Hybrid Microsoft Entra Join
- [x] Register Windows 11 Hybrid Joined Device
- [x] Configure Authentication Methods Policy
- [x] Configure Temporary Access Pass (TAP)
- [x] Register Microsoft Authenticator
- [x] Configure Registration Campaign
- [x] Enable Passwordless Authentication
- [x] Validate MFA and Passwordless Authentication
- [x] Conditional Access Policies
- [x] Configure Self-Service Password Reset (SSPR)
- [x] Configure Password Writeback
- [x] Validate On-Premises Password Writeback
- [x] Verify SSPR Audit Logs
- [x] Configure OU-Based Synchronization Scope (CloudSync)

<br>

# 🚀 TODO Roadmap

<br>

## Next Phase 🎯

Phase 10 - Group Based Access

- ⏳ Groups: GG-IT-Admins, GG-HelpDesk, GG-AzureUsers
- ⏳ Synchronize groups through `CloudSync\Groups`
- ⏳ Group-based permissions and licensing
- ⏳ Joiner / Mover / Leaver lifecycle, automated with PowerShell

<br>

## Planned 📋

- [ ] Phase 11 - Group Policy Objects (GPO)
- [ ] Phase 12 - Microsoft Intune (Enrollment, Compliance, Configuration Profiles)
- [ ] Phase 13 - Windows LAPS
- [ ] Phase 14 - File and Print Services (FS01, PRN01)
- [ ] Phase 15 - Certificate Services (CA01)
- [ ] Phase 16 - Windows Admin Center
- [ ] Phase 17 - Microsoft 365 Administration (Exchange Online, Teams, SharePoint, OneDrive)
- [ ] Phase 18 - Azure Infrastructure (VNet, VM, Storage, RBAC, Policy, Monitor, Backup, Arc)
- [ ] Phase 19 - Swiss Sniper Application on Azure
- [ ] Phase 20 - Monitoring (PRTG / Zabbix / Grafana)
- [ ] Phase 21 - Active Directory Hardening
- [ ] Phase 22 - Microsoft Defender, Identity Protection, PIM, Zero Trust
- [ ] Phase 23 - Active Directory Backup and Recovery
- [ ] Phase 24 - FSMO Role Transfer
- [ ] Phase 25 - SV1 Decommission, Entra Cloud Sync evaluation, single Windows Server 2022 DC

### Optional

- [ ] Core Windows Services (DHCP, advanced DNS, WSUS)

### Ongoing

- [ ] PowerShell automation (`/scripts` folder)
- [ ] Network and IP plan
- [x] Troubleshooting index and Skills Demonstrated table (see the top of this page)

<br>
