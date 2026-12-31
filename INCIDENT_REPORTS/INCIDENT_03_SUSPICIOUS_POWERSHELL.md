# HONEYTRAP – Incident Report 03

## Suspicious PowerShell Execution

### 1. Incident Information

| Field | Details |
|---|---|
| Incident ID | HONEYTRAP-INC-003 |
| Detection Platform | LimaCharlie |
| Endpoint | Windows 11 |
| Hostname | DESKTOP-7MJ73SF |
| Detection | Suspicious PowerShell Execution |
| Severity | Based on detection rule |
| Test Type | Controlled lab simulation |

### 2. Incident Summary

During controlled testing, a PowerShell process was executed on the Windows endpoint using a hidden window.

The LimaCharlie endpoint sensor collected the resulting process activity, and the configured detection rule generated a detection event.

The event was reviewed in the LimaCharlie console.

### 3. Test Activity

The following command was used:

```powershell
powershell.exe -NoProfile -WindowStyle Hidden -Command "Write-Output 'HONEYTRAP-XDR-FRESH-TEST'"
```

The command was used to generate controlled endpoint activity for detection validation.

### 4. Detection Details

The LimaCharlie detection provided process information for investigation.

Available details included:

- Process information
- Process ID (PID)
- Parent process ID
- Command-related information
- Endpoint identification

The detection was configured for reporting rather than automatic containment.

### 5. Investigation Process

1. Reviewed the Windows endpoint status in LimaCharlie.
2. Executed the controlled PowerShell test.
3. Opened the resulting detection event.
4. Reviewed the process information.
5. Identified the PID and parent PID.
6. Searched the Windows Sysmon telemetry in Splunk.
7. Compared relevant process details manually.
8. Recorded the investigation findings.

### 6. Splunk Correlation

Sysmon Operational events from the Windows endpoint were available in Splunk.

The test command marker and process information were used to compare the endpoint activity across both platforms.

This was a manual process-level correlation.

There was no automated LimaCharlie-to-Splunk integration.

### 7. Analyst Assessment

Hidden-window PowerShell execution can be relevant to a security investigation because adversaries may use PowerShell for execution and other activities.

However, hidden-window execution alone does not establish malicious intent.

In this case, the command was intentionally executed as part of a controlled lab test.

No actual compromise was established.

### 8. Response Actions

- Reviewed the LimaCharlie detection.
- Examined process and parent process information.
- Compared relevant Sysmon events in Splunk.
- Confirmed the controlled test marker.
- Recorded the findings.

No process termination, endpoint isolation or automated remediation was performed.

### 9. Final Status

**Status:** Closed – Controlled Lab Test

**Result:** Endpoint detection and manual process-level correlation successfully validated.

**Analyst Conclusion:** HONEYTRAP demonstrated endpoint monitoring through LimaCharlie and manual investigation using corresponding Windows Sysmon telemetry in Splunk.