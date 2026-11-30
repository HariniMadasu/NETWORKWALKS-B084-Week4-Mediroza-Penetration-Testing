
# 🛡️ Mediroza Training Website - Penetration Testing Report

![Cybersecurity](https://img.shields.io/badge/Focus-Cybersecurity-blue)
![Project](https://img.shields.io/badge/Project-Web%20Application%20Security-red)
![Program](https://img.shields.io/badge/Program-NetworkWalks-darkblue)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

**Date:** 30 November 2026

**Prepared by:** Harini Madasu

**Engagement:** NetworkWalks Cybersecurity Internship - Week 4

**Type:** Authorized Training Environment Security Assessment

**Target:** https://medirozahospital.com

---

## 1. 📋 Executive Summary

A structured security assessment was conducted against the Mediroza training website and the associated documents and database backup provided as part of the NetworkWalks Week 4 cybersecurity exercise.

The objective was to examine the security of publicly accessible website resources, password-protected PDF documents, document metadata and database backup resources.

The assessment was completed in three phases:

1. **Website Reconnaissance (M1):** Public information gathering, website resource inspection, and examination of authentication and input interfaces.
2. **PDF Security Analysis (M2):** Password analysis, hash analysis, document access and text extraction of three supplied PDF training documents.
3. **Metadata and Database Analysis (M3):** PDF metadata inspection, backup HTTP verification and examination of the SQL backup structure, including staff and shareholder tables.

The assessment identified three main areas of concern:

1. Publicly accessible website information that may assist further reconnaissance.
2. Weak password protection on the supplied PDF documents, which allowed password recovery during the authorised exercise.
3. Information disclosure through PDF metadata and accessibility of the training database backup resource.

The findings demonstrate the importance of secure document protection, appropriate access controls and careful handling of database backups.

**Important:** The target was used as a student training website. The findings relate to the supplied training environment and materials. They should not be interpreted as confirmation of a compromise of a real hospital or production patient database.

### Findings Summary

| Ref | Finding | Risk | Status |
|---|---|---|---|
| F1 | Public Information Disclosure and Website Reconnaissance | Informational / Low | Observed |
| F2 | Weak Password Protection of PDF Documents | High | Demonstrated |
| F3 | PDF Metadata Disclosure and Database Backup Exposure | High | Investigated |

---

## 2. 🎯 Scope and Methodology

### Assessment Details

| Detail | Information |
|---|---|
| Target | `https://medirozahospital.com` |
| Engagement Type | Training Environment Security Assessment |
| Assessment Phases | M1, M2 and M3 |
| Testing Environment | Kali Linux |
| Assessment Focus | Website reconnaissance, document security, metadata and database backup analysis |
| Authorisation | NetworkWalks training exercise |
| Data Handling | Sensitive training records and original documents excluded from the public repository |

### Methodology

The assessment followed a phased security testing methodology.

| Phase | Activity | Tools / Techniques |
|---|---|---|
| Reconnaissance | Website information gathering and resource inspection | `whois`, `nmap`, `curl`, browser inspection |
| Website Analysis | Review of public links, robots.txt, sitemap and security.txt | Browser, `curl` |
| Interface Inspection | Authentication and input-form observations | Browser Developer Tools, manual inspection |
| PDF Password Analysis | Password recovery of supplied PDF documents | `pdfcrack` and PDF utilities |
| Hash Analysis | Examination of PDF password hashes | Hash analysis utilities |
| Document Analysis | PDF text extraction and verification | `pdftotext` and PDF utilities |
| Metadata Analysis | Inspection and comparison of PDF metadata | `exiftool` |
| Backup Verification | HTTP response and accessibility inspection | `curl` |
| Database Analysis | SQL backup structure and table inspection | SQL inspection utilities |

### Limitations Encountered

- The assessment was restricted to the provided training website and exercise materials.
- The three PDF documents and SQL backup were treated as supplied training resources.
- Authentication and input-form observations did not establish a successful login bypass or SQL injection vulnerability.
- Sensitive extracted document contents, passwords, hashes and individual database records are not included in this public report.
- The assessment does not establish that the observed conditions exist on a real production hospital system.

---

## 3. 🔍 Findings and Proof of Exploitation

---

### Finding F1 - Public Information Disclosure and Website Reconnaissance

**Severity:** Informational / Low

| Field | Detail |
|---|---|
| CWE | No specific vulnerability established from reconnaissance alone |
| OWASP | A05:2021 — Security Misconfiguration (review area) |
| Location | Public-facing website resources |
| Phase | M1 — Reconnaissance |

#### Description

The reconnaissance phase involved examining publicly accessible information and resources associated with the target website.

The investigation included website reconnaissance, public links, indexing-related files, security-related resources and inspection of authentication and input interfaces.

The purpose was to understand the website's publicly visible attack surface and identify information that could assist further investigation.

The inspection of public resources and website interfaces provided useful information about the target environment. However, these observations alone do not establish an exploitable vulnerability.

#### Evidence

**Website reconnaissance:**

![M1 – Website Reconnaissance](evidence/M1/S1_M1_Reconnaissance.png)

**Authentication interface observations:**

![M1 – Authentication Observations](evidence/M1/S6_M1_Authentication_Observations.png)

#### Root Cause / Security Concern

Publicly available information may reveal website structure, accessible resources and other details that could assist an attacker during reconnaissance.

The assessment did not establish that the observed public resources exposed confidential information.

#### Impact

- Provides information about the website's structure.
- May help identify resources for further security investigation.
- Can reduce the effort required for subsequent reconnaissance.

#### Recommendation

- Review publicly accessible website resources.
- Avoid exposing unnecessary internal information.
- Ensure sensitive resources have appropriate access restrictions.
- Regularly review website configuration and publicly accessible files.

---

### Finding F2 — Weak Password Protection of PDF Documents

**Severity:** High

| Field | Detail |
|---|---|
| CWE | CWE-521: Weak Password Requirements |
| OWASP | A02:2021 — Cryptographic Failures |
| Location | Three supplied password-protected PDF training documents |
| Phase | M2 — PDF Security Analysis |

#### Description

During the document security analysis phase, three supplied password-protected PDF training documents were examined.

Password-recovery techniques were applied as part of the authorised exercise. The passwords protecting the supplied documents were successfully recovered, allowing further document analysis.

The investigation included:

- PDF password analysis.
- Hash analysis.
- Document access verification.
- Text extraction.
- Extraction result verification.

The results demonstrate that weak or predictable document passwords can reduce the effectiveness of password-based document protection.

#### Evidence

**PDF password analysis:**

![M2 – PDF 1 Password Analysis](evidence/M2/S8_M2_PDF1_Password_Analysis.png)

**Hash analysis:**

![M2 – PDF 1 Hash Analysis](evidence/M2/S11_M2_PDF1_Hash_Analysis.png)

**Text extraction verification:**

![M2 – Extraction Verification](evidence/M2/S15_M2_Extraction_Verification.png)

#### Root Cause

The password protection used on the supplied PDF documents was insufficient to prevent password recovery using the techniques applied during the exercise.

Weak or predictable passwords can make encrypted documents vulnerable to offline dictionary and guessing attacks.

#### Impact

- Unauthorised access to protected documents may become possible if the files are obtained.
- Confidential document contents may be exposed.
- Sensitive information may be disclosed or misused.

#### Recommendation

- Use strong, randomly generated and unique passwords.
- Apply appropriate encryption to confidential documents.
- Avoid predictable passwords and reused credentials.
- Restrict document access to authorised individuals.
- Review document storage and distribution practices regularly.

*Recovered passwords, hashes and sensitive document contents have intentionally been excluded from this public report.*

---

### Finding F3 — PDF Metadata Disclosure and Database Backup Exposure

**Severity:** High

| Field | Detail |
|---|---|
| CWE | CWE-200: Exposure of Sensitive Information to an Unauthorized Actor |
| OWASP | A01:2021 — Broken Access Control (backup access review) |
| Location | PDF metadata and supplied training database backup resource |
| Phase | M3 — Metadata and Database Analysis |

#### Description

The final phase involved examining PDF metadata and comparing metadata information obtained from the supplied training documents.

The metadata investigation identified information that provided a lead for further examination of the training backup resource.

The backup resource was then checked through HTTP verification. The associated SQL backup was analysed to understand its structure and identify the tables included in the training database.

The database analysis included examination of:

- SQL backup structure.
- Staff-related table.
- Shareholder-related table.

This demonstrated the potential security implications of metadata disclosure and insufficient protection of database backup resources.

#### Evidence

**PDF metadata investigation:**

![M3 – PDF Metadata Clue](evidence/M3/S16_M3_PDF_Metadata_Clue.png)

**Backup HTTP verification:**

![M3 – Backup HTTP Verification](evidence/M3/S18_M3_Backup_HTTP_Verification.png)

**SQL backup structure:**

![M3 – SQL Backup Structure](evidence/M3/S19_M3_SQL_Backup_Structure.png)

#### Root Cause / Security Concern

The investigation highlighted two security concerns:

1. Document metadata may retain information that should not be disclosed when documents are distributed.
2. Database backup resources require strict access restrictions and should not be exposed through publicly accessible web locations.

#### Impact

- Metadata may reveal document-related information that assists further reconnaissance.
- Accessible backup files may expose database structure.
- Sensitive organisational information may be disclosed if backup files are not adequately protected.
- Exposure of staff or shareholder-related information may create privacy and organisational risks.

#### Recommendation

- Remove unnecessary metadata before publishing documents.
- Store database backups outside publicly accessible web directories.
- Apply authentication and access restrictions to backup resources.
- Encrypt backup files during storage and transfer.
- Review server permissions and backup storage configurations.
- Monitor access logs for unauthorised backup-file requests.
- Remove outdated backups that are no longer required.

*Individual names, contact information, salary details, shareholder information and raw SQL contents are intentionally excluded from this public report.*

---

## 4. 🚦 Risk Ratings

The following table summarises the security findings and their assessed risk levels.

| # | Vulnerability / Security Concern | Rating | Justification |
|---|---|---|---|
| 1 | Public information disclosure and reconnaissance | Informational / Low | Public information can assist further reconnaissance, but the observations alone do not establish direct compromise. |
| 2 | Weak password protection of supplied PDF documents | High | Passwords were successfully recovered during the exercise, demonstrating that the document protection was insufficient. |
| 3 | PDF metadata disclosure | Low | Metadata may reveal information that assists reconnaissance and can provide leads for further investigation. |
| 4 | Database backup accessibility | High | An accessible backup resource can expose database structure and potentially sensitive organisational information. |

**Overall Assessment Risk: High**

The overall assessment is rated High because the document password protection was successfully overcome and the training backup resource was investigated as accessible. The potential consequences of similar weaknesses in a production environment could include unauthorised disclosure of confidential documents and database information.

The risk ratings are based on the observations and evidence collected during the authorised training exercise. They do not represent confirmation of a real-world data breach.

---

## 5. 🛠️ Recommendations and Remediation

The following remediation measures are recommended to address the identified security concerns.

| Finding | Recommendation | Priority |
|---|---|---|
| F1 – Public Information Disclosure | Review publicly accessible resources and remove unnecessary internal information. Apply appropriate access restrictions to sensitive resources. | Low |
| F2 – Weak PDF Password Protection | Use strong, unique passwords and suitable encryption. Restrict document access and avoid predictable or reused passwords. | High |
| F3 – Metadata Disclosure | Remove unnecessary metadata from documents before publication. Establish document sanitisation procedures. | Medium |
| F3 – Database Backup Exposure | Store backups outside public web directories. Enforce access controls, encrypt backup files and regularly review backup permissions. | High |

### Additional Security Recommendations

**Website Security**
- Review public-facing website resources regularly.
- Apply secure authentication and access-control mechanisms.
- Review server configuration and security headers.
- Monitor suspicious access attempts.

**Document Security**
- Use strong document passwords.
- Apply suitable encryption.
- Restrict access to confidential documents.
- Remove unnecessary metadata before distribution.

**Database and Backup Security**
- Keep database backups in protected storage locations.
- Prevent direct public access to backup files.
- Encrypt backup files.
- Regularly review permissions and retention policies.
- Monitor backup access and investigate unexpected requests.

---

## 📌 Conclusion

The NetworkWalks Week 4 assessment provided practical experience in website reconnaissance, PDF password analysis, hash analysis, document metadata investigation and database backup inspection.

The three assessment phases demonstrated how public information, weak document protection and insufficient backup access controls can introduce security risks.

The exercise also highlighted the importance of systematic evidence collection, careful verification of findings and responsible handling of sensitive information.

All findings documented in this report relate to the authorised training exercise and supplied materials. Sensitive information has been excluded from the public repository.

---

---

## 👤 Author

**Harini Madasu**  
B.Tech – Mathematics and Computing  
Central University of Karnataka  

**Project:** NetworkWalks Cybersecurity Internship – Week 4  
**Role:** Security Assessment and Documentation  

---
