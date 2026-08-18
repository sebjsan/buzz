# Precision Prints on Buzz

Buzz is the local collaboration and audit layer for Precision Prints. It runs only on the owner's Windows computer at `ws://127.0.0.1:3100`; it is not internet-exposed, hosted, or shared with a third party.

## What Buzz is for

- Organizing company work into searchable channels and decision records.
- Preserving task context, approvals, references, and final outcomes together.
- Sharing a clear handoff between the owner and Precision Prints Agent HQ.

## What Buzz is not for

- Customer data, payment information, passwords, API tokens, or private keys.
- Direct publishing, store changes, spending, email sends, calendar changes, or product activation.
- A replacement for Precision Prints Agent HQ.

Agent HQ remains the control surface for the signed-in Codex/OpenAI subscription. Buzz's ACP Codex adapter currently requires an OpenAI API key, so it is deliberately **not** enabled here. Use the existing local Agent HQ app to perform Codex work, then place the task brief, evidence, and owner decision in the related Buzz channel.

## Channel structure

| Channel | Type | Visibility | Purpose |
| --- | --- | --- | --- |
| `owner-briefing` | forum | private | CEO-level priorities, decisions, and approval requests. |
| `operations` | stream | private | Fulfillment, catalog health, production risks, and process improvements. |
| `marketing-studio` | stream | private | Campaign briefs, drafts, content QA, and approved assets. |
| `catalog-and-storefront` | forum | private | Shopify catalog/reconciliation findings and owner-gated changes. |
| `customer-experience` | forum | private | Customer themes, reply drafts, and service improvements. |
| `technical-and-systems` | stream | private | Agent HQ, integrations, local tools, and reliability work. |
| `research-and-growth` | forum | private | Market research, partnership ideas, experiments, and learnings. |
| `company-announcements` | stream | private | Final decisions and important owner updates only. |

## Operating rules

1. Every substantive work item starts with a short brief: outcome, owner, deadline, sources, and whether a decision or external action is requested.
2. Put research links, drafts, and evidence in the task thread. The final owner decision ends with `Decision:` and a plain next action.
3. Anything that publishes, sends, spends, modifies Shopify, changes a calendar, or activates a product stays a proposal until Sebastian explicitly approves it.
4. Do not place secrets or customer records in Buzz. Link to the approved source of truth instead.
5. Use the `owner-briefing` forum for cross-functional decisions; use `company-announcements` only after the decision is made.

## Daily rhythm

- Morning: review `owner-briefing` and `operations` for blockers and approvals.
- During work: create one task thread per decisionable outcome; link related Agent HQ work.
- End of day: record the outcome, owner, next step, and any approval still needed.
- Weekly: post a concise scorecard in `owner-briefing`: wins, risks, approvals, and next priorities.
