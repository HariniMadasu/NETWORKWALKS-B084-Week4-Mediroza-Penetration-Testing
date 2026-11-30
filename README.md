
# 🛡️ MEDIROZA TRAINING WEBSITE — PENETRATION TESTING REPORT

![Focus](https://img.shields.io/badge/Focus-Cybersecurity-blue)
![Assessment](https://img.shields.io/badge/Assessment-Web%20Application%20Security-red)
![Program](https://img.shields.io/badge/Program-NetworkWalks-darkblue)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)
![Environment](https://img.shields.io/badge/Environment-Authorized%20Training-lightgrey)

**Assessment Date:** 30 November 2026  
**Prepared by:** Harini Madasu  
**Engagement:** NetworkWalks Cybersecurity Internship — Week 4  
**Assessment Type:** Authorized Training Environment Security Assessment  
**Target:** `https://medirozahospital.com`  
**Testing Environment:** Kali Linux

---

## 1. Executive Summary

A structured security assessment was conducted against the Mediroza training website and its associated documents and database backup resources as part of the NetworkWalks Week 4 cybersecurity exercise.

The primary objective was to examine the publicly accessible attack surface, evaluate the security of supplied password-protected PDF documents, investigate document metadata and assess the accessibility and structure of the associated SQL database backup.

The assessment was conducted in three phases, following a systematic approach from initial reconnaissance to document security analysis and database backup investigation.

**Phase 1 — Website Reconnaissance (M1)**

The initial phase focused on identifying publicly accessible website resources and understanding the target's visible structure. This included reviewing public links, `robots.txt`, `sitemap.xml`, `security.txt`, website technologies, security headers and the authentication and input interfaces.

**Phase 2 — PDF Security Analysis (M2)**

The second phase examined three supplied password-protected PDF training documents. Password recovery, hash analysis, document access and text extraction were performed to evaluate the effectiveness of the document protection mechanisms.

**Phase 3 — Metadata and Database Analysis (M3)**

The final phase involved inspecting and comparing PDF metadata, investigating the associated training backup resource through HTTP verification and analysing the SQL backup structure, including staff-related and shareholder-related tables.

### Key Security Observations

The assessment identified the following security concerns:

1. **Public Information Exposure:** Publicly accessible website resources provided information about the target's structure and potential attack surface.
2. **Weak PDF Password Protection:** Passwords protecting all three supplied PDF documents were successfully recovered during the authorised exercise.
3. **PDF Metadata Disclosure:** Document metadata contained information that provided a lead for further investigation.
4. **Database Backup Accessibility:** The training backup resource was accessible for HTTP verification and subsequent SQL structure analysis, highlighting the risks associated with insufficiently protected backup files.

The most significant findings concern the strength of document password protection and the accessibility of database backup resources. In a production environment, similar weaknesses could create a risk of unauthorised access to confidential documents and organisational information.

> **Assessment Context:** The target was used as a student training website. This report documents findings from the authorised training environment and supplied exercise materials. It does not establish a compromise of a real hospital, production patient database or live healthcare infrastructure.

### Findings Summary

| Ref | Finding | Risk | Status |
|---|---|---|---|
| F1 | Public Information Disclosure and Website Reconnaissance | 🟢 Low / Informational | Observed |
| F2 | Weak Password Protection of PDF Documents | 🟠 High | Demonstrated |
| F3-A | PDF Metadata Information Disclosure | 🟢 Low | Identified |
| F3-B | Database Backup Accessibility | 🟠 High | Verified and Analysed |

---

## 2. Scope and Methodology

### 2.1 Assessment Details

| Detail | Information |
|---|---|
| Target | `https://medirozahospital.com` |
| Engagement | NetworkWalks Cybersecurity Internship — Week 4 |
| Assessment Type | Authorized Training Environment Security Assessment |
| Assessment Phases | M1, M2 and M3 |
| Testing Environment | Kali Linux |
| Primary Focus | Website reconnaissance, document security, metadata and database backup analysis |
| Authorisation | NetworkWalks training exercise |
| Evidence | Screenshots and analysis files collected during the assessment |
| Data Handling | Sensitive training information excluded from the public repository |

### 2.2 Scope of Assessment

The assessment was limited to the website and resources associated with the authorised training exercise.

The following areas were included:

**Website Reconnaissance**
- Public-facing website inspection.
- Identification of publicly accessible links and resources.
- Examination of `robots.txt`, `sitemap.xml` and `security.txt`.
- Website technology and security-header observations.
- Inspection of authentication and input interfaces.

**PDF Document Security**
- Analysis of three supplied password-protected PDF documents.
- Password hash extraction and examination.
- Password recovery using authorised testing techniques.
- Verification of document accessibility.
- Text extraction and extraction-result verification.

**Metadata and Database Analysis**
- PDF metadata extraction and comparison.
- Identification of metadata information relevant to further investigation.
- HTTP verification of the training backup resource.
- Examination of the SQL backup structure.
- Inspection of staff-related and shareholder-related table structures and contents.

### 2.3 Methodology

A phased methodology was followed to ensure that each stage built upon the observations collected during the preceding phase.

| Phase | Activity | Tools / Techniques |
|---|---|---|
| Reconnaissance | Domain and website information gathering | `whois`, `nmap`, `curl` |
| Public Resource Discovery | Review of public links and website resource files | Browser, `curl` |
| Website Analysis | Technology and security-header inspection | Browser Developer Tools, `curl` |
| Interface Inspection | Authentication and input-form observations | Browser Developer Tools, manual inspection |
| PDF Password Analysis | Password recovery of supplied documents | `pdfcrack`, PDF utilities |
| Hash Analysis | Extraction and examination of PDF password hashes | Hash analysis utilities |
| Document Analysis | PDF text extraction and verification | `pdftotext`, PDF utilities |
| Metadata Analysis | Metadata extraction and comparison | `exiftool` |
| Backup Verification | HTTP response and resource accessibility inspection | `curl` |
| Database Analysis | SQL backup structure and table inspection | SQL inspection utilities |

### 2.4 Assessment Limitations

The following limitations apply to the findings documented in this report:

- The assessment was restricted to the supplied training website and exercise materials.
- The three PDF documents and SQL backup were treated as training resources.
- Authentication and input-form observations did not establish a successful login bypass.
- No successful SQL injection vulnerability was established during the assessment.
- No production patient-data compromise is claimed.
- No sensitive passwords, hashes, extracted records or raw SQL backup contents are published.
- Risk ratings are based on the evidence collected during the authorised exercise and should not be interpreted as confirmation of production-system exposure.

---

## 3. Findings and Proof of Exploitation

This section provides the technical details of the security concerns identified during the assessment.

Each finding includes its severity, affected area, technical observations, supporting evidence, root cause, potential impact and recommended remediation.

---

### Finding F1 — Public Information Disclosure and Website Reconnaissance

**Severity:** 🟢 Low / Informational

| Field | Detail |
|---|---|
| Reference | F1 |
| Assessment Phase | M1 — Website Reconnaissance |
| Affected Area | Public-facing website resources |
| CWE | No specific vulnerability established from reconnaissance alone |
| OWASP | General security configuration review area |
| Status | Observed |

#### 3.1.1 Description

The reconnaissance phase involved examining publicly accessible information and resources associated with the target website.

The objective was to understand the externally visible structure of the website and identify information that could assist further security investigation.

The investigation included:

- Initial website reconnaissance.
- Inspection of publicly accessible links and resources.
- Examination of `robots.txt`.
- Inspection of `sitemap.xml`.
- Review of `security.txt`.
- Website technology identification.
- Security-header observations.
- Manual inspection of authentication and input interfaces.

These activities helped establish an understanding of the website's publicly visible attack surface.

Public resource discovery is an important part of a security assessment because information exposed through website files, links and configuration details may provide useful context for subsequent testing.

However, the observations collected during this phase do not independently establish an exploitable vulnerability or unauthorised access to confidential information.

#### 3.1.2 Technical Observations

The following categories of information were examined during M1:

| Area | Assessment Activity |
|---|---|
| Website structure | Initial reconnaissance and identification of accessible resources |
| Public links | Inspection of publicly visible website links |
| robots.txt | Examination of indexing-related resource information |
| sitemap.xml | Review of website sitemap information |
| security.txt | Inspection of security-related contact information |
| Technology | Identification of website technologies and server-related information |
| Security headers | Review of HTTP security-header observations |
| Authentication | Manual inspection of the login interface |
| Input interfaces | Observation of available input fields and form behaviour |

#### 3.1.3 Evidence

**Website reconnaissance**

![M1 – Website Reconnaissance](evidence/M1/S1_M1_Reconnaissance.png)

**Authentication interface observations**

![M1 – Authentication Observations](evidence/M1/S6_M1_Authentication_Observations.png)

**Input interface observations**

![M1 – Input Observations](evidence/M1/S7_M1_Input_Observations.png)

#### 3.1.4 Root Cause / Security Concern

Public-facing resources may contain more information than is necessary for normal website operation.

If public files, resource paths or configuration details are not reviewed periodically, they may reveal information about the website's structure and implementation.

The assessment identified reconnaissance information, but did not establish that the observed resources exposed confidential information.

#### 3.1.5 Potential Impact

- Reveals information about the website's structure and publicly accessible resources.
- May assist attackers in identifying additional locations for investigation.
- Can reduce the time required for subsequent reconnaissance.
- May expose unnecessary technical details if public resources are not properly reviewed.

#### 3.1.6 Recommendation

- Review publicly accessible resources periodically.
- Remove unnecessary internal information from public files.
- Ensure that sensitive resources have appropriate access restrictions.
- Review website configuration and security headers.
- Avoid exposing unnecessary technical or operational details.
- Include public-resource inspection in routine security reviews.

---

### Finding F2 — Weak Password Protection of PDF Documents

**Severity:** 🟠 High

| Field | Detail |
|---|---|
| Reference | F2 |
| Assessment Phase | M2 — PDF Security Analysis |
| Affected Area | Three supplied password-protected PDF training documents |
| CWE | CWE-521 — Weak Password Requirements (related weakness) |
| OWASP | A02:2021 — Cryptographic Failures (related category) |
| Status | Password Recovery Demonstrated |

#### 3.2.1 Description

During the second phase of the assessment, three supplied password-protected PDF training documents were examined to evaluate the effectiveness of their password-based protection.

The investigation focused on determining whether the passwords protecting the documents could be recovered using authorised password-analysis techniques.

The assessment involved extracting and examining the document password hashes, performing password-recovery attempts and verifying whether the documents could subsequently be accessed.

All three supplied PDF documents had their passwords successfully recovered during the exercise.

This demonstrated that the password protection used on the supplied documents was insufficient to resist the techniques applied during the assessment.

The finding highlights the importance of using strong, unpredictable passwords and suitable encryption mechanisms when protecting confidential documents.

#### 3.2.2 Technical Assessment

The following activities were performed:

| Step | Activity | Purpose |
|---|---|---|
| 1 | PDF password analysis | Identify the protection mechanism applied to the supplied documents |
| 2 | Hash extraction | Obtain the password-hash information required for analysis |
| 3 | Hash examination | Prepare the extracted information for password-recovery testing |
| 4 | Password recovery | Test the strength of document passwords |
| 5 | Document access verification | Confirm whether recovered passwords allowed document access |
| 6 | Text extraction | Examine the accessibility of document contents |
| 7 | Extraction verification | Confirm that the extracted content was readable and usable |

#### 3.2.3 Evidence

**PDF password hash analysis**

![M2 – PDF 1 Hash Analysis](evidence/M2/S11_M2_PDF1_hashcalc.png)

![M2 – PDF 3 Hash Analysis](evidence/M2/S12_M2_PDF2_hashcalc.png)

![M2 – PDF 3 Hash Analysis](evidence/M2/S13_PDF3_hashcalculator.png)

**PDF password recovery**

![M2 – PDF 3 Password Analysis](evidence/M2/S8_PDF1_passcrack.png)

![M2 – PDF 3 Password Analysis](evidence/M2/S9_PDF2_passcrack.png)

![M2 – PDF 3 Password Analysis](evidence/M2/S10_PDF3_passcrack.png)

**Document extraction verification**

![M2 – Extraction Verification](evidence/M2/S15_M2_Extraction_Verification.png)

#### 3.2.4 Root Cause

The password protection applied to the supplied PDF documents was insufficient to prevent password recovery using the techniques employed during the authorised exercise.

Weak or predictable passwords reduce the effectiveness of password-based document protection.

When encrypted documents are obtained by an unauthorised party, offline password-guessing techniques may be used without interacting with the original application or website.

This makes password complexity and secure password management important components of document security.

#### 3.2.5 Potential Impact

- Unauthorised access to protected documents may become possible if the files are obtained.
- Confidential document contents may be exposed.
- Sensitive organisational information may be disclosed or misused.
- Weak password practices may undermine the protection provided by document encryption.
- Reuse of passwords across documents may increase the impact of a successful password-recovery attempt.

#### 3.2.6 Recommendation

- Use strong, randomly generated and unique passwords for confidential documents.
- Avoid predictable passwords and commonly used password patterns.
- Apply suitable encryption mechanisms to sensitive PDF documents.
- Avoid reusing the same password across multiple documents.
- Distribute document passwords through a separate secure communication channel.
- Restrict document access to authorised individuals.
- Review document storage, sharing and distribution procedures.
- Periodically evaluate document protection practices.

> **Evidence Handling:** Recovered passwords, password hashes and sensitive document contents have intentionally been excluded from this public report.

---

### Finding F3 — PDF Metadata Disclosure and Database Backup Exposure

The M3 investigation identified two related security concerns. They are documented separately below to distinguish the information-disclosure concern from the backup-accessibility concern.

---

#### Finding F3-A — PDF Metadata Information Disclosure

**Severity:** 🟢 Low

| Field | Detail |
|---|---|
| Reference | F3-A |
| Assessment Phase | M3 — Metadata Analysis |
| Affected Area | Metadata of supplied PDF training documents |
| CWE | CWE-200 — Exposure of Sensitive Information to an Unauthorized Actor (where sensitive metadata is disclosed) |
| Status | Identified |

##### 3.3.1 Description

During the final assessment phase, the metadata of the supplied PDF documents was inspected to identify information retained within their document properties.

Metadata inspection was performed to examine information that may not be visible in the main document content.

The investigation included:

- Extraction of PDF metadata.
- Inspection of document properties.
- Comparison of metadata information between documents.
- Identification of information relevant to further investigation.

The metadata investigation identified information that provided a lead for examining the associated training database backup resource.

This demonstrates how document metadata may retain information that is useful during reconnaissance and subsequent security investigation.

Metadata disclosure does not necessarily provide direct access to confidential information. Its significance depends on the nature of the information exposed and how it can be used.

##### 3.3.2 Technical Observations

| Area | Observation |
|---|---|
| Metadata extraction | Metadata was extracted from the supplied PDF documents |
| Document properties | Available document properties were inspected |
| Metadata comparison | Information from the supplied documents was compared |
| Investigative lead | Metadata information provided a lead for further backup-resource investigation |

##### 3.3.3 Evidence

**PDF metadata investigation**

![M3 – PDF Metadata Clue](evidence/M3/S16_M3_PDF_Metadata_Clue.png)

**Metadata comparison**

![M3 – Metadata Comparison](evidence/M3/S17_M3_Metadata_Comparison.png)

##### 3.3.4 Root Cause / Security Concern

Document metadata may retain information from the document creation, editing or publishing process.

If documents are distributed without reviewing their metadata, unnecessary information may be disclosed to external users.

The finding highlights the importance of document sanitisation before external publication.

##### 3.3.5 Potential Impact

- May reveal document-related information.
- Can provide clues for further reconnaissance.
- May expose internal document properties or operational details.
- Can assist an attacker in identifying additional resources for investigation.

##### 3.3.6 Recommendation

- Remove unnecessary metadata before publishing documents.
- Review document properties before external distribution.
- Establish document sanitisation procedures.
- Ensure internal comments and operational information are not retained in public documents.
- Include metadata review in document publishing workflows.

---

#### Finding F3-B — Database Backup Accessibility

**Severity:** 🟠 High

| Field | Detail |
|---|---|
| Reference | F3-B |
| Assessment Phase | M3 — Backup and Database Analysis |
| Affected Area | Supplied training database backup resource |
| CWE | CWE-200 — Exposure of Sensitive Information to an Unauthorized Actor (subject to confirmed content and access conditions) |
| OWASP | A01:2021 — Broken Access Control (related access-control review area) |
| Status | HTTP Verified and SQL Structure Analysed |

##### 3.3.7 Description

During the metadata investigation, information obtained from the supplied PDF documents provided a lead for examining the associated training database backup resource.

The resource was subsequently investigated through HTTP verification to examine its accessibility and response behaviour.

The associated SQL backup was then analysed to understand its structure and identify the tables included in the training database.

The analysis covered:

- SQL backup structure.
- Staff-related table.
- Shareholder-related table.
- General database organisation and table relationships.

The investigation demonstrated the importance of protecting database backup resources from unauthorised access.

Database backups may contain large amounts of organisational information. If such files are accessible through public web locations without appropriate restrictions, they can create significant confidentiality and privacy risks.

##### 3.3.8 Technical Assessment

| Step | Activity | Objective |
|---|---|---|
| 1 | Metadata investigation | Identify information relevant to further resource investigation |
| 2 | Backup resource identification | Locate the associated training backup resource |
| 3 | HTTP verification | Examine the resource's accessibility and HTTP response |
| 4 | SQL structure inspection | Understand the organisation of the supplied database backup |
| 5 | Staff table analysis | Examine the structure of the staff-related table |
| 6 | Shareholder table analysis | Examine the structure of the shareholder-related table |
| 7 | Evidence verification | Review and verify the collected assessment evidence |

##### 3.3.9 Evidence

**Backup HTTP verification**

![M3 – Backup HTTP Verification](evidence/M3/S18_M3_Backup_HTTP_Verification.png)

**SQL backup structure**

![M3 – SQL Backup Structure](evidence/M3/S19_M3_SQL_Backup_Structure.png)

**Staff table analysis**

![M3 – Staff Table Analysis](evidence/M3/S20_M3_Staff_Table_Analysis.png)

**Shareholder table analysis**

![M3 – Shareholder Table Analysis](evidence/M3/S21_M3_Shareholder_Table_Analysis.png)

**Final evidence verification**

![M3 – Final Evidence Verification](evidence/M3/S22_M3_Final_Evidence_Verification.png)

##### 3.3.10 Root Cause / Security Concern

Database backups are sensitive resources and should not be placed in publicly accessible web directories.

Insufficient access restrictions or inappropriate backup storage locations may allow users who are not authorised to access the underlying data to retrieve backup resources.

The assessment highlighted the need for secure backup storage, appropriate access controls and regular review of web-accessible files.

##### 3.3.11 Potential Impact

- Exposure of database structure and organisational information.
- Potential disclosure of staff-related information.
- Potential disclosure of shareholder-related information.
- Privacy and organisational risks if sensitive records are accessible to unauthorised parties.
- Increased impact if backup files contain credentials or other sensitive operational information.
- Potential use of exposed information for further targeted attacks.

##### 3.3.12 Recommendation

- Store database backups outside publicly accessible web directories.
- Enforce authentication and access restrictions on backup resources.
- Encrypt backup files during storage and transfer.
- Review server permissions and backup storage configurations.
- Remove outdated backup files that are no longer required.
- Monitor access logs for unexpected backup-file requests.
- Establish secure backup retention and disposal procedures.
- Periodically audit web directories for forgotten or unnecessary backup files.

> **Evidence Handling:** Individual names, contact information, salary details, shareholder information and raw SQL contents are intentionally excluded from this public report.

---

## 4. Risk Ratings

The following section consolidates the security concerns identified during the assessment and provides their corresponding risk classifications.

The ratings consider the nature of each observation, the results demonstrated during testing and the potential consequences if similar weaknesses existed in a production environment.

### 4.1 Consolidated Risk Assessment

| # | Vulnerability / Security Concern | Rating | Justification |
|---|---|---|---|
| 1 | Public information disclosure and website reconnaissance | 🟢 Low / Informational | Public information may assist further reconnaissance, but the observations alone do not establish direct compromise. |
| 2 | Weak password protection of supplied PDF documents | 🟠 High | Passwords protecting all three supplied documents were successfully recovered during the authorised exercise. |
| 3 | PDF metadata information disclosure | 🟢 Low | Metadata provided useful investigative information but did not independently establish direct access to confidential data. |
| 4 | Database backup accessibility | 🟠 High | The training backup resource was investigated through HTTP verification and its SQL structure was analysed, demonstrating the potential consequences of insufficient backup protection. |

### 4.2 Risk Classification

| Indicator | Severity | Description |
|---|---|---|
| 🔴 | Critical | Severe security weakness with a demonstrated path to major compromise or significant data exposure. |
| 🟠 | High | Significant security weakness requiring priority remediation. |
| 🟡 | Medium | Security weakness that may increase exposure or assist further attacks. |
| 🟢 | Low / Informational | Limited direct impact, reconnaissance information or an observation requiring review. |

### 4.3 Overall Assessment Risk: 🟠 High

The overall assessment is rated **High** because the password protection applied to all three supplied PDF documents was successfully overcome, and the training database backup resource was investigated and its SQL structure analysed.

These findings demonstrate the potential consequences of weak document protection and insufficient restrictions on backup resources.

In a production environment, similar weaknesses could result in unauthorised access to confidential documents and organisational information.

The overall rating is based on the observations and evidence collected during the authorised training exercise. It does not represent confirmation of a real-world data breach.

---

## 5. Recommendations and Remediation

The assessment identified security concerns involving public information exposure, document password protection, metadata handling and database backup accessibility.

The following remediation measures are recommended to address these concerns and improve the overall security posture.

### 5.1 Remediation Matrix

| Finding | Recommended Remediation | Priority |
|---|---|---|
| F1 — Public Information Disclosure | Review public-facing resources, remove unnecessary internal information and apply suitable access restrictions. | 🟢 Low |
| F2 — Weak PDF Password Protection | Use strong, unique passwords, suitable encryption and secure document-distribution procedures. | 🟠 High |
| F3-A — Metadata Disclosure | Remove unnecessary document metadata and establish document sanitisation procedures. | 🟢 Low |
| F3-B — Database Backup Accessibility | Store backups outside public web directories, enforce access controls and encrypt backup files. | 🟠 High |

### 5.2 Website Security Recommendations

- Review publicly accessible website resources regularly.
- Remove unnecessary internal information from public-facing files.
- Apply appropriate authentication and access-control mechanisms.
- Review server configuration and security headers.
- Restrict access to sensitive resources.
- Monitor suspicious access attempts.
- Include public-resource inspection in periodic security assessments.

### 5.3 Document Security Recommendations

- Use strong, randomly generated and unique document passwords.
- Apply suitable encryption to confidential PDF documents.
- Avoid predictable passwords and password reuse.
- Distribute document passwords through a separate secure communication channel.
- Restrict document access to authorised individuals.
- Remove unnecessary metadata before external distribution.
- Review document storage and publishing practices.

### 5.4 Database and Backup Security Recommendations

- Store database backups outside publicly accessible web directories.
- Prevent direct public access to backup resources.
- Enforce appropriate authentication and access restrictions.
- Encrypt backup files during storage and transfer.
- Regularly review server permissions.
- Remove outdated and unnecessary backup files.
- Monitor access logs for unexpected backup-file requests.
- Establish secure backup retention and disposal procedures.

### 5.5 Remediation Priority

The recommended remediation activities should be prioritised as follows:

**Priority 1 — High**

- Strengthen password protection for confidential PDF documents.
- Review and secure database backup storage.
- Ensure backup resources cannot be accessed by unauthorised users.

**Priority 2 — Medium**

- Review website configuration and access-control practices.
- Periodically inspect publicly accessible website resources.

**Priority 3 — Low**

- Introduce document metadata sanitisation.
- Establish regular reviews of publicly distributed document properties.

### 5.6 Remediation Validation

After implementing the recommended controls, the following validation activities should be performed:

| Area | Validation Activity | Expected Result |
|---|---|---|
| Public resources | Review accessible files and resource paths | No unnecessary sensitive information exposed |
| PDF protection | Reassess document password strength | Passwords resist common guessing techniques |
| Document metadata | Inspect sanitised documents | Unnecessary internal metadata removed |
| Backup access | Recheck backup resource accessibility | Backup files inaccessible to unauthorised users |
| Backup storage | Review storage permissions | Backups stored in protected locations |
| Security monitoring | Review access logs | Unexpected access attempts identifiable |

Successful remediation should be verified through a follow-up security review rather than assumed from configuration changes alone.

---
## 📂 Supporting Evidence and Analysis

- [Evidence Folder](evidence/)
- [Analysis Folder](analysis/)
---

## 6. Conclusion

The NetworkWalks Week 4 security assessment provided practical experience in performing a structured investigation of a web-based training environment.

The assessment progressed through three phases, beginning with website reconnaissance, followed by PDF password and hash analysis, and concluding with metadata investigation and database backup analysis.

The investigation demonstrated several important security principles:

- Public information can assist reconnaissance and reveal details about a website's structure.
- Weak document passwords can undermine the protection provided by encrypted PDF files.
- Document metadata may retain information that should be reviewed before external distribution.
- Database backup resources require strict access controls and secure storage.
- Technical findings must be supported by collected evidence and verified observations.
- Sensitive information must be handled responsibly and excluded from public reporting.

The exercise reinforced the importance of systematic testing, evidence verification, risk classification and practical remediation.

All findings in this report relate to the authorised training exercise and supplied materials. Sensitive document contents, passwords, hashes and individual database records have been excluded from the public repository.

---

## Author

**Harini Madasu**  
B.Tech — Mathematics and Computing  
Central University of Karnataka  

**Project:** NetworkWalks Cybersecurity Internship — Week 4  
**Role:** Security Assessment and Documentation

---

*NetworkWalks Cybersecurity Internship — Week 4*  
*Mediroza Training Website | Authorized Security Assessment*

