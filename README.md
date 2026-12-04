# Web Application & API Penetration Test

**Digital Egypt Pioneers Initiative (DEPI) - Graduation Project**

**Track:** Vulnerability Analyst / Penetration Tester  
**Supervised by:** Eng/ Omar Elmasry  
**Group:** GHR5_ISS3_S1 – Vuln/Pen Test  
**Project:** Web Application & API Penetration Test (OWASP Juice Shop)

---

## Project Infographic

![Project Infographic](./Assets/Infographic.jpeg)

---

## Overview

A black-box web application and API penetration testing engagement conducted against OWASP Juice Shop, an intentionally vulnerable, legally authorized web application. The assessment covers application mapping and test planning, input-based vulnerabilities, authentication/session/access control and API testing, and comprehensive security reporting with actionable remediation.

**Target Application:** OWASP Juice Shop (`https://preview.owasp-juice.shop` / Local deployment)

> All testing is conducted exclusively on an intentionally vulnerable application in a controlled environment for educational and training purposes. No real-world systems are targeted.

---

## Team

| #   | Name                                | Role / Focus                   | GitHub                                                      |
| --- | ----------------------------------- | ------------------------------ | ----------------------------------------------------------- |
| 1   | Muhammad Saleh Fetouh Elsayad       | Team Lead / Reporting          | [elsayadm901-1211](https://github.com/elsayadm901-1211)     |
| 2   | Abdallah Muhammad Elsayed Elkorashy | Input-Based Vulnerabilities    | [abdallahelkorashy](https://github.com/abdallahelkorashy)   |
| 3   | Omar Elbakry Yehia Elbakry          | Auth, Session & Access Control | [Omar-Elbakry-Yehia](https://github.com/Omar-Elbakry-Yehia) |
| 4   | Mazen Nabil Muhammad Alrasi         | API Testing & Retest           | [mazenalrasi1](https://github.com/mazenalrasi1)             |

---

## Assessment Sections & Deliverables

| Section | Focus                               | Main Deliverables                                                                                                      |
| ------- | ----------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| 1       | Introduction & Executive Overview   | Scope, OWASP Top 10 methodology, CVSS v3.1 severity classification, and summary of 16 findings (3 Critical, 4 High, 6 Medium, 3 Low) |
| 2       | Application Mapping & Test Planning | SPA architecture map, request/response analysis, JWT session flow, and 6-module verification test plan                 |
| 3       | Input-Based Vulnerabilities         | PoCs, payloads, HTTP evidence, impact, and remediation for 8 input flaws (SQLi, Reflected/Stored XSS, CSRF, File Upload, Null Byte FTP, Race Condition) |
| 4       | Auth, Session, Access Control & API | PoCs, HTTP evidence, impact, and remediation for 8 auth/API flaws (Unsigned JWT, IDOR, `main.js` Secrets, OSINT, Rate Limit, Business Logic, Password Reset, CAPTCHA Bypass) |

---

## Repository Structure

```text
web-api-pentest-project/
├── assets/
│   └── infographic.png
├── 1-introduction/
├── 2-application-mapping-and-test-plan/
├── 3-input-based-vulnerabilities/
└── 4-auth-session-access-control-api/
