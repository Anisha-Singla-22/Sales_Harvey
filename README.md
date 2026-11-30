# Sales Harvey

How TeenyTechTrek configured an open-source AI sales agent for its own outbound: who it writes to, what it offers, what it is never allowed to say, and where a person stays in control.

This repository holds **only our configuration layer**. The agent itself is [Harvey](https://github.com/ethanplusai/harvey) by Ethan Rogers. Its code is not in this repository and is not ours. We wrote this layer against Harvey 0.3.0, which was released under the MIT licence.

## What is here

| File | What it is |
|---|---|
| [`harvey.yaml`](harvey.yaml) | The persona, product description, offer ladder, objection answers, target customers, sending limits and compliance settings |
| [`skills/dashboard_offer.md`](skills/dashboard_offer.md) | The playbook for our entry offer: a personalised dashboard of the prospect's business, built by a person |
| [`prompts/writer_dashboard_rules.md`](prompts/writer_dashboard_rules.md) | The seven rules we added to the agent's email-writing prompt |
| [`docs/email_sequence_example.md`](docs/email_sequence_example.md) | A three-email reference sequence with a rules check under each email |
| [`LICENSE-harvey-upstream`](LICENSE-harvey-upstream) | The upstream MIT licence, kept because `harvey.yaml` follows the upstream template |

## The decisions behind it

### Who it writes to

- Owner-led service businesses with 5 to 50 employees: home services, healthcare practices, professional services, restaurants and retail.
- Owners, founders, managing directors and operations managers.
- A hiring signal decides who is in the market now. A company advertising for a dispatcher or an office administrator is usually short of hands for manual work, which is the problem we solve.

### What it offers, in order

1. **Email 1 makes one specific observation and asks one question.** It names no product.
2. **Email 2 offers a personalised dashboard** of the prospect's business. The offer has to follow a detail that can be checked, or it is not made.
3. **After interest, a 30-minute strategy call**, then a four-week pilot with a fixed scope: one workflow automated or one live dashboard.

### What it is never allowed to say

- The word "free", anywhere in an email.
- That the dashboard already exists. It offers to make one.
- A delivery date nobody has confirmed.
- Any figure about the prospect's business that is not publicly visible. Illustrative numbers are labelled as illustrative.

### Where a person stays in control

- Every email waits for approval before it is sent (`require_approval: true`).
- A person builds the dashboard. The agent only offers it and delivers the link.
- Sending pauses if the bounce rate passes 5%.
- Every cold email carries an opt-out line, and a do-not-contact list is checked at send time.
- Canada's consent rules are stricter than the US rules, so geography is left as an open decision in the file and is settled before any real send.

## What we changed in the upstream files

- `prompts/writer.md`: added the seven dashboard-offer rules (see [`prompts/writer_dashboard_rules.md`](prompts/writer_dashboard_rules.md)).
- `skills/offer_strategy.md`: email 2 now carries the dashboard offer and nothing else.
- `skills/README.md`: one row and one description for the new skill.

## Using it

1. Get Harvey 0.3.0 from the upstream repository and follow its setup.
2. Copy `harvey.yaml` over the default and `skills/dashboard_offer.md` into `skills/`.
3. Add the rules in `prompts/writer_dashboard_rules.md` to `prompts/writer.md`.
4. Fill in the booking link, the postal address and the geography before sending anything.

## Status

This is a configuration and a reference sequence, approved internally on 30 October 2026. The booking link and the geography decision are still open, and no campaign results are claimed here.

## Credit and licence

Harvey is copyright 2026 Ethan Rogers and was MIT-licensed at version 0.3.0. Later versions are published under a different licence, so check upstream before using a newer release. The files in this repository that are TeenyTechTrek's own work are shared for reference.
