# HONEYTRAP – Incident Report 02

## Cowrie Reconnaissance Command Detection

### 1. Incident Information

| Field | Details |
|---|---|
| Incident ID | HONEYTRAP-INC-002 |
| Alert Name | HONEYTRAP - Cowrie Reconnaissance Command Detection |
| Severity | MEDIUM |
| Source IP | 10.0.2.15 |
| Target System | Cowrie Honeypot |
| Detection Platform | Splunk Enterprise |
| Notification Platform | Shuffle |

### 2. Incident Summary

During controlled testing, an SSH session was established with the Cowrie honeypot running on Ubuntu.

Several commands were entered into the honeypot's emulated shell to simulate basic reconnaissance activity.

Cowrie recorded the commands, and Splunk identified selected commands through a scheduled detection search.

The reconnaissance alert was triggered with MEDIUM severity.

### 3. Observed Activity

The controlled test included commands such as:

```bash
whoami
id
hostname
uname -a
pwd
ls
cat /etc/passwd
```

These commands can provide information about the user, system and available files or directories.

### 4. Detection Details

The Splunk search monitored Cowrie command input events.

Relevant event information included:

- Source IP address
- Commands entered
- Number of matching commands
- Alert severity

The detection assigned MEDIUM severity to matching activity.

### 5. Investigation Process

1. Opened the triggered Splunk reconnaissance alert.
2. Reviewed the source IP address.
3. Examined the commands recorded by Cowrie.
4. Identified the commands matching the detection conditions.
5. Reviewed the corresponding Cowrie JSON events.
6. Confirmed that the activity was generated during controlled lab testing.
7. Checked the Shuffle workflow execution.

### 6. Evidence Sources

- Cowrie command input events.
- Splunk search results.
- Splunk triggered alert.
- Shuffle workflow execution.
- Email notification.

### 7. SOAR Notification

The Splunk reconnaissance alert was sent to the Shuffle webhook.

Shuffle processed the alert information and generated a MEDIUM severity email notification.

The notification was successfully received during testing.

### 8. Analyst Assessment

The recorded commands were consistent with basic system and user reconnaissance behaviour.

The activity was generated intentionally from the Kali testing environment against the Cowrie honeypot.

The commands were recorded inside Cowrie's emulated shell. They do not demonstrate that the actual Ubuntu operating system was compromised.

### 9. Response Actions

- Reviewed the recorded commands.
- Identified the source IP.
- Verified the Cowrie event records.
- Checked the triggered Splunk alert.
- Confirmed the Shuffle email notification.
- Documented the investigation findings.

No automatic blocking or remediation was performed.

### 10. Final Status

**Status:** Closed – Controlled Lab Test

**Result:** Reconnaissance detection and email notification successfully validated.

**Analyst Conclusion:** HONEYTRAP successfully identified selected reconnaissance commands entered into the Cowrie honeypot and generated a MEDIUM severity notification.