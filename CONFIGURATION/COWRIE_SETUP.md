# HONEYTRAP – Cowrie Honeypot Configuration

## 1. Purpose

Cowrie is an SSH honeypot deployed in the HONEYTRAP lab to observe and record SSH login attempts and commands entered by connecting clients.

It provides a controlled environment for generating and investigating suspicious SSH activity.

## 2. Installation Environment

| Setting | Configuration |
|---|---|
| Operating system | Ubuntu 26.04 |
| Hostname | ubuntu2604 |
| Service account | cowrie |
| Installation directory | /home/cowrie/cowrie |
| Python virtual environment | /home/cowrie/cowrie/cowrie-env |
| SSH honeypot port | 2222 |

## 3. Installation and Service

Cowrie was installed from its Git repository under a dedicated Linux user.

A Python virtual environment was created to manage the required dependencies.

The Cowrie service was started and checked to confirm that it was listening on TCP port 2222.

## 4. Log Files

Cowrie generated the following log files:

| File | Purpose |
|---|---|
| cowrie.json | Structured honeypot events |
| cowrie.log | Text-based honeypot activity |

Log directory:

`/home/cowrie/cowrie/var/log/cowrie/`

The JSON log was used as the primary source for Splunk detection searches.

## 5. Log Forwarding to Splunk

The Ubuntu Splunk Universal Forwarder was configured to monitor the Cowrie logs.

Relevant monitoring configuration:

```ini
[monitor:///home/cowrie/cowrie/var/log/cowrie/cowrie.json]
disabled = 0
index = main
sourcetype = cowrie:json

[monitor:///home/cowrie/cowrie/var/log/cowrie/cowrie.log]
disabled = 0
index = main
sourcetype = cowrie:log
```

The `splunkfwd` account was given the required access to read the Cowrie log files.

After restarting the forwarder, Cowrie events were searchable in Splunk.

## 6. Event Types Observed

The following Cowrie event types were observed:

- `cowrie.session.connect`
- `cowrie.login.failed`
- `cowrie.login.success`
- `cowrie.command.input`
- `cowrie.client.size`
- `cowrie.session.closed`
- `cowrie.session.params`

These events provide information about connections, authentication activity, commands and session activity.

## 7. Controlled Testing

The honeypot was tested from Kali Linux using SSH:

```bash
ssh wronguser@10.0.2.3 -p 2222
```

Controlled testing included:

- Connecting to the honeypot.
- Generating failed authentication attempts.
- Entering commands in the emulated shell.
- Observing session and command events.
- Checking whether the generated events appeared in Splunk.

Commands tested included:

```bash
whoami
id
hostname
uname -a
pwd
ls
cat /etc/passwd
exit
```

## 8. Detection Use Cases

### Failed SSH Login Detection

Repeated failed authentication attempts were used to test the Cowrie failed-login alert.

The configured threshold was three failed attempts within the five-minute search window.

The alert assigned HIGH severity.

### Reconnaissance Command Detection

Selected commands such as `whoami`, `id`, `hostname`, `pwd` and `ls` were used to test the reconnaissance detection.

The alert assigned MEDIUM severity.

## 9. Important Investigation Note

Cowrie provides an emulated shell environment.

A `cowrie.login.success` event indicates that a session was accepted by the honeypot. It does not mean that an attacker successfully logged into the actual Ubuntu operating system.

The activity in this project was generated as controlled testing, not evidence of a real external compromise.

## 10. Validation

The following were confirmed during testing:

- Cowrie service running.
- SSH honeypot listening on port 2222.
- Cowrie JSON and text logs being generated.
- Splunk Universal Forwarder able to read the logs.
- Cowrie event types visible in Splunk.
- Failed-login and reconnaissance searches returning matching events.
- Cowrie alerts connected to the Shuffle notification workflow.