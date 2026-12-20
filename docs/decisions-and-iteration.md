# Design choices and pilot plan

## Diagnose before automating

The scenario starts with a 12% unmatched rate, but the percentage alone does not explain why reports fail. Start by sampling the real exception queue and grouping reports by source, territory and reason.

Check for missing or malformed IDs, duplicate reports, unknown works, claims outside their active dates, territory mismatches and ownership shares that do not add up. Each cause points to a different fix and often a different team.

## Use deterministic rules for facts

The workflow normalizes work IDs and territories, checks required fields, detects repeated report IDs and compares claims by work, territory, active dates and ownership shares.

These checks are predictable and explainable. They also give each exception a reason. The workflow prepares a destination and next action for Finance, Publishing, Data or QA. It does not open external tickets or send notifications.

A valid 60/40 ownership split can match when both claims are active and the shares total 100%. A split that totals 120% is sent for review.

## Use AI only when text may help

The model runs only when a report has an unknown work ID and a free-text note. In the example, the note says “Paper Satelites / M. Vale?” while the supplied catalogue contains “Paper Satellites” by Mira Vale.

The model can suggest a work ID and provide the clues it used. It cannot invent an ID, approve a match, calculate ownership shares or trigger a payout. The workflow checks the suggestion against the supplied catalogue before showing it to a reviewer.

## Keep a person in the decision

A reviewer can approve the candidate, reject it or request evidence. Approval is not the final match. The candidate must pass the same rules again before it is prepared for Finance review. If revalidation fails, it is prepared for Publishing. Evidence requests, rejected suggestions and AI failures are prepared for Data follow-up.

The workflow records the review in an n8n Data Table. Select the table again after importing the public workflow.

## Measure quality and workload

The example has nine rows. It is too small to say anything about real match quality or savings. Its outcome check catches changes to expected example results, but it does not measure model quality.

For a real pilot, establish a baseline and track:

- match precision on a reviewed sample;
- match coverage, reported separately from precision;
- reviewer approvals, rejections and evidence requests;
- manual minutes per exception;
- age of the exception queue and delayed payout exposure;
- errors and queue size by source, territory and reason.

Expand only if manual work falls without an unacceptable increase in incorrect matches or queue age.

## A two-week plan

**Days 1 to 3:** Sample failures, agree reason codes with the teams and set a baseline.

**Days 4 to 7:** Ship field cleanup, validation, duplicate checks and reason-based routing.

**Days 8 to 10:** Try AI suggestions on a small group of text-note exceptions. Keep human review and rules checks.

**Days 11 to 14:** Review quality and workload with the same teams. Continue, adjust or stop based on the evidence.
