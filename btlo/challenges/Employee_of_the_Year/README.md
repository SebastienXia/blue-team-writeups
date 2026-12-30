# [Write-up] [Employee of the Year](https://blueteamlabs.online/home/challenge/employee-of-the-year-df16bc36f3)

| Field | Details |
| :--- | :--- |
| **Platform** | Blue Team Labs Online (BTLO) |
| **Type** | Challenge *(Retired)* |
| **Category** | DFIR / CTF-like |
| **Difficulty** | Easy |
| **Date** | 2026-12-30 |
| **Verdict** | Benign |
| **Tools Used** | [Autopsy](https://www.autopsy.com/), [photorec](https://www.cgsecurity.org/wiki/PhotoRec_FR), [CyberChef](https://gchq.github.io/CyberChef/)|

---

## 1. Executive Summary

Provide a brief, high-level overview of the incident (3–5 sentences). Include:
- What triggered the alert or investigation
- The confirmed root cause or attack vector
- The impact (affected host, user, data)
- The final verdict and containment status

---

## 2. Scenario & Scope

- **Objective:** The goal is to investigate on a `.dd` disk and look at deleted files.
- **Provided Artifacts:** List the files analyzed `recoverfiles.dd`, `Vanilla.gif`, `SBTCertications.mp4`, `Flag1.png`, `Flag2.docx` and `Flag3.pdf`.
- **Affected Assets:** None.

---

## 3. Investigation & Analysis

### 3.1 Initial Triage

First, I do a scan on [Autopsy](https://www.autopsy.com/) but the photorec carve module didn't work well on Linux so I switched to [photorec](https://www.cgsecurity.org/wiki/PhotoRec_FR) with the next command.

<img src="assets/autopsy_screenshot.png" alt="screenshot_autopsy_view_on_vols">

```
photorec recoverfiles.dd
```
Then in the terminal the photorec interface will appear, go on Process > Your Partition > file system > Free, then quit and go to the directory where we did the photorec manipulation, we will have a directory with all the recovery files.

<img src="assets/photorec_directory_screenshot.png" alt="photorec directory screenshot">
<img src="assets/photorec_in_directory_screenshot.png" alt="photorec in the directory screenshot">

Let's look at the `.gif` file, not really interesting but that will respond the question 1.

<img src="assets/gif_file_screenshot.png" alt="gif file content">

Lets do this with all the files on the directory :

<img src="assets/flag1_screenshot.png" alt="flag1 content">
<img src="assets/flag2_base64_screenshot.png" alt="flag2 content">

```
(convert to from base64 with CyberChef tool)
```
On the flag 3 it's a little bite more complicated, but to know more about a file we goona use the commane line `exiftool` on the file.

<img src="assets/flag3_where_is_the_flag.png" alt="flag3 not the flag">

```
exiftool name.extension
```

<img src="assets/flag3_autor_url_encoded.png" alt="flag3 encoded url">

```
(convert to from url Decode with CyberChef tool)
```

We need to know the file system to do that we have the command line `fsstat` [here](https://manpages.ubuntu.com/manpages/focal/man1/fsstat.1.html), with the option `-o 2048` so that the command start to do his thing at sectors 2048.

<img src="assets/file_system.png" alt="the file system of the .dd">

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
