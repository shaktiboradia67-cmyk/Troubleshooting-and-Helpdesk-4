# Troubleshooting-and-Helpdesk-4
# Q1.<p>Run the Windows Memory Diagnostic (`mdsched.exe`) in Standard mode on your own PC for a fictional Surat textile showroom, 'Rangoli Textiles', then save the result in 'ram_test_result.txt' with `Get-WinEvent -FilterHashtable @{LogName='System';ProviderName='Microsoft-Windows-MemoryDiagnostics-Results'} -MaxEvents 1 | Format-List TimeCreated,Id,Message`. On Linux, save `sudo dmidecode -t memory` and write 'memtest not run'. Hint: The result appears only after the restart and sign-in. Constraint: Save your work first and keep the test on Standard mode.</p>
Ans.>
# 🧠 RAM Diagnostic Report – Rangoli Textiles

**🖥️ Diagnostic Tool:** Windows Memory Diagnostic (`mdsched.exe`)  
**⚙️ Test Mode:** Standard  
**📅 Date:** 27 November 2026  
**🕒 Time:** 4:33:14 PM  
**🆔 Event ID:** 1103  

### 📋 Test Result

**Evidence File:** `ram_test_result.txt`

```text
TimeCreated : 11/27/2026 4:33:14 PM
Id          : 1103
Message     : The Windows Memory Diagnostic was canceled during execution.
```

### ⚠️ Final Verdict

The Windows Memory Diagnostic was canceled during execution. Therefore, the memory test result is inconclusive. RAM health could not be confirmed as PASS or FAIL.

### 🔒 Safety Compliance

- Work was saved before restarting.
- Windows Memory Diagnostic was selected.
- No BIOS or hardware settings were changed.
- No unsupported PASS/FAIL result was reported.
# Q2.<p>Run a read-only disk check on your own system drive and save the proof in 'disk_check.txt': `chkdsk C:` from an Administrator Command Prompt, then `Get-PhysicalDisk | Get-StorageReliabilityCounter | Format-List Temperature,Wear,ReadErrorsTotal,WriteErrorsTotal,PowerOnHours`. On Linux, use `sudo smartctl -H -A /dev/<disk>` if already installed, else `lsblk`. Hint: A field your drive does not expose is shown empty; write 'not exposed' beside it. Constraint: Never add /f or /r to `chkdsk`.</p>
Ans.>
# 💽 Disk Check Report – Rangoli Textiles

### 🔍 Disk Check Details
- **System Drive:** C:
- **Command:** `chkdsk C:`
- **Check Type:** Read-only
- **Evidence File:** `disk_check.txt`

### 📋 CHKDSK Result

```text
Access Denied as you do not have sufficient privileges or
the disk may be locked by another process.

You have to invoke this utility running in elevated mode
and make sure the disk is unlocked.
```

**Status:** CHKDSK could not complete because elevated permissions were unavailable.

### 📊 Storage Reliability Counters

| Field | Result |
|---|---|
| Temperature | Not exposed – CIM access denied |
| Wear | Not exposed – CIM access denied |
| ReadErrorsTotal | Not exposed – CIM access denied |
| WriteErrorsTotal | Not exposed – CIM access denied |
| PowerOnHours | Not exposed – CIM access denied |

### ⚠️ Final Verdict
The disk check was attempted, but CHKDSK could not access the C: drive due to insufficient privileges. Storage reliability counters were also unavailable because Windows denied CIM access. Therefore, disk health remains unverified.

### 🔒 Safety Compliance
- Used `chkdsk C:` without `/f` or `/r`.
- No disk repair or modification was performed.
- No unsupported PASS/FAIL conclusion was reported.
# Q3.<p>Capture display-adapter evidence for the Rangoli Textiles billing PC in 'gpu_health.txt': the 'Display Devices' section and Notes line from `dxdiag /t gpu_report.txt`, plus `Get-WinEvent -FilterHashtable @{LogName='System';ProviderName='Display';StartTime=(Get-Date).AddDays(-30)} -ErrorAction SilentlyContinue`. On Linux, use `lspci -k | grep -A3 -Ei 'vga|3d'` and `journalctl -k | grep -Ei 'gpu|drm'`. Hint: Display event 4101 means the driver stopped responding and recovered; if none exist, write 'Zero Display events'. Constraint: Do not update, roll back or uninstall any driver.</p>
Ans.>
# 🖥️ GPU Health Report – Rangoli Textiles

### 🔍 Diagnostic Details
- **Diagnostic Tool:** DirectX Diagnostic (`dxdiag`)
- **Evidence File:** `gpu_health.txt`
- **Event Log:** Windows System – Display
- **Search Period:** Last 30 days

### 📋 Display Devices Result
**Status:** `dxdiag` report not found. Display adapter details and Notes line could not be collected.

### 📊 Display Event Result

```text
=== DISPLAY EVENTS - LAST 30 DAYS ===

Zero Display events
```

**Event 4101:** No Display events were found in the last 30 days. Therefore, no Event ID 4101 was reported in the collected results.

### ⚠️ Final Verdict
No Display events were detected in the collected 30-day event search. However, GPU health cannot be fully verified because the `dxdiag` report was not found.

### 🔒 Safety Compliance
- No graphics driver was updated.
- No driver rollback or uninstall was performed.
- No unsupported GPU health conclusion was reported.
# Q4.<p>Finish by writing a service ticket 'RT-2026-014.txt' for a fictional terminal 'RT-PC-04' of Rangoli Textiles using your own results: a Reported_Symptom line you invent, then RAM, STORAGE and DISPLAY lines each with PASS, WARN or FAIL, the command used and one quoted line from 'ram_test_result.txt', 'disk_check.txt' or 'gpu_health.txt', and a final Action of Monitor, Repair or Replace. Zip all four files as 'rangoli_s4.zip' and submit. Constraint: Every verdict needs a real quoted line; never invent a failing result.</p>
Ans.>
# 🏢 RANGOLI TEXTILES – FINAL SERVICE REPORT

## 📋 Service Ticket

**Ticket ID:** RT-2026-014  
**Terminal:** RT-PC-04  
**Location:** Rangoli Textiles, Surat  

**Reported Symptom:** Billing terminal has reported occasional slow performance. Hardware failure is not yet confirmed.

### 🧠 RAM – WARN

**Command Used:**
`Get-WinEvent -FilterHashtable @{LogName='System';ProviderName='Microsoft-Windows-MemoryDiagnostics-Results'} -MaxEvents 1`

**Evidence from ram_test_result.txt:**
> The Windows Memory Diagnostic was canceled during execution.

**Verdict:** WARN – Memory diagnostic was canceled. RAM health remains unverified.

### 💽 STORAGE – WARN

**Commands Used:**
- `chkdsk C:`
- `Get-PhysicalDisk | Get-StorageReliabilityCounter`

**Evidence from disk_check.txt:**
> Access Denied as you do not have sufficient privileges or

**Verdict:** WARN – CHKDSK could not complete due to insufficient privileges. Storage reliability counters were unavailable.

### 🖥️ DISPLAY – WARN

**Commands Used:**
- `dxdiag /t gpu_report.txt`
- `Get-WinEvent -FilterHashtable @{LogName='System';ProviderName='Display';StartTime=(Get-Date).AddDays(-30)}`

**Evidence from gpu_health.txt:**
> Zero Display events

**Verdict:** WARN – No Display events were found in the last 30 days. The dxdiag report was not found, so GPU health remains unverified.

### ⚠️ Final Action

**Action: MONITOR**

Continue monitoring the billing terminal and arrange further diagnostics if the symptoms persist. No confirmed hardware failure has been established, so replacement is not recommended based on the available evidence.

### 📦 Submission Files

1. `RT-2026-014.txt`
2. `ram_test_result.txt`
3. `disk_check.txt`
4. `gpu_health.txt`

**Final ZIP:** `rangoli_s4.zip`

**ZIP Location:** `C:\Users\A\Documents\rangoli_s4.zip`

### 🔒 Safety and Verification

- No disk repair parameters `/f` or `/r` were used.
- No graphics driver was updated, rolled back, or uninstalled.
- RAM, storage, and display verdicts are based on collected evidence.
- All four files were packaged into the final ZIP archive.
