# HONEYTRAP – Splunk Configuration

## 1. Purpose

Splunk Enterprise is the central SIEM platform in the HONEYTRAP lab. It receives security events from Windows and Ubuntu, stores them in the configured index and provides the interface for searching, monitoring and alerting.

## 2. Installation Environment

| Setting | Configuration |
|---|---|
| Operating system | Kali Linux |
| Hostname | skynet |
| Splunk installation path | /opt/splunk |
| Web interface port | 8000 |
| Forwarder receiving port | 9997 |
| HEC port | 8088 |
| Main index used | main |

## 3. Data Collection

### Windows Log Collection

The Windows Splunk Universal Forwarder collects configured event channels, including:

- Windows Security events
- Sysmon Operational events

The forwarder sends the collected events to the Splunk receiving service.

### Ubuntu Log Collection

The Ubuntu Universal Forwarder collects configured Linux logs and Cowrie honeypot logs.

Cowrie log files monitored:

- cowrie.json
- cowrie.log

The Cowrie JSON events use the sourcetype:

`cowrie:json`

### Kali Linux Logs

Kali Linux also provides local system and authentication telemetry for monitoring in Splunk.

## 4. Network Configuration

The Splunk receiving service listens on TCP port 9997.

Configured forwarding destinations:

| Source | Splunk destination |
|---|---|
| Windows 11 | 192.168.56.101:9997 |
| Ubuntu | 10.0.2.15:9997 |

The Splunk Web interface is accessed through port 8000.

## 5. Dashboard

Dashboard name:

`HONEYTRAP - SOC Monitoring`

The dashboard contains 15 panels:

1. Event Volume by Host
2. Live Event Activity Timeline
3. Windows Sysmon Event Distribution
4. Windows Security Event Distribution
5. Ubuntu Log Activity
6. Authentication Activity Across Hosts
7. Latest Events
8. Kali Linux Log Activity
9. SSH Brute-Force Detection (Ubuntu)
10. Failed Login Trends Across Hosts
11. High-Severity Detection Summary
12. Windows Network Connection Activity
13. Cowrie Honeypot Attacker Activity
14. Cowrie SSH Authentication Monitoring
15. Cowrie Attacker Command Activity

## 6. Scheduled Alerts

Nine Splunk alerts were configured:

1. Ubuntu SSH Brute Force Detection
2. Windows Failed Login Detection
3. Linux Authentication Failure Detection
4. Suspicious PowerShell Execution
5. Suspicious Utility Execution
6. PowerShell Network Connection
7. Suspicious File Creation
8. HONEYTRAP - Cowrie Failed SSH Login Detection
9. HONEYTRAP - Cowrie Reconnaissance Command Detection

The alerts use scheduled searches and configured trigger conditions to identify matching activity.

## 7. Cowrie Detection Searches

### Failed SSH Login Detection

The following search identifies repeated failed Cowrie authentication attempts:

```spl
index=main sourcetype="cowrie:json" eventid="cowrie.login.failed" earliest=-5m latest=now
| stats count as FailedAttempts values(username) as TargetUsers by src_ip
| where FailedAttempts >= 3
| eval Severity="HIGH"
| table src_ip TargetUsers FailedAttempts Severity
```

### Reconnaissance Command Detection

This search identifies selected reconnaissance commands entered into the Cowrie honeypot:

```spl
index=main sourcetype="cowrie:json" eventid="cowrie.command.input" earliest=-5m latest=now
| eval Command=lower(input)
| search Command IN ("whoami","id","hostname","uname -a","pwd","ls","cat /etc/passwd")
| stats count as CommandCount values(Command) as Commands by src_ip
| eval Severity="MEDIUM"
| table src_ip Commands CommandCount Severity
```

## 8. Validation

Splunk functionality was tested by:

- Checking that Windows, Ubuntu and Kali events were searchable.
- Checking Cowrie event types in Splunk.
- Reviewing Sysmon Operational events.
- Generating controlled failed SSH login attempts.
- Testing Cowrie reconnaissance command detection.
- Checking saved alert configurations and triggered alerts.
- Confirming that alert information reached the Shuffle workflow.

## 9. Configuration Notes

The HTTP Event Collector service was checked locally on port 8088. It was not used as an external LimaCharlie-to-Splunk integration in this implementation.

The Splunk dashboard and alert searches were built for this lab environment. Hostnames, IP addresses and thresholds reflect the local configuration and should be adjusted before reuse in another environment.