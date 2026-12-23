# SOP: MFA Reset & Caller Identity Verification

**Purpose:** Prevent social-engineering account takeovers when users lose access to their MFA device (new phone, wiped authenticator app, broken hardware token).

## 1. Mandatory Identity Verification
Never reset MFA solely on the user's word. Complete **at least two** verification steps before making changes in Entra ID:
* **Manager Confirmation:** Message or call the user's listed manager in Teams/directory to confirm the employee requested the reset.
* **HR / Employee Record Check:** Confirm employee ID, hire month, or direct supervisor name against internal directory records.
* **Callback Verification:** Call the user back on their verified phone number listed in HR/AD records (not a number provided on the call).

## 2. Reset Procedure (Microsoft Entra Admin Center)
* Sign in to **entra.microsoft.com** → **Users** → **All users** and locate the user.
* Open **Authentication methods** from the left blade.
* Select **Require re-register multifactor authentication** (this clears existing authenticator bindings and forces fresh setup at next login).
* Click **Revoke multifactor authentication sessions** to invalidate any active browser/app tokens if the old device was lost or stolen.

## 3. User Re-Enrollment & Closure
* Have the user open a private/incognito browser window and sign in to `https://aka.ms/mysecurityinfo`.
* Stay on the line while they scan the QR code in Microsoft Authenticator and complete a test approval prompt.
* Document the verification method used (e.g., *"Verified via direct Teams confirmation from manager J. Doe"*) in the ticket before closing.
