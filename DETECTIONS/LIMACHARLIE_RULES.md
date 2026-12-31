# HONEYTRAP – LimaCharlie Detection Rules

## 1. Overview

LimaCharlie was deployed to monitor Windows endpoint activity and identify selected suspicious execution behaviours.

Five detection rules were created and configured in report-only mode.

## 2. Configured Detection Rules

| No. | Detection Rule | Purpose |
|---|---|---|
| 1 | HONEYTRAP - Suspicious PowerShell Execution | Identify selected suspicious PowerShell execution |
| 2 | HONEYTRAP - Encoded PowerShell Detection | Identify encoded PowerShell activity |
| 3 | HONEYTRAP - Suspicious Script Host Execution | Identify selected script-host execution |
| 4 | HONEYTRAP - Suspicious Windows Utility Execution | Identify selected Windows utility execution |
| 5 | HONEYTRAP - PowerShell Network Connection | Identify PowerShell-related network activity |

## 3. Detection Rule Details

### Rule 1 – Suspicious PowerShell Execution

**Objective:** Identify selected PowerShell execution behaviours that require investigation.

**Investigation details:**
- Process name
- Process ID
- Parent process ID
- Command-line information
- Related endpoint activity

### Rule 2 – Encoded PowerShell Detection

**Objective:** Identify PowerShell activity involving encoded execution patterns.

Encoded commands can make command-line inspection more difficult and should be reviewed in context.

### Rule 3 – Suspicious Script Host Execution

**Objective:** Identify selected activity involving Windows script-host processes.

The analyst should review the script host, command line, parent process and related activity.

### Rule 4 – Suspicious Windows Utility Execution

**Objective:** Identify selected execution of Windows utilities that may require investigation.

The process and its context should be reviewed before determining whether the activity is suspicious.

### Rule 5 – PowerShell Network Connection

**Objective:** Identify selected network activity associated with PowerShell.

The analyst should review the process, destination information and related endpoint events.

## 4. Controlled Testing

A controlled PowerShell command was executed on the Windows endpoint:

```powershell id="0f92ky"
powershell.exe -NoProfile -WindowStyle Hidden -Command "Write-Output 'HONEYTRAP-XDR-FRESH-TEST'"
```

The resulting endpoint activity was reviewed in the LimaCharlie console.

Process information, including PID and parent PID, was available for investigation.

## 5. Correlation with Splunk

Relevant endpoint activity was compared manually with Windows Sysmon events collected in Splunk.

The comparison used available process information, including:

- Test command marker
- Process ID
- Parent process ID

This provided experience investigating endpoint activity across two security monitoring platforms.

No automatic event forwarding from LimaCharlie to Splunk was configured.

## 6. Response Configuration

All five detection rules were configured for report-only detection.

They did not automatically terminate processes, isolate endpoints or block network connections.

## 7. Investigation Workflow

When a LimaCharlie detection appears:

1. Review the detection name.
2. Identify the affected endpoint.
3. Examine process and parent process information.
4. Review command-line details where available.
5. Check related network or DNS activity.
6. Compare relevant Sysmon events in Splunk.
7. Record the findings and determine whether further investigation is required.

## 8. Validation

The following were confirmed:

- Windows sensor was online.
- Endpoint telemetry was visible.
- Five detection rules were configured.
- Controlled PowerShell activity was tested.
- Detection information was reviewed.
- Relevant Sysmon telemetry was available for manual comparison.

## 9. Investigation Note

A detection rule identifies activity matching its configured conditions. It does not independently establish malicious intent.

Legitimate administrative activity can also trigger suspicious-behaviour detections. Context and investigation are required before classifying an event as malicious.