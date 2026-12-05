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

**01 - Initial environment and project setup**

![01 - Initial environment and project setup](Screenshots/01-Initial%20environment%20and%20project%20setup.png)

**02 - Robots.txt inspection**

![02 - Robots.txt inspection](Screenshots/02-Robots.txt%20inspection.png)

**03 - Reconnaissance evidence**

![03 - Reconnaissance evidence](Screenshots/03-Reconnaissance%20evidence.png)

#### Milestone 2: PDF Encryption Analysis

- Examined the provided PDF documents.
- Extracted password hashes for auditing.
- Performed password-strength testing.
- Used John the Ripper for password auditing.
- Installed and used QPDF for PDF decryption.
- Documented the analysis results.

**Screenshots:**

**04 - PDF file identification**

![04 - PDF file identification](Screenshots/04-PDF%20file%20identification.png)

**05 - Hash extraction**

![05 - Hash extraction](Screenshots/05-Hash%20extraction.png)

**06 - Password auditing**

![06 - Password auditing](Screenshots/06-Password%20auditing.png)

**07 - QPDF installation**

![07 - QPDF installation](Screenshots/07-QPDF%20installation.png)

**08 - PDF decryption result**

![08 - PDF decryption result](Screenshots/08-PDF%20decryption%20result.png)

#### Milestone 3: Deep Reconnaissance and Metadata Analysis

- Inspected PDF metadata using ExifTool.
- Identified exposed document metadata.
- Analyzed internal metadata references.
- Documented the backup exposure risk.
- Prepared redacted evidence summaries to protect sensitive information.

**Screenshots:**

**09 - ExifTool execution and PDF metadata output**

![09 - ExifTool execution and PDF metadata output](Screenshots/09-ExifTool%20execution%20%26%20PDF%20metadata%20output.png)

**10 - Metadata reconnaissance finding**

![10 - Metadata reconnaissance finding](Screenshots/10-Metadata%20reconnaissance%20finding.png)

**11 - Backup directory exposure finding**

![11 - Backup directory exposure finding](Screenshots/11-Backup%20directory%20exposure%20finding.png)

**12 - Documented findings**

![12 - Documented findings](Screenshots/12-Documented%20findings.png)

#### Milestone 4: Penetration Testing Report

- Consolidated findings from the previous milestones.
- Classified vulnerabilities according to risk level.
- Documented technical impact and remediation recommendations.
- Prepared the professional penetration testing report.

**Screenshot:**

**13 - Final penetration testing report**

![13 - Final penetration testing report](Screenshots/13-Final%20penetration%20testing%20report.png)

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

**Disclaimer:** This project is intended for educational and authorized security assessment purposes. Sensitive personal, financial, and confidential records have been excluded or redacted from the repository.
