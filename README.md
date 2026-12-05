# Windows Authentication & Endpoint Activity Investigation

A Security Operations Center (SOC) investigation demonstrating Windows authentication analysis, account lifecycle reconstruction, endpoint activity monitoring, timeline correlation, and MITRE ATT&CK mapping using Splunk Enterprise and Sysmon.

---

## Overview

This project documents the investigation of a newly created Windows administrator account within a controlled Windows 11 laboratory environment. Windows Security Events and Sysmon telemetry were analyzed using Splunk Enterprise to reconstruct administrative activity, validate legitimate behavior, and demonstrate practical SOC investigation techniques.

The investigation correlates authentication events, account management activity, process creation, and file creation into a unified investigation timeline while mapping observed behavior to the MITRE ATT&CK framework.

---

## Objectives

- Analyze Windows authentication activity using Windows Security Event Logs.
- Verify user account creation and administrative privilege assignment.
- Investigate endpoint process and file creation activity using Sysmon.
- Correlate multiple log sources to reconstruct a complete investigation timeline.
- Map observed activity to the MITRE ATT&CK framework.

---

## Lab Environment

| Component | Technology |
|-----------|------------|
| Operating System | Windows 11 |
| SIEM | Splunk Enterprise |
| Endpoint Telemetry | Sysmon |
| Log Sources | Windows Security Logs, Sysmon |
| Query Language | SPL (Search Processing Language) |

---

## Investigation Workflow

```text
Authentication Analysis
        ↓
Account Lifecycle Investigation
        ↓
Endpoint Activity Analysis
        ↓
File Creation Activity Analysis
        ↓
Timeline Correlation
        ↓
MITRE ATT&CK Mapping
```

---

## Investigation Summary

The investigation reconstructed the complete lifecycle of a newly created Windows administrator account by correlating Windows Security Events and Sysmon telemetry.

The investigation verified:

- Successful and failed authentication attempts
- User account creation
- Administrator group membership assignment
- Process execution (`whoami`, `hostname`, and `ipconfig`)
- PowerShell script file creation (`lab.ps1`)
- Investigation timeline reconstruction
- MITRE ATT&CK technique mapping

---

## Key Findings

- Created local administrator account (`soclab`)
- Added the account to the local Administrators group
- Verified successful interactive logon
- Observed host enumeration commands (`whoami`, `hostname`, `ipconfig`)
- Confirmed PowerShell script creation (`lab.ps1`)

---

## Windows Events Investigated

| Event ID | Description |
|-----------|-------------|
| 4624 | Successful Logon |
| 4625 | Failed Logon |
| 4720 | User Account Created |
| 4732 | Added to Local Administrators Group |
| Sysmon Event ID 1 | Process Creation |
| Sysmon Event ID 11 | File Creation |

---

## MITRE ATT&CK Mapping

| Technique | Technique ID |
|-----------|--------------|
| Valid Accounts | T1078 |
| Account Manipulation | T1098 |
| System Owner/User Discovery | T1033 |
| System Information Discovery | T1082 |
| System Network Configuration Discovery | T1016 |

---

## Skills Demonstrated

- Splunk Enterprise
- Search Processing Language (SPL)
- Windows Event Log Analysis
- Sysmon Analysis
- Authentication Investigation
- Account Management Investigation
- Process Creation Analysis
- File Creation Monitoring
- Security Event Correlation
- Timeline Reconstruction
- MITRE ATT&CK Mapping
- Security Operations Center (SOC) Investigation

---

## Report

The complete investigation report is available as [a PDF in the repository root](Splunk_Windows_Authentication_Investigation.pdf).

---

## Disclaimer

This project was completed in a controlled Windows 11 laboratory environment using synthetic or lab-generated activity for educational and portfolio purposes.

---

## Reproducing the Lab

See the [lab guide](docs/REPRODUCING.md) for ingestion assumptions and instructions. The `samples/` records are synthetic examples, not raw telemetry from the report.

---

## Report Screenshots

Selected Splunk result views from the report:

| Authentication events | Account management |
| --- | --- |
| ![Successful Windows logon events](images/authentication-events.png) | ![Account creation and group membership events](images/account-management.png) |

| Endpoint commands | File creation |
| --- | --- |
| ![Sysmon process creation results](images/endpoint-commands.png) | ![PowerShell script file creation event](images/file-creation.png) |

---

## Repository Structure

```text
.
├── README.md
├── Splunk_Windows_Authentication_Investigation.pdf
├── docs/
│   └── REPRODUCING.md
├── samples/
│   ├── windows-security-events.jsonl
│   └── sysmon-events.jsonl
├── images/
│   ├── authentication-events.png
│   ├── account-management.png
│   ├── endpoint-commands.png
│   └── file-creation.png
├── spl/
└── LICENSE
```

---

## Author

**Jung Yu**

Cybersecurity Portfolio Project
