# HONEYTRAP





## Integrated Security Operations Center (SOC) Home Lab



&#x20;Project Overview



HONEYTRAP is a personal cybersecurity home lab developed to understand and practise the activities performed by a Level 1 Security Operations Center (SOC) Analyst.



The project combines Security Information and Event Management (SIEM), endpoint detection, Linux authentication monitoring, SSH honeypot monitoring and security alert automation.



The main objective was to build a small SOC environment where security events could be generated, collected, monitored, detected and investigated using multiple security tools.



&#x20;Project Objectives



\- Build a multi-source security monitoring environment.

\- Collect Windows and Linux security logs.

\- Monitor endpoint activity using Sysmon and LimaCharlie.

\- Deploy an SSH honeypot to observe authentication attempts and command activity.

\- Develop detection rules and scheduled alerts in Splunk.

\- Build dashboards for security event monitoring.

\- Automate alert notifications using Shuffle SOAR.

\- Map selected detection activities to MITRE ATT\&CK techniques.



&#x20;Tools and Technologies



| Tool | Purpose |

|---|---|

| Splunk Enterprise | SIEM and security monitoring |

| Splunk Universal Forwarder | Log collection and forwarding |

| Sysmon | Windows system telemetry |

| LimaCharlie | Endpoint detection and monitoring |

| Cowrie | SSH honeypot |

| Shuffle | SOAR workflow automation |

| Kali Linux | Security testing and lab activity |

| Ubuntu Linux | Linux log source and honeypot host |

| Windows 11 | Endpoint monitoring |



Project Architecture



The lab uses three primary systems:



1\. Kali Linux:\*\* Hosts Splunk Enterprise and is used for controlled security testing.

2\. Ubuntu Linux:\*\* Generates Linux authentication telemetry and hosts the Cowrie SSH honeypot.

3\. Windows 11:\*\* Generates endpoint and security telemetry through Sysmon and LimaCharlie.



Splunk Universal Forwarders send Windows and Ubuntu logs to Splunk Enterprise.



Splunk analyses the collected events using searches, dashboards and scheduled detection alerts.



When selected alerts trigger, Splunk sends the alert information to a Shuffle webhook workflow. Shuffle processes the alert and sends an email notification.



LimaCharlie provides an additional endpoint detection source. Process-level correlation with Splunk Sysmon events was performed manually.



Implemented Features



1\. SIEM Monitoring

\- Splunk Enterprise deployment.

\- Windows, Ubuntu and Kali log collection.

\- Cowrie JSON log integration.

\- Security event searches and analysis.

\- Nine scheduled detection alerts.



2\. SOC Dashboard



Created a Splunk dashboard containing 15 monitoring panels covering:

\- Overall event volume.

\- Event activity over time.

\- Windows Sysmon events.

\- Windows Security events.

\- Ubuntu activity.

\- Authentication monitoring.

\- Cowrie honeypot activity.

\- SSH brute-force monitoring.

\- Suspicious command activity.



3\. Endpoint Detection



Installed and configured LimaCharlie on Windows.



Created and tested five report-only detection rules covering suspicious PowerShell, encoded PowerShell, script-host execution, suspicious Windows utility execution and PowerShell network activity.



4\. SSH Honeypot



Installed Cowrie on Ubuntu Linux.



Configured SSH honeypot monitoring and integrated Cowrie JSON logs with Splunk.



Observed connection attempts, failed authentication, emulated login activity and commands entered into the honeypot.



5\. SOAR Automation



Created a Shuffle workflow named:



`HONEYTRAP - SOC Alert Response



Integrated Splunk alert webhooks with Shuffle and configured automated email notifications.



Successfully tested HIGH-severity failed-login and MEDIUM-severity reconnaissance notifications.



&#x20;Security Detection and Investigation



The project includes detection scenarios covering:



\- SSH brute-force attempts.

\- Failed Windows logons.

\- Linux authentication failures.

\- Suspicious PowerShell execution.

\- Suspicious utility execution.

\- PowerShell network connections.

\- Suspicious file creation.

\- Cowrie SSH authentication failures.

\- Cowrie reconnaissance commands.



&#x20;Project Validation



The following activities were tested in the lab:



\- Windows, Ubuntu and Kali logs appearing in Splunk.

\- Cowrie authentication and command events appearing in Splunk.

\- Windows failed-logon Event ID 4625 identification.

\- Sysmon event collection.

\- LimaCharlie detection rule testing.

\- Splunk alert triggering.

\- Shuffle workflow execution.

\- HIGH and MEDIUM email notification delivery.



Project Limitations



\- LimaCharlie detections were manually correlated with Splunk; automated integration was not implemented.

\- Shuffle was configured for email notification, not automated endpoint containment.

\- Wireshark packet analysis was not included.

\- Testing was performed in a controlled home lab and does not represent a real production security incident.



&#x20;Learning Outcomes



Through this project, I gained practical experience in:



\- SIEM administration and SPL searches.

\- Windows and Linux log analysis.

\- Endpoint telemetry investigation.

\- Authentication monitoring.

\- Honeypot deployment and analysis.

\- Security detection engineering.

\- Alert triage and incident investigation.

\- SOAR workflow configuration.

\- MITRE ATT\&CK mapping.



&#x20;Project Type



Personal Cybersecurity Home Lab



Target Role: Junior SOC Analyst / SOC Analyst L1

