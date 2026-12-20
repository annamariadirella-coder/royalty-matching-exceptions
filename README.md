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

## Rules first, AI for ambiguity

Rules handle facts that can be checked consistently: IDs, territories, dates and ownership shares.

AI can read an unclear note and suggest a possible work. It cannot establish ownership or approve a payout. The catalogue check and a person’s review stay in the decision path.

## Scope

The prototype assumes the recording-to-composition link is already available. It does not build a global rights registry, calculate royalty statements, send external tickets or notifications, or make payments.

The data is synthetic. The 12% figure describes the scenario, not a measured result from this workflow.

## A two-week first release

1. **Diagnose:** Group real unmatched reports by reason, source and territory. Review a sample with the teams handling the queue.
2. **Ship the safe fixes:** Clean and validate fields, detect duplicate IDs, and route known exception types with clear reasons.
3. **Pilot AI carefully:** Try suggestions on a small set of ambiguous text notes, with human approval and a second rules check.
4. **Measure and adjust:** Track match coverage, precision on reviewed samples, resolution time, manual effort, queue age and delayed payout exposure. Pause or adjust if errors or the queue grow.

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

A production version would need a queue and concurrency design, duplicate checks matched to the available data, and an agreed timeout and escalation policy.

## Design notes

See [docs/decisions-and-iteration.md](docs/decisions-and-iteration.md) for the reasoning behind the rules, AI boundaries, review flow and pilot measures.

## License

The workflow and documentation in this repository are licensed under the MIT License. This does not change the licenses of n8n or other third-party software.
