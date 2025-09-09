Here is a step-by-step verification plan for the `CMMC-L2-Baseline-Auditor.ps1` script.

### Lab Environment Setup

This script's validation can be tested on a single, standalone Windows machine.

1.  **Create the VM:**

      * **Name:** CMMC-Test-VM
      * **OS:** Windows Server 2022 or Windows 11.
      * **Network:** An isolated or local network is fine.
      * **Pro-Tip:** Before you begin testing, take a **snapshot** of the clean VM. This will allow you to instantly revert to a fresh state to re-run tests.

2.  **Initial State:** For the initial test, ensure the machine is in a **non-compliant state**. Most default Windows installations will fail many of the checks (e.g., password length is often not set to 14).

-----

## Test Plan: Fail -\> Fix -\> Pass

The best way to validate an audit script is to first confirm it correctly identifies a failure, then fix the setting, and finally confirm it correctly identifies a pass.

### **Test 1: Initial Baseline Audit**

1.  **Action:** On the fresh, non-compliant VM, run the script and generate an HTML report.
    ```powershell
    .\CMMC-L2-Baseline-Auditor.ps1 -ReportPath "C:\CMMC-Audits\Initial-Baseline.html" -Verbose
    ```
2.  **Expected Outcome:** Open the `Initial-Baseline.html` report. Most, if not all, of the checks should have a **FAIL** status. This confirms the script can correctly identify non-compliant settings.

### **Test 2: Validate Access Control Fixes**

1.  **Action (Fix):**
      * Using the Local Group Policy Editor (`gpedit.msc`), enable the Guest account (`Computer Configuration > Windows Settings > Security Settings > Local Policies > Security Options > "Accounts: Guest account status"`).
      * Set the inactivity timeout to 20 minutes (`... > Security Options > "Interactive logon: Machine inactivity limit"`).
      * Run `gpupdate /force` from a command prompt.
2.  **Action (Verify):** Re-run the script and generate a new report.
3.  **Expected Outcome:** The report should now show **PASS** for the Guest account and Session lock checks.

### **Test 3: Validate IA & AU Fixes**

1.  **Action (Fix):** Using the Local Group Policy Editor, configure all the password, account lockout, and audit log settings to meet the compliant values defined in the script.
      * Password Complexity: **Enabled**
      * Password History: **24**
      * Minimum Password Length: **14**
      * Lockout Threshold: **10**
      * Lockout Duration: **15**
      * Security Log Size: **4194304 KB**
      * Run `gpupdate /force`.
2.  **Action (Verify):** Re-run the script one last time and generate a final report.
3.  **Expected Outcome:** The final report should now show **PASS** for all checked items.