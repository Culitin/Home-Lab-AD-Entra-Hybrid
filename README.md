# Home Lab - Active Directory + Microsoft Entra ID Hybrid
## 1. Visual Architecture

        Microsoft Entra ID
                        Cloud Tenant
                             │
                             │
      Password Hash Sync (PHS) + Hybrid Entra Join
                             │
                             ▼
                 Microsoft Entra Connect
                            (VS2)
                             │
                             ▼
               On-Premises Active Directory
                             │
              ┌──────────────┴──────────────┐
              │                             │
              ▼                             ▼

      SV1 (Windows Server 2016)    VS2 (Windows Server 2022)
           DC + DNS + FSMO          DC + GC + Entra Connect

                ◄─── Replication ───►

                            

                   USER1 (Windows 11)
                      Domain Joined
                      Hybrid Joined
                   Microsoft Authenticator
                    Passwordless Enabled
                      
Fully functional hybrid identity lab.

## Infrastructure

| Server | OS | Role | IP |
|--------|----|------|----|
| SV1 | Windows Server 2016 | Domain Controller, DNS, FSMO | 192.168.0.10 |
| VS2 | Windows Server 2022 | Domain Controller, Global Catalog, Entra Connect | 192.168.0.3 |
| USER1 | Windows 11 | Hybrid Microsoft Entra Joined | - |

**Domain:** mercedesrainier.com  
**NetBIOS:** MERCEDESRAINIER  
**Tenant:** [Redacted].onmicrosoft.com

---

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

<br>

</details>

# 🚀 TODO Roadmap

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

<br>

## Next Phase 🎯
Phase 8 - Self Service Password Reset (SSPR)

<br>

## Planned 📋


### Endpoint Management

- [ ] Microsoft Intune Enrollment
- [ ] Compliance Policies
- [ ] Configuration Profiles
- [ ] Device Management
- [ ] Windows LAPS
- [ ] Group Policy Objects (GPO)

### Infrastructure Services

- [ ] File Server (FS01)
- [ ] Print Server (PRN01)
- [ ] Certificate Services (CA01)
- [ ] Windows Admin Center

### Security

- [ ] Microsoft Defender
- [ ] Identity Protection
- [ ] Privileged Identity Management (PIM)
- [ ] Zero Trust Architecture

### Monitoring & Operations

- [ ] PRTG / Zabbix / Grafana Monitoring
- [ ] Domain Controller Health Monitoring
- [ ] DNS Monitoring
- [ ] Performance Metrics

### Migration & Modernization

- [ ] FSMO Role Transfer
- [ ] SV1 Decommission
- [ ] Microsoft Entra Cloud Sync
- [ ] Single Windows Server 2022 Domain Controller

<br>
