Splunk Universal Forwarder – Windows 11

1. Overview

Splunk Universal Forwarder was installed on the Windows 11 endpoint to collect and forward system and security logs to the centralized Splunk Enterprise SIEM server.

2. Environment

Component = Details |
Endpoint OS = Windows 11 |
Forwarder = Splunk Universal Forwarder |
Version = 10.6.2.5 |
Destination = Ubuntu Splunk Server |
Receiving Port = TCP 9997

3. Installation

- Downloaded the Windows Splunk Universal Forwarder installer.
- Installed the forwarder on Windows 11.
- Configured the forwarder service.
- Verified that the service was running.

4. Forwarder Configuration

The forwarder was configured to communicate with the Ubuntu Splunk Enterprise server.

The forwarding destination uses:

<UBUNTU-SERVER-IP>:9997

Replace the placeholder with the actual SIEM server IP address.

5. Windows Event Log Collection

Configured log inputs included:

- Security
- System
- Application
- Microsoft-Windows-Sysmon/Operational

The inputs were configured in the forwarder's inputs.conf file.

6. Configuration Verification

The following command can be used to inspect effective forwarder configuration:

& "C:\Program Files\SplunkUniversalForwarder\bin\splunk.exe" btool inputs list --debug

Forwarder service status can be checked through Windows Services.

7. Result

Successfully configured Splunk Universal Forwarder to collect Windows endpoint events and forward them to the centralized Splunk Enterprise environment.

---

Project: Home SOC Analyst Lab
