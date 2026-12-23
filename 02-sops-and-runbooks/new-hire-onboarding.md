# SOP: New Hire Account & Workstation Provisioning

**Audience:** Tier 1 / Desktop Support  
**Trigger:** Approved HR onboarding ticket received at least 48 hours prior to start date.

## 1. Identity & Licensing (AD / Entra ID)
* Verify manager approval, department, job title, and start date on the HR ticket.
* Create Active Directory account in the appropriate departmental OU (`firstname.lastname` / `f.lastname` per naming standard).
* Set a temporary 14-character complex password and check **User must change password at next logon**.
* Add user to base security groups (`SG_All_Staff`, `SG_VPN_Users`) plus department-specific share and distribution groups (mirroring a peer in the same role).
* Trigger Entra ID Connect delta sync (`Start-ADSyncSyncCycle -PolicyType Delta`) and confirm account appears in Microsoft 365 Admin Center.
* Assign required M365 license (e.g., Microsoft 365 Business Premium / E3) and verify Exchange mailbox + Teams provisioning.

## 2. Hardware Prep & Enrollment
* Assign available laptop from inventory and log serial number + asset tag (`CORP-LT-XXX`) in asset tracker.
* Run baseline Windows 11 deployment checklist (`workstation-deployment.md`).
* Sign into the workstation once on the corporate network to cache the user profile and verify mapped drives and VPN client launch properly.

## 3. Handoff
* Send welcome instructions and temporary password securely to the **hiring manager** (never to the new hire's personal email).
* Schedule a 15-minute Day 1 setup call to walk the user through password change and Microsoft Authenticator MFA registration.
