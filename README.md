# Blue Team & SOC Write-ups

Welcome to my **Blue Team / SOC** investigation portfolio.  
This repository contains my detailed write-ups for **retired challenges** and **investigations** from [Blue Team Labs Online (BTLO)](https://blueteamlabs.online/).

> **Publication Policy:** In accordance with BTLO's Terms of Service, this repository only includes **retired** or publicly permitted scenarios. Rather than simply listing answers, each report is structured to reflect a real-world SOC investigation workflow (triage, evidence analysis, timeline, IoCs, MITRE ATT&CK mapping, and remediation).

---

## Skills & Domains Covered

- **Alert Triage & SOC Operations**
- **Phishing Analysis** (email headers, URLs, malicious attachments)
- **DFIR & Forensics** (Windows/Linux artifacts, memory dumps, registry)
- **Network Forensics** (PCAP analysis, Wireshark, DNS/HTTP traffic)
- **Log Analysis & SIEM** (Event Logs, Sysmon, Splunk, ELK)
- **Threat Intelligence & MITRE ATT&CK Mapping**

---

## Repository Structure

```text
blue-team-writeups/
├── README.md                          # Main index and overview
├── LICENSE                            # Repository license
├── templates/
│   └── writeup-template.md            # Reusable SOC report template
└── btlo/
    ├── challenges/                    # Short labs (Phishing, Logs, PCAP...)
    │   └── challenge-name/
    │       ├── README.md              # Full write-up
    │       └── assets/                # Screenshots and diagrams
    └── investigations/                # Scenario-based labs (DFIR, EDR, SIEM...)
        └── investigation-name/
            ├── README.md              # Full write-up
            └── assets/                # Screenshots and diagrams
```

---

## Write-ups Index (BTLO)

### Investigations (Retired)

| Date | Scenario | Category | Difficulty | Tools Used | Report |
| :--- | :--- | :--- | :--- | :--- | :--- |
| — | *Coming soon — first write-up in progress.* | — | — | — | — |

### Challenges (Retired)

| Date | Challenge | Category | Difficulty | Tools Used | Report |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 2026-12-29 | [The Planet's Prestige](btlo/challenges/The_Planet_s_Prestige) | CTF-Like | Easy | [Visual Studio Code](https://code.visualstudio.com/), [emlreader.com](https://www.emlreader.com/), [CyberChef](https://gchq.github.io/CyberChef/), `file` (Linux / Git for Windows), `exiftool` | **True Positive** (Spoofed / Suspicious Email) |
| 2026-12-30 | [Employee of the Year](btlo/challenges/Employee_of_the_Year)| CTF-Like | Easy | [Autopsy](https://www.autopsy.com/), [PhotoRec](https://www.cgsecurity.org/wiki/PhotoRec_FR), [ExifTool](https://exiftool.org/), [The Sleuth Kit (`fsstat`)](https://manpages.ubuntu.com/manpages/focal/man1/fsstat.1.html), [CyberChef](https://gchq.github.io/CyberChef/) | Benign (Training / CTF Exercise) |

---

## Reporting Methodology

Each write-up follows a structured **SOC incident report** format:
1. **Executive Summary** (Context, root cause, and verdict)
2. **Scenario & Scope** (Objective, provided artifacts, affected assets)
3. **Investigation & Analysis** (Step-by-step triage and deep-dive)
4. **Timeline of Events**
5. **Indicators of Compromise (IoCs)** (Defanged)
6. **MITRE ATT&CK Mapping**
7. **Remediation & Recommendations**
8. **Lessons Learned**

---

## License

My original write-ups, templates, scripts, and detection rules in this repository are licensed under the **MIT License** — see the [LICENSE](./LICENSE) file for details.  
All underlying lab scenarios, artifacts, and trademarks remain the property of their respective owners ([Blue Team Labs Online](https://blueteamlabs.online/)).

---

## Contact

- **LinkedIn:** Sébastien Xia(https://www.linkedin.com/in/s%C3%A9bastien-xia/)
- **BTLO Profile:** 0xia(blueteamlabs.online/home/user/0xia)
