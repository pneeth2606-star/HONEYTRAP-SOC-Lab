# HONEYTRAP – Validation and Testing Report

## 1. Purpose

This report records the validation activities performed during the HONEYTRAP SOC lab implementation.

The objective was to verify that log collection, endpoint monitoring, detection searches, dashboards and alert notifications were working as expected.

## 2. Lab Components Tested

| Component | Validation |
|---|---|
| Splunk Enterprise | Web interface and event searches |
| Windows Universal Forwarder | Windows event collection |
| Ubuntu Universal Forwarder | Linux and Cowrie log forwarding |
| Sysmon | Windows operational telemetry |
| LimaCharlie | Endpoint sensor and detection rules |
| Cowrie | SSH honeypot activity and logging |
| Shuffle | Webhook workflow and email notifications |

## 3. Log Collection Validation

### Windows

- Windows Security events were visible in Splunk.
- Sysmon Operational events were searchable.
- Windows hostname appeared in the collected event data.
- Event ID 4625 was extracted from raw XML for failed-login searches.

### Ubuntu

- Ubuntu host events were visible in Splunk.
- Linux authentication activity was searchable.
- Cowrie JSON and text logs were forwarded.

### Cowrie

The following event types were observed:

- cowrie.session.connect
- cowrie.login.failed
- cowrie.login.success
- cowrie.command.input
- cowrie.client.size
- cowrie.session.closed
- cowrie.session.params

## 4. Dashboard Validation

Dashboard name:

`HONEYTRAP - SOC Monitoring`

Total panels:

**15**

The dashboard was checked for event visibility across the configured hosts and monitoring use cases.

## 5. Splunk Alert Validation

Nine Splunk alerts were configured.

| No. | Detection Use Case | Validation |
|---|---|---|
| 1 | Ubuntu SSH Brute Force | Tested |
| 2 | Windows Failed Login | Tested |
| 3 | Linux Authentication Failure | Configured |
| 4 | Suspicious PowerShell | Tested |
| 5 | Suspicious Utility Execution | Configured |
| 6 | PowerShell Network Connection | Configured |
| 7 | Suspicious File Creation | Configured |
| 8 | Cowrie Failed SSH Login | Tested |
| 9 | Cowrie Reconnaissance | Tested |

The Windows failed-login search was updated to extract Event ID 4625 from raw XML before applying its detection condition.

## 6. LimaCharlie Validation

The Windows endpoint sensor was confirmed online.

Five detection rules were configured in report-only mode.

A controlled hidden-window PowerShell command was executed to generate test activity.

The resulting detection was reviewed in LimaCharlie.

## 7. Manual Correlation Validation

Selected LimaCharlie detection information was manually compared with Windows Sysmon events in Splunk.

Process IDs, parent process IDs and the controlled test marker were used during the investigation.

This demonstrated process-level manual correlation across the two platforms.

## 8. Shuffle Validation

The Shuffle workflow was tested using two Cowrie alert scenarios.

| Test | Result |
|---|---|
| Failed SSH login notification | Received |
| Reconnaissance notification | Received |

The workflow successfully processed webhook alert information and sent email notifications.

## 9. Overall Validation Summary

The following capabilities were demonstrated:

- Centralised log collection.
- Windows and Linux event monitoring.
- Sysmon telemetry collection.
- SSH honeypot monitoring.
- Scheduled Splunk detection searches.
- Security dashboards.
- LimaCharlie endpoint detections.
- Manual endpoint event correlation.
- Shuffle email notification workflow.

## 10. Limitations

- Not all nine Splunk alerts were independently validated through controlled testing.
- LimaCharlie detections were report-only.
- LimaCharlie-to-Splunk correlation was manual.
- Shuffle did not perform automatic remediation.
- Wireshark was not implemented.
- Testing was performed in a controlled home lab.

## 11. Conclusion

The HONEYTRAP lab demonstrated an end-to-end security monitoring workflow covering log collection, detection, investigation and alert notification.

The validation activities provided practical experience with SIEM searches, endpoint monitoring, honeypot analysis and basic SOC investigation procedures.