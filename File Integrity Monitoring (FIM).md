# File-Integrity-Monitoring
**File Integrity Monitoring (FIM)** is a security process that continuously monitors files, folders, and system configurations for unauthorized changes. It helps detect when important files are modified, deleted, created, or accessed unexpectedly.

## Why is FIM Important?

Attackers often modify system files, configuration files, or application files after gaining access to a system. FIM helps organizations detect these changes quickly and respond before significant damage occurs.

### Benefits of FIM

- Detects unauthorized file modifications.
- Identifies malware infections and ransomware activity.
- Helps detect insider threats.
- Supports compliance requirements (PCI DSS, HIPAA, ISO 27001, etc.).
- Provides an audit trail of file changes.
- Improves incident response and forensic investigations.

# How FIM Works

1. **Baseline Creation**
    - FIM records the original state of critical files.
    - Information collected may include:
        - File name
        - Size
        - Permissions
        - Creation/modification time
        - Cryptographic hash (MD5, SHA-256)
2. **Continuous Monitoring**
    - The system regularly scans files or monitors them in real time.
3. **Change Detection**
    - Current file information is compared with the baseline.
4. **Alert Generation**
    - If changes are detected, alerts are generated for investigation.

# What FIM Monitors

Critical files commonly monitored include:

- Operating system files
- Application files
- Log files
- Configuration files
- Database files
- User account files
- Security policy files

# FIM in Cybersecurity

### Detecting Malware

Malware may replace legitimate files with malicious versions. FIM detects the modification immediately.

### Detecting Privilege Escalation

An attacker modifying `/etc/passwd` or administrator settings can be identified through FIM alerts.

### Detecting Ransomware

Ransomware rapidly encrypts files. FIM can detect large-scale file modifications and trigger alerts.

### Detecting Insider Threats

Employees modifying sensitive files without authorization can be identified.

# Hash Function

A **hash function** is a mathematical algorithm that converts any file or data into a fixed-length string of characters called a **hash value**, **checksum**, or **digest**.

Even a tiny change in the file (such as changing one letter) produces a completely different hash value.

# What is File Integrity?

**File integrity** means ensuring that a file has **not been modified, corrupted, or tampered with** since it was created.

Hash functions are used to verify this integrity.

## MD5 (Message Digest Algorithm 5)

MD5 is a cryptographic hash function that generates a **128-bit hash value**, represented as a **32-character hexadecimal string**. It is commonly used to verify whether a file has been accidentally altered or corrupted by comparing its hash value before and after transfer or storage. MD5 is very fast to compute, but it is **not considered secure** for modern cybersecurity applications because attackers can create two different files with the same hash value (a collision). Therefore, MD5 should not be used for digital signatures, password storage, or security-critical file integrity checks.

**Key Points:**

- Produces a **128-bit (32 hexadecimal characters)** hash.
- Fast and easy to compute.
- Used for basic file checksum verification.
- Vulnerable to collision attacks.
- Not recommended for security-sensitive applications.

---

## SHA-256 (Secure Hash Algorithm 256)

SHA-256 is a member of the **SHA-2 family** of cryptographic hash functions. It generates a **256-bit hash value**, represented as a **64-character hexadecimal string**. It provides much stronger security than MD5 and is widely used to verify file integrity, secure digital signatures, blockchain technology, SSL/TLS certificates, and software downloads. Due to its strong collision resistance, SHA-256 is the preferred choice for modern File Integrity Monitoring (FIM) systems.

**Key Points:**

- Produces a **256-bit (64 hexadecimal characters)** hash.
- More secure than MD5.
- Highly resistant to collision attacks.
- Widely used in cybersecurity and digital forensics.
- Recommended for modern file integrity verification and security applications.

### MD5 vs SHA-256

| Feature | MD5 | SHA-256 |
| --- | --- | --- |
| Hash Length | 128 bits | 256 bits |
| Hex Characters | 32 | 64 |
| Speed | Faster | Slightly slower |
| Security | Weak | Strong |
| Collision Resistance | Poor | Excellent |
| Recommended for File Integrity Monitoring | No | Yes |

## Common File Integrity Monitoring (FIM) Tools

File Integrity Monitoring (FIM) tools help organizations detect unauthorized changes to files, directories, and system configurations. They compare the current state of files with a trusted baseline and alert administrators when unexpected modifications occur. These tools are widely used to improve system security, meet compliance requirements, and detect cyberattacks.

### 1. Tripwire

**Overview:**

Tripwire is one of the most popular commercial File Integrity Monitoring solutions. It creates a baseline of critical system files and continuously monitors them for any changes.

**Key Features:**

- Monitors critical files and directories
- Detects unauthorized file modifications
- Generates detailed security reports
- Real-time alerts for suspicious changes
- Compliance support (PCI DSS, HIPAA, SOX, NIST)

**Real-World Applications:**

- Banking and financial institutions
- Government organizations
- Healthcare systems
- Enterprise data centers
- Regulatory compliance auditing

**Advantages:**

- Highly accurate monitoring
- Strong reporting and auditing capabilities
- Supports multiple operating systems
- Enterprise-level security

**Limitations:**

- Commercial product with licensing costs
- More complex to configure than lightweight tools

---

### 2. OSSEC

**Overview:**

OSSEC is an open-source Host-based Intrusion Detection System (HIDS) that includes File Integrity Monitoring along with log analysis, rootkit detection, and active response.

**Key Features:**

- File integrity monitoring
- Log analysis
- Rootkit detection
- Real-time alerting
- Active response to attacks
- Centralized monitoring for multiple systems

**Real-World Applications:**

- Linux and Windows servers
- Security Operations Centers (SOC)
- Small and medium-sized businesses
- Educational institutions
- Cloud infrastructure monitoring

**Advantages:**

- Free and open source
- Supports Windows, Linux, and macOS
- Combines multiple security features in one tool
- Large community support

**Limitations:**

- Initial configuration may be challenging
- Interface is less user-friendly than commercial products

---

### 3. Wazuh

**Overview:**

Wazuh is a modern security platform built from the OSSEC project. It provides File Integrity Monitoring along with Security Information and Event Management (SIEM) capabilities.

**Key Features:**

- Real-time file monitoring
- Vulnerability detection
- Malware detection
- Log analysis
- Cloud security monitoring
- Web-based dashboard

**Real-World Applications:**

- Cloud environments (AWS, Azure, Google Cloud)
- Enterprise security monitoring
- Compliance management
- SOC environments
- Container and Kubernetes security

**Advantages:**

- Free and open source
- Modern graphical dashboard
- Easy integration with Elasticsearch and Kibana/OpenSearch
- Active development and community support

**Limitations:**

- Requires more system resources
- Initial deployment can be complex

---

### 4. AIDE

**Overview:**

AIDE is an open-source File Integrity Monitoring tool mainly used on Linux systems. It detects unauthorized changes by comparing files against a stored database.

**Key Features:**

- File hashing (SHA-256, SHA-512, etc.)
- Detects file additions, deletions, and modifications
- Lightweight and fast
- Scheduled integrity checks

**Real-World Applications:**

- Linux servers
- Web servers
- Academic institutions
- Small businesses
- Security auditing

**Advantages:**

- Free and lightweight
- Easy to install
- Strong cryptographic hash support

**Limitations:**

- No real-time monitoring
- Limited graphical interface

---

### 5. Samhain

**Overview:**

Samhain is an open-source host-based intrusion detection system with File Integrity Monitoring capabilities for Linux and Unix systems.

**Key Features:**

- File integrity monitoring
- Rootkit detection
- Centralized management
- Stealth operation
- Encrypted logging

**Real-World Applications:**

- Linux servers
- Unix-based enterprise systems
- Government environments
- Security monitoring

**Advantages:**

- Lightweight
- Secure logging
- Good for Unix/Linux environments

**Limitations:**

- Smaller community
- Limited Windows support

---

## Comparison of Common FIM Tools

| Tool | License | Real-Time Monitoring | Supported OS | Best For |
| --- | --- | --- | --- | --- |
| Tripwire | Commercial | Yes | Windows, Linux, Unix | Large enterprises and compliance |
| OSSEC | Open Source | Yes | Windows, Linux, macOS | General security monitoring |
| Wazuh | Open Source | Yes | Windows, Linux, macOS | SOCs and cloud security |
| AIDE | Open Source | No (scheduled scans) | Linux, Unix | Lightweight Linux monitoring |
| Samhain | Open Source | Yes | Linux, Unix | Unix/Linux environments |

## Real-World Importance of FIM Tools

Organizations use File Integrity Monitoring tools to:

- Detect malware or ransomware modifying critical files.
- Identify unauthorized changes made by attackers or insiders.
- Protect operating system and application files.
- Meet regulatory compliance requirements (PCI DSS, HIPAA, ISO 27001, NIST).
- Monitor servers, databases, and cloud infrastructure.
- Improve incident detection and forensic investigations.

### **File Integrity Monitoring (FIM) in SOC Operations**

**File Integrity Monitoring (FIM)** is a cybersecurity process that monitors files, directories, and system configurations for unauthorized or unexpected changes. It works by creating a baseline of important files using cryptographic hash functions such as **MD5** or **SHA-256**. The system periodically recalculates the hashes and compares them with the baseline. If any file is modified, deleted, or replaced, FIM generates an alert for investigation.

In a **Security Operations Center (SOC)**, FIM plays an important role in detecting security incidents at an early stage. Attackers often modify system files, configuration files, or application files to install malware, maintain persistence, or hide their activities. FIM helps SOC analysts quickly identify these unauthorized changes, allowing them to investigate and respond before the attack causes significant damage.

### **Need for FIM in SOC Operations**

- Detects unauthorized file modifications and suspicious activities.
- Identifies malware infections, ransomware, and insider threats.
- Provides real-time alerts for critical system changes.
- Supports compliance with security standards such as **PCI DSS**, **HIPAA**, and **ISO 27001**.
- Helps maintain the integrity and availability of critical systems.
- Assists in forensic investigations by showing when and where files were changed.
