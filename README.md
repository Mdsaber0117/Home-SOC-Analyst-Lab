# Home-SOC-Analyst-Lab
Hands-on SOC Analyst Home Lab using Splunk Enterprise, Ubuntu Server, Windows Event Logs, Sysmon and Splunk Universal Forwarder.

🎯 Project Objectives

- Build a functional SOC monitoring environment.
- Deploy and configure Splunk Enterprise as a SIEM solution.
- Collect Windows endpoint logs centrally.
- Monitor endpoint activities using Sysmon.
- Forward security events using Splunk Universal Forwarder.
- Search, analyze, and visualize security events using Splunk.

🏗️ Lab Architecture

Environment Overview:

Windows 11 Endpoint
↓
Sysmon + Windows Event Logs
↓
Splunk Universal Forwarder
↓ TCP Port 9997
Ubuntu Server (VMware)
↓
Splunk Enterprise SIEM
↓
Security Monitoring & Log Analysis

🧰 Technologies & Tools

Technology                           | Purpose
Splunk Enterprise 10.6.2.5           | SIEM and log analysis
Ubuntu Server                        | SIEM server operating system
Windows 11                           | Endpoint monitoring
Sysmon                               | Detailed system activity monitoring
Splunk Universal Forwarder 10.6.2.5  | Log collection and forwarding
VMware Workstation                   | Virtualization platform
SPL                                  | Splunk Search Processing Language

⚙️ Implementation

1. SIEM Server Deployment

- Created an Ubuntu Server virtual machine.
- Installed Splunk Enterprise.
- Configured Splunk receiving on TCP port 9997.
- Started and verified the Splunk service.

2. Windows Endpoint Configuration

- Configured Windows 11 as the monitored endpoint.
- Installed Splunk Universal Forwarder.
- Configured the forwarder to communicate with the Splunk server.
- Enabled Windows Event Log collection.

3. Sysmon Configuration

- Installed Microsoft Sysmon.
- Enabled Sysmon Operational event logging.
- Configured the Splunk Forwarder to collect Sysmon events.

4. Log Forwarding & Collection

Configured log collection for:

- Windows Security Events
- Windows System Events
- Windows Application Events
- Sysmon Operational Events

Successfully forwarded endpoint events to the centralized Splunk SIEM environment.

5. Monitoring & Visualization

- Verified incoming events in Splunk.
- Explored collected Windows and Sysmon logs.
- Performed searches using SPL.
- Created a Splunk dashboard for security monitoring.

🔎 Sample SPL Queries

1. View collected events

index=main

2. Count events by host

index=main
| stats count by host

3. View events by source type

index=main
| stats count by sourcetype

4. View recent events

index=main
| sort - _time

📊 Project Results

- Successfully deployed a working Splunk SIEM environment.
- Established endpoint-to-SIEM log forwarding.
- Collected Windows event logs centrally.
- Integrated Sysmon for detailed endpoint monitoring.
- Verified successful event reception.
- Created a monitoring dashboard in Splunk.

🎓 Skills Demonstrated

- SIEM Deployment and Configuration
- Windows Event Log Analysis
- Endpoint Monitoring
- Sysmon Integration
- Log Collection and Forwarding
- Splunk Administration
- SPL Search Queries
- Security Monitoring
- Basic SOC Operations

🔐 Security Note

This project was developed in a controlled home lab environment for educational and cybersecurity learning purposes.

No passwords, authentication tokens, private keys, or sensitive personal information should be included in this repository.

👨‍💻 Author

Mohammad Saber

Cybersecurity Enthusiast | Aspiring SOC Analyst

GitHub: "Mdsaber0117" (https://github.com/Mdsaber0117)

---

⭐ If you find this project useful, feel free to explore the repository.
