# Incident: Recurring Active Directory Account Lockouts

**Category:** Identity & Access (Active Directory)  
**Affected User:** `m.patel`  

## Reported Issue
User called in stating their Windows account locked out every 15–20 minutes immediately after an unlock, despite typing the correct password at login.

## Troubleshooting Steps
1. Verified user password had been changed the previous afternoon and confirmed user was not mistyping credentials on their primary laptop (`CORP-LT-109`).
2. Checked Security logs on the primary Domain Controller for **Event ID 4740** (A user account was locked out).
3. Inspected the `Caller Computer Name` field in Event 4740—lockouts were originating from `EXCH-GW01` (mail/ActiveSync gateway) rather than the user's laptop.
4. Confirmed with the user that their personal iPhone still had the native iOS Mail app configured with their work Exchange profile.

## Root Cause
Stale cached password on the user's mobile mail client repeatedly attempting background sync and triggering the 5-attempt AD lockout threshold.

## Resolution
* Had the user remove and re-add their work account on their phone (or update the password prompt) and sign in via Microsoft Authenticator.
* Unlocked the AD account in Active Directory Users and Computers (ADUC).
* Monitored Event Viewer for 30 minutes—no further Event ID 4740 entries recorded.
