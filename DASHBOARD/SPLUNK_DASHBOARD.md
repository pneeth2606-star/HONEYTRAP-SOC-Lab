# HONEYTRAP – Splunk SOC Monitoring Dashboard

## 1. Dashboard Overview

**Dashboard Name:** HONEYTRAP - SOC Monitoring

The HONEYTRAP dashboard was created in Splunk Enterprise to provide a central view of security events collected from Windows, Ubuntu Linux, Kali Linux and the Cowrie SSH honeypot.

It helps a SOC analyst monitor system activity, identify suspicious behaviour and investigate security events.

## 2. Dashboard Panels

The dashboard contains 15 panels.

| No. | Panel Name | Purpose |
|---|---|---|
| 1 | Event Volume by Host | Displays the number of events received from each host. |
| 2 | Live Event Activity Timeline | Shows event activity over time. |
| 3 | Windows Sysmon Event Distribution | Displays the distribution of Windows Sysmon events. |
| 4 | Windows Security Event Distribution | Displays Windows Security event activity. |
| 5 | Ubuntu Log Activity | Monitors log activity received from Ubuntu. |
| 6 | Authentication Activity Across Hosts | Provides visibility into authentication events across systems. |
| 7 | Latest Events | Displays recently collected events for investigation. |
| 8 | Kali Linux Log Activity | Monitors log activity received from Kali Linux. |
| 9 | SSH Brute-Force Detection (Ubuntu) | Helps identify repeated SSH authentication failures. |
| 10 | Failed Login Trends Across Hosts | Displays failed-login activity across monitored systems. |
| 11 | High-Severity Detection Summary | Provides an overview of high-severity detection activity. |
| 12 | Windows Network Connection Activity | Displays Windows network connection telemetry. |
| 13 | Cowrie Honeypot Attacker Activity | Monitors activity recorded by the Cowrie honeypot. |
| 14 | Cowrie SSH Authentication Monitoring | Displays Cowrie SSH authentication events. |
| 15 | Cowrie Attacker Command Activity | Shows commands entered during Cowrie honeypot sessions. |

## 3. Data Sources

The dashboard uses events collected from:

- Windows Security logs.
- Windows Sysmon logs.
- Ubuntu Linux logs.
- Kali Linux logs.
- Cowrie JSON event logs.

These events are collected and searched through Splunk Enterprise.

## 4. Security Monitoring Use Cases

The dashboard supports the following monitoring activities:

1. Monitoring incoming events from different hosts.
2. Reviewing authentication failures.
3. Observing Windows endpoint activity.
4. Identifying suspicious SSH login patterns.
5. Reviewing commands entered into the Cowrie honeypot.
6. Monitoring high-severity detection activity.
7. Supporting initial alert investigation and triage.

## 5. SOC Analyst Investigation Workflow

When suspicious activity appears on the dashboard:

1. Identify the affected host.
2. Review the relevant event details.
3. Check the source IP and username where available.
4. Search related events in Splunk.
5. Review the corresponding detection alert.
6. Record investigation findings.
7. Follow the notification and escalation process where applicable.

## 6. Dashboard Evidence

Save actual screenshots of the dashboard in:

`EVIDENCE/SPLUNK/`

Suggested screenshot:

- `honeytrap-soc-dashboard.png`

To display the screenshot in this document after adding it to the folder, use:

![HONEYTRAP Splunk SOC Dashboard](../EVIDENCE/SPLUNK/honeytrap-soc-dashboard.png)

Replace the suggested filename if your actual screenshot uses a different name.

## 7. Conclusion

The HONEYTRAP Splunk dashboard provides a central monitoring view for the lab environment. It brings together events from multiple systems and helps demonstrate practical SOC L1 activities such as security monitoring, log analysis, alert review and initial investigation.