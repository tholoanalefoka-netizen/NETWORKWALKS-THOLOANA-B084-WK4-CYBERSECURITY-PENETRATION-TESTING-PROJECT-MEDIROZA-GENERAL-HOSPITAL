# NETWORKWALKS-THOLOANA-B084-WK4-CYBERSECURITY-PENETRATION-TESTING-PROJECT-MEDIROZA-GENERAL-HOSPITAL

##  Intern Details

| Field | Value |
|---|---|
| **Name** |Tholoana Jeanet Lefoka |
| **Intern ID** |NW-084-2RV |
| **Batch** | B084 |
| **Modules** | W4-Mediroza v1 |
| **Topic** | Black-box Pentesting |
| **Target** | Mediroza Hospital |

## Disclaimer

The contents of this repository—including all tools, scripts, reports, and documentation related to penetration testing—are provided strictly for educational and informational purposes.

Full Written Authorization: All penetration testing activities documented in this repository were conducted strictly within a defined scope and with full, explicit written permission from the respective system and asset owners.

Strict Warning Against Misuse: Do not misuse the information, techniques, or materials found in this repository. Attempting to access, scan, or exploit systems, networks, or data without prior written authorization is illegal and unethical.

No Liability: Neither the author nor Network Walks accepts any responsibility or liability for any misuse, unauthorized access, damage, or legal consequences resulting from the use of the contents in this repository.

By accessing or using any material from this repository, you acknowledge that you are solely responsible for your own actions and agree to comply with all applicable local, national, and international laws.

## Objectives
Perform domain registration and DNS reconnaissance.

Identify web server technologies and HTTP response behaviour.

Enumerate exposed network services and commonly used ports.

Examine metadata and encryption properties of patient-portal PDF documents.

Identify potential security risks and assess their impact.

Document findings and recommend appropriate security improvements.

## Tools Used
1. Web Browser
2. Kali Linux
3. Curl
4. Dirbuster
5. Wireshark
6. Burp Suite
7. NetworkWalks Hash Calculator
8. NetworkWalks Password Cracker

## Techniques that produced findings

1. Web reconnaissance
2. Directory enumeration
3. SQL injection
4. Username enumeration
5. Database backup exposure analysis
6. PDF password recovery
7. HTTP response analysis
8. TLS traffic analysis
   
## Findings and Proof of exploitation

### Finding 1: SQL Injection – Patient Portal Authentication Bypass

Affected endpoint: /patient/login.php

Vulnerability: The patient login form was vulnerable to SQL injection. User-supplied input was apparently incorporated into a database query without safe parameterisation.

Evidence collected:
1. Submitting an SQL injection test string produced a raw MySQLi syntax error.
2. The login form returned different messages for an existing username with an incorrect password and a nonexistent username.
3. Using the username payload admin'-- with a random password resulted in successful access to the patient portal.
4. The portal displayed three downloadable PDF reports.
   
Impact: An attacker could bypass patient portal authentication and access restricted patient documents.

Recommended remediation: Use prepared statements, implement secure authentication, return generic login errors and prevent database errors from being displayed to users.

### Finding 2: Publicly Accessible Database Backup

Affected path: /old/mediroza_db_backup_2019.sql

Vulnerability: A database backup was publicly accessible through a directory listing without authentication.

Evidence collected:
1. The /old/ directory displayed a publicly accessible file listing.
2. The SQL backup was downloadable without authentication.
3. Inspection of its contents revealed employee and shareholder records.
Information exposed:
Data category	Evidence discovered
Employee records	30
Shareholder records	10
Total monthly payroll	R1,863,000
Average monthly salary	R62,100
Highest monthly salary	R160,000
Lowest monthly salary	R19,000
Total shareholder ownership	100%

Impact: Unauthorised parties could obtain confidential employment, salary and shareholder information.

Recommended remediation: Remove database backups from public web directories, restrict access to backup storage, enforce appropriate file permissions and rotate credentials if any secrets were exposed.

### Finding 3: Confidential Patient Laboratory Reports Exposed

Affected areas:
- /patient/
- /patient/reports/
- Patient portal download functionality.
Vulnerability: Confidential laboratory reports were accessible after bypassing patient portal authentication.

Evidence collected:

Three pathology laboratory reports were retrieved and their passwords recovered.
| Report |	Report date	|Tests recorded|	Abnormal flags |
| ---| --|---|--|
| **Patient Report 1**|	4 November 2024|	5|	1 |
|**Patient Report 2**	| 5 November 2024	|5	|3|
| **Patient Report 3**	|6 November 2024	|5|	3|
|Total | |	15|	7|

The documents contained:
- Patient identifying information.
- Dates of birth and patient identifiers.
- Referring doctor information.
- Laboratory results and reference ranges.
- Clinical flags indicating abnormal results.

Impact: Unauthorised disclosure of confidential patient information and medical test results.

Recommended remediation: Fix the SQL injection vulnerability, enforce server-side authorisation for every report download, store documents outside publicly accessible directories and implement appropriate access controls.

Supporting observations
These are useful supporting findings, but they should not be confused with the three major exploitable findings.
Observation	Evidence
Username enumeration	Different login responses for existing and nonexistent usernames
Database error disclosure	Raw MySQLi error displayed after malformed login input
Directory listing enabled	/old/ and /patient/ exposed file listings
Server information disclosure	PHP version 8.2.36 disclosed in responses
Session cookie configuration	Observed cookie had Secure enabled, but HttpOnly and SameSite were not set
Network reconnaissance	DNS resolution and TLS 1.3 handshake observed in Wireshark

The session-cookie observation is based on the particular response inspected, not proof that every session cookie on the website has the same configuration.

## Risk Assessment

The assessment identified the following security risks:

| ID | Security Finding | Likelihood | Impact | Risk Rating |
|---|---|---|---|---|
| F-01 | SQL Injection – Patient Portal Authentication Bypass | High | Critical | Critical |
| F-02 | Publicly Accessible Database Backup | High | Critical | Critical |
| F-03 | Confidential Patient Laboratory Report Exposure | High | High | High |

### Risk Rating Methodology

Risk ratings were assigned by considering the likelihood of successful exploitation and the potential impact on the confidentiality, integrity and availability of information.

- **Critical:** Vulnerabilities that enable serious unauthorised access or exposure of highly sensitive information.
- **High:** Vulnerabilities that could result in significant information disclosure or compromise.
- **Medium:** Vulnerabilities with a moderate security impact or more restrictive exploitation conditions.
- **Low:** Vulnerabilities with limited security consequences.

# 6. Conclusion and Recommendations

## 6.1 Conclusion

The penetration-testing assessment of Mediroza General Hospital identified significant security weaknesses within its web infrastructure and patient information systems.

The assessment successfully demonstrated an SQL injection vulnerability in the patient login mechanism, which allowed authentication bypass and access to the restricted patient portal. Three encrypted laboratory reports were retrieved and their passwords successfully recovered.

Additionally, a publicly accessible database backup was discovered under the `/old/` directory. Analysis of the backup revealed 30 employee records containing salary information and 10 shareholder records containing ownership information.

The findings demonstrate weaknesses in authentication, database security, access control and the protection of sensitive information. The most significant risks identified were the SQL injection vulnerability and the public exposure of the database backup, both of which could facilitate unauthorised access to confidential information.

Overall, the assessment demonstrates the importance of implementing stronger security controls to protect the confidentiality, integrity and availability of organisational information.

## Recommendations

The following corrective measures are recommended:

**1. Prevent SQL Injection**
- Implement prepared statements and parameterised SQL queries.
- Avoid constructing database queries through direct concatenation of user input.
- Conduct regular code reviews and security testing of authentication mechanisms.

**2. Strengthen Authentication and Session Management**
- Implement secure authentication procedures.
- Use generic login error messages to prevent username enumeration.
- Regenerate session identifiers after successful authentication.
- Configure session cookies with Secure, HttpOnly and appropriate SameSite attributes.
- Introduce rate limiting and account lockout protections where appropriate.

**3. Secure Database Backups**
- Immediately remove database backups from publicly accessible web directories.
- Store backups in restricted locations outside the web root.
- Apply appropriate file permissions and encryption to backup files.
- Regularly audit backup storage locations for accidental exposure.

**4. Protect Confidential Patient Documents**
- Store laboratory reports outside publicly accessible directories.
- Enforce server-side authentication and authorisation for every document download.
- Ensure that users can only access records they are authorised to view.
- Implement secure document storage and controlled download mechanisms.

**5. Improve Server Configuration**
- Disable public directory indexing.
- Prevent PHP and database error messages from being displayed to visitors.
- Apply security updates to the web server, PHP environment and database software.
- Review HTTP security headers and session cookie configurations.

**6. Conduct Regular Security Assessments**
- Perform periodic vulnerability assessments and penetration tests.
- Monitor server logs for suspicious authentication attempts and unusual access patterns.
- Review access permissions and database privileges regularly.
- Conduct follow-up testing to verify that identified vulnerabilities have been successfully remediated.

## Final Statement

The assessment highlights how weaknesses in web application security and server configuration can expose sensitive organisational information. Addressing the identified vulnerabilities should be treated as a priority, particularly the SQL injection vulnerability and publicly accessible database backup.

Implementing the recommended security controls and conducting regular security assessments will help strengthen the organisation's security posture and reduce the likelihood of future information exposure.

## Lessons Learnt

Through the Mediroza General Hospital penetration-testing assessment, I gained practical experience in identifying, analysing and exploiting web application security vulnerabilities. I learnt the importance of conducting reconnaissance before attempting exploitation, using tools such as Kali Linux, curl, DirBuster, Burp Suite and Wireshark to inspect web applications, identify exposed directories and analyse network traffic. I developed a better understanding of SQL injection, username enumeration and authentication bypass, particularly how poorly handled user input can compromise database security and allow unauthorised access to restricted resources. I also gained experience analysing publicly exposed SQL backups, interpreting employee salary and shareholder records, and recovering passwords protecting encrypted PDF documents. Furthermore, I learnt how to assess vulnerabilities according to their likelihood and potential impact, preserve evidence of exploitation, assign risk ratings and recommend appropriate security measures. Overall, the project strengthened my technical problem-solving, analytical and documentation skills while demonstrating the importance of secure authentication, proper access control, database protection and the confidentiality of sensitive organisational information.

## Challenges and Weaknesses Encountered

One of my main weaknesses during this project was time management. I spent considerable time on reconnaissance and exploring different tools before focusing on the vulnerabilities that were most relevant to the project objectives. At times, I also struggled to interpret certain tool outputs and determine which findings were genuine vulnerabilities and which were false positives. My limited practical experience with some penetration-testing tools meant that I occasionally needed additional time to understand their configurations and outputs. Furthermore, I initially found it challenging to coordinate the different stages of the assessment, particularly moving from reconnaissance to exploitation, password recovery and documentation. I also spent more time than anticipated troubleshooting certain approaches that did not produce useful results. This experience taught me the importance of prioritising tasks according to the project objectives, setting time limits for individual activities, understanding the purpose of each tool before using it and documenting findings as soon as they are confirmed. In future assessments, I intend to improve my time management, strengthen my familiarity with penetration-testing tools and adopt a more structured approach to ensure that I complete each milestone efficiently.
