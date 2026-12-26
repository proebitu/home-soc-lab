# Home SOC Lab

A home security operations lab built on a single Windows endpoint. Windows event logs and Sysmon telemetry are collected into Splunk, where scheduled searches run as detections and fire alerts for triage.

## How it flows

Windows endpoint (the workstation)
- Windows Security, System, and Application event logs
- Sysmon (Microsoft Sysinternals) with the sysmon-modular configuration, Balanced profile

Splunk Enterprise
- Local event log inputs for the Windows channels
- Sysmon Operational channel added as a Splunk input
- 5,105 Sysmon events indexed at setup; 255 successful sign-ins (EventCode 4624) verified in the first proof search

## Detections

### 1. Possible brute force - repeated failed logons (4625)
- Search: index=* EventCode=4625 | stats count by Account_Name | where count>5
- Schedule: every 5 minutes, looking back 10 minutes
- Severity: Medium
- First firing: December 24, 2026, 10:25 PM CST, on controlled test activity
- ## Screenshots
- Both detections firing, December 24, 2026:


Triage note: On December 24, 2026, this alert fired at 10:25 PM after six failed logon attempts (EventCode 4625) against one account inside ten minutes, produced in testing with the runas command. Reviewing the events in Splunk, every failure came from the local workstation, in a tight window, with no successful logon for the target account in between. In production, the checks are whether the account owner recognises the attempts, whether any attempt eventually succeeded, and whether the same source is failing against other accounts. Verdict on this firing: expected test activity; the detection worked as designed.

### 2. New local account created (4720)
- Search: index=* EventCode=4720
- Schedule: every 5 minutes, looking back 5 minutes
- Severity: High
- First firing: December 24, 2026, 11:00 PM CST, on controlled test activity

Triage note: On December 24, 2026, this alert fired at 11:00 PM when a new local account, labtest2, was created on the workstation (EventCode 4720) during testing. I matched the account name and creation time in Splunk to the administrator session that created it, removed the account, and confirmed the deletion event (4726) in the log. In production, an unexplained 4720 is treated as possible persistence: who created the account, whether a ticket or onboarding covers it, and what the account did while it existed. Verdict on this firing: expected test activity; the detection worked as designed.

## Tools

- Splunk Enterprise (free license path)
- Sysmon v15.31 with sysmon-modular configuration
- Windows Event Logs (Security, System, Application)

## Author

Promise Ebitu — IT Support & Security. Built as hands-on preparation for SOC analyst work.
