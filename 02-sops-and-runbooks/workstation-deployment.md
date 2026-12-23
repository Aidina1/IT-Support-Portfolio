# Runbook: Windows 11 Workstation Deployment Checklist
 
**Target OS:** Windows 11 Pro / Enterprise (23H2 / 24H2)

## 1. OS & Domain Join
* Complete initial OOBE setup and verify Ethernet/Wi-Fi connectivity.
* Rename machine to match company asset tag (`CORP-LT-XXX`) and reboot.
* Join workstation to `corp.local` domain (or Entra ID join for cloud-only endpoints) and move computer object into the target OU.
* Run `gpupdate /force` and reboot to apply baseline security and desktop policies.

## 2. Updates, Security & Drivers
* Run **Windows Update** until zero OS or cumulative security patches remain.
* Install OEM driver and BIOS/firmware updates (Dell Command Update / Lenovo Vantage).
* Verify **BitLocker Drive Encryption** is active on `C:\` and confirm the recovery key is backed up to Active Directory / Entra ID.
* Confirm Microsoft Defender / endpoint AV agent is running and checking in with the management console.

## 3. Standard Software & Peripheral Check
* Install/verify core suite: Microsoft 365 Apps, Microsoft Teams, OneDrive, Adobe Acrobat Reader, corporate VPN client, and Google Chrome/Edge bookmarks.
* Remove pre-installed consumer bloatware.
* Test webcam, microphone, speakers, USB-C docking station external display output, and default network printer mapping.
