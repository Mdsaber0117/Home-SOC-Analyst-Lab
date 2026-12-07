Sysmon Installation and Configuration – Windows 11

1. Overview

Microsoft Sysmon (System Monitor) was installed on the Windows 11 endpoint to provide detailed information about system activities for security monitoring and investigation.

Sysmon events were collected through Splunk Universal Forwarder and forwarded to Splunk Enterprise.

2. Environment

Component = Details |
Operating System = Windows 11 |
Monitoring Tool = Microsoft Sysmon |
Log Channel = Microsoft-Windows-Sysmon/Operational |
SIEM = Splunk Enterprise |
Log Forwarder = Splunk Universal Forwarder

3. Installation

- Downloaded Microsoft Sysmon from Microsoft Sysinternals.
- Installed Sysmon on the Windows endpoint.
- Verified that Sysmon was running.
- Confirmed that Sysmon Operational events were being generated.

Official download: https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon

4. Event Monitoring

Sysmon provides detailed endpoint activity information.

Important event categories include:

Event ID| Activity
1| Process Creation
3| Network Connection
7| Image Loaded
11| File Created
13| Registry Value Set
22| DNS Query

Event availability depends on the Sysmon configuration.

5. Log Collection Through Splunk

The Sysmon Operational channel was configured as an input in Splunk Universal Forwarder.

Log channel:

Microsoft-Windows-Sysmon/Operational

The collected events were forwarded to the Ubuntu Splunk SIEM server.

6. Verification

- Verified Sysmon service operation.
- Checked Sysmon Operational logs in Windows Event Viewer.
- Configured Splunk Universal Forwarder to collect Sysmon events.
- Verified event reception in Splunk.

7. Result

Successfully integrated Sysmon with the Windows endpoint monitoring environment and centralized event collection through Splunk Enterprise.

---

Project: Home SOC Analyst Lab
