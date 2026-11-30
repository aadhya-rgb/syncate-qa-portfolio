<p align="center"><img src="banner.png" alt="Syncate QA Portfolio" width="100%"></p>

# Syncate — QA Portfolio

Syncate is my period tracking app, and this is the testing work I did on it. Most of my time went into the prediction maths. A period app that predicts the wrong date is useless, so the test cases lean hard on cycle lengths, month boundaries, and leap years.

## What's in here

- **Test_Plan** — scope, approach, entry and exit criteria, risks
- **Test_Cases.xlsx** — 26 cases, written with equivalence partitioning, boundary value analysis, and error guessing
- **Bug_Reports.xlsx** — 6 defects, each with severity, priority, and steps to reproduce
- **Test_Execution_Report.xlsx** — the results of the documented test cycle
- **Postman_Collection.json** — basic API checks for the profile, prediction, and cycle-log endpoints

## How the cycle went

26 cases run: 21 passed, 4 failed, 1 blocked. The failed cases are tied to the open defects in the bug report file. Defects that got fixed were retested before closing.

## Tools

Jira for defect tracking, Postman for API checks, JMeter for basic performance checks, and Excel for the test documentation.
