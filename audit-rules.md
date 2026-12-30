# Pre-Payroll Validation Rules (Read-Only Specification)

This document lists the checks applied to synthetic attendance, overtime, and contract exports. Executable scripts and threshold parameters remain private.

## Check Matrix

| Rule ID | Input Scope | Condition Checked | Assigned Flag | Business Action |
| :--- | :--- | :--- | :--- | :--- |
| P-01 | Badge punch logs | Clock-in event without a matching clock-out within the shift window | MISSING_CLOCK_OUT | Request supervisor confirmation before cutoff |
| P-02 | Paired shift intervals | Two recorded shifts overlap for the same employee_id and date | OVERLAPPING_SHIFT | Keep verified interval and remove duplicate span |
| P-03 | Badge OT vs. manual sheet | Identical employee, date, and overtime block present in both sources | DUPLICATE_OVERTIME | Deduplicate overtime hours before pay export |
| P-04 | Timesheet vs. contract history | Applied hourly rate differs from rate effective on work_date | CONTRACT_RATE_MISMATCH | Re-rate row using active contract version |
| P-05 | Aggregated employee period | Daily or weekly total exceeds configured contract cap | HOURS_CAP_EXCEEDED | Route exception to HR compliance review |
