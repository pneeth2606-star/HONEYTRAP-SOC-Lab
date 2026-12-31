### &#x20;HONEYTRAP – System Architecture



&#x20;1. Architecture Overview



HONEYTRAP uses multiple systems to collect security telemetry, detect suspicious activity and generate incident notifications.



Splunk Enterprise acts as the central SIEM. Windows and Ubuntu provide security logs, while Cowrie captures SSH honeypot activity. LimaCharlie monitors the Windows endpoint, and Shuffle handles alert notifications.



&#x20;2. Architecture Components



| Component | Function |

|---|---|

| Windows 11 | Endpoint and authentication event source |

| Sysmon | Windows process and network telemetry |

| LimaCharlie | Endpoint monitoring and detection |

| Ubuntu 26.04 | Linux log source and honeypot host |

| Cowrie | SSH honeypot |

| Splunk Universal Forwarder | Forwards Windows and Ubuntu logs |

| Kali Linux | Splunk Enterprise and controlled testing |

| Splunk Enterprise | Central log analysis, dashboards and alerts |

| Shuffle | SOAR workflow and email notification |



&#x20;3. Log Collection Flow



&#x20;Windows

1\. Sysmon and Windows Security generate events.

2\. Splunk Universal Forwarder collects the configured event logs.

3\. Events are forwarded to Splunk Enterprise.

4\. Splunk searches and dashboards display the collected activity.



&#x20;Ubuntu

1\. Ubuntu generates Linux system and authentication logs.

2\. Splunk Universal Forwarder collects configured logs.

3\. Cowrie generates honeypot JSON and text logs.

4\. The forwarder collects the Cowrie logs.

5\. Splunk receives and indexes the events.



&#x20;LimaCharlie

1\. The LimaCharlie sensor monitors the Windows endpoint.

2\. Endpoint activity is sent to the LimaCharlie cloud platform.

3\. Configured detection rules identify selected suspicious behaviour.

4\. Detections are reviewed in the LimaCharlie console.

5\. Related Windows activity can be manually compared with Sysmon events in Splunk.



&#x20;4. Detection and Notification Flow



1\. Security events are collected in Splunk.

2\. Saved searches examine the collected events.

3\. Scheduled alerts identify activity matching detection conditions.

4\. Alert information is sent to a Shuffle webhook.

5\. Shuffle processes the received alert data.

6\. An email notification is generated and sent.



&#x20;5. Architecture Diagram





&#x20;                HONEYTRAP SOC LAB



&#x20;      WINDOWS 11                  UBUNTU 26.04

&#x20;   +----------------+          +------------------+

&#x20;   | Windows Events |          | Linux Auth Logs  |

&#x20;   | Sysmon         |          | Cowrie Honeypot  |

&#x20;   | LimaCharlie    |          | Cowrie JSON Logs |

&#x20;   +-------+--------+          +--------+---------+

&#x20;           |                            |

&#x20;     Splunk UF                    Splunk UF

&#x20;           |                            |

&#x20;           +-------------+--------------+

&#x20;                         |

&#x20;                         v

&#x20;                +------------------+

&#x20;                | KALI LINUX       |

&#x20;                | Splunk Enterprise|

&#x20;                | SIEM             |

&#x20;                +--------+---------+

&#x20;                         |

&#x20;                Searches and Alerts

&#x20;                         |

&#x20;                         v

&#x20;                +------------------+

&#x20;                | SHUFFLE SOAR     |

&#x20;                | Webhook Workflow |

&#x20;                | Email Notification|

&#x20;                +------------------+



&#x20;   LimaCharlie endpoint detections

&#x20;   are reviewed separately and manually

&#x20;   correlated with relevant Splunk events.





&#x20;6. Network Information



| System | Hostname | Lab IP |

|---|---|---|

| Kali Linux | skynet | 10.0.2.15 |

| Ubuntu | ubuntu2604 | 10.0.2.3 |

| Windows 11 | DESKTOP-7MJ73SF | 192.168.56.1 |



Splunk services used in the lab:



\- Web interface: TCP 8000

\- Forwarder receiving: TCP 9997

\- HTTP Event Collector: TCP 8088



&#x20;7. Architecture Notes



\- Splunk is the central SIEM platform.

\- LimaCharlie operates independently as the endpoint monitoring platform.

\- No automatic LimaCharlie-to-Splunk event integration was implemented.

\- Shuffle handles alert notification, not automatic endpoint isolation or remediation.

\- The lab uses controlled testing activity to validate the detection workflow.

