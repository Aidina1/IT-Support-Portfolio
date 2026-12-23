# Incident: OneDrive & Outlook Authentication Loop

**Category:** Microsoft 365 / Endpoint  
**Affected Asset:** `CORP-LT-114`  

## Reported Issue
User reported OneDrive stuck on "Signing in" with a grey cloud icon, and Outlook repeatedly prompting for credentials without completing MFA.

## Troubleshooting Steps
1. Verified user account status and M365 license assignment in Entra ID / M365 Admin Center—no blocks or expired licenses.
2. Tested sign-in via private browser window (`portal.office.com`)—succeeded immediately, isolating the issue to local Windows token caching.
3. Opened Windows **Credential Manager** → **Windows Credentials** and found multiple stale `MicrosoftOffice16_Data:ADAL` and OneDrive cached tokens.

## Root Cause
Corrupted local Web Account Manager (WAM) / ADAL authentication tokens blocking modern auth handshakes for desktop M365 apps.

## Resolution
* Quit OneDrive and Outlook completely via Task Manager.
* Cleared cached Office/OneDrive entries in Windows Credential Manager.
* Reset OneDrive client via `%localappdata%\Microsoft\OneDrive\onedrive.exe /reset` and relaunched.
* Signed back in and completed MFA prompt; OneDrive resumed syncing and Outlook connected cleanly.
