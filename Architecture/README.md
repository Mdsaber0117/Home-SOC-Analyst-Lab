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

Data Flow
Windows generates system and security events.
Sysmon collects detailed endpoint activity.
Splunk Universal Forwarder collects configured logs.
Events are forwarded to Ubuntu Server.
Splunk Enterprise receives and indexes events.
The SOC analyst investigates events using SPL and dashboards.

<button block variant="outline" onClick={() => GenUI.copy('# SOC Lab Architecture\n\n## Architecture Overview\n\nThis diagram represents my Home SOC Analyst Lab.\n\n```mermaid\nflowchart TD\n    A["Windows 11 Endpoint"]\n    B["Windows Event Logs"]\n    C["Sysmon Events"]\n    D["Splunk Universal Forwarder"]\n    E["TCP Port 9997"]\n    F["Ubuntu Server"]\n    G["Splunk Enterprise SIEM"]\n    H["SOC Monitoring and Analysis"]\n    I["SPL Queries and Dashboard"]\n\n    A --> B\n    A --> C\n    B --> D\n    C --> D\n    D --> E\n    E --> F\n    F --> G\n    G --> H\n    H --> I\n```\n\n## Data Flow\n\n1. Windows generates system and security events.\n2. Sysmon collects detailed endpoint activity.\n3. Splunk Universal Forwarder collects configured logs.\n4. Events are forwarded to Ubuntu Server.\n5. Splunk Enterprise receives and indexes events.\n6. The SOC analyst investigates events using SPL and dashboards.')}>
  <icon name="copy"/> Copy architecture content
</button>
</box>
