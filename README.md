Public Safety Microsoft 365 & Identity Administration Lab

Overview

This project simulates a public safety environment utilizing Microsoft Entra ID, Microsoft 365, Microsoft Intune, SharePoint Online, Microsoft Teams, Conditional Access, Multi-Factor Authentication (MFA), Role-Based Access Control (RBAC), and Identity Governance.

The objective of this lab is to demonstrate identity administration, access management, user lifecycle management, endpoint management, and security controls commonly used within public safety and government organizations.

Technologies

Microsoft Entra ID
Microsoft Intune
Microsoft 365
SharePoint Online
Microsoft Teams
Conditional Access
Multi-Factor Authentication (MFA)
Role-Based Access Control (RBAC)
Identity Governance
Public Safety Departments

Patrol Division
Dispatch Center
Records Division
Investigations Division
Command Staff
Information Technology
Identity Administration

Security Groups Created

Public Safety - Patrol
Public Safety - Dispatch
Public Safety - Records
Public Safety - Investigations
Public Safety - Command Staff
Public Safety - IT
Security groups were created to support:

Role-Based Access Control (RBAC)
Group-Based Licensing
Microsoft Teams Access
SharePoint Permissions
Identity Governance Processes
Least-Privilege Access Controls
User Accounts Created

Command Staff

Chief Johnson
Captain Smith
Patrol Division

Sergeant Miller
Officer Jones
Officer Davis
Dispatch Center

Dispatcher Brown
Dispatcher Walker
Investigations Division

Detective Wilson
Detective Taylor
Records Division

Records Clerk
Information Technology

IT Admin
Group Membership Assignments

Command Staff

Chief Johnson
Captain Smith
Patrol Division

Sergeant Miller
Officer Jones
Officer Davis
Dispatch Center

Dispatcher Brown
Dispatcher Walker
Investigations Division

Detective Wilson
Detective Taylor
Records Division

Records Clerk
Information Technology

IT Admin
Microsoft 365 Licensing

Licensing Strategy

A licensing plan was developed for the Public Safety Microsoft 365 environment based on user roles, department responsibilities, and access requirements.

Planned License Assignments

Department	Planned License
Command Staff	Microsoft 365 Business Premium
Patrol Division	Microsoft 365 Business Premium
Dispatch Center	Microsoft 365 Business Premium
Investigations Division	Microsoft 365 Business Premium
Records Division	Microsoft 365 Business Premium
Information Technology	Microsoft 365 Business Premium
Administrative Tasks Demonstrated

License Planning
User Provisioning
Access Management
Microsoft 365 Administration
Identity Administration
Role-Based Access Planning
Future Licensing Enhancements

Group-Based Licensing
Automated License Assignment
License Reclamation Process
Role-Based Licensing Strategy
Current Objectives

Identity Administration

User Creation
Group Management
Role Assignments
Identity Governance
Device Management

Microsoft Intune Enrollment
Device Compliance
Configuration Profiles
Microsoft 365 Administration

Licensing
Teams Administration
SharePoint Administration
Security

Multi-Factor Authentication (MFA)
Conditional Access
Zero Trust Principles
Administrative Role Separation
Future Enhancements

Identity Governance

Officer Onboarding Workflow

Create User Account
Assign Department Group Membership
Assign Microsoft 365 License
Enable MFA
Grant Teams Access
Grant SharePoint Access
Verify Access and Compliance
Officer Transfer Workflow
Officer Offboarding Workflow
Scenario
Officer Jones separates from the Castle Rock Public Safety Agency.
Lifecycle Management Summary
The Public Safety Microsoft 365 & Identity Administration Lab demonstrates the complete user lifecycle:

Joiner
Officer Garcia onboarding process
User creation
Group assignment
License planning
Mover
Officer Davis promoted to Sergeant
Role modification
Additional supervisory access
Leaver
Officer Jones offboarding process
Account deprovisioning
Access removal
Identity governance controls

Deprovisioning Process
Disable User Account
Remove Group Memberships
Remove Microsoft 365 License
Revoke Active Sessions
Archive Required Data
Document Account Closure
Outcome
Access is removed according to Identity Governance policies and the principle of least privilege.

Remove Existing Department Access
Assign New Department Group Membership
Review Access Rights
Update Teams Membership
Update SharePoint Permissions
Officer Offboarding Workflow

Disable User Account
Remove Group Memberships
Remove Microsoft 365 License
Revoke Active Sessions
Archive Required Data
Document Account Closure
Additional Enhancements

CAD Simulation Using SharePoint Lists
RMS Simulation Using SharePoint Lists
CJIS-Inspired Security Controls
Microsoft Purview Compliance Controls
Access Reviews
Privileged Identity Management (PIM)
Skills Demonstrated

Identity & Access Management (IAM)
Microsoft Entra ID
Microsoft 365 Administration
Identity Governance
Promotion Workflow
This section contains screenshots and documentation for employee role changes (Mover Processes) in the Public Safety Microsoft 365 & Identity Administration Lab.

Scenario
Officer Davis is promoted to Sergeant within the Patrol Division.

Access Modification Process
Update Job Title
Review Department Assignment
Assign Supervisor Security Group
Review Role-Based Access Controls
Validate Access Permissions
Outcome
Access rights are modified to align with supervisory responsibilities while maintaining least-privilege access.
RBAC
MFA
Conditional Access

Conditional Access Implementation
Require MFA for Administrators
Created a Microsoft Entra ID Conditional Access policy targeting Global Administrators across all cloud applications.
Policy Configuration:

- Policy: CA - Require MFA for Admins
- Users: Global Administrators
- Resources: All cloud applications
- Grant Control: Require Multi-Factor Authentication
- Status: Report-only
The policy was configured to evaluate MFA requirements for privileged administrator accounts before enforcement.
Security Benefits

- Privileged identity protection
- Zero Trust security planning
- Conditional Access administration
- MFA policy configuration
- Security policy evaluation
Evidence
Configuration screenshots are available in the screenshots/EntraID/ConditionalAccess folder.

User Lifecycle Management
Access Management
Microsoft Intune
SharePoint Online
Microsoft Teams
Microsoft Teams Administration
Public Safety - Patrol
Purpose: Patrol operations, shift communications, and operational updates.

Public Safety - Dispatch
Purpose: Dispatch operations, emergency communications, and coordination activities.

Public Safety - Investigations
Purpose: Criminal investigations, case coordination, and investigative communications.

Public Safety - Command Staff
Purpose: Strategic planning, oversight, and administrative communications.

Public Safety - IT
Purpose: IT administration, technical support, system maintenance, and cybersecurity initiatives.
Public Safety IT Operations
## Administrative Roles & Role-Based Access Control (RBAC)

### Overview
Implemented Microsoft Entra ID administrative role assignments within a simulated public safety organization to demonstrate least-privilege access, separation of duties, and delegated administration.

### Administrative Role Assignments

| Account | Assigned Role | Purpose |
|---|---|---|
| IT Admin | User Administrator | Manage user accounts and identity lifecycle operations |
| IT Admin | Groups Administrator | Manage security groups and group memberships |
| IT Support | Authentication Administrator | Manage authentication methods for supported users |
| Security Analyst | Security Reader | Review security information without administrative modification permissions |

### Implementation
- Reviewed built-in Microsoft Entra ID administrative roles.
- Assigned User Administrator and Groups Administrator to the fictional IT Admin account.
- Created a dedicated IT Support account and assigned Authentication Administrator.
- Created a dedicated Security Analyst account and assigned Security Reader.
- Verified each role assignment in the Microsoft Entra admin center.
- Captured screenshots documenting the completed configurations.

### Security Principles Demonstrated
- Role-Based Access Control (RBAC)
- Principle of Least Privilege
- Separation of Duties
- Delegated Administration
- Read-Only Security Monitoring
- Identity and Access Governance

### Configuration Evidence

Screenshots of the verified role assignments:

- [User Administrator](screenshots/EntraID/RBAC/RBAC-User-Administrator.png)
- [Groups Administrator](screenshots/EntraID/RBAC/RBAC-Groups-Administrator.png)
- [Authentication Administrator](screenshots/EntraID/RBAC/RBAC-Authentication-Administrator.png)
- [Security Reader](screenshots/EntraID/RBAC/RBAC-Security-Reader.png)

### Outcome
Successfully configured and verified four administrative role assignments across three fictional IT accounts. This exercise demonstrated how Microsoft Entra ID roles can be used to delegate administrative responsibilities while limiting unnecessary privileged access.

This configuration was completed in a personal lab environment for educational and portfolio purposes.
