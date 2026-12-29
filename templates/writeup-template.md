# [Scenario / Challenge Name + IMAGE]

| Field | Details |
| :--- | :--- |
| **Platform** | Blue Team Labs Online (BTLO) |
| **Type** | Investigation / Challenge *(Retired)* |
| **Category** | DFIR / Phishing / Log Analysis / Network Forensics |
| **Difficulty** | Easy / Medium / Hard |
| **Date** | YYYY-MM-DD |
| **Verdict** | True Positive / False Positive / Benign |
| **Tools Used** | Wireshark, CyberChef, Splunk, Eric Zimmerman Tools, etc. |

---

## 1. Executive Summary

Provide a brief, high-level overview of the incident (3–5 sentences). Include:
- What triggered the alert or investigation
- The confirmed root cause or attack vector
- The impact (affected host, user, data)
- The final verdict and containment status

---

## 2. Scenario & Scope

- **Objective:** Summarize the goal of the investigation.
- **Provided Artifacts:** List the files analyzed (e.g., `capture.pcap`, `Security.evtx`, `suspicious.eml`, memory dump).
- **Affected Assets:** Hostname, IP address, user account, or email address (if known).

---

## 3. Investigation & Analysis

Document your step-by-step investigative workflow, including commands, filters, and screenshots.

### 3.1 Initial Triage
Describe what you checked first and why.

```text
# Example filter, query, or command used
```

> **Finding:** Summarize what this step revealed.

![Screenshot description](./assets/01-initial-triage.png)

### 3.2 Deep-Dive Analysis
Detail the main evidence (suspicious processes, network connections, decoded payloads, email headers, persistence mechanisms, etc.).

```text
# Example decoded payload, log snippet, or query
```

> **Finding:** Explain the relevance of this artifact to the attack chain.

![Screenshot description](./assets/02-deep-dive.png)

---

## 4. Timeline of Events

| Timestamp (UTC) | Source / Artifact | Event Description |
| :--- | :--- | :--- |
| `YYYY-MM-DD HH:MM:SS` | Email / Logs / PCAP | Initial delivery or trigger |
| `YYYY-MM-DD HH:MM:SS` | Sysmon / Event Logs | Execution or suspicious activity |
| `YYYY-MM-DD HH:MM:SS` | Firewall / DNS | External connection or exfiltration |

---

## 5. Indicators of Compromise (IoCs)

> Defang URLs, domains, and IP addresses (e.g., `hxxp://`, `[.]`) before publishing.

| Type | Indicator | Context |
| :--- | :--- | :--- |
| **IP Address** | `192[.]0[.]2[.]10` | C2 / Source IP |
| **Domain / URL** | `hxxps://malicious[.]example[.]com/payload` | Phishing / Download URL |
| **File Hash (SHA-256)** | `<sha256_hash>` | Malicious binary / attachment |
| **File Path** | `C:\Users\Public\update.exe` | Dropped payload |
| **Email / Sender** | `attacker[@]example[.]com` | Phishing sender |

---

## 6. MITRE ATT&CK Mapping

| Tactic | Technique ID | Technique Name | Evidence Observed |
| :--- | :--- | :--- | :--- |
| Initial Access | `T1566.001` | Spearphishing Attachment | Malicious attachment delivered via email |
| Execution | `T1059.001` | PowerShell | Encoded PowerShell command executed |

---

## 7. Remediation & Recommendations

### Immediate Containment
- Action 1 (e.g., isolate the affected host from the network)
- Action 2 (e.g., block identified IoCs on firewall/proxy/email gateway)
- Action 3 (e.g., reset compromised user credentials and revoke active sessions)

### Long-Term Hardening & Detection
- **Detection Rule:** Briefly describe a Sigma/SIEM rule or alert logic to catch this behavior in the future.
- **Preventive Control:** Configuration change, MFA enforcement, email filtering, or user awareness.

---

## 8. Lessons Learned

A short takeaway (2–3 bullet points) on what worked well, what was tricky, or which tool/technique you learned during this lab.
