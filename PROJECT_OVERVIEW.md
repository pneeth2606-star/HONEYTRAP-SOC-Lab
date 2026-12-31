## HONEYTRAP – Project Overview



#### &#x20;1. Project Background



HONEYTRAP is a home-based Security Operations Center (SOC) lab built to understand how security events are collected, monitored, detected and investigated.



The project brings together Windows endpoint monitoring, Linux authentication logs, an SSH honeypot and a SIEM platform.



The objective was to build a practical environment where different types of suspicious activity could be generated and investigated using security tools.



&#x20;2. Project Objectives



\- Collect security logs from Windows and Linux systems.

\- Monitor endpoint and authentication activity.

\- Detect repeated SSH login failures.

\- Identify suspicious PowerShell and Windows utility execution.

\- Monitor attacker activity through an SSH honeypot.

\- Build Splunk dashboards to view security events.

\- Configure alerts for suspicious activity.

\- Send alert notifications through a SOAR workflow.

\- Practise basic SOC investigation and incident reporting.



&#x20;3. Lab Environment



The lab uses the following systems:



| System | Purpose |

|---|---|

| Kali Linux | Splunk Enterprise and controlled testing |

| Ubuntu 26.04 | Cowrie honeypot and Linux log source |

| Windows 11 | Endpoint monitoring and security testing |

| VirtualBox | Virtual lab environment |



&#x20;4. Security Tools



| Tool | Role |

|---|---|

| Splunk Enterprise | SIEM and log analysis |

| Splunk Universal Forwarder | Log collection and forwarding |

| Sysmon | Windows system activity monitoring |

| LimaCharlie | Endpoint detection and response telemetry |

| Cowrie | SSH honeypot |

| Shuffle | SOAR workflow and email notifications |



&#x20;5. Main Implementation Areas



&#x20;Centralised Log Monitoring

Windows, Ubuntu and other available lab telemetry are collected and searched through Splunk.



&#x20;Endpoint Monitoring

Sysmon provides Windows process and system activity logs. LimaCharlie provides endpoint telemetry and report-only detections.



&#x20;Honeypot Monitoring

Cowrie records SSH connection attempts, authentication activity and commands entered into its emulated environment.



&#x20;Security Detection

Splunk searches and scheduled alerts identify suspicious authentication attempts, PowerShell activity and honeypot reconnaissance commands.



&#x20;SOAR Notification

Shuffle receives Splunk alert data through a webhook workflow and sends email notifications containing incident information.



&#x20;6. Validation



The lab was tested using controlled activity, including:



\- Repeated failed SSH login attempts.

\- SSH connections to the Cowrie honeypot.

\- Reconnaissance commands entered into the honeypot.

\- Windows failed-login activity.

\- Suspicious PowerShell execution.

\- Endpoint detection testing through LimaCharlie.

\- Alert notification testing through Shuffle.



&#x20;7. Project Limitations



This is a controlled home lab, not a production SOC environment.



\- LimaCharlie detections are configured for reporting, not automatic containment.

\- LimaCharlie and Splunk events were manually correlated at process level.

\- Shuffle is used for email notification, not automated remediation.

\- Cowrie provides an emulated environment and does not represent a real Ubuntu compromise.

\- Wireshark network analysis is not part of this implementation.



&#x20;8. Project Outcome



The project provided practical experience with log collection, SIEM searches, security alert configuration, endpoint monitoring, honeypot investigation and SOAR-based notifications.



It also helped develop a basic SOC investigation workflow: monitor, detect, investigate, document and notify.

