### &#x20;HONEYTRAP – Tools and Technologies



This document lists the tools used in the HONEYTRAP SOC lab and explains how each one was used.



&#x20;1. Splunk Enterprise



Category: SIEM



Operating system: Kali Linux



Purpose: Centralised security log monitoring and analysis.



Implementation:

\- Received logs from Windows and Ubuntu through Universal Forwarders.

\- Indexed and searched security events.

\- Created dashboards for monitoring activity.

\- Configured scheduled searches and security alerts.

\- Investigated authentication failures and honeypot activity.



&#x20;2. Splunk Universal Forwarder



Category: Log collection agent



Purpose: Forward logs from endpoints to Splunk Enterprise.



Implementation:

\- Installed on Windows and Ubuntu.

\- Configured Windows event log collection.

\- Configured Ubuntu and Cowrie log monitoring.

\- Forwarded collected events to the Splunk receiving port.



&#x20;3. Sysmon



Category: Windows system monitoring



Purpose: Capture detailed Windows system activity.



Implementation:

\- Collected process and network-related telemetry.

\- Forwarded Sysmon Operational events to Splunk.

\- Used event data to investigate suspicious PowerShell execution.

\- Compared relevant process information with LimaCharlie detections.



&#x20;4. LimaCharlie



Category: Endpoint detection and response



Purpose: Monitor Windows endpoint activity and identify suspicious behaviour.



Implementation:

\- Installed and verified the Windows sensor.

\- Created five report-only detection rules.

\- Tested suspicious PowerShell and Windows utility activity.

\- Reviewed endpoint detection events.

\- Manually correlated selected detections with Splunk Sysmon events.



&#x20;5. Cowrie



Category:SSH honeypot



Operating system: Ubuntu 26.04



Purpose: Record SSH connection attempts, login activity and commands entered into an emulated shell.



Implementation:

\- Installed Cowrie under a dedicated Linux account.

\- Configured the honeypot SSH service on port 2222.

\- Generated controlled SSH login attempts.

\- Captured authentication events and command activity.

\- Forwarded Cowrie logs to Splunk.



&#x20;6. Shuffle



Category: SOAR



Purpose: Process security alert information and send notifications.



Implementation:

\- Created the HONEYTRAP SOC Alert Response workflow.

\- Configured a webhook trigger.

\- Used a datastore step to store alert information.

\- Configured an email action.

\- Tested notifications using Splunk Cowrie alerts.



&#x20;7. Kali Linux



Category: Linux operating system and testing environment



Purpose: Host Splunk Enterprise and perform controlled security testing.



Implementation:

\- Hosted the Splunk SIEM.

\- Generated test SSH activity against the Cowrie honeypot.

\- Used the environment to validate log ingestion and detections.



&#x20;8. Ubuntu Linux



Category:Linux server



Purpose:Provide Linux authentication telemetry and host Cowrie.



Implementation:

\- Hosted Cowrie.

\- Generated controlled authentication activity.

\- Forwarded Linux and Cowrie logs to Splunk.



&#x20;9. Windows 11



Category: Endpoint operating system



Purpose: Provide Windows security and endpoint telemetry.



Implementation:

\- Generated Windows authentication events.

\- Collected Sysmon Operational events.

\- Ran the LimaCharlie endpoint sensor.

\- Tested selected suspicious execution behaviours.



&#x20;10. VirtualBox



Category: Virtualisation



Purpose: Provide the virtual lab environment for the Linux systems.



Implementation:

\- Used to run Kali Linux and Ubuntu virtual machines.

\- Supported isolated and controlled lab testing.



&#x20;11. Technology Summary



| Area | Technology |

|---|---|

| SIEM | Splunk Enterprise |

| Log forwarding | Splunk Universal Forwarder |

| Windows telemetry | Sysmon |

| Endpoint detection | LimaCharlie |

| Honeypot | Cowrie |

| SOAR | Shuffle |

| Testing environment | Kali Linux |

| Linux log source | Ubuntu |

| Endpoint | Windows 11 |

| Virtualisation | VirtualBox |



&#x20;12. Implementation Scope



All tools listed above were used as part of the HONEYTRAP lab. The project focuses on practical monitoring, detection, investigation and notification rather than claiming production-level automated incident response.

