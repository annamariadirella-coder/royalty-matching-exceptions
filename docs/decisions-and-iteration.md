# Design choices and pilot plan

## Diagnose before automating

The scenario starts with a 12% unmatched rate, but the percentage alone does not explain why reports fail or how much the failures matter. The first deliverable should be a ranked diagnosis from the real unmatched queue.

Agree reason codes with Publishing, Data, Finance and QA. Group reports by reason, source and territory. Check missing or malformed IDs, formatting variations, duplicates, unknown works, claims outside their active dates, territory mismatches and ownership shares that do not add up.

Rank each cause by report count and unmatched usage units. Where reliable rate or royalty data can be joined, add estimated financial exposure. The prototype's nine synthetic rows include usage units but no payout amounts or royalty rates, so they cannot show how much money is delayed. Do not imply that they can.

This ranking determines what to fix first. A common formatting issue may need normalization; missing or conflicting claims need review by the right team; duplicate reports need duplicate handling. Each reason should leave the workflow with an owner and next action. The prototype assumes each recording is already linked to its composition, so discovery should also ask where the failures occur: at that link, or later when checking ownership claims?

## Use deterministic rules for facts

The workflow normalizes work IDs and territories, checks required fields, detects repeated report IDs and compares claims by work, territory, active dates and ownership shares.

These checks are predictable and explainable. They also give each exception a reason. The workflow prepares a destination and next action for Finance, Publishing, Data or QA. It does not create a shared live cross-team dashboard, open external tickets or send notifications.

A valid 60/40 ownership split can match when both claims are active and the shares total 100%. A split that totals 120% is sent for review.

## Try simple text matching before an LLM

A typo or formatting variation, such as “Satelites” instead of “Satellites”, can often be handled with normalization and string similarity. Those methods are cheaper, repeatable and easier to inspect, so they should be tested before an LLM.

The LLM is a proposed option for free-text notes that combine several clues, such as a title, writer and reference. The current prototype uses the model for its synthetic note example; it does not implement a separate fuzzy-matching stage. In a real rollout, the diagnosis should first show whether this exception group is common and important enough to justify the extra step. If not, do not ship the LLM path.

The model can suggest a work ID and provide the clues it used. It cannot invent an ID, approve a match, calculate ownership shares or trigger a payout. The workflow checks the suggestion against the supplied catalogue before showing it to a reviewer.

## Keep a person in the decision

A wrong match can direct money to the wrong owner; an unmatched report delays the right payment. These risks are different, so measure match precision separately from match coverage.

A reviewer can approve the candidate, reject it or request evidence. Approval is not the final match. The candidate must pass the same rules again before it is prepared for Finance review. If revalidation fails, it is prepared for Publishing. Evidence requests, rejected suggestions and AI failures are prepared for Data follow-up.

The workflow records the review in an n8n Data Table. Select the table again after importing the public workflow.

## Measure quality, money and workload

The example has nine rows. It is too small to say anything about real match quality, financial exposure or savings. Its outcome check catches changes to expected example results, but it does not measure model quality.

For a real pilot, establish a baseline and track:

- match precision on a reviewed sample, separately from match coverage;
- report count and unmatched usage units by reason, source and territory;
- estimated payout value at risk where trusted financial data is available;
- reviewer approvals, rejections and evidence requests;
- manual minutes per exception;
- age of the exception queue and delayed payout exposure;
- errors and queue size by source, territory and reason.

Expand only if manual work falls without an unacceptable increase in incorrect matches or queue age. A wrong match is not a successful match.

## A two-week plan

**Days 1 to 3: Diagnose.** Agree reason codes with the teams, classify the real unmatched queue and create a ranked view by report count and usage units. Add estimated value only where reliable royalty or rate data can be joined. Use the ranking to select the first fixes and decide whether the free-text group warrants an AI pilot.

**Days 4 to 7: Ship safe fixes.** Ship field cleanup, validation, duplicate checks and reason-based routing with clear team ownership and next actions.

**Days 8 to 10: Pilot only where evidence supports it.** First compare normalization and string similarity for typo-like cases. If free-text cases remain material, try LLM suggestions on a small group. Keep catalogue validation, human review and the second rules check.

**Days 11 to 14: Review and decide.** Review precision, coverage, workload and queue age with the same teams. Continue, adjust or stop based on the evidence.
