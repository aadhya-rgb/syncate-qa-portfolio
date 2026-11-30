# Test Plan - Syncate

## 1. Introduction
This test plan describes the manual testing of Syncate. Syncate records menstrual cycles and symptoms and predicts upcoming periods. The highest-risk area is the date and cycle calculation logic, so the test cases concentrate on boundaries: cycle length limits, month and year boundaries, and leap years.

## 2. Scope
### In scope
- Profile setup and cycle settings
- Period and symptom logging (create, edit, delete)
- Next-period prediction and average cycle calculation
- Reminders
- History and statistics
- Input validation (dates, cycle length, empty and invalid values)
### Out of scope
- Automation testing (planned as future work)
- Load testing beyond basic JMeter checks
- Testing on iOS / other platforms not listed under Environment

## 3. Test Approach
- Manual functional testing based on the requirements and user flows
- Test design techniques: equivalence partitioning, boundary value analysis, error guessing
- Positive and negative test cases for every major flow
- Defect reporting with severity, priority, steps to reproduce, expected vs actual results
- Regression: re-running the failed and fixed cases after each fix

## 4. Entry and Exit Criteria
Entry: build available, main flows functional, test data prepared.
Exit: all High priority cases executed, no open Critical defects, Major defects documented with workarounds or fixes.

## 5. Test Deliverables
- Test_Plan (this document)
- Test_Cases.xlsx
- Bug_Reports.xlsx
- Test_Execution_Report.xlsx
- Postman_Collection.json (API checks, where the product has an API)

## 6. Environment
Android phone, Syncate app (current build), test accounts with prepared cycle histories (regular 28-day, irregular, and leap-year scenarios).

## 7. Risks
- Date and boundary logic can hide defects that only appear on specific dates (month ends, leap years)
- Fixes can break related flows, so regression cases are re-run after every fix
