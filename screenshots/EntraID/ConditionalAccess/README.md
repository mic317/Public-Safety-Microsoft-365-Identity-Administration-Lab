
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
