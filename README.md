<div align="center">

# Royalty Matching & Exception Handling

**A practical n8n prototype for checking music usage reports and routing exceptions.**

![Languages](https://img.shields.io/github/languages/count/annamariadirella-coder/royalty-matching-exceptions)
![Top language](https://img.shields.io/github/languages/top/annamariadirella-coder/royalty-matching-exceptions)
![Contributors](https://img.shields.io/github/contributors/annamariadirella-coder/royalty-matching-exceptions)
![License](https://img.shields.io/github/license/annamariadirella-coder/royalty-matching-exceptions)
![GitHub Pages](https://img.shields.io/github/deployments/annamariadirella-coder/royalty-matching-exceptions/github-pages?label=demo)

[▶ Watch the demo](https://annamariadirella-coder.github.io/royalty-matching-exceptions/)

[![Watch the royalty matching workflow demo](assets/workflow-overview.jpg)](https://annamariadirella-coder.github.io/royalty-matching-exceptions/)

**Tap the preview to watch the walkthrough.**

</div>

---

## The problem

Every time someone streams a recording, the music platform sends a **usage report**. It says which recording was played, where it was played and when.

That recording is connected to a **composition**, the underlying song written by one or more people. Those writers and their publishers can have different ownership shares. A **royalty** is money owed to them when the song is used.

Before that money can be prepared for payment, the report has to match the right composition and the ownership claims that were active in that territory on that date. If a work ID is missing, the details are formatted differently, a claim is missing or ownership shares conflict, the system cannot safely decide where the money belongs. The report goes into a manual queue, and payment can be delayed.

In the scenario explored here, **12% of incoming music usage reports fail automatic matching**. Publishing, Data, Finance and QA each see only part of the wider process, so exceptions can also slow down while moving between teams.

## The prototype

This n8n workflow focuses on one operational step: checking a usage report against active ownership claims and preparing a clear next action for unresolved cases.

- Loads synthetic usage reports and ownership claims.
- Cleans fields and checks required IDs, territories, dates and usage units.
- Flags duplicate report IDs and conflicting details under the same ID.
- Matches reports to active claims with deterministic rules, including valid ownership splits such as 60/40.
- Uses an AI model only when an unknown work ID is paired with an unclear text note.
- Checks AI suggestions against the supplied catalogue and claims.
- Sends uncertain cases to human review. Approved suggestions pass the rules again.
- Records the review decision and prepares a team handoff with a reason and next action.

## Diagnose first, then choose the fix

The 12% is a starting signal, not a diagnosis. The first step is to classify real unmatched reports by reason, source and territory, then rank the causes by report count and unmatched usage units. Where reliable rate or royalty data can be joined, include estimated financial exposure too.

The public sample contains usage units but no royalty rates or payout amounts. It can illustrate volume, but it cannot estimate the money delayed. A production diagnosis would need a trusted link to financial data before making that comparison.

This ranked view helps decide what to ship: a formatting issue may need normalization; missing or conflicting claims need a rights review; a repeated report ID needs duplicate handling. Each reason should have an owner and a next action across Publishing, Data, Finance or QA.

## Rules first, AI for ambiguity

Rules own every fact the workflow can check consistently: IDs, territories, dates and ownership shares.

For a typo or formatting variation, try deterministic cleanup and string similarity first. These methods are cheaper, repeatable and easier to inspect. An LLM is a later option for free-text notes that combine clues such as a title, writer and reference. It should be piloted only if diagnosis shows that this exception group is large enough to matter.

AI can suggest a possible work. It cannot establish ownership or approve a payout. The catalogue check and a person’s review stay in the decision path. After a person approves a suggestion, the candidate passes the same rules again before the Finance handoff.

A wrong match can send money to the wrong owner; an unmatched report delays the right payment. Measure precision separately from match coverage, and keep human review for uncertain rights.

## Scope

The prototype assumes the recording-to-composition link is already available. A real diagnosis should test that assumption: do most failures happen while linking a recording to a composition, or while checking active ownership claims? The prototype does not build a global rights registry or a shared live cross-team dashboard, calculate royalty statements, send external tickets or notifications, or make payments.

The data is synthetic. The 12% figure describes the scenario, not a measured result from this workflow.

## A two-week first release

1. **Days 1 to 3: Diagnose.** Agree reason codes with the teams and rank real unmatched reports by reason, source and territory. Show report counts and unmatched units; add estimated value only where reliable financial data can be joined. This ranking is the first deliverable and sets the priorities.
2. **Days 4 to 7: Ship safe fixes.** Clean and validate fields, detect duplicate IDs, and route known exception types with clear reasons and owners.
3. **Days 8 to 10: Pilot AI only if warranted.** Try suggestions on a small group of ambiguous text-note exceptions, after deterministic normalization and string-similarity checks. Keep catalogue validation, human approval and the second rules check.
4. **Days 11 to 14: Review and decide.** Measure precision separately from coverage, plus reviewer changes, manual effort, queue age and delayed payout exposure. Continue, adjust or stop based on the evidence.

## Run it in n8n

1. Import [Royalty-Matching-Exceptions.json](Royalty-Matching-Exceptions.json).
2. Connect your own Groq credential to **Groq Chat Model**. No API key is included.
3. Create or select an n8n Data Table called **royalty_demo_audit** and bind it to **Store Human Audit Event**.
4. Run **Start Demo**. It may pause at **Human Review** until a person submits a decision.

The exported workflow has no credential, workflow ID, webhook ID or local Data Table link. Set those up in your own n8n instance.

## Known limits

- Human review handles one case at a time.
- Duplicate detection uses the report ID. It does not catch duplicates with different IDs.
- Human review has no timeout or escalation.
- Team routing prepares a handoff; it does not open tickets or send notifications.
- The sample has nine report rows and cannot establish production accuracy or savings.
- The sample has usage units but no royalty rates or payout amounts, so it cannot estimate financial exposure.

A production version would need a queue and concurrency design, duplicate checks matched to the available data, an agreed timeout and escalation policy, and a reliable way to connect usage units to estimated royalty value.

## Design notes

See [docs/decisions-and-iteration.md](docs/decisions-and-iteration.md) for the reasoning behind the diagnosis, rules, AI boundaries, review flow and pilot measures.

## Long story short

> I’d first find out what makes up the 12%. It’s a failure rate, not one root cause: missing IDs, inconsistent formats, duplicates and conflicting claims need different fixes. I’d group the real unmatched queue by reason, source and territory, then rank each cause by report count and usage units. If reliable rate data is available, I’d add estimated payout value. The sample has units but no rates, so it can’t tell us how much money is at risk. That ranked diagnosis would be my first deliverable.
>
> With two weeks and no extra headcount, I’d start with the biggest safe, repeatable problems: normalize and validate fields, detect duplicate IDs, then route the remaining exceptions with a reason and team owner. These checks are explainable and can reduce avoidable manual work while keeping uncertain ownership decisions with people. I’d test normalization and string similarity for typo-like cases before considering an LLM. I’d pilot a model for notes that combine clues such as a title, writer and reference only if that group is large enough to justify the extra risk and review effort. A person checks each suggestion against the catalogue and claims; an approved candidate goes through the rules again.
>
> A wrong match can pay the wrong person, while an unmatched report delays the right payment, so I’d measure precision separately from coverage. The prototype assumes the recording is already linked to its composition; I’d check whether real failures happen at that link or during the claim check. Its nine synthetic rows show how the workflow works, not production accuracy.

## License

The workflow and documentation in this repository are licensed under the MIT License. This does not change the licenses of n8n or other third-party software.
