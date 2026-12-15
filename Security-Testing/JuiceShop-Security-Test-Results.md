# OWASP Juice Shop — Security Testing Report

## 1. Project Information

- **Application:** OWASP Juice Shop
- **Testing Type:** Web Application Security Testing
- **Testing Environment:** Windows + Docker
- **Application URL:** http://localhost:3001
- **Testing Scope:** Authentication, Input Validation, Access Control, Password Security, Session Management

## 2. Test Execution Summary

| Test ID | Security Test | Status |
|---|---|---|
| SEC-001 | SQL Injection | FAILED |
| SEC-002 | Cross-Site Scripting (XSS) | PASS |
| SEC-003 | Broken Access Control | FAILED |
| SEC-004 | Weak Password | FAILED |
| SEC-005 | Session Management | PASSED |

## 3. Detailed Test Results

### SEC-001: SQL Injection

**Status:** FAILED

**Test Objective:** Verify whether the login form is vulnerable to SQL injection.

**Test Input:**
- Email: `' OR 1=1--`
- Password: `anything123`

**Expected Result:** The application should reject invalid credentials and prevent unauthorized authentication.

**Actual Result:** The application logged in as the administrator account.

**Impact:** An attacker may bypass authentication and gain unauthorized administrator access.

**Severity:** Critical (preliminary; subject to impact validation).

**OWASP Category:** A03 – Injection.

---

### SEC-002: Cross-Site Scripting (XSS)

**Status:** PASS

**Test Objective:** Verify whether the search field executes malicious JavaScript.

**Test Input:**
`<script>alert('XSS Test')</script>`

**Expected Result:** The application should safely handle user input without executing unwanted JavaScript.

**Actual Result:** No alert popup appeared. The search returned no results.

**Conclusion:** No XSS execution was observed during this test. 

**OWASP Category:** A03 – Injection.

---

### SEC-003: Broken Access Control

**Status:** FAILED

**Test Objective:** Verify whether a normal registered user can access administrator functionality.

**Steps Performed:**
1. Logged in using a normal registered user account.
2. Opened the administration page.
3. Checked access to administrator functionality.

**Expected Result:** Normal users should not have access to administrator-only functionality.

**Actual Result:** Administrator privileges were reportedly accessible using the normal user account.

**Impact:** Unauthorized users may gain access to restricted administrative functionality.

**Severity:** High (preliminary; depends on the functionality accessible).

**OWASP Category:** A01 – Broken Access Control.

---

### SEC-004: Weak Password Acceptance

**Status:** FAILED

**Test Objective:** Verify whether the registration form accepts weak passwords.

**Test Input:**
- Password: `12345`
- Confirm Password: `12345`

**Expected Result:** The application should enforce its defined password-strength requirements.

**Actual Result:** The application successfully registered a user with a weak password.

**Impact:** Weak passwords can make user accounts easier to compromise through password guessing.

**Severity:** Medium (preliminary).

**OWASP Category:** A07 – Identification and Authentication Failures.

---

### SEC-005: Session Management

**Status:** PASSED

**Test Objective:** Verify whether protected information remains inaccessible after logout.

**Steps Performed:**
1. Logged in using a registered account.
2. Opened the account/profile page.
3. Logged out.
4. Pressed the browser Back button.
5. Refreshed the page.
6. Checked access to protected information.

**Expected Result:** Protected account information should not be accessible after logout.

**Actual Result:** Protected information remained inaccessible after logout and refresh.

**Conclusion:** The application behaved as expected during this session test.

**OWASP Category:** A07 – Identification and Authentication Failures.

## 4. Final Conclusion

Five security test cases were executed against OWASP Juice Shop.

- Three tests identified potential security weaknesses.
- One test did not demonstrate XSS execution and requires further verification.
- One session management test passed.

The testing exercise provided practical experience with SQL Injection, XSS, Broken Access Control, weak password policies, and session management.

## 5. Recommendations

1. Use parameterized queries to prevent SQL injection.
2. Apply proper input handling and output encoding to prevent XSS.
3. Enforce server-side role-based access control.
4. Establish and enforce a reasonable password policy.
5. Invalidate authentication sessions after logout.
6. Perform additional security testing to validate inconclusive findings.


## 6. Screenshot Evidence

Screenshots were captured during security testing to provide visual evidence of the observed results.

SEC-001: SQL Injection — Administrator Login

Image: ![SQL IJECTION](screenshots/SEC-001.png)

Description: Screenshot showing successful administrator login after submitting SQL injection test input.

Result: FAILED



SEC-002: CROSS SITE SCRIPTING (XSS)

Image: ![BROKEN ACCESS CONTROL](screenshots/SEC-002.png)

Description: Script doesnot executes in the search bar and no alert pops .

Result: PASS





SEC-003: Broken Access Control

Image: ![BROKEN ACCESS CONTROL](screenshots/SEC-003.png)

Description: Screenshot showing administrator functionality accessed while logged in as a normal registered user.

Result: FAILED



**Note:** These results are from an intentionally vulnerable local training application and should not be interpreted as findings against a production application.