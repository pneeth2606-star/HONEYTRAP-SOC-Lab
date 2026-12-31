# HONEYTRAP – SOC Analyst L1 Runbook

## 1. Purpose

This runbook describes the basic investigation process followed when a security alert is generated in the HONEYTRAP SOC lab.

It provides a repeatable approach for reviewing alerts, examining supporting evidence and documenting investigation results.

## 2. Standard Alert Investigation Process

When an alert appears:

1. Open the alert in Splunk or the relevant security console.
2. Identify the affected host.
3. Review the alert name and severity.
4. Check the event timestamp.
5. Identify the source IP and target username, if available.
6. Examine the related events.
7. Check whether similar activity occurred earlier.
8. Review endpoint telemetry when relevant.
9. Determine whether the activity is expected, suspicious or requires further investigation.
10. Record the findings and notification status.

## 3. SSH Brute Force Alert

**Detection:** Repeated SSH authentication failures.

**Primary platform:** Splunk

**Log source:** Ubuntu authentication logs or Cowrie honeypot events.

### Investigation Steps

1. Open the SSH failed-login alert.
2. Identify the source IP.
3. Review the attempted usernames.
4. Check the number of failed attempts.
5. Examine the timestamps of the attempts.
6. Review related Cowrie or Linux authentication events.
7. Check for any corresponding successful authentication events.
8. Determine whether the activity is part of a controlled test or requires further investigation.

### Evidence to Record

- Source IP
- Target username
- Failed attempt count
- Event timestamps
- Related authentication events
- Investigation conclusion

## 4. Cowrie Reconnaissance Alert

**Detection:** Selected reconnaissance commands entered into the honeypot.

**Primary platform:** Splunk

### Investigation Steps

1. Open the reconnaissance alert.
2. Identify the source IP.
3. Review the commands recorded by Cowrie.
4. Check the sequence of commands.
5. Examine the associated Cowrie session events.
6. Determine whether the activity is controlled testing or unexpected activity.
7. Document the findings.

### Evidence to Record

- Source IP
- Commands observed
- Command count
- Cowrie session information
- Alert timestamp
- Investigation conclusion

## 5. Windows Failed Login Alert

**Detection:** Repeated Windows Event ID 4625 events.

**Primary platform:** Splunk

### Investigation Steps

1. Open the Windows failed-login alert.
2. Identify the affected Windows host.
3. Review the target username.
4. Examine the source IP, if available.
5. Check the number of failed attempts.
6. Review surrounding Windows Security events.
7. Look for related authentication activity.
8. Determine whether the activity is expected or suspicious.

### Evidence to Record

- Hostname
- Target username
- Source IP
- Failed attempt count
- Event timestamps
- Investigation conclusion

## 6. Suspicious PowerShell Alert

**Detection:** Selected suspicious PowerShell execution.

**Primary platforms:** LimaCharlie and Splunk

### Investigation Steps

1. Open the LimaCharlie detection.
2. Identify the Windows endpoint.
3. Review the process name and command line.
4. Examine the process ID and parent process ID.
5. Review related endpoint activity.
6. Search for relevant Sysmon events in Splunk.
7. Compare available process information manually.
8. Determine whether the activity is expected or requires further investigation.

### Evidence to Record

- Endpoint hostname
- Process name
- Process ID
- Parent process ID
- Command-line information
- Related Sysmon events
- Investigation conclusion

## 7. Shuffle Notification Review

When a notification is received:

1. Review the email subject.
2. Identify the alert name.
3. Check the severity.
4. Review the source IP and available investigation details.
5. Open the corresponding security console.
6. Validate the original alert and supporting events.

An email notification is an indication that an alert workflow executed. It is not a substitute for investigating the original security events.

## 8. Alert Classification

| Classification | Meaning |
|---|---|
| True Positive | Activity matches the detection and is confirmed suspicious or malicious |
| False Positive | Activity matched the rule but was determined to be benign |
| Benign True Positive | Activity matched the rule and is real, but was authorised or expected |
| Inconclusive | Available evidence is insufficient for a decision |

## 9. Escalation Guidelines

Escalate an alert to the appropriate senior analyst or incident response team when:

- Suspicious activity continues.
- Multiple hosts are affected.
- Unexpected privileged account activity is observed.
- Evidence suggests possible compromise.
- The activity cannot be explained using available information.
- The incident requires containment or remediation beyond the analyst's permissions.

Do not perform disruptive actions without appropriate authorisation.

## 10. Incident Documentation Template

For every investigated alert, record:

- Incident ID
- Alert name
- Detection timestamp
- Affected host
- Source IP
- Target username
- Severity
- Evidence reviewed
- Investigation steps
- Analyst assessment
- Response actions
- Final status

## 11. HONEYTRAP Investigation Workflow

**Monitor → Detect → Triage → Investigate → Correlate → Document → Notify → Escalate if required**

This workflow represents the investigation approach demonstrated in the HONEYTRAP lab.