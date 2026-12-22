
Conditional Access Administration
Overview
This section documents the implementation of a Microsoft Entra ID Conditional Access policy within the Public Safety Microsoft 365 & Identity Administration Lab.
The policy was created to evaluate Multi-Factor Authentication (MFA) requirements for privileged administrator accounts.
Policy Configuration
Policy Name: CA - Require MFA for Admins
Configuration:

- Target Users: Global Administrators
- Target Resources: All cloud applications
- Grant Control: Require Multi-Factor Authentication (MFA)
- Policy State: Report-only
- Purpose: Evaluate administrative authentication requirements before enforcement
Security Objectives

- Strengthen privileged account security
- Apply Zero Trust principles
- Reduce risks associated with compromised credentials
- Evaluate Conditional Access policy impact
- Support least-privilege administration
Implementation Status
The Conditional Access policy was created in Report-only mode.
Report-only mode allows policy evaluation without enforcing the configured MFA requirement.
Documentation
Screenshots demonstrate the Conditional Access policy configuration, administrator targeting, grant controls, and Report-only status.

Block Legacy Authentication
Overview
Configured and documented a Microsoft Entra ID Conditional Access policy to evaluate blocking legacy authentication methods within the Public Safety Microsoft 365 & Identity Administration Lab.
Legacy authentication protocols do not support modern authentication protections such as Multi-Factor Authentication (MFA), making them a potential security risk.
Policy Configuration
Policy Name: Baseline - Block Legacy Authentication
Configuration:

- Included Users: All users
- Excluded Account: Break Glass Admin
- Target Resources: All resources
- Client Applications: Exchange ActiveSync clients and Other clients
- Access Control: Block access
- Policy State: Report-only
Security Objectives

- Reduce exposure to legacy authentication vulnerabilities.
- Support Zero Trust security principles.
- Protect organizational accounts against unauthorized access.
- Maintain emergency administrative access through Break Glass account exclusions.
- Evaluate the potential impact of blocking legacy authentication before enforcement.
Implementation
An existing Conditional Access policy from the Microsoft 365 IAM Lab was reviewed and updated for the Public Safety lab environment.
The policy was configured to target legacy authentication clients and set to Report-only mode.
Report-only mode allows administrators to evaluate policy behavior without actively blocking authentication requests.
Outcome
Successfully configured and verified a Conditional Access policy designed to block legacy authentication.
The policy remains in Report-only mode pending evaluation and potential future enforcement.
Screenshot Evidence
A potentially unsafe link has been removed
