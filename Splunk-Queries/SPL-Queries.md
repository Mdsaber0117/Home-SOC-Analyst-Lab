Splunk SPL Queries – SOC Analyst Lab

This document contains sample Splunk Search Processing Language (SPL) queries for Windows endpoint monitoring and basic SOC investigations.

Index used: "main"

1. View All Events

index=main

Purpose: Displays events collected in the main index.

2. Count Events by Host

index=main
| stats count by host

Purpose: Identifies the number of events received from each host.

3. Count Events by Source Type

index=main
| stats count by sourcetype

Purpose: Understands which types of logs are being collected.

4. View Recent Events

index=main
| sort - _time

Purpose: Displays the most recent events first.

5. Search Windows Security Events

index=main source="WinEventLog:Security"

Purpose: Searches collected Windows Security logs.

6. Search Windows System Events

index=main source="WinEventLog:System"

Purpose: Searches collected Windows System logs.

7. Search Windows Application Events

index=main source="WinEventLog:Application"

Purpose: Searches collected Windows Application logs.

8. Search Sysmon Events

index=main source="WinEventLog:Microsoft-Windows-Sysmon/Operational"

Purpose: Searches collected Sysmon Operational events.

9. Analyze Process Creation Events

index=main EventCode=1

Purpose: Searches for Sysmon Process Creation events, when available.

10. Count Events by Event ID

index=main
| stats count by EventCode
| sort - count

Purpose: Identifies frequently occurring event IDs.

---

SOC Investigation Note

These queries are examples for learning and investigation.

Event availability depends on the configured inputs, event collection permissions, and time range selected in Splunk.

Queries should be validated against the actual event data before drawing security conclusions.
