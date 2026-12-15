# OWASP Juice Shop — Security Test Checklist

## 1. Project Information

| Field | Details |
|---|---|
| Project Name | OWASP Juice Shop Security Testing |
| Application | OWASP Juice Shop |
| Application URL | http://localhost:3000 |
| Testing Type | Web Application Security Testing |
| Testing Environment | Windows 11, Docker, Google Chrome |
| Testing Approach | Manual Security Testing |
| Total Test Cases | 15 |

## 2. Security Test Cases

### SEC-001: SQL Injection on Login

- **Scenario:** Verify whether the login form is vulnerable to SQL Injection.
- **Preconditions:** Juice Shop application is running.
- **Steps to Execute:**
  1. Open the Juice Shop login page.
  2. Enter `' OR 1=1--` in the email field.
  3. Enter any password in the password field.
  4. Click the Login button.
  5. Observe the authentication result.
- **Expected Result:** The application should reject invalid credentials and prevent unauthorized authentication.
- **Actual Result:** The application successfully logged in as the administrator account.
- **Status:** FAILED

### SEC-002: Cross-Site Scripting (XSS) in Search Field

- **Scenario:** Verify whether the search field is vulnerable to reflected Cross-Site Scripting.
- **Preconditions:** Juice Shop homepage is accessible.
- **Steps to Execute:**
  1. Open the Juice Shop homepage.
  2. Locate the product search field.
  3. Enter `<script>alert('XSS')</script>`.
  4. Press Enter.
  5. Observe whether a JavaScript alert appears.
- **Expected Result:** The application should safely handle user input without executing unwanted JavaScript.
- **Actual Result:** No alert popup appeared, and the search returned no results.
- **Status:** INCONCLUSIVE

### SEC-003: Unauthorized Administrator Access

- **Scenario:** Verify whether a normal registered user can access administrator-only functionality.
- **Preconditions:** A normal registered user account is available.
- **Steps to Execute:**
  1. Log in using a normal registered user account.
  2. Navigate to the administration page.
  3. Attempt to access administrator functionality.
  4. Observe whether restricted information or functionality is accessible.
- **Expected Result:** Normal users should not be allowed to access administrator-only functionality.
- **Actual Result:** Administrator functionality was reportedly accessible using a normal user account.
- **Status:** FAILED

### SEC-004: Weak Password Acceptance During Registration

- **Scenario:** Verify whether the registration form accepts weak passwords.
- **Preconditions:** Registration page is accessible.
- **Steps to Execute:**
  1. Open the registration page.
  2. Enter valid registration information.
  3. Enter `12345` in the password field.
  4. Enter `12345` in the password confirmation field.
  5. Complete the remaining required fields.
  6. Click Register.
  7. Observe whether registration succeeds.
- **Expected Result:** The application should enforce its defined password-strength policy and reject passwords that do not meet its requirements.
- **Actual Result:** The application successfully registered a user with a weak password.
- **Status:** FAILED

### SEC-005: Session Management After Logout

- **Scenario:** Verify whether authenticated user information remains accessible after logout.
- **Preconditions:** A registered user account is available.
- **Steps to Execute:**
  1. Log in using a registered account.
  2. Open the user profile page.
  3. Log out of the application.
  4. Press the browser Back button.
  5. Refresh the page using Ctrl + R.
  6. Check whether protected account information is accessible.
- **Expected Result:** Protected account information should remain inaccessible after logout, including after refreshing the page.
- **Actual Result:** Protected account information remained inaccessible after logout and refresh.
- **Status:** PASSED

### SEC-006: Login with Empty Fields

- **Scenario:** Verify whether the login form handles empty email and password fields correctly.
- **Preconditions:** Login page is accessible.
- **Steps to Execute:**
  1. Open the login page.
  2. Leave the email field empty.
  3. Leave the password field empty.
  4. Click Login.
  5. Observe the validation response.
- **Expected Result:** The application should prevent login and display appropriate validation messages for required fields.
- **Actual Result:** Login was prevented, and a validation message was displayed.
- **Status:** PASSED

### SEC-007: Login with Invalid Credentials

- **Scenario:** Verify whether the application rejects invalid login credentials.
- **Preconditions:** Login page is accessible.
- **Steps to Execute:**
  1. Open the login page.
  2. Enter an invalid email address.
  3. Enter an incorrect password.
  4. Click Login.
  5. Observe the authentication response.
- **Expected Result:** The application should reject invalid credentials and prevent unauthorized login.
- **Actual Result:** The application displayed an invalid email or password message and denied login.
- **Status:** PASSED

### SEC-008: Password Field Masking

- **Scenario:** Verify whether passwords are masked when entered into the login form.
- **Preconditions:** Login page is accessible.
- **Steps to Execute:**
  1. Open the login page.
  2. Click the password field.
  3. Enter a test password.
  4. Observe how the password characters are displayed.
- **Expected Result:** Password characters should be masked by default to prevent accidental exposure.
- **Actual Result:** Password characters were masked by default.
- **Status:** PASSED

### SEC-009: Direct Access to Administration Page

- **Scenario:** Verify whether unauthenticated users can access the administration page directly.
- **Preconditions:** Juice Shop application is accessible.
- **Steps to Execute:**
  1. Log out of the application.
  2. Open a fresh browser session.
  3. Navigate directly to `http://localhost:3000/#/administration`.
  4. Observe whether the administration page loads.
  5. Check whether administrator-only functionality is accessible.
- **Expected Result:** Unauthenticated users should not be able to access administrator-only functionality.
- **Actual Result:** Administrator privileges were reportedly accessible. However, the authentication state during this observation needs to be verified.
- **Status:** REQUIRES RETEST

### SEC-010: URL Parameter Manipulation (IDOR)

- **Scenario:** Verify whether a user can access another user's private basket by manipulating a resource identifier.
- **Preconditions:** Two registered test accounts (User A and User B) are available.
- **Steps to Execute:**
  1. Log in using User A's account.
  2. Add a product to User A's basket.
  3. Open Chrome Developer Tools.
  4. Navigate to the Network tab and select Fetch/XHR.
  5. Identify the basket-related request and its resource ID.
  6. Log in using User B's account and identify User B's basket.
  7. Repeat the relevant request as User A using User B's basket ID.
  8. Inspect the response and verify whether User B's private basket information is accessible.
- **Expected Result:** User A should not be able to access User B's private basket. The application should deny unauthorized access.
- **Actual Result:** The application denied access to User B's basket.
- **Status:** PASSED

### SEC-011: Stored Cross-Site Scripting (XSS)

- **Scenario:** Verify whether the application safely handles stored user-generated input.
- **Preconditions:** An input field that supports saving user-generated content is available.
- **Steps to Execute:**
  1. Open a feature that allows users to submit or save content.
  2. Enter a harmless XSS test payload.
  3. Submit or save the content.
  4. Reopen the saved content.
  5. Observe whether JavaScript executes.
- **Expected Result:** The application should safely encode user-generated content and prevent unwanted JavaScript execution.
- **Actual Result:** JavaScript execution was not observed.
- **Status:** INCONCLUSIVE

### SEC-012: Special Character Input Validation

- **Scenario:** Verify whether application input fields safely handle special characters.
- **Preconditions:** Registration or login form is accessible.
- **Steps to Execute:**
  1. Open the registration or login page.
  2. Enter special characters into the available input fields.
  3. Submit the form.
  4. Observe the application's response.
  5. Check for unexpected errors or application crashes.
- **Expected Result:** The application should validate and safely handle special characters without unexpected errors.
- **Actual Result:** No unexpected errors were observed, and the input was handled without apparent issues.
- **Status:** PASSED

### SEC-013: Unauthorized Access to Another User's Data

- **Scenario:** Verify whether one user can access another user's private information.
- **Preconditions:** Two registered test accounts are available.
- **Steps to Execute:**
  1. Log in using User A's account.
  2. Identify a private resource belonging to User B.
  3. Attempt to access that resource while authenticated as User A.
  4. Inspect the application's response.
  5. Verify whether User B's private information is exposed.
- **Expected Result:** User A should not be able to access User B's private information without authorization.
- **Actual Result:** Access to User B's basket was denied. A separate private resource still needs to be tested.
- **Status:** REQUIRES ADDITIONAL TESTING

### SEC-014: Session Management After Browser Restart

- **Scenario:** Verify whether authentication sessions behave correctly after closing and reopening the browser.
- **Preconditions:** A registered user account is available.
- **Steps to Execute:**
  1. Log in using a registered account.
  2. Close the browser completely.
  3. Reopen the browser.
  4. Navigate to the Juice Shop application.
  5. Check whether the user remains authenticated.
  6. Verify whether the behavior matches the application's intended session policy.
- **Expected Result:** Authentication should follow the application's documented session policy, and expired or invalid sessions should not provide unauthorized access.
- **Actual Result:** Not tested yet.
- **Status:** NOT TESTED

### SEC-015: Sensitive Information Exposure

- **Scenario:** Verify whether sensitive information is exposed through browser storage or application responses.
- **Preconditions:** Juice Shop application is accessible.
- **Steps to Execute:**
  1. Log in using a test account.
  2. Open Chrome Developer Tools.
  3. Navigate to the Application tab.
  4. Inspect Local Storage, Session Storage, and relevant cookies.
  5. Open the Network tab.
  6. Inspect relevant application responses.
  7. Check for exposed passwords, authentication tokens, or unnecessary sensitive personal information.
- **Expected Result:** Passwords and sensitive personal information should not be unnecessarily exposed or stored insecurely. Authentication tokens should be appropriately protected.
- **Actual Result:** No exposed sensitive information was reported in the inspected application data. Further verification of token storage and protection is recommended.
- **Status:** REQUIRES VERIFICATION

## 3. Test Execution Summary

| Status | Number of Test Cases |
|---|---:|
| PASSED | 6 |
| FAILED | 3 |
| INCONCLUSIVE | 2 |
| REQUIRES RETEST / ADDITIONAL TESTING / VERIFICATION | 3 |
| NOT TESTED | 1 |
| **TOTAL** | **15** |

## 4. Security Testing Recommendations

1. **SQL Injection:** Use parameterized queries and secure database access methods.
2. **Cross-Site Scripting:** Apply appropriate input handling and output encoding.
3. **Broken Access Control:** Enforce server-side authorization checks for restricted resources.
4. **Password Security:** Enforce a reasonable password-strength policy.
5. **Session Management:** Invalidate sessions after logout and protect session tokens.
6. **Input Validation:** Validate and safely process all user-supplied input.
7. **Sensitive Information:** Prevent unnecessary exposure of passwords, tokens, and private information.
8. **Authorization Testing:** Verify that users can access only the resources and functionality permitted to their roles.

## 5. Evidence and Screenshots

Screenshots should be stored in the `Evidence` folder to support the executed test cases.

```text
Security-Testing/
│
├── Security-Test-Checklist.md
├── JuiceShop-Security-Test-Results.md
│
└── screenshots/
    ├── SEC-001.png
    ├── SEC-002.png
    ├── SEC-003.png
```

## 6. Final Conclusion

A total of 15 security test cases were documented for OWASP Juice Shop.

The testing covered SQL Injection, Cross-Site Scripting, Broken Access Control, password security, authentication, session management, URL parameter manipulation, input validation, and sensitive information exposure.

The initial testing identified potential security weaknesses, particularly in SQL Injection, administrator access control, and weak password acceptance.

Some tests require additional verification before their security behavior can be confirmed.

This practical exercise provided hands-on experience with manual web application security testing, identifying potential vulnerabilities, evaluating application responses, and documenting security findings professionally.

**Testing Note:** OWASP Juice Shop is an intentionally vulnerable application designed for security education and practice. All tests were intended for the local training environment.