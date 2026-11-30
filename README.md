
# Enterprise Active Directory Home Lab

## Project Overview

Designed, deployed, and administered a simulated enterprise Windows domain environment using Oracle VirtualBox. This project demonstrates practical skills in Active Directory administration, identity and access management, Group Policy, file sharing, and IT support troubleshooting.

## Technologies Used

- Windows Server 2025
- Windows 11
- Oracle VirtualBox
- Active Directory Domain Services (AD DS)
- DNS
- Group Policy Management
- SMB File Sharing
- NTFS Permissions
- Windows Command Prompt

## Lab Environment

| Component | Configuration |
|---|---|
| Domain Controller | DC01 |
| Client Workstation | CLIENT01 |
| Domain | corp.example.test |
| NetBIOS Name | CORP |
| Departments | Finance, HR, IT, Sales |

## Infrastructure Architecture

```mermaid
flowchart TD
    A["DC01 - Domain Controller"] --> B["Active Directory and DNS"]
    A --> C["Group Policy"]
    A --> D["SMB File Shares"]
    B --> E["CLIENT01 - Windows 11"]
    C --> E
    D --> E
    D --> F["Finance"]
    D --> G["HR"]
    D --> H["IT"]
    D --> I["Sales"]
```

## Implementation

### 1. Active Directory Administration

- Deployed and configured a Windows Server domain controller.
- Established an Active Directory domain.
- Created organizational units for employees, workstations, security groups, and service accounts.
- Created departmental user accounts and security groups.
- Joined a Windows 11 workstation to the domain.
- Verified domain authentication.

### 2. Group Policy and Security

- Created and deployed a workstation security GPO.
- Configured automatic workstation locking after five minutes of inactivity.
- Configured an account lockout threshold of five failed login attempts.
- Configured a 15-minute lockout duration and observation window.
- Verified Group Policy application using gpupdate and gpresult.

### 3. Identity and Account Management

- Performed administrative password resets.
- Enforced password changes at the next user logon.
- Simulated account lockouts through failed authentication attempts.
- Unlocked affected accounts and verified restored access.

### 4. Departmental File Sharing

- Created dedicated SMB shares for Finance, HR, IT, and Sales.
- Configured share-level and NTFS permissions.
- Implemented role-based access control through departmental security groups.
- Verified authorized read/write access.
- Confirmed unauthorized cross-department access was denied.

### 5. Automated Network Drive Mapping

- Configured Group Policy Preferences for network drive mapping.
- Implemented security group-based item-level targeting.
- Automatically assigned the Z: drive to each employee's departmental share.
- Verified successful drive mapping across all four departments.

## Testing and Validation

| Test | Result |
|---|---|
| Domain authentication | Passed |
| Group Policy application | Passed |
| Automatic workstation locking | Passed |
| Password reset | Passed |
| Forced password change | Passed |
| Account lockout | Passed |
| Account unlocking | Passed |
| Authorized file access | Passed |
| Unauthorized access prevention | Passed |
| Automatic departmental drive mapping | Passed |

## Troubleshooting Experience

- Diagnosed incorrect SMB share paths.
- Resolved security group naming mismatches.
- Corrected NTFS permission inheritance.
- Verified Group Policy application using command-line tools.
- Tested access controls using departmental user accounts.

## Skills Demonstrated

- Windows Server administration
- Active Directory administration
- Identity and access management
- Group Policy management
- Role-based access control
- Windows workstation administration
- File and folder permissions
- Technical troubleshooting
- Infrastructure deployment

## Project Status

Technical implementation and functional testing completed.

## Screenshots and Validation Evidence

### 1. Active Directory Organizational Units
Departmental OU hierarchy and centralized domain organization.

![Organizational Units](screenshots/01-ad-organizational-units.png)

### 2. Departmental Security Groups
Security groups used to manage departmental access permissions.

![Security Groups](screenshots/02-security-groups.png)

### 3. Group Policy Management
Custom Group Policy Objects linked to their respective organizational units.

![Group Policy](screenshots/03-group-policy.png)

### 4. Account Lockout Policy
Verification of the domain account lockout threshold, duration, and observation window.

![Account Lockout Policy](screenshots/04-account-lockout-policy.png)

### 5. Departmental SMB Shares
Command-line verification of all four departmental network shares.

![SMB Shares](screenshots/05-smb-shares.png)

### 6. NTFS Permissions
Group-based access control with restricted departmental permissions.

![NTFS Permissions](screenshots/06-ntfs-permissions.png)

### 7. Automatic Network Drive Mapping
Successful client-side verification of the Finance Z: drive.

![Mapped Network Drive](screenshots/07-mapped-network-drive.png)

### 8. Unauthorized Access Prevention
Verification that a Finance employee cannot access the HR network share.

![Access Denied](screenshots/08-access-denied.png)
