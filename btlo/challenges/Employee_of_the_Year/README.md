# [Write-up] [Employee of the Year](https://blueteamlabs.online/home/challenge/employee-of-the-year-df16bc36f3)

| Field | Details |
| :--- | :--- |
| **Platform** | Blue Team Labs Online (BTLO) |
| **Type** | Challenge *(Retired)* |
| **Category** | DFIR / File Carving / CTF-like |
| **Difficulty** | Easy |
| **Date** | 2026-12-30 |
| **Verdict** | Benign (Training / CTF Exercise) |
| **Tools Used** | [Autopsy](https://www.autopsy.com/), [PhotoRec](https://www.cgsecurity.org/wiki/PhotoRec_FR), [ExifTool](https://exiftool.org/), [The Sleuth Kit (`fsstat`)](https://manpages.ubuntu.com/manpages/focal/man1/fsstat.1.html), [CyberChef](https://gchq.github.io/CyberChef/) |

---

## 1. Executive Summary

This digital forensics investigation focused on analyzing a raw disk image (`recoverfiles.dd`) to recover and inspect deleted files. Following initial triage with Autopsy, file carving was performed using PhotoRec, successfully recovering five media and document artifacts alongside an XML recovery report. Examination of the carved files revealed embedded strings and metadata containing three encoded/hidden flags. No malicious activity or indicators of compromise (IoCs) were identified; the verdict is **Benign** within the scope of this retired DFIR training exercise.

---

## 2. Scenario & Scope

- **Objective:** Inspect the provided `.dd` disk image, determine its file system, recover deleted files via file carving, and analyze both file contents and metadata.
- **Provided Artifacts:** `recoverfiles.dd` (disk image).
- **Recovered Artifacts (`recup_dir.1/`):** `f0008848.gif` (`Vanilla.gif`), `f0009040.pdf` (`Flag3.pdf`), `f0009072.docx` (`Flag2.docx`), `f0016384.mp4` (`SBTCertications.mp4`), `f0017848.png` (`Flag1.png`), and `report.xml`.
- **Affected Assets:** None (isolated forensic image).

---

## 3. Investigation & Analysis

### 3.1 Initial Triage & File Carving

An initial scan was conducted in [Autopsy](https://www.autopsy.com/) to inspect the disk layout and partitions. Because the built-in PhotoRec carver module did not perform reliably on Linux in this environment, carving was executed directly via the command-line version of [PhotoRec](https://www.cgsecurity.org/wiki/PhotoRec_FR):

<img src="assets/autopsy_screenshot.png" alt="Autopsy view of disk image volumes">

```bash
photorec recoverfiles.dd
```

Within the interactive PhotoRec interface, the target partition and file system were selected (`Proceed` → target partition → `File system` → `Free` unallocated space). Once completed, PhotoRec output the carved files into the `recup_dir.1/` directory:

<img src="assets/photorec_directory_screenshot.png" alt="PhotoRec output directory">
<img src="assets/photorec_in_directory_screenshot.png" alt="Recovered files inside recup_dir.1">

> **Finding:** Five deleted user files (`gif`, `pdf`, `docx`, `mp4`, `png`) were successfully carved from unallocated space along with `report.xml`.

---

### 3.2 File System Identification

To confirm the underlying file system of `recoverfiles.dd`, `fsstat` from The Sleuth Kit was executed with a sector offset of `2048`:

```bash
fsstat -o 2048 recoverfiles.dd
```

<img src="assets/file_system.png" alt="fsstat output showing Ext4 file system">

> **Finding:** The partition uses an **Ext4** file system (`Source OS: Linux`, last written on `2021-02-13 05:22:07 CET`).

---

### 3.3 Artifact & Metadata Analysis

Each carved file was inspected for visible content, hidden strings, encoding, and metadata:

1. **Animated Image (`f0008848.gif` / `Vanilla.gif`):** Visual inspection showed the text `GoodJobDefender`.
   <img src="assets/gif_file_screenshot.png" alt="Content of recovered GIF file">

2. **Image Artifact (`f0017848.png` / `Flag1.png`):** Direct viewing revealed the first flag in plaintext (`FLAG1:WELOVEBTLO`).
   <img src="assets/flag1_screenshot.png" alt="Flag 1 image content">

3. **Document Artifact (`f0009072.docx` / `Flag2.docx`):** The document contained the text `Nice Work / Find Flag3` along with an embedded **Base64-encoded** string, which was decoded using [CyberChef](https://gchq.github.io/CyberChef/) (`From Base64`).
   <img src="assets/flag2_base64_screenshot.png" alt="Flag 2 Base64 content">

4. **PDF Metadata (`f0009040.pdf` / `Flag3.pdf`):** The visible content of the PDF did not contain the flag. Metadata extraction via `exiftool` was therefore performed:
   <img src="assets/flag3_where_is_the_flag.png" alt="PDF content inspection">

   ```bash
   exiftool f0009040.pdf
   ```

   <img src="assets/flag3_autor_url_encoded.png" alt="PDF metadata showing URL-encoded Author field">

   > **Finding:** The `Author` metadata field contained a **URL-encoded** string, which was successfully decoded using [CyberChef](https://gchq.github.io/CyberChef/) (`URL Decode`).

---

## 4. Timeline of Events

| Timestamp (CET / Local) | Source / Artifact | Event Description |
| :--- | :--- | :--- |
| `2020-12-30 18:46:53+01:00` | `f0009040.pdf` (`exiftool`) | File modification timestamp observed in PDF metadata |
| `2021-02-13 05:22:07` | `recoverfiles.dd` (`fsstat`) | Last recorded write/check timestamp on the `Ext4` volume |

---

## 5. Indicators of Compromise (IoCs)

No malicious IoCs (C2 IPs, domains, hashes, or attacker emails) were identified during this forensic analysis.

| Type | Indicator | Context |
| :--- | :--- | :--- |
| **Disk Image** | `recoverfiles.dd` | Provided Ext4 forensic image (training artifact) |
| **Status** | `N/A` | No malicious infrastructure or payloads present |

---

## 6. MITRE ATT&CK Mapping

As this is a benign DFIR file-carving exercise, no adversary techniques were observed in a live environment. In a real-world incident, **data hiding / obfuscation** within file metadata or encoding (e.g., Base64 / URL encoding) can be related to:

| Tactic | Technique ID | Technique Name | Relevance |
| :--- | :--- | :--- | :--- |
| Defense Evasion | `T1027` | Obfuscated Files or Information | Use of Base64 and URL encoding to hide strings inside documents and metadata |

---

## 7. Remediation & Recommendations

For real-world DFIR investigations involving deleted files or suspected data staging:
- **Preserve Evidence First:** Always work on a verified forensic copy (`.dd` / `.E01`) and compute SHA-256 hashes before carving or mounting.
- **Inspect Metadata Systematically:** Automated triage should extract metadata (`exiftool`) alongside file carving, as sensitive data or indicators are frequently stored outside the visible body of documents.
- **Check Partition Offsets:** When tools like Autopsy fail or behave inconsistently across OSes, fallback to CLI utilities (`mmls`, `fsstat`, `photorec`, `fls`) with explicit sector offsets.

---

## 8. Lessons Learned

- Switching from a GUI module (Autopsy's PhotoRec wrapper) to the native `photorec` CLI provides a fast and reliable fallback on Linux.
- File content alone is not sufficient in DFIR: combining visual inspection, decoding tools (CyberChef), and metadata analysis (`exiftool`) is essential to avoid missing hidden artifacts.
- `fsstat -o <offset>` quickly confirms the underlying file system (`Ext4`) and volume timestamps directly from the command line.
