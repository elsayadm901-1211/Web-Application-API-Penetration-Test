# 1. Introduction

## 1.1 About the Application

OWASP Juice Shop is an open-source, deliberately insecure web application built for security training, penetration-testing practice and Capture the Flag competitions. It is built with Node.js and Angular, simulates an online juice store, and contains over 100 hacking challenges covering the OWASP Top Ten.

## 1.2 Description

Juice Shop commissioned DEPI to perform a security evaluation of its infrastructure, aligned with current industry standards. The assessment covered a full web application penetration test in four phases:

- **Planning:** understanding objectives, defining testing boundaries and procedures.
- **Reconnaissance & Analysis:** scanning, enumeration and analysis to find potential weaknesses.
- **Exploitation:** actively testing and exploiting discovered weaknesses to verify impact.
- **Reporting:** compiling confirmed vulnerabilities, unsuccessful attempts and observations on the overall security posture.

## 1.3 Assessment Overview

The test was carried out as a Black Box assessment, approaching the application as an external attacker with no prior knowledge of the internal systems. Testing used manual techniques and Burp Suite to identify SQL Injection, Cross-Site Scripting, broken access control and weak authentication.

## 1.4 Executive Overview

The goal was to identify and test common web application vulnerabilities in a controlled environment. Several critical and high-severity issues were found across authentication, injection flaws, broken access control and security misconfigurations, all aligned with the OWASP Top 10.

Vulnerability categories identified: Cross-Site Scripting (XSS), SQL Injection (SQLi), broken access control, sensitive data exposure, improper input validation, broken authentication, vulnerable component and broken anti-automation.

## 1.5 Severity Classification

| Severity | CVSS v3.1 | Description |
|---|---|---|
| Low | 0.1 – 3.9 | Minor vulnerabilities with very limited impact. |
| Medium | 4.0 – 6.9 | Moderate risk; may allow limited access or disruption. |
| High | 7.0 – 8.9 | Serious flaws enabling data breaches or system compromise. |
| Critical | 9.0 – 10.0 | Remote, unauthenticated takeover or mass data theft. |

Findings by severity: **3 Critical · 4 High · 6 Medium · 3 Low**

## 1.6 Vulnerability Overview

| Vulnerability | Severity | Impact |
|---|---|---|
| SQL Injection – In-Band SQLi (Authentication Bypass) | Critical | Unauthorized admin access |
| SQL Injection – UNION-based | Critical | Full data extraction |
| Vulnerable Component (Unsigned JWT) | Critical | Forged tokens and user impersonation |
| Stored XSS | High | Script execution in admin's browser |
| Restricted FTP File Access via Null Byte | High | Exposure of confidential files and customer order data |
| Insecure Password Reset — Security Question Leaked | High | Full account takeover via password reset |
| Rate Limit (Broken Authentication) | High | Admin account takeover via brute-force |
| Reflected XSS | Medium | Malicious script execution via a crafted link |
| Cross-Site Request Forgery (CSRF) | Medium | Unauthorized profile changes on behalf of the victim |
| IDOR - View Basket | Medium | Viewing other users' basket contents |
| Broken Business Logic | Medium | Negative basket total (free products or credit) |
| Information Disclosure — Hidden Routes in main.js | Medium | Login with exposed testing account |
| Credential Disclosure (Login MC SafeSearch Account) | Medium | Account takeover via OSINT-derived password |
| Unrestricted File Upload (Size & Type Bypass) | Low | Bypass of client-side file type restriction |
| Race Condition in "Like Review" Functionality | Low | Inflating like counts beyond the limit |
| Broken Anti Automation (CAPTCHA Bypass) | Low | Bulk feedback spam using one CAPTCHA |

## 1.7 Scope

- **Target:** OWASP Juice Shop (local deployment)
- **URL:** https://preview.owasp-juice.shop
- **Testing type:** Black-box / Manual
- **Allowed techniques:** Web vulnerability scanning, manual exploitation, injection attacks, enumeration
- **Tools:** Burp Suite Community, Dirsearch, Browser Developer Tools

## 1.8 Methodology

Testing followed the OWASP Top 10 guidelines, using manual testing and fuzzing across five steps: reconnaissance, enumeration of inputs and hidden functionality, vulnerability testing, exploitation to validate findings, and reporting with recommendations.
