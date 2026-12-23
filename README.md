# IT-Support-Portfolio

**Aidina Ishema Kayitare** | IT Support Specialist

Hands-on IT support experience in remote troubleshooting, user account
management, ticket documentation and customer service.

## Skills
- **Operating systems:** Windows, macOS
- **Identity:** Active Directory, Microsoft Entra ID
- **Tools:** LogMeIn Rescue, Salesforce
- **Support:** hardware, software and networking troubleshooting

## Experience highlights
- Remote phone support as a Geek Squad contractor for Best Buy
- IT support for 80+ users at Swahili Vision International Association

## Certifications and education
- Google IT Support
- Microsoft IT Support
- Mobile & Web Development diploma, Sundance College
- BSc Computing and Information Systems, Athabasca University (in progress)

## Documentation samples

*(Note: All hostnames, usernames, and internal IPs have been sanitized for privacy.)*

### Incident & Escalation Logs
* [01 - DNS Resolution Failure on Domain Workstation](./01-incident-logs/01-dns-resolution-failure.md)
* [02 - Recurring Active Directory Account Lockouts](./01-incident-logs/02-ad-account-lockout.md)
* [03 - Departmental Network Drive Missing After Login](./01-incident-logs/03-mapped-drive-gpo-issue.md)
* [04 - OneDrive & Outlook Authentication Loop](./01-incident-logs/04-onedrive-auth-loop.md)
* [05 - Remote VPN Connected But SMB File Shares Unreachable](./01-incident-logs/05-vpn-split-tunnel-share.md)

### SOPs & Internal Runbooks
* [New Hire Account & Workstation Provisioning](./02-sops-and-runbooks/new-hire-onboarding.md)
* [MFA Reset & Caller Identity Verification](./02-sops-and-runbooks/mfa-reset-verification.md)
* [Windows 11 Workstation Deployment Checklist](./02-sops-and-runbooks/workstation-deployment.md)

### Support Scripts (PowerShell)
* [Get-EndpointDiagnostics.ps1](./03-scripts/Get-EndpointDiagnostics.ps1) — Pulls OS build, uptime, disk/RAM health, and recent critical Event Log errors
* [Reset-NetworkStack.ps1](./03-scripts/Reset-NetworkStack.ps1) — Automates DNS flush, DHCP lease renewal, and Winsock reset
* [New-ADUserBatch.ps1](./03-scripts/New-ADUserBatch.ps1) — Provisions standardized AD accounts and security groups from CSV
