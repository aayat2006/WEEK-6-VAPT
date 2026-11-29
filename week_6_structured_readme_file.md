# Week 6 — Web Security and VAPT Basics

Program:DG Interns Hub — Cybersecurity Internship  
Intern Name:AAYAT ANSARI  
Week:Week 6 (DVWA, Metasploitable 2, Burp Suite, OWASP ZAP)  
Submission Date: November 2026  

---

## 1. Executive Overview
This repository organizes all deliverables completed for **Week 6: Web Security and VAPT Basics**. The objective of this module was to master end-to-end Vulnerability Assessment and Penetration Testing (VAPT) methodology by deploying deliberately vulnerable web applications inside an isolated Host-Only virtual network, performing automated scanning and manual exploitation across progressive security levels (**Low** and **Medium**), scoring findings using **CVSS v3.1**, and compiling formal technical and executive documentation.

---

## 2. Directory & Deliverable Structure

```text
DG Interns HUB/
└── Week 6/
    ├── Notes/                                  # Theoretical Q1–Q9 saved as separate files
    │   ├── Q1_VAPT_Phases_and_Comparison.docx
    │   ├── Q2_Scope_Authorization_and_RoE.docx
    │   ├── Q3_OWASP_Top_10_2021_and_2025.docx
    │   ├── Q4_SQL_Injection_and_Prepared_Statements.docx
    │   ├── Q5_XSS_and_CSRF_Mitigations.docx
    │   ├── Q6_CMDi_File_Inclusion_and_Upload.docx
    │   ├── Q7_Auth_Session_SOC_Detection.docx
    │   ├── Q8_CVSS_v3.1_Metrics_and_Scores.docx
    │   └── Q9_Security_Tools_Comparison.docx
    │
    ├── Writeups/                               # External lab walkthroughs with proof screenshots
    │   ├── PortSwigger_SQLi_Lab1_Writeup.pdf
    │   ├── PortSwigger_SQLi_Lab2_Writeup.pdf
    │   └── TryHackMe_SQL_Injection_Writeup.pdf
    │
    ├── Findings/                               # Evidence, scans, manual PoCs & CVSS calculations
    │   ├── 01_HostOnly_Network_and_Nmap.png
    │   ├── 02_DVWA_Setup_and_Security_Levels.png
    │   ├── 03_OWASP_ZAP_Scan_Report.html
    │   ├── 04_ZAP_Top5_Alerts_Triage.pdf
    │   └── 05_Manual_DVWA_Vulnerabilities_and_CVSS.pdf
    │
    ├── Payloads/
    │   └── payloads.txt                        # Columns: Payload | Vulnerability | DVWA Level | Result
    │
    ├── VAPT Report/
    │   ├── Week6_VAPT_Report.pdf               # Formal VAPT Report (Executive Summary to Remediation)
    │   └── Week6_VAPT_Presentation.pdf         # 8-Slide Executive & Technical Summary Presentation
    │
    ├── Cheat Sheet/
    │   └── Week6_Cheat_Sheet.pdf               # 14-Row Vulnerability - Payload - Tool - Fix Table
    │
    ├── Week6_VAPT_Report.pdf                   # Root PDF Report of weekly work
    ├── Week6_VAPT_Presentation.pdf             # Root Presentation Report of weekly work
    └── README.md                               # Structured Week 6 summary document
```

---

## 3. Lab Environment & Network Isolation Verification
* **Network Topology:** VirtualBox **Host-Only Adapter (`192.168.56.0/24`)** — all external NAT and Bridged adapters were disabled on target machines.
* **Attacker VM (Kali Linux):** `192.168.56.101`
* **Target 1 (DVWA):** `192.168.56.102` (verified via `nmap -sV`)
* **Target 2 (Metasploitable 2):** `192.168.56.103` (verified via `nmap -sV`)
* **Isolation Proof:** Outbound ping tests (`ping -c 3 8.8.8.8`) from target VMs returned `Network is unreachable`, confirming complete isolation from the public internet.

---

## 4. Summary of Validated Findings & CVSS v3.1 Scores

| Finding ID | Vulnerability Type | DVWA Module | Security Levels Tested | CVSS v3.1 Vector | Score | Severity |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **VULN-01** | OS Command Injection | Command Injection | Low, Medium | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` | **8.8** | High |
| **VULN-02** | Unrestricted File Upload | File Upload | Low, Medium | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H` | **8.8** | High |
| **VULN-03** | UNION-Based SQL Injection | SQL Injection | Low, Medium | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:L` | **8.3** | High |
| **VULN-04** | Authentication Brute Force | Brute Force | Low, Medium | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` | **7.5** | High |
| **VULN-05** | Stored Cross-Site Scripting | XSS (Stored) | Low, Medium | `CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:C/C:L/I:L/A:N` | **5.4** | Medium |
| **VULN-06** | Reflected Cross-Site Scripting | XSS (Reflected) | Low, Medium | `CVSS:3.1/AV:N/AC:L/PR:L/UI:R/S:C/C:L/I:L/A:N` | **5.4** | Medium |

---

