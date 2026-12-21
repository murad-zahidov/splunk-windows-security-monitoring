# Windows Security Monitoring with Splunk

## 1. Project Overview

This project demonstrates the implementation of a centralized security monitoring environment using **Splunk Enterprise SIEM**.

The main objective was to collect security logs from Windows and Linux hosts, analyze security events, identify potentially suspicious activities, and configure detection alerts.

The project focuses on practical Blue Team and Security Operations Center (SOC) workflows, including log collection, event analysis, threat detection, and alert configuration.

## 2. Project Objectives

- Deploy Splunk Enterprise on a cloud-based Ubuntu server.
- Configure centralized log collection.
- Install and configure Splunk Universal Forwarder on a Windows host.
- Collect and monitor Windows Security Event Logs.
- Ingest Linux system logs into Splunk.
- Analyze failed Windows login attempts.
- Develop a basic brute-force detection rule.
- Identify potentially suspicious PowerShell activity.
- Configure Splunk alerts for security monitoring.

## 3. Architecture and Environment

The monitoring environment consists of the following components:

| Component | Description |
|---|---|
| Splunk Enterprise | Centralized SIEM platform |
| Ubuntu Linux | Cloud-based Splunk server |
| Windows Host | Source of Windows Security logs |
| Splunk Universal Forwarder | Log collection and forwarding agent |
| TCP 9997 | Receiving port for forwarded logs |
| TCP 8000 | Splunk Web interface |

### Log Collection Workflow

1. Splunk Enterprise was deployed on an Ubuntu server.
2. Splunk receiving was configured to accept forwarded data.
3. Splunk Universal Forwarder was installed on the Windows host.
4. The forwarder was configured using `inputs.conf` and `outputs.conf`.
5. Windows Security logs and Linux system logs were ingested into Splunk.
6. Collected events were analyzed using Splunk Search & Reporting.

## 4. Technologies and Tools

- Splunk Enterprise
- Splunk Universal Forwarder
- Ubuntu Linux
- Windows Security Event Logs
- Windows Event Viewer
- PowerShell
- SPL (Search Processing Language)
- Cloud Server Infrastructure

## 5. Log Collection and Monitoring

### Windows Security Logs

Windows Security Event Logs were collected and forwarded to Splunk.

Particular attention was given to:

- **Event ID 4625:** Failed logon attempts.
- **Event ID 4104:** PowerShell script block logging.
- **Event ID 4688:** Process creation events.

These events provide useful information for investigating authentication failures and potentially suspicious PowerShell execution.

### Linux Log Collection

Linux system logs from the Ubuntu server were also ingested into Splunk to provide visibility into the server environment.

## 6. Detection Use Cases

### 6.1. Brute Force Detection

A basic detection rule was developed to identify repeated failed Windows login attempts.

**Detection logic:**
- Monitor Windows Event ID 4625.
- Group failed login events by time, host, user, and source address.
- Identify repeated failures within a five-minute time window.
- Use a threshold of five or more failed attempts as a basic detection condition.

This is a lab detection rule and may require tuning to reduce false positives in a production environment.

### 6.2. Suspicious PowerShell Activity Detection

A detection search was developed to identify potentially suspicious PowerShell activity.

The monitoring logic focuses on suspicious command patterns and script execution indicators, including:

- Encoded command execution.
- DownloadString usage.
- Invoke-Expression and IEX.
- Execution policy bypass indicators.

The detection uses Windows Event ID 4104 and Event ID 4688 where the relevant event data is available.

These indicators are not conclusive proof of malicious activity and require further investigation.

## 7. Alert Configuration

Splunk alerts were configured for the developed detection use cases.

The purpose of these alerts is to notify analysts when events matching the defined detection conditions are identified.

The project includes alert configuration for:

- Repeated failed login attempts.
- Potentially suspicious PowerShell activity.

Alert configuration and successful alert triggering are separate validation steps. Only confirmed test results should be considered evidence of successful triggering.

## 8. Configuration Files

The repository includes the following configuration files:

- `Configuration/inputs.conf` — Defines the Windows Security event log input.
- `Configuration/outputs.conf` — Defines the destination Splunk server and receiving port.

Sensitive infrastructure information has been excluded from the published configuration examples.

## 9. Project Documentation

The complete project report is available here:

[View the full project report (PDF)](Report/Splunk%20Windows%20Security%20Monitoring.pdf)

The report contains implementation steps, configuration details, technical explanations, and screenshots documenting the project.

## 10. Skills Demonstrated

Through this project, I gained practical experience in:

- SIEM deployment and configuration.
- Centralized log collection.
- Windows Security Event Log analysis.
- Linux log monitoring.
- Splunk Universal Forwarder configuration.
- Security event investigation.
- Basic detection engineering.
- Brute-force activity monitoring.
- Suspicious PowerShell activity identification.
- Alert configuration and SOC workflows.

## 11. Project Scope and Limitations

This project was developed as a practical learning lab to demonstrate fundamental SOC monitoring workflows.

The detection rules use basic conditions and thresholds. They are not intended to replace production-grade detection engineering, and further tuning, testing, and validation would be necessary before deployment in a real enterprise environment.

---

**Project:** Windows Security Monitoring with Splunk  
**Focus:** Blue Team / SOC  
**Platform:** Splunk Enterprise
