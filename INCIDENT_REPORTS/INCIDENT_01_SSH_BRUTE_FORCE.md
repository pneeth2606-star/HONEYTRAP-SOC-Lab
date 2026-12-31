# HONEYTRAP – Incident Report 01

## SSH Brute Force Detection

### 1. Incident Information

| Field | Details |
|---|---|
| Incident ID | HONEYTRAP-INC-001 |
| Alert Name | HONEYTRAP - Cowrie Failed SSH Login Detection |
| Severity | HIGH |
| Source IP | 10.0.2.15 |
| Target Username | wronguser |
| Failed Attempts | 3 |
| Detection Platform | Splunk Enterprise |
| Notification Platform | Shuffle |

### 2. Incident Summary

During controlled testing, repeated SSH authentication failures were generated against the Cowrie honeypot running on Ubuntu.

Splunk collected the Cowrie authentication events and identified three failed login attempts from the same source IP.

The configured detection alert was triggered with HIGH severity.

### 3. Detection Details

The following event information was available in Splunk:

- Source IP: 10.0.2.15
- Target username: wronguser
- Failed authentication attempts: 3
- Event type: cowrie.login.failed
- Detection threshold: 3 or more failed attempts within five minutes.

### 4. Investigation Process

The following investigation steps were performed:

1. Opened the triggered Splunk alert.
2. Reviewed the source IP address.
3. Identified the attempted username.
4. Checked the number of failed authentication attempts.
5. Reviewed the corresponding Cowrie events.
6. Confirmed that the activity was generated during controlled lab testing.
7. Checked the Shuffle notification workflow.

### 5. Evidence

The investigation used the following telemetry:

- Cowrie JSON authentication events.
- Splunk alert results.
- Source IP and target username information.
- Failed attempt count.
- Shuffle email notification.

### 6. SOAR Notification

The Splunk alert information was sent to the Shuffle webhook.

Shuffle processed the received data and generated an email notification containing the alert name, severity and source IP information.

The notification was successfully received during testing.

### 7. Analyst Assessment

The repeated authentication failures matched the configured SSH brute-force detection condition.

However, this was a controlled lab simulation. The source IP belonged to the Kali testing environment.

There was no evidence of a successful login to the actual Ubuntu operating system.

### 8. Response Actions

- Reviewed the authentication events.
- Verified the alert details.
- Confirmed the controlled test source.
- Checked the corresponding SOAR notification.
- Recorded the investigation findings.

No automatic IP blocking or endpoint containment was performed.

### 9. Final Status

**Status:** Closed – Controlled Lab Test

**Result:** Detection and email notification successfully validated.

**Analyst Conclusion:** The HONEYTRAP detection workflow correctly identified repeated failed SSH authentication attempts against the Cowrie honeypot and generated a HIGH severity notification.