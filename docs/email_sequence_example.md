# Email Sequence Reference v0.1 — dashboard teaser offer

Approved 2026-10-30. Follows `prompts/writer.md` strict rules and
`skills/dashboard_offer.md` language + honesty rules verbatim. Example vertical:
Home Services (job pipeline, crew utilization, callback rate — the KPIs the
playbook names for this vertical). Persona: Harvey @ TeenyTechTrek, tone
professional/consultative/confident.

---

## Email 1 (example lead-in — no pitch, <75 words)

Subject: crews and callbacks

Saw {{company}} is hiring dispatchers for the third time this year. That
usually means the schedule is filling faster than the office can run it. How
are you keeping the callbacks from piling up while you hire?

Rules check: 37 words. Starts with "Saw", not I/We. One specific verifiable
detail (dispatcher hiring). No product named. One question. Lowercase 2-word
subject, no prospect name. Plain text, no banned phrases.

## Email 2 (the dashboard teaser — <75 words)

Subject: one more angle

Your service area expanded to three counties last quarter, which usually
breaks the old dispatch spreadsheet. I can mock up a live 3D dashboard of
{{company}}'s job pipeline, crew utilization, and callback rate, built from
what is publicly listed on your site, so you can see your week the way
software sees it. Want me to put one together for {{company}}?

Rules check: 61 words. Specific detail precedes the offer (service-area
expansion). No "free" anywhere — framed as a personal gesture ("Want me to put
one together"). Does not claim the dashboard already exists ("I can mock up",
"Want me to put one together"). No delivery date promised. One CTA only
(the teaser). No links, no formatting, no banned phrases.

## Email 3 (breakup — <40 words)

Subject: closing this out

Tried one last time. Worth a look at the dashboard idea for {{company}}, or
should I close the loop?

Rules check: 19 words. One question. No "just following up", no false "Re:".

---

## Notes for the user

- The writer LLM prompt already carries the dashboard rules; these drafts are
  the human-reviewable reference of what it will generate, and a sanity check
  that the rules produce good copy.
- Committed as the reference sequence. If the copy is edited later, the writer
  prompt needs no change unless a rule itself is being changed.
- Still open (from Phase 1): geography US+CA vs CASL strictness; strategy-call
  `booking_url` TODO in harvey.yaml. Neither blocks this draft.
- Fulfillment per the playbook: in v1 a person builds the dashboard for anyone who says yes.
