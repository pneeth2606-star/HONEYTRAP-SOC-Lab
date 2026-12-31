# HONEYTRAP – MITRE ATT&CK Mapping

## 1. Overview

MITRE ATT&CK is a knowledge base of adversary tactics and techniques.

The following mappings connect selected HONEYTRAP detection use cases to relevant ATT&CK techniques.

These are candidate mappings based on observed behaviour. They do not prove that an actual attack or compromise occurred.

## 2. Detection Mapping

| HONEYTRAP Detection | MITRE Technique | Technique Name |
|---|---|---|
| Repeated SSH authentication failures | T1110.001 | Password Guessing |
| Cowrie failed SSH login activity | T1110.001 | Password Guessing |
| Cowrie user and identity commands | T1033 | System Owner/User Discovery |
| Cowrie hostname and system information commands | T1082 | System Information Discovery |
| Cowrie directory and file listing commands | T1083 | File and Directory Discovery |
| Suspicious PowerShell execution | T1059.001 | PowerShell |
| Encoded PowerShell detection | T1059.001 | PowerShell |
| Suspicious script-host execution | T1059.005 / T1059.007 | Visual Basic / JavaScript |
| Suspicious Windows utility execution | Depends on the utility | Review the specific technique |
| PowerShell network connection | T1059.001 | PowerShell |

## 3. Technique Details

### T1110.001 – Password Guessing

Repeated failed SSH login attempts can be consistent with password guessing.

**HONEYTRAP evidence:**
- Ubuntu authentication failure events.
- Cowrie failed-login events.
- Source IP and attempted usernames.

### T1033 – System Owner/User Discovery

Commands such as `whoami` and `id` can reveal user or identity information.

**HONEYTRAP evidence:**
- Cowrie command input events.
- Recorded command information.

### T1082 – System Information Discovery

Commands such as `hostname` and `uname -a` can reveal system information.

**HONEYTRAP evidence:**
- Cowrie command input events.
- Recorded reconnaissance activity.

### T1083 – File and Directory Discovery

Commands such as `pwd` and `ls` can reveal directory and file information.

**HONEYTRAP evidence:**
- Cowrie command input events.
- Recorded directory discovery activity.

### T1059.001 – PowerShell

PowerShell is a legitimate Windows administration tool that can also be used to execute adversary commands.

**HONEYTRAP evidence:**
- LimaCharlie PowerShell detections.
- Windows Sysmon process telemetry.
- Controlled PowerShell testing.

### T1059.005 and T1059.007 – Script Execution

These techniques relate to Visual Basic and JavaScript execution respectively.

The exact mapping depends on the script language and process behaviour detected. A generic script-host detection alone does not establish which technique occurred.

## 4. Important Mapping Limitations

- Failed authentication does not automatically prove password guessing.
- A reconnaissance command does not automatically indicate malicious activity.
- PowerShell execution is not inherently malicious.
- A Windows utility detection must be mapped according to the actual utility and its behaviour.
- Technique mappings are investigative references, not proof of compromise.

## 5. Reference

MITRE ATT&CK official website:

https://attack.mitre.org/

The mappings should be reviewed against the latest ATT&CK technique descriptions when the project is updated.