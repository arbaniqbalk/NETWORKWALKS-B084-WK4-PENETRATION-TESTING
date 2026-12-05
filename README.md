# NETWORKWALKS-B084-WK4-PENETRATION-TESTING

## Penetration Testing and Security Assessment

### 1. Overview

This project was completed as part of the Networkwalks Cybersecurity Internship, Batch B084.

The objective was to conduct a structured security assessment, examine potential vulnerabilities, analyze document security, investigate information disclosure risks, and prepare a professional penetration testing report.

The project covers four milestones, from initial reconnaissance to final security documentation.

### 2. Objectives

- Perform initial reconnaissance and identify exposed resources.
- Understand web application security weaknesses.
- Analyze PDF encryption and password strength.
- Inspect document metadata using ExifTool.
- Investigate backup exposure and information disclosure risks.
- Document vulnerabilities with appropriate risk levels.
- Prepare a professional penetration testing report.

### 3. Tools Used

| Tool | Purpose |
|---|---|
| Kali Linux | Security testing environment |
| cURL | HTTP requests and reconnaissance |
| Wget | Resource retrieval |
| QPDF | PDF decryption and analysis |
| John the Ripper | Password auditing |
| ExifTool | Document metadata analysis |
| Nmap | Network reconnaissance |

### 4. Steps and Implementation

#### Milestone 1: Initial Reconnaissance

- Inspected publicly accessible website information.
- Reviewed the website's `robots.txt` file.
- Identified potentially exposed resource paths.
- Documented the initial reconnaissance results.

**Screenshots:**
- Screenshot 01: Initial environment and project setup.
- Screenshot 02: robots.txt inspection.
- Screenshot 03: Reconnaissance evidence.

#### Milestone 2: PDF Encryption Analysis

- Examined the provided PDF documents.
- Extracted password hashes for auditing.
- Performed password-strength testing.
- Used John the Ripper for password auditing.
- Installed and used QPDF for PDF decryption.
- Documented the analysis results.

**Screenshots:**
- Screenshot 04: PDF file identification.
- Screenshot 05: Hash extraction.
- Screenshot 06: Password auditing.
- Screenshot 07: QPDF installation.
- Screenshot 08: PDF decryption result.

#### Milestone 3: Deep Reconnaissance and Metadata Analysis

- Inspected PDF metadata using ExifTool.
- Identified exposed document metadata.
- Analyzed internal metadata references.
- Documented the backup exposure risk.
- Prepared redacted evidence summaries to protect sensitive information.

**Screenshots:**
- Screenshot 09: ExifTool execution.
- Screenshot 10: PDF metadata output.
- Screenshot 11: Metadata reconnaissance finding.
- Screenshot 12: Backup directory exposure finding.
- Screenshot 13: Redacted evidence documentation.
- Screenshot 14: Backup exposure evidence with sensitive content redacted.

#### Milestone 4: Penetration Testing Report

- Consolidated findings from the previous milestones.
- Classified vulnerabilities according to risk level.
- Documented technical impact and remediation recommendations.
- Prepared the professional penetration testing report.

**Screenshot:**
- Screenshot 15: Final penetration testing report.

### 5. Problems Encountered

- QPDF was initially unavailable in the Kali environment.
- Installed the missing package through the APT package manager.
- Resolved file-location issues when working with downloaded PDF documents.
- Analyzed document metadata to identify information disclosure risks.
- Used redacted evidence summaries to avoid exposing confidential information in project documentation.

### 6. Learning Outcomes

Through this project, I gained practical experience in:

- Web reconnaissance and information gathering.
- HTTP request analysis.
- PDF encryption and password auditing.
- Using QPDF and John the Ripper.
- Document metadata investigation with ExifTool.
- Identifying information disclosure and backup exposure risks.
- Vulnerability classification and risk assessment.
- Preparing professional penetration testing reports.
- Evidence collection and secure documentation practices.

### 7. Author

**Arban Iqbal Khan**

Cybersecurity Intern  
Networkwalks Internship, Batch B084

GitHub: [arbaniqbalk](https://github.com/arbaniqbalk)

LinkedIn: [arbaniqbalk](https://www.linkedin.com/in/arbaniqbalk/)

---

**Disclaimer:** This project is intended for educational and authorized security assessment purposes. Sensitive personal, financial, and confidential records have been excluded or redacted from this repository.
