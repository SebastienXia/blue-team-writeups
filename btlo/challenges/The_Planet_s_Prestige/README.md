# [Write-up] <a href="https://blueteamlabs.online/home/challenge/the-planets-prestige-e5beb8e545">The Planet's Prestige</a>

> **Scenario:** CoCanDa, a planet known as *'The Heaven of the Universe'*, has been having a bad year. A series of riots have taken place across the planet due to the frequent abduction of citizens, known as CoCanDians, by a mysterious force. CoCanDa’s Planetary President arranged a war-room with the best brains and military leaders to work on a solution. After the meeting concluded, the President was informed his daughter had disappeared. CoCanDa agents spread across multiple planets were working day and night to locate her. Two days later there was no update, no demand for ransom, and no clue regarding the whereabouts of the missing people. On the third day, a CoCanDa representative—an Army Major on Earth—received a suspicious email.

| Field | Details |
| :--- | :--- |
| **Platform** | Blue Team Labs Online (BTLO) |
| **Type** | Challenge *(Retired)* |
| **Category** | Email Forensics / CTF-Like |
| **Difficulty** | Easy |
| **Date** | 2026-12-29 |
| **Verdict** | **True Positive** (Spoofed / Suspicious Email) |
| **Tools Used** | [Visual Studio Code](https://code.visualstudio.com/), [emlreader.com](https://www.emlreader.com/), [CyberChef](https://gchq.github.io/CyberChef/), `file` (Linux / Git for Windows), `exiftool` |

---

## 1. Executive Summary

This investigation was triggered when a CoCanDa representative (an Army Major stationed on Earth) received a suspicious email titled `A Hope to CoCanDa.eml` three days after the abduction of the Planetary President's daughter. Analysis of the raw email headers revealed that the message was spoofed using `emkei[.]cz` (a public free email spoofing service) with a mismatched `Reply-To` address (`negeja3921[@]pashter[.]com`) acting as the probable C&C/response channel. The email body contained Base64-encoded text, and its attachment—disguised as a `.pdf` file—was actually a renamed `.zip` archive containing an `.xlsx` spreadsheet. Extracting and inspecting the spreadsheet uncovered a hidden Base64-encoded string in `Sheet3`, cell `C4`, revealing a clue regarding the missing persons' location. **Final Verdict:** True Positive (spoofed email with disguised payload); no host compromise occurred during the analysis as the artifact was handled safely offline.

---

## 2. Scenario & Scope

- **Objective:** Analyze the raw email `A Hope to CoCanDa.eml` (download <a href="assets/A Hope to CoCanDa.eml">here</a>) to inspect its headers, body, and attachments, identify spoofing/C&C indicators, and extract hidden clues.
- **Provided Artifacts:** `A Hope to CoCanDa.eml`
- **Affected Assets:** CoCanDa representative's mailbox (Army Major on Earth)

---

## 3. Investigation & Analysis

### 3.1 Initial Triage (Header Analysis)

Put the .eml in the visual .eml reader (emlreader site) :

<img src="assets/emlreader.png" alt="emlreader visual">


Inspecting the raw `.eml` file headers (`From`, `Received`, `To`, and `Reply-To`) inside Visual Studio Code (using `CTRL+F` for quick string matching) reveals clear indicators of email spoofing:

- **To Header:** `billjobs@microapple.com` (destination address).
- **From Header:** `billjobs@microapple.com` (claimed sender address, identical to the recipient).
- **Originating Mail Service:** The `Received` / `From` headers trace the email back to `emkei[.]cz`, a publicly known free email spoofing service.
- **Reply-To Mismatch:** The `Reply-To` header redirects replies to `negeja3921[@]pashter[.]com`, which does not match the claimed sender domain. This disposable email domain likely serves as the attacker's **C&C / drop-box channel** to receive responses from autonomous bots or targets.

> **Finding:** The message was spoofed using an external anonymity/spoofing service (`emkei[.]cz`) to bypass basic visual checks by the recipient, while routing all replies to an attacker-controlled disposable domain (`pashter[.]com`).

<img src="assets/header.png" alt="Header information in VS Code">

### 3.2 Email Body Decoding

Opening the `.eml` body shows that the text content is encoded in **Base64**. Using **CyberChef** (`From Base64` recipe), we decode the payload to read the plaintext message from the attacker.

<img src="assets/cyberchef.png" alt="Decoded email body on CyberChef">

### 3.3 Attachment Inspection (Magic Bytes)

The email includes an attachment appearing to be a `.pdf` file. Before opening anything (to avoid potential exploitation), download the file into your `Downloads` folder and verify its true file type using the `file` utility to inspect its *magic bytes*:

```bash
# On Linux / WSL / Git Bash
file name_file.pdf

# On Windows (via Git for Windows)
& "C:\Program Files\Git\usr\bin\file.exe" name_file.pdf
```

<img src="assets/filecommand.png" alt="File command output showing Zip archive">

> **Finding:** Despite the `.pdf` extension, the `file` command reveals that it is actually a **ZIP archive**. This is a classic extension-spoofing/masquerading technique.

### 3.4 Archive Extraction, Metadata & Hidden Clue

Rename the file extension from `.pdf` to `.zip` and extract its contents safely. Run `exiftool` on the extracted files to collect metadata and look for clues about the author or creation environment:

```bash
exiftool extracted_file
```

<img src="assets/exiftool.png" alt="Exiftool metadata output">

Inspecting the extracted Excel workbook (`.xlsx`), we navigate to **`Sheet3`, cell `C4`**, which contains a **Base64-encoded string**. Decoding this value in **CyberChef** reveals a clue pointing to the target location.

<img src="assets/location_xlsx.png" alt="C4 cell decoded on CyberChef">

---

## 4. Timeline of Events

| Timestamp (UTC) | Source / Artifact | Event Description |
| :--- | :--- | :--- |
| `<YYYY-MM-DD HH:MM:SS>` | `A Hope to CoCanDa.eml` | Spoofed email sent via `emkei[.]cz` claiming to be from `billjobs@microapple.com` |
| `2026-12-29` | Analyst Workstation (VS Code / CyberChef) | Static triage of headers, Base64 body decoding, and `file` magic-bytes verification |
| `2026-12-29` | Analyst Workstation (`exiftool` / Spreadsheet) | Archive extraction (`.pdf` -> `.zip`), metadata analysis, and Base64 clue extraction from `Sheet3!C4` |

---

## 5. Indicators of Compromise (IoCs)

> All domains and email addresses have been defanged before publishing.

| Type | Indicator | Context |
| :--- | :--- | :--- |
| **Domain / Service** | `emkei[.]cz` | Public email spoofing service used to originate the email |
| **Domain (Probable C&C)** | `pashter[.]com` | Disposable domain used in `Reply-To` header (probable C&C / reply channel) |
| **Email Address** | `negeja3921[@]pashter[.]com` | Attacker's `Reply-To` address |
| **Email Address (Spoofed)** | `billjobs[@]microapple[.]com` | Impersonated `From` / `To` address |
| **Artifact / Filename** | `A Hope to CoCanDa.eml` | Analyzed phishing/spoofed email file |
| **File Hash (SHA-256)** | `<sha256_hash>` | *(Optional: run `Get-FileHash` or `sha256sum` on the attachment)* |

---

## 6. MITRE ATT&CK Mapping

| Tactic | Technique ID | Technique Name | Evidence Observed |
| :--- | :--- | :--- | :--- |
| Initial Access | `T1566.001` | Spearphishing Attachment | Malicious/hidden archive delivered as an email attachment |
| Defense Evasion | `T1036.008` | Masquerade File Type | `.zip` archive disguised with a `.pdf` file extension |
| Defense Evasion | `T1027` | Obfuscated Files or Information | Email body and hidden spreadsheet cell (`Sheet3!C4`) encoded in Base64 |
| Command and Control | `T1071.003` | Application Layer Protocol: Mail Protocols | Use of `Reply-To` (`negeja3921[@]pashter[.]com`) as a probable C&C/communication channel |

---

## 7. Remediation & Recommendations

### Immediate Containment
- **Quarantine the email:** Remove `A Hope to CoCanDa.eml` and its attachments from the recipient's mailbox and mail server.
- **Block IoCs:** Add `emkei[.]cz`, `pashter[.]com`, and `negeja3921[@]pashter[.]com` to the email gateway / secure email gateway (SEG) blocklist.
- **Verify no execution:** Confirm with the recipient (Army Major) that the renamed attachment was not extracted or opened on a production host.

### Long-Term Hardening & Detection
- **Email Authentication (SPF/DKIM/DMARC):** Enforce strict DMARC policies (`p=reject`) to prevent external spoofing services like `emkei[.]cz` from impersonating internal or trusted domains (`From` == `To`).
- **Detection Rule (SIEM / Email Gateway):** Create an alert rule flagging inbound emails where:
  1. `From` domain equals `To` domain but fails SPF/DKIM alignment.
  2. `Reply-To` domain differs from the `From` domain and matches known disposable email providers.
  3. Attachment file extension mismatches its actual magic bytes (e.g., `.pdf` extension with `PK` / ZIP header `50 4B 03 04`).
- **User Awareness:** Train recipients not to trust displayed sender names/addresses alone and to report suspicious attachments without opening them.

---

## 8. Lessons Learned

- **Never trust file extensions:** Always verify an attachment's true type using `file` (on Linux, WSL, or Git for Windows) or `Format-Hex` in PowerShell before interacting with it.
- **Email can act as a C&C channel:** When looking for a probable C&C domain in an email forensics challenge, always inspect the `Reply-To` header—attackers frequently use disposable email domains there when the `From` address is spoofed.
- **Hidden layers matter:** Checking raw headers, Base64-encoded bodies, and non-default spreadsheet tabs (`Sheet3!C4`) was essential to uncovering all clues in the artifact.
