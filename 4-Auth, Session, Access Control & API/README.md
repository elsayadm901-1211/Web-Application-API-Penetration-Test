# 4. Auth, Session, Access Control & API

Eight authentication, session, authorisation and API findings, each with its severity, affected URL and fix.

### 4.1 Vulnerable Component (Unsigned JWT)
**Severity:** Critical
**URL:** https://preview.owasp-juice.shop/rest/user/whoami

**Impact:** An attacker can forge JWTs and impersonate any user, including administrative or non-existing accounts.

**Fix:** Disable support for the none algorithm and strictly enforce strong signing algorithms such as RS256 or HS256. Always verify the JWT signature on the server side before trusting any claims.

### 4.2 IDOR - View Basket
**Severity:** Medium
**URL:** https://preview.owasp-juice.shop/#/basket

**Impact:** Disclosure of another customer's basket contents, quantities, and internal identifiers. Exposure of user-linked information that may support further account enumeration or targeted attacks.

**Fix:** Derive the active basket identifier from the authenticated session or JWT instead of accepting it from the client. Enforce object-level authorization on every read operation: verify that basket.

### 4.3 Information Disclosure — Hidden Routes in main.js
**Severity:** Medium
**URL:** https://preview.owasp-juice.shop/#/

**Impact:** Unauthorized Access: Attackers can use the exposed credentials to log into the application and access the account’s data. Privilege Escalation: If the account is privileged, this could lead to broader system compromise.

**Fix:** Remove all hardcoded credentials and secrets from client-side code (JavaScript, HTML, etc.). Perform authentication and credential verification exclusively on the server side.

### 4.4 Credential Disclosure (Login MC SafeSearch Account)
**Severity:** Medium
**URL:** https://preview.owaspjuice.shop/#/search?q=OWASP%20Juice%20Shop%20Temporary%20Tatt

**Impact:** Full account takeover – unauthorized access to the victim’s account using legitimate credentials Identity impersonation – the attacker can act as the user within the application Exposure of sensitive account data – order history,…

**Fix:** Enforce strong password policies that reject predictable patterns (dictionary words, common letter-to-number substitutions). Implement Multi-Factor Authentication (MFA) on all user accounts.

### 4.5 Rate Limit (Broken Authentication)
**Severity:** High
**URL:** https://preview.owasp-juice.shop/#/login

**Impact:** Account Takeover (ATO): An attacker can systematically guess a victim’s password, or test leaked credentials from other breaches (credential stuffing), until a valid combination is found.

**Fix:** Implement Request Throttling: Restrict the number of login attempts allowed per IP address and/or per account (e.g., a maximum of 5 attempts per 15 minutes).

### 4.6 Broken Business Logic
**Severity:** Medium
**URL:** https://preview.owasp-juice.shop/#/basket

**Impact:** An attacker can manipulate the basket to produce a negative total price, potentially resulting in free products or an unintended refund/credit if this value reaches payment processing.

**Fix:** Enforce strict server-side validation on the quantity field for any basket or order update: it must be a positive integer within a sensible minimum and maximum (e.g., 1–100 per item).

### 4.7 Insecure Password Reset — Security Question Leaked
**Severity:** High
**URL:** https://preview.owasp-juice.shop/#/forgot-password

**Impact:** Full account takeover – attacker gains complete control of Jim’s account via a legitimate password reset No authentication bypass required – the attack uses the application’s own “forgot password” flow, making it harder to detect…

**Fix:** Remove security questions entirely as an identity verification method. Avoid allowing hints or personal details to be inferred from user-generated content (e.g., product reviews).

### 4.8 Broken Anti Automation (CAPTCHA Bypass)
**Severity:** Low
**URL:** https://preview.owasp-juice.shop/#/contact

**Impact:** Anti-automation bypass: One solved CAPTCHA allows unlimited parallel submissions. Spam and data pollution: The feedback database can be flooded with junk entries. Rating manipulation: Bulk submissions can skew customer ratings.

**Fix:** Make CAPTCHA verification and invalidation atomic (e.g., DELETE ... RETURNING, Redis GETDEL, or a lock on captchaId).
