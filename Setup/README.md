SOC Lab – Setup and Configuration

This document provides an overview of the setup and configuration of my Home SOC Analyst Lab.

1. Lab Environment

Component                    Configuration
SIEM Server                  OS Ubuntu Server
Endpoint OS                  Windows 11
Hypervisor                   VMware Workstation
SIEM Platform                Splunk Enterprise 10.6.2.5
Log Forwarder                Splunk Universal Forwarder 10.6.2.5
Endpoint Monitoring          Microsoft Sysmon
Data Receiving Port          TCP 9997

2. Splunk Enterprise – Ubuntu Server

Splunk Enterprise was installed on an Ubuntu Server virtual machine.

Configuration activities:

- Created an Ubuntu Server VM in VMware.
- Installed Splunk Enterprise.
- Configured the Splunk receiving port (9997).
- Started and verified the Splunk service.
- Prepared the server to receive endpoint logs.

3. Splunk Universal Forwarder – Windows 11

Splunk Universal Forwarder was installed on the Windows endpoint.

Configuration activities:

- Installed Splunk Universal Forwarder.
- Configured communication with the Splunk Enterprise server.
- Enabled collection of Windows Event Logs.
- Configured forwarding of collected events.

4. Sysmon – Endpoint Monitoring

Microsoft Sysmon was installed on the Windows endpoint.

Purpose:

- Monitor process creation activity.
- Collect detailed system activity events.
- Provide additional endpoint visibility.
- Support security investigations.

Sysmon events were configured for collection through Splunk Universal Forwarder.

5. Log Collection

The configured log sources included:

- Windows Security
- Windows System
- Windows Application
- Sysmon Operational

The collected events were forwarded to Splunk Enterprise for centralized monitoring and analysis.

6. Verification

The lab implementation was verified through:

- Splunk service status.
- Forwarder service status.
- Configured log input verification.
- Successful event reception in Splunk.
- Splunk dashboard visualization.

7. Next Steps

Planned improvements include:

- Process creation analysis.
- Suspicious activity investigation.
- Windows authentication event analysis.
- Security alert development.
- Advanced SPL queries and dashboards.

---

Project: Home SOC Analyst Lab

Author: Mohammad Saber
