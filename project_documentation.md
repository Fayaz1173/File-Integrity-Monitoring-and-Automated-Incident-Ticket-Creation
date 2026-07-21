# File Integrity Monitoring (FIM) System - Project Documentation

> **Project Version:** 2.0 (Enhanced Integrity & Incident Automation)  
> **Target Platform:** Windows / Linux / macOS  
> **Core Stack:** Python 3.11, Watchdog, SHA-256 Cryptography, Gmail SMTP API, Jira REST API v2  

---

## 📋 Executive Summary

The **File Integrity Monitor (FIM)** is a real-time cybersecurity monitoring system designed to detect, classify, log, and respond to unauthorized or unexpected filesystem operations within a designated target directory (`monitor_folder/`). 

The system tracks six primary file event types:
1. **File Creation**
2. **File Content Modification**
3. **File Deletion**
4. **File Renaming / Relocation**
5. **Permission Mode Changes (Octal Mode)**
6. **Ownership Changes (User & Group SID)**

Whenever an event is detected, FIM immediately calculates full cryptographic and attribute state metadata, compares it against a stored reference baseline ([baseline.json](file:///Z:/brocamp/fim-project-main/baseline.json)), filters out false positive OS touch events, logs the incident locally to [fim.log](file:///Z:/brocamp/fim-project-main/fim.log), dispatches formatted **Gmail SMTP email alerts**, and automatically files incident tickets in **Atlassian Jira**.

---

## 🏗️ System Architecture & Data Flow

The architecture operates on an event-driven model using `watchdog.observers.Observer`. Below is the high-level system architecture and component interaction diagram.

![System Architecture Diagram](C:\Users\ASUS\.gemini\antigravity-cli\brain\dc3b590c-ca11-4cbd-8b1c-7f89c2f9fa23\fim_architecture_diagram_1784632412000.jpg)

### Architectural Modules:
* **[baseline.py](file:///Z:/brocamp/fim-project-main/baseline.py)**: Scans directories recursively, computes 4KB chunk-buffered SHA-256 hashes, extracts octal permission modes (`0o666`, `0o444`), retrieves cross-platform file owners (via Win32 Security API `ctypes` on Windows & `pwd`/`grp` on POSIX), and persists metadata to JSON.
* **[monitor.py](file:///Z:/brocamp/fim-project-main/monitor.py)**: Real-time event listener implementing `FileSystemEventHandler`. Features debouncing filters, editor temporary file exclusions, attribute diffing logic, and alert dispatches.
* **[config.py](file:///Z:/brocamp/fim-project-main/config.py)**: Central configuration manager loading environment variables from `.env` via `python-dotenv`.
* **[email_alert.py](file:///Z:/brocamp/fim-project-main/email_alert.py)**: Gmail SMTP gateway utilizing TLS encryption (`smtplib` port 587) to send formatted security incident alerts.
* **[jira_integration.py](file:///Z:/brocamp/fim-project-main/jira_integration.py)**: HTTP basic authentication client interacting with Jira REST API v2 (`/rest/api/2/issue`) for automatic ticket creation.

---

## 🛡️ Integrity Loss Taxonomy

To support enterprise security operations centers (SOC) and compliance auditing, security events are mapped directly to specific **Integrity Loss Categories**:

| Security Event | Integrity Loss Classification | Technical Detection Mechanism |
| :--- | :--- | :--- |
| **File Created** | `System Baseline Integrity (Unauthorized File Addition)` | `on_created` watchdog event + initial SHA-256 & stat computation. |
| **File Modified** | `Data Content Integrity (SHA-256 Hash Mismatch)` | `on_modified` event + SHA-256 digest comparison against baseline. |
| **File Deleted** | `Availability & Storage Integrity (File Removed/Missing)` | `on_deleted` event + baseline entry removal. |
| **File Renamed** | `Identity & Traceability Integrity (File Name/Path Altered)` | `on_moved` event + old path to new path baseline migration. |
| **File Permission Changed** | `Access Control & Authorization Integrity (File Mode Altered)` | `on_modified` event + octal permission mode diffing (`st_mode & 0o777`). |
| **File Ownership Changed** | `Access Control & Ownership Integrity (File Owner Altered)` | `on_modified` event + user/group account SID diffing. |

---

## 📸 System Screenshots & Visual Gallery

### 1. Terminal Console Real-Time Monitoring
The terminal window displays live logging outputs when the FIM daemon is active, highlighting security alerts in red/yellow with exact timestamp and metadata parameters.

![Terminal Console Screenshot](C:\Users\ASUS\.gemini\antigravity-cli\brain\dc3b590c-ca11-4cbd-8b1c-7f89c2f9fa23\terminal_monitor_screenshot_1784632429308.jpg)

---

### 2. Gmail Security Email Incident Alert
When a security event occurs, the system immediately emails the SOC administrator. In accordance with strict alert requirements, the message body specifies the **exact event timestamp only** and **what type of integrity has been lost**.

![Gmail Alert Screenshot](C:\Users\ASUS\.gemini\antigravity-cli\brain\dc3b590c-ca11-4cbd-8b1c-7f89c2f9fa23\email_alert_screenshot_1784632446017.jpg)

---

### 3. Atlassian Jira Automated Ticket Creation
The system integrates with Jira REST API to automatically file security incident tickets under project key `FIM` with complete diagnostic payloads.

![Jira Ticket Screenshot](C:\Users\ASUS\.gemini\antigravity-cli\brain\dc3b590c-ca11-4cbd-8b1c-7f89c2f9fa23\jira_ticket_screenshot_1784632464246.jpg)

---

## ⚙️ False Positive Minimization Strategy

To prevent alert fatigue in high-volume environments, FIM enforces a multi-tier false positive suppression filter:

1. **Temporary File & Editor Pattern Exclusion**:
   Ignores temporary text editor backups, swap files, hidden OS files, and internal FIM storage:
   * Prefixes ignored: `.`, `~$`, `4913`, `tmp_`
   * Suffixes ignored: `.tmp`, `.swp`, `.bak`, `~`, `.log`
   * Specific file paths ignored: `baseline.json`, `fim.log`
2. **Debouncing Window**:
   Applies a 1.0-second timestamp debounce per file path to suppress duplicate events generated by multi-stage OS disk write operations.
3. **Attribute Verification Engine**:
   If a file `on_modified` event is received but SHA-256 hash, octal mode, and owner string are **identical** to the baseline state (e.g., OS timestamp touch operations), the event is silently dropped as a false positive.

---

## 🧪 Verification & Test Suite Execution

The automated verification suite ([test_fim_features.py](file:///Z:/brocamp/fim-project-main/test_fim_features.py)) executes synthetic file operations inside `monitor_folder/` to validate all detection channels.

```bash
# Run automated verification suite
.\.venv\Scripts\python.exe test_fim_features.py
```

### Test Suite Output Log:
```text
==================================================
STARTING FIM FEATURE VALIDATION TEST SUITE
==================================================

--- TEST 1: File Creation ---
SUCCESS: File Creation detected and recorded. (Jira Ticket: FIM-9)

--- TEST 2: File Modification ---
SUCCESS: File Content Modification detected. (Jira Ticket: FIM-10)

--- TEST 3: Permission Change ---
SUCCESS: Permission Change detected. (Jira Ticket: FIM-12)

--- TEST 4: False Positive Filter ---
SUCCESS: Touch-only event correctly ignored (Zero false positive).

--- TEST 5: File Rename ---
SUCCESS: File Rename detected and baseline updated. (Jira Ticket: FIM-15)

--- TEST 6: File Deletion ---
SUCCESS: File Deletion detected and baseline cleaned. (Jira Ticket: FIM-16)

==================================================
ALL FIM TESTS COMPLETED SUCCESSFULLY!
==================================================
```

---

## 🚀 Deployment & Operational Guide

### 1. Generating Baseline
Before starting real-time monitoring, generate or update the reference state:
```bash
.\.venv\Scripts\python.exe baseline.py
```

### 2. Launching Real-Time Monitor
To launch the background monitoring process:
```bash
.\.venv\Scripts\python.exe monitor.py
```

---

## 🛡️ License & Author
Created for Python File Integrity Monitoring & Security Incident Response Demonstration.
