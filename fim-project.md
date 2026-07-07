# Project Report: File Integrity Monitoring (FIM) System with Jira Integration

This document serves as the official project report for the Python-based **File Integrity Monitoring (FIM) System**. The system continuously monitors a specified directory for any modifications, creations, deletions, or permission/metadata changes, alerting administrators via email and auto-creating Jira tickets. 

Crucially, the system utilizes a **reviewed-state lifecycle**: baseline hashes and metadata are only updated *after* an administrator has reviewed and moved the corresponding Jira ticket out of the **"To Do"** status.

---

## 1. Executive Summary
Organizations require robust controls to detect unauthorized file access, malicious modifications, or accidental configuration drift. This FIM system actively watches targeted directories, records a baseline state, compares subsequent scans against this baseline, and logs events. By integrating directly with Jira Cloud and SMTP-based emails, it provides security officers with real-time alerting.

To prevent alert fatigue and duplicate ticket creation, the FIM system checks the status of existing Jira tickets before firing alerts or updating its local baseline.

---

## 2. System Architecture & Components
The application is structured into modular Python files, each handling a single responsibility:

```mermaid
graph TD
    Monitor[monitor.py] -->|Repeatedly calls| Compare[compare.py]
    Compare -->|Loads/Saves| Baseline[baseline.json]
    Compare -->|Scans| Dir[monitor_folder/]
    Compare -->|Queries Status| Jira[jira_integration.py]
    Compare -->|Triggers Alert| AlertMgr[alert_manager.py]
    AlertMgr -->|Sends Email| Email[email_alert.py]
    AlertMgr -->|Creates Issue| Jira
    AlertMgr -->|Logs Event| Logger[logger.py]
```

### Component Details
* **[monitor.py](file:///home/kali/fim/monitor.py)**: The orchestrator. It runs as a daemon process and triggers a scan at a configured interval (default: 10 seconds).
* **[compare.py](file:///home/kali/fim/compare.py)**: The comparison engine. It scans the current state of files, sanitizes legacy baselines, determines changes, queries Jira for ticket states, and decides whether to alert or update the baseline.
* **[baseline.py](file:///home/kali/fim/baseline.py)**: Used to initialize or force-reset the `baseline.json` file. It gathers permissions, UID, GID, file size, modification times, executable status, hidden flags, and SHA-256 hashes.
* **[jira_integration.py](file:///home/kali/fim/jira_integration.py)**: Connects to Jira Cloud APIs. It handles targeted issue searches by JQL (`project = KAN AND description ~ "item"`), ticket creation, and status inspections.
* **[alert_manager.py](file:///home/kali/fim/alert_manager.py)**: Standardizes alert payloads and routes them to Jira and email modules.
* **[email_alert.py](file:///home/kali/fim/email_alert.py)**: Handles SMTP connection, TLS upgrades, and sending alert emails.
* **[logger.py](file:///home/kali/fim/logger.py)**: Logs events to `logs/fim.log`.
* **[config.json](file:///home/kali/fim/config.json)**: Stores Jira URL, API tokens, Project Key, and SMTP configuration parameters.

---

## 3. Core Reviewed-State Workflow
To prevent automatic baseline approval (which would let a malicious modification bypass future scans after a single alert) and avoid ticket duplicate spam, the FIM utilizes a Jira-state-driven lifecycle:

```mermaid
sequenceDiagram
    participant OS as OS Filesystem
    participant FIM as FIM (compare.py)
    participant BL as baseline.json
    participant Jira as Jira Cloud

    FIM->>OS: Scan files
    FIM->>BL: Load baseline metadata
    Note over FIM: Detects change (e.g. apple.txt modified)
    FIM->>Jira: Search issues for "apple.txt"
    
    alt Ticket does not exist
        FIM->>Jira: Create Ticket (Status: To Do)
        Note over FIM: Do NOT update baseline.json
    else Ticket exists in "To Do"
        Note over FIM: Suppress email & ticket creation.<br/>Do NOT update baseline.
    else Ticket transitioned out of "To Do" (e.g. In Progress, Done)
        FIM->>BL: Update baseline entry with new metadata
        Note over FIM: Baseline matches new state.<br/>No future alerts for this change.
    end
```

### Supported Alert Events
The system performs granular checks and flags the following events:
1. **New File / New Folder**: An item not registered in the baseline.
2. **Permission Changed**: File permissions mismatch.
3. **Owner / Group Changed**: Owner UID or group GID modification.
4. **File Size Changed**: Size in bytes mismatch.
5. **Modified Time Changed**: Last modified timestamp mismatch.
6. **Hidden File Created**: A file or folder prefixed with `.` created.
7. **Executable Permission Added**: Executable bits added.
8. **File Content Modified**: SHA-256 hash mismatch.
9. **File / Folder Renamed**: Matched via inode mapping to detect moves.
10. **Deleted File / Folder**: Registered item no longer present in filesystem.

---

## 4. Configuration
Configuration parameters are maintained in **[config.json](file:///home/kali/fim/config.json)**:

```json
{
    "jira_url": "https://<your-instance>.atlassian.net",
    "email": "user@example.com",
    "api_token": "JIRA_API_TOKEN",
    "project_key": "KAN",
    "smtp_server": "smtp.gmail.com",
    "smtp_port": 587,
    "sender_email": "user@example.com",
    "sender_password": "SMTP_APP_PASSWORD",
    "receiver_email": "security-alerts@example.com"
}
```

---

## 5. Usage & Operations Guide

### A. Initializing the Baseline
Before starting the monitor, create the initial baseline file representing your "golden image":
```bash
python3 baseline.py
```
This scans all files and folders in `monitor_folder/` and writes their hashes and metadata to `baseline.json`.

### B. Starting the Monitor
Run the monitoring daemon process:
```bash
python3 monitor.py
```
This runs in an infinite loop, performing scans every 10 seconds.

### C. Resolving Alerts
When a file modification is detected:
1. The FIM generates a ticket in your Jira project under the status **"To Do"** and sends an email.
2. The FIM will continue to detect this modification on subsequent scans but will remain silent (no emails, no duplicate tickets).
3. Open Jira, examine the modification, and verify if it is authorized.
4. Move the Jira ticket from **"To Do"** to any other status (e.g., **"In Progress"** or **"Done"**).
5. On the next FIM scan, the system detects the status change, updates the baseline file to reflect the new state, and saves it. Future scans will now run silently.
