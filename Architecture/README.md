# SOC Lab Architecture

## Architecture Overview

This diagram represents my Home SOC Analyst Lab.

```mermaid
flowchart TD
    A["Windows 11 Endpoint"]
    B["Windows Event Logs"]
    C["Sysmon Events"]
    D["Splunk Universal Forwarder"]
    E["TCP Port 9997"]
    F["Ubuntu Server"]
    G["Splunk Enterprise SIEM"]
    H["SOC Monitoring and Analysis"]
    I["SPL Queries and Dashboard"]

    A --> B
    A --> C
    B --> D
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I

