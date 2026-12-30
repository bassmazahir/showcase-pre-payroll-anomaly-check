# Pre-Payroll Attendance & Timesheet Anomaly Check

Read-only portfolio case study (synthetic data): Validates badge clock-ins, approved shift rosters, overtime claims, and employee contract rates using Google Colab (Python + DuckDB SQL).

> Access note: Source notebooks, transformation queries, and threshold parameters are intentionally excluded from this public repository. Reviewers can inspect the design, validation logic, and synthetic before/after evidence below.

## 1. Business Problem

Monthly payroll files are often consolidated under tight deadlines from badge exports and manual supervisor sheets. Three recurring defects create costly payroll corrections:

- Missing clock-outs: open shifts get exported with default hours or zero paid time.
- Overlapping or duplicate overtime: the same extra hours appear in both the badge log and a manual approval sheet.
- Contract-rate mismatches: shift premiums or hourly rates do not match the active contract version for that date.

## 2. Conceptual Workflow

1. Raw intake: load four synthetic CSV exports (badge punches, shift schedule, overtime sheet, contract rates) into isolated DuckDB staging tables without altering source keys or timestamps.
2. Shift & contract alignment: pair clock-in and clock-out events in chronological order, normalize durations to decimal hours, and join each shift to the contract rate active on that work date.
3. Exception tagging: flag unpaired punches, overlapping shifts, duplicate overtime claims, and rate mismatches before payroll aggregation.
4. Decision view: publish one pre-payroll exception table by employee, department, and pay code.

## 3. Sample Before / After Evidence (Synthetic Data)

| Record ID | Raw Hours | Naive Status | Defect Isolated | Validated Hours | Audit Flag |
| :--- | ---: | :--- | :--- | ---: | :--- |
| PAY-3012 | 0.00 h | Unpaired punch | Clock-in recorded at 08:02 with missing clock-out | Pending review | MISSING_CLOCK_OUT |
| PAY-3027 | 4.00 h OT | Approved overtime | Same 2.00 h overtime logged in badge export and manual sheet | 2.00 h OT | DUPLICATE_OVERTIME |
| PAY-3039 | 8.00 h | Ready for payroll | Applied prior contract rate instead of rate effective this month | 8.00 h (re-rated) | CONTRACT_RATE_MISMATCH |

## 4. Operational Decision Enabled

HR and payroll teams can resolve only the flagged rows before sending the final file to the payroll provider, avoiding retroactive adjustments in the following month.

## 5. Repository Contents

- README.md — case overview, synthetic before/after evidence, and business decision enabled.
- audit-rules.md — read-only validation matrix (P-01 to P-05).
- logic-preview.sql — selected non-runnable DuckDB SQL excerpt.
