# 🔍 Digital Forensics Lab — Disk Image Analysis with Autopsy

**Module:** MACS804 – Digital Forensics | MSc Applied Cybersecurity  
**University:** University of Wollongong in Dubai  
**Tool Used:** Autopsy 4.23.0  
**Date:** May 2026

---

## 📌 Overview

This project is a hands-on digital forensics investigation of a forensic disk image (`evidence.E01`) from a Windows machine last active in August 2004. The analysis was conducted using **Autopsy**, an industry-standard open-source forensics platform.

The goal was to simulate a real-world forensic investigation — loading a disk image, recovering deleted files, examining browser artifacts, running keyword searches, and building a timeline of activity.

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|------|---------|
| Autopsy 4.23.0 | Primary forensic analysis platform |
| PhotoRec (via Autopsy) | File carving from unallocated space |
| NTFS file system analysis | Deleted file recovery |
| Entropy analysis | Encryption/compression detection |

---

## 🔎 Key Findings

- **264 deleted files** fully recovered — demonstrating that standard deletion leaves data intact
- **Password cracking tools** found: `john_16.zip` (John the Ripper), `NTpasslist.txt`, `biglist_990218.txt` — located inside an `EXPLOIT` folder
- **Remote Access Trojan documentation**: `NetBus.rtf` (created April 1998)
- **Account enumeration tools**: `GetAcct.zip`, `sid2user.zip`
- **Anonymization software**: GhostWare and Anonymizer tools referenced in Recent Documents
- **Web history** from a single day (27 Aug 2004): visits to wardriving.com, netstumbler.com, and a university security FTP mirror
- **High-entropy file** (entropy: 7.999987/8.0) — flagged as likely encrypted or deliberately concealed
- **Timeline** spanning 1989–2004 with activity spikes in 1997–98 and August 2004

---

## 📂 Repository Contents

| File | Description |
|------|-------------|
| `Assessment2_MACS904_guidelines.docx` | Full lab report with methodology, findings, evidence table, and analysis |

---

## 💡 Skills Demonstrated

- Digital forensics investigation methodology
- Disk image acquisition and analysis
- Deleted file recovery and artifact examination
- Keyword search and evidence documentation
- Timeline analysis and forensic reporting
- Use of industry-standard tools (Autopsy, PhotoRec)

---

## 📚 References

- Basis Technology. (2023). *Autopsy Digital Forensics Platform* (v4.23.0). https://www.autopsy.com
- Carrier, B. (2005). *File System Forensic Analysis*. Addison-Wesley Professional.
- Casey, E. (2011). *Digital Evidence and Computer Crime* (3rd ed.). Academic Press.
- NIST. (2014). *Guide to Integrating Forensic Techniques into Incident Response* (SP 800-86).

---

> 📧 Open to cybersecurity internship and SOC analyst opportunities in the UAE.
