# Login Demo – Manual QA Test Project

## Project Overview
This is a sample manual testing project for a web application's login functionality. It demonstrates test analysis, test-case design, positive and negative testing, boundary testing, and defect reporting.

> **Note:** This is a practice portfolio project. It does not represent testing performed for a real client or production application.

## Scope
- Login with valid credentials
- Login with invalid username or password
- Required-field validation
- Password masking and show/hide behaviour (if available)
- Remember-me behaviour (if available)
- Forgot-password navigation (if available)
- Keyboard navigation and basic accessibility checks
- Session and logout behaviour (if available)

## Test Approach
1. Review the expected login requirements and identify test conditions.
2. Prepare positive, negative, boundary, and usability test cases.
3. Execute the cases against a suitable demo application when available.
4. Record actual results and attach evidence.
5. Log reproducible defects with steps, expected result, actual result, severity, and priority.
6. Retest fixes and perform regression checks.

## Test Scenarios
| ID | Scenario | Expected Result |
|---|---|---|
| LOGIN-001 | Submit valid username and password | User is authenticated and reaches the expected landing page |
| LOGIN-002 | Submit an incorrect password | Login is rejected with a clear, safe error message |
| LOGIN-003 | Submit an unregistered username | Login is rejected without exposing sensitive account information |
| LOGIN-004 | Leave username empty | Required-field validation is displayed |
| LOGIN-005 | Leave password empty | Required-field validation is displayed |
| LOGIN-006 | Leave both fields empty | Required-field validation is displayed for both fields |
| LOGIN-007 | Enter leading/trailing spaces | Input is handled according to the documented requirements |
| LOGIN-008 | Toggle password visibility | Password visibility changes correctly, if the control exists |
| LOGIN-009 | Navigate using keyboard only | Controls are reachable and usable in a logical order |
| LOGIN-010 | Use the logout function after login | Session ends and protected pages are no longer accessible |

## Test Data
Use only non-sensitive dummy credentials supplied by the demo application. Never commit real usernames, passwords, tokens, or personal data to this repository.

## Execution Results
Execution status is **Not Run** until the cases have been executed against a named test environment. Update results with:
- Environment / browser / device
- Test date
- Pass / Fail / Blocked status
- Evidence or defect reference

## Defect Reporting
Use the repository's [Bug Report Template](../../templates/bug-report-template.md) to document any issue found. Include clear reproduction steps and expected versus actual results.

## Related Files
- [Login test cases](test-cases.csv)
- [Bug report template](../../templates/bug-report-template.md)
- [Portfolio home](../../README.md)

## Skills Demonstrated
Manual test design · Functional testing · Negative testing · Boundary-value analysis · Usability checks · Defect documentation · Regression testing
