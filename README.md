# qa-practise
QA practice case - RZD website testing (Manual QA)


This document contains manual QA practice based on testing publicly available functionality of the RZD (Russian Railways) ticket booking system. The purpose is to demonstrate skills in functional testing, test case design, and defect reporting.

Test object: RZD ticket booking and registration system
URL: https://ticket.rzd.ru
Type of testing: Manual functional testing
TEST CHECKLIST
Registration / Login
Registration form is accessible


Required fields are clearly indicated


Email validation behaves as expected


Password validation enforces defined rules


Validation messages are displayed appropriately


Form submission works correctly under valid conditions


Ticket search
Search form loads
Train selection works
Date selection works
No errors on empty input


UI / usability
Page loads without errors
Buttons are clickable
No broken layout on main pages

TEST CASES
Test Case 1: Successful registration with valid data
Precondition: Registration page is open
Steps:
Open registration form
Enter valid email
Enter valid password (meeting requirements)
Enter required personal data
Click “Register”
Expected result:
User is successfully registered and sees confirmation message
Test Case 2: Registration with invalid email format
Steps:
Open registration form
Enter invalid email (e.g. test@@, test.com)
Fill other required fields
Click “Register”
Expected result:
Validation error is shown, registration is blocked
Test Case 3: Registration with empty required fields
Steps:
Open registration form
Leave required fields empty
Click “Register”
Expected result:
System shows validation errors for missing fields
Test Case 4: Password validation check
Steps:
Open registration form
Enter password with valid combination of characters
Click “Register”
Expected result:
Password is accepted if it meets requirements
Test Case 5: Captcha refresh behavior
Steps:
Open registration form
Fill required fields
Go to security code field
Click “refresh code”
Click into input field
Expected result:
Captcha field remains active and allows input

BUG REPORTS

Bug #1 Password validation inconsistency in registration form (issue observed, later resolved)
Type
Previously observed production defect (now not reproducible)
Description
During testing of the registration form on RZD website, an inconsistency was observed between the documented password requirements and system validation rules.
At the time of testing, the password policy stated that a valid password must contain 3 out of 4 character groups, including:
uppercase Latin letters
lowercase Latin letters
digits
special characters (_, .)

However, passwords that did not include _ or . were incorrectly rejected.
Expected result
Password should be accepted if it meets 3 out of 4 required character groups.
Actual result (at time of observation)
System rejected passwords without _ or . special characters despite meeting other requirements.
Current status
Issue is no longer reproducible (assumed fixed).
Impact
Confusion for users
Increased registration failure rate
Mismatch between UI requirements and backend validation logic



BUG #2 Security code (captcha) input field becomes disabled during interaction with refresh flow
Type
UI / state management issue
Description
Security code input field changes state unexpectedly during interaction with refresh functionality.
Steps to reproduce
Open registration form
Start filling in required fields
Navigate to security code field
Click “refresh code”
Click into security code input field
Expected result
Field remains active and allows user input after refresh.
Actual result
Field becomes inactive (greyed out) after clicking into it following refresh action.
In some cases, field temporarily becomes active and then disables again on interaction.
Severity
High
Reproducibility
Intermittent
Notes
Possible frontend state handling issue (focus/blur event conflict or incorrect state reset).
