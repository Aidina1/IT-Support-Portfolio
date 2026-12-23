# Incident: Departmental Network Drive Missing After Login

**Category:** Group Policy / File Shares  
**Affected Asset:** `CORP-LT-087`  

## Reported Issue
New transfer to the Finance department reported that their `F:\` (`\\FS01\Finance`) shared drive was missing from File Explorer after rebooting.

## Troubleshooting Steps
1. Checked user's group memberships in ADUC—confirmed `SG_Finance_RW` had been added earlier that morning.
2. Had the user lock and unlock Windows; drive still did not appear (Kerberos TGT had not refreshed).
3. Ran `gpresult /r` from Command Prompt on `CORP-LT-087` to inspect applied Group Policies and security group tokens.
4. Confirmed `SG_Finance_RW` was not yet reflected in the cached logon session, and `GPO-DriveMaps-Finance` had not processed.

## Root Cause
User had only locked/unlocked their workstation rather than performing a full sign-out/reboot, preventing Kerberos security group token refresh and foreground GPO processing.

## Resolution
* Ran `klist purge` followed by `gpupdate /force` in an elevated prompt.
* Performed a full Windows sign-out and sign-in to refresh the Kerberos ticket.
* Verified `F:\` (`\\FS01\Finance`) mapped automatically and read/write permissions worked.
