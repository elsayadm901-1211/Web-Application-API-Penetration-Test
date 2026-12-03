# 3. Input-Based Vulnerabilities

Eight input-handling findings, each with its severity, affected URL and fix.

### 3.1 SQL Injection – In-Band SQLi (Authentication Bypass)
**Severity:** Critical
**URL:** https://preview.owasp-juice.shop/#/login

**Impact:** Complete authentication bypass — attacker can log in as any user, including administrators, without valid credentials. Full disclosure of all user data accessible after authentication (PII, order history, admin panels).

**Fix:** Use parameterized queries or an ORM with built-in query parameterization for all database access involving user input. Never concatenate or interpolate raw user input into SQL statements.

### 3.2 SQL Injection – UNION-based
**Severity:** Critical
**URL:** https://preview.owasp-juice.shop/#/search?q=

**Impact:** Data Breach & Extraction: Full read access to the database, including tables never exposed through the application’s normal functionality.

**Fix:** Use parameterized queries (prepared statements) for all database access — never concatenate user input into SQL strings.

### 3.3 Reflected XSS in Search Functionality
**Severity:** Medium
**URL:** https://preview.owasp-juice.shop/#/search?q=<iframe

**Impact:** Attacker can run malicious scripts in the victim’s browser just by sending them a link with the payload in the search parameter. Possible theft of session cookies or tokens, leading to account takeover.

**Fix:** Encode or sanitize all user input before displaying it on the page. Use the framework’s built-in safe binding (such as Angular’s default text interpolation) instead of methods that render raw HTML.

### 3.4 Stored XSS via User Registration
**Severity:** High
**URL:** https://preview.owasp-juice.shop/#/register

**Impact:** Any user can inject code that executes automatically in another user’s or an admin’s browser, with no need to trick them into clicking a link.

**Fix:** Validate and sanitize all user input at the point of registration (reject or strip HTML/script tags from fields like email and name).

### 3.5 Cross-Site Request Forgery (CSRF)
**Severity:** Medium
**URL:** https://preview.owasp-juice.shop/profile

**Impact:** An attacker can change profile data of any logged-in user, including privileged accounts such as admin, without their knowledge, beyond the victim visiting a malicious page or link.

**Fix:** Implement anti-CSRF tokens (synchronizer token pattern) on all state-changing requests: generated per session, unpredictable, and validated server-side on every POST/PUT/DELETE.

### 3.6 Unrestricted File Upload (Size & Type Bypass)
**Severity:** Low
**URL:** https://preview.owasp-juice.shop/#/complain

**Impact:** Attackers can bypass the intended file type restriction and upload files of any extension, including potentially executable or malicious files.

**Fix:** Enforce file extension and content-type validation on the server side, not only in client-side JavaScript. Verify the actual file content (e.g.

### 3.7 Restricted FTP File Access via Null Byte
**Severity:** High
**URL:** https://preview.owasp-juice.shop/ftp

**Impact:** Mass disclosure of other customers’ personal order data (products purchased, prices, order IDs) to any unauthenticated visitor — a direct privacy/PII breach affecting potentially hundreds of users.

**Fix:** Disable directory listing on the web server immediately. Move all internal/backup files outside the publicly served directory.

### 3.8 Race Condition in "Like Review" Functionality
**Severity:** Low
**URL:** https://preview.owasp-juice.shop/#/

**Impact:** Integrity of the like/rating system is broken — a single user can inflate like counts arbitrarily. The same race condition pattern, if present in more sensitive operations (e.g.

**Fix:** Enforce the "already liked" check and the like-count update atomically using a database-level unique constraint (e.g.
