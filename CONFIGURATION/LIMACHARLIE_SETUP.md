# HONEYTRAP – LimaCharlie Configuration

## 1. Purpose

LimaCharlie was used as the endpoint detection and response platform for monitoring Windows endpoint activity.

The Windows sensor collected endpoint telemetry and evaluated configured detection rules.

## 2. Environment

| Setting | Configuration |
|---|---|
| Endpoint | Windows 11 |
| Hostname | DESKTOP-7MJ73SF |
| Platform | LimaCharlie Cloud |
| Sensor | Windows endpoint sensor |
| Detection mode | Report-only |

## 3. Sensor Deployment

The LimaCharlie sensor was installed on the Windows endpoint.

The sensor status was checked in the LimaCharlie console to confirm that the endpoint was online and reporting telemetry.

## 4. Endpoint Telemetry

The following types of endpoint activity were observed:

- Process creation
- Process termination
- Network connections
- DNS requests
- Code identity information
- New document activity

This telemetry helped provide visibility into activity occurring on the Windows endpoint.

## 5. Detection Rules

Five detection rules were created:

1. HONEYTRAP - Suspicious PowerShell Execution
2. HONEYTRAP - Encoded PowerShell Detection
3. HONEYTRAP - Suspicious Script Host Execution
4. HONEYTRAP - Suspicious Windows Utility Execution
5. HONEYTRAP - PowerShell Network Connection

These rules were configured for reporting detections rather than automatic endpoint containment.

## 6. Controlled Testing

A controlled PowerShell test was performed on Windows:

```powershell
powershell.exe -NoProfile -WindowStyle Hidden -Command "Write-Output 'HONEYTRAP-XDR-FRESH-TEST'"
```

The test generated endpoint activity that was reviewed in the LimaCharlie console.

The detection included process information such as the process ID and parent process ID.

## 7. Splunk Correlation

Windows Sysmon events were also collected in Splunk.

Selected LimaCharlie detection details were manually compared with relevant Sysmon process information.

The comparison included:

- Process activity
- Process ID
- Parent process ID
- Test command marker

This demonstrated process-level investigation across two monitoring platforms.

There was no automated LimaCharlie-to-Splunk event integration in this project.

## 8. Response Capability

The configured LimaCharlie rules were report-only.

They identified and reported matching activity but did not automatically:

- Terminate processes
- Isolate the endpoint
- Block network connections
- Remove files

## 9. Validation

The following checks were completed:

- Windows sensor appeared online.
- Endpoint telemetry was visible.
- Five detection rules were configured.
- Controlled PowerShell activity was generated.
- Matching detection activity was reviewed.
- Relevant Sysmon information was available in Splunk for manual comparison.

## 10. Investigation Note

A detection indicates that activity matched a configured rule. It does not automatically prove malicious intent or a successful compromise.

The analyst must review the process context, parent process, command details and related endpoint activity before deciding whether the event is malicious.