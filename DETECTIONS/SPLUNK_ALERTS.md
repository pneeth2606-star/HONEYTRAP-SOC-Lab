# HONEYTRAP – Splunk Detection Rules and Alerts

## 1. Overview

Splunk Enterprise was used to create scheduled searches that identify selected suspicious activities across the lab environment.

Nine alerts were configured to monitor authentication failures, Windows execution activity and Cowrie honeypot events.

## 2. Configured Alerts

| No. | Alert Name | Detection Purpose |
|---|---|---|
| 1 | Ubuntu SSH Brute Force Detection | Repeated SSH authentication failures |
| 2 | Windows Failed Login Detection | Windows failed logon events |
| 3 | Linux Authentication Failure Detection | Linux authentication failures |
| 4 | Suspicious PowerShell Execution | Suspicious PowerShell activity |
| 5 | Suspicious Utility Execution | Suspicious Windows utility execution |
| 6 | PowerShell Network Connection | PowerShell-related network activity |
| 7 | Suspicious File Creation | Selected suspicious file creation activity |
| 8 | HONEYTRAP - Cowrie Failed SSH Login Detection | Repeated failed honeypot logins |
| 9 | HONEYTRAP - Cowrie Reconnaissance Command Detection | Selected reconnaissance commands |

## 3. Alert Configuration

The alerts were configured using Splunk saved searches.

General scheduling configuration:

- Schedule: Every 5 minutes
- Cron expression: `*/5 * * * *`
- Trigger condition: More than zero results, where configured
- Trigger action: Add to Triggered Alerts
- Severity: Assigned according to the detection use case

Individual searches use their own search conditions and thresholds.

## 4. Cowrie Failed SSH Login Detection

**Alert name:** HONEYTRAP - Cowrie Failed SSH Login Detection

**Severity:** HIGH

**Purpose:** Identify repeated failed SSH authentication attempts against the Cowrie honeypot.

Search:

```spl
index=main sourcetype="cowrie:json" eventid="cowrie.login.failed" earliest=-5m latest=now
| stats count as FailedAttempts values(username) as TargetUsers by src_ip
| where FailedAttempts >= 3
| eval Severity="HIGH"
| table src_ip TargetUsers FailedAttempts Severity
```

**Detection threshold:** Three or more failed attempts within the five-minute search window.

**Investigation fields:**
- Source IP
- Target username
- Failed attempt count
- Severity

## 5. Cowrie Reconnaissance Command Detection

**Alert name:** HONEYTRAP - Cowrie Reconnaissance Command Detection

**Severity:** MEDIUM

**Purpose:** Identify selected reconnaissance commands entered into the Cowrie emulated shell.

Search:

```spl
index=main sourcetype="cowrie:json" eventid="cowrie.command.input" earliest=-5m latest=now
| eval Command=lower(input)
| search Command IN ("whoami","id","hostname","uname -a","pwd","ls","cat /etc/passwd")
| stats count as CommandCount values(Command) as Commands by src_ip
| eval Severity="MEDIUM"
| table src_ip Commands CommandCount Severity
```

**Investigation fields:**
- Source IP
- Commands observed
- Command count
- Severity

## 6. Windows Failed Login Detection

**Alert name:** Windows Failed Login Detection

**Severity:** HIGH

**Purpose:** Identify repeated Windows failed logon events using Event ID 4625.

The event ID and relevant fields were extracted from the raw Windows event XML.

Search:

```spl
index=main host="DESKTOP-7MJ73SF" earliest=-5m latest=now
| rex field=_raw "<EventID>(?<EventCode>\d+)</EventID>"
| rex field=_raw "Name='TargetUserName'>(?<TargetUserName>[^<]*)</Data>"
| rex field=_raw "Name='IpAddress'>(?<IpAddress>[^<]*)</Data>"
| search EventCode="4625"
| stats count as FailedAttempts by host TargetUserName IpAddress
| where FailedAttempts >= 5
| eval Severity="HIGH"
| table host TargetUserName IpAddress FailedAttempts Severity
```

**Detection threshold:** Five or more matching failed logon events within the five-minute search window.

## 7. Validation

The alerts were tested through controlled activity in the lab.

Validation included:

- Generating Ubuntu SSH authentication failures.
- Generating Windows failed logon events.
- Testing suspicious PowerShell activity.
- Testing selected Windows utility activity.
- Generating Cowrie failed login events.
- Entering reconnaissance commands into Cowrie.
- Reviewing matching search results and triggered alerts.

## 8. Investigation Approach

When an alert triggers, the analyst should:

1. Review the alert name and severity.
2. Identify the affected host.
3. Check the source IP and target user, where available.
4. Review the event timestamp and surrounding activity.
5. Search for related events in Splunk.
6. Compare relevant endpoint telemetry when available.
7. Document the findings.
8. Review the notification generated through Shuffle, where applicable.

## 9. Important Notes

- An alert is a detection signal, not proof of a successful compromise.
- Failed login activity should be investigated in context.
- A reconnaissance command entered into Cowrie is honeypot activity, not proof that the actual Ubuntu server was accessed.
- Detection thresholds are configured for this lab and are not universal production security thresholds.
- Only the two Cowrie alerts were connected to the tested Shuffle email notification workflow.