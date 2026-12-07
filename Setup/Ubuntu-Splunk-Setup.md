Splunk Enterprise Installation – Ubuntu Server

1. Overview

Splunk Enterprise was deployed on an Ubuntu Server virtual machine using VMware Workstation.

It acts as the centralized SIEM server in this Home SOC Analyst Lab.

2. Environment

Component = Details |
Operating System = Ubuntu Server |
SIEM = Splunk Enterprise |
Version = 10.6.2.5 |
Hypervisor = VMware Workstation |
Receiving Port = TCP 9997

3. Installation

The Splunk Enterprise Linux Debian package was used for installation.

Step 1: Install the package

sudo dpkg -i splunk-10.6.2.5-b07ce3b48d58-linux-amd64.deb

Step 2: Start Splunk

sudo /opt/splunk/bin/splunk start

Complete the initial license and administrator setup when prompted.

Step 3: Enable Splunk at boot

sudo /opt/splunk/bin/splunk enable boot-start

Step 4: Verify Splunk status

sudo /opt/splunk/bin/splunk status

4. Receiving Configuration

Splunk Enterprise was configured to receive forwarded data from the Windows endpoint.

- Receiving port: TCP 9997
- Forwarding client: Splunk Universal Forwarder
- Endpoint: Windows 11

The receiving configuration was enabled in Splunk.

5. Accessing Splunk Web

Splunk Web can be accessed using:

http://<UBUNTU-SERVER-IP>:8000

Replace the placeholder with the actual Ubuntu VM IP address.

6. Verification

The following checks were performed:

- Splunk service was running.
- Receiving port 9997 was listening.
- Splunk Web interface was accessible.
- Forwarded Windows events were received.

7. Result

Successfully deployed Splunk Enterprise on Ubuntu Server and configured it as the centralized SIEM platform for the Home SOC Analyst Lab.

---

Project: Home SOC Analyst Lab
