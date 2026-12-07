# Loan file quality review

A loan intake file can be held up by a missing signed form, an appraisal date that conflicts with the status, or a file reference used twice. This Excel case study turns those issues into a queue a reviewer can work through.

**Open the [Excel workbook](loan-intake-quality.xlsx).** It runs offline in Excel and uses 80 fictional intake records. It contains no applicant details, real documents, or rules for deciding whether anyone qualifies for a loan.

## What the workbook found

**26 of 80 records (32.5%) need follow-up.** There are 29 flags because a record can have more than one issue. Missing signed forms are the largest group at 10 flags. Two duplicate references create four affected records. Both reconciliation checks on **Summary** are zero.

| Tab | How to use it |
| --- | --- |
| **Summary** | Read the batch counts, checks, and breakdown by issue |
| **Review queue** | Filter **File check** to **Follow up**. Use **First action** to start, and check the other flagged columns before closing the item |
| **Intake** | Find the matching receipt reference. On a practice copy, change the yellow fields after checking the fictional source record |

The case uses five rules: a file reference must be present, signed forms are expected, supporting documents are checked where this case requires appraisal, appraisal status and dates must agree, and both rows in a duplicate pair are flagged. These are rules for the workbook exercise. An actual lender would define its own checklist and escalation process.

## Try it

1. On **Review queue**, find receipt **SYN-R001**. It has two flags. Start with the signed form.
2. On a copy, set **Intake!E8** to **On file**. The next action changes to requesting supporting documents. The record stays in the follow-up queue.
3. Set **Intake!H8** to **On file**. The total falls to 25 records needing follow-up and 27 flags. The difference between a flag and a record matters when costing a backlog.

The checks use Excel formulas and a filterable queue. This workbook covers the 80 existing intake rows. If you extend the batch, extend the review table and summary formula ranges and recheck the totals.

## Design note

The workbook tracks whether a document is on file and uses fictional receipt and file references. That keeps details out of the review view that a reviewer doesn't need to see. The approach draws on the data minimisation principle in section 25 of Kenya’s Data Protection Act. [Kenya Law, Data Protection Act](https://kenyalaw.org/akn/ke/act/2019/24)
