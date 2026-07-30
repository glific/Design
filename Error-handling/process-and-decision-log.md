# How we approached this — process & decision log

**Project:** Glific error & system→operator communication framework
**Source of truth for the code audit:** issue #5341
**Status:** framework + references + prototypes + deck drafted; decisions to be confirmed and logged into the repo's `design-decisions.md`.

This document records *how* the work was done and *why* the main calls were made, so anyone picking it up can trace the reasoning rather than re-derive it. It is deliberately a narrative + a decision log, not another reference — the references themselves live in `index.html`.

---

## 1 · Where we started

Glific's errors were scattered and inconsistent. Backend, provider (Meta/WhatsApp) and Stripe strings were surfaced raw; many landed in the Notifications tab regardless of type or urgency; copy was technical; and because everything looked the same, staff stopped reading it and raised support tickets instead. The #5341 codebase audit gave us the real inventory — the actual messages, where they come from, and how they're handled today.

The brief began as "a framework for handling errors." Two things reframed it early:

- Not everything the system tells an operator is an error. There are warnings, info, success and progress messages too — and lumping them together is part of why the signal was lost.
- The real problem wasn't any single message; it was the absence of rules for *which kind of message goes where, how loud it is, and who owns fixing it.*

So the work became a **system→operator communication framework**, with errors as one message class among several.

## 2 · How we worked (method)

- **Audit-grounded, not aspirational.** Every error discussed traces back to a section/file in #5341 (the coverage matrix and cross-cutting review carry the Source IDs), so recommendations map to real code.
- **Framework first, then apply.** We defined the taxonomy, the urgency ladder and the ownership model, then ran real errors through it — feature by feature (cross-cutting, HSM, Chats, AI Assistant, Settings) rather than all at once.
- **Review checkpoints.** Direction was corrected at several points ("too high level," "give me a list," "the cross-cutting errors look too simplistic"). Each time we dropped to plainer enumerations and more concrete, per-feature detail.
- **Prove coverage.** We built a coverage matrix mapping every documented error to a tier, surface and owner, so we could show nothing falls through the framework.
- **Prototype in the real UI.** Behaviours were mocked in HTML in Glific's brand (notifications centre variants, activity surfaces, blocked composer, status indicators, the persistent banner) so decisions could be *seen*, not just described.
- **Consolidate.** As pages multiplied and became hard to navigate, we folded explorations together and made one `index.html` hub the entry point.

## 3 · Key decisions

Logged in decision format for lifting into the repo's `design-decisions.md`. Each is a proposal to confirm, not yet ratified.

**D-01 — Frame the work as system→operator communication, not error handling.**
Errors are one class alongside Warning / Info / Success / Progress. *Rationale:* mixing classes into one channel is why staff stopped reading; separating them is the core fix.

**D-02 — Ground everything in the #5341 audit and keep it traceable.**
Every recommendation carries a Source ID back to the code. *Rationale:* makes the migration a concrete backlog, not a redesign on paper.

**D-03 — A four-tier urgency ladder: Silent → Passive → Prominent → Blocking.**
Reserve the loud tiers; email is the reach channel when the operator is away. *Rationale:* urgency, not category, should decide how intrusive a message is.

**D-04 — Three distinct surfaces.**
Notifications (errors/warnings — the bell), Activity (info/success — quiet, no badge), and Status/monitoring (3rd-party connections + wallet + messaging health, with a nav status line for the worst item). *Rationale:* one tab for everything was the original failure.

**D-05 — The bell counts errors and warnings only.**
*Rationale:* a badge that also counts info/success trains people to ignore it.

**D-06 — Never render a raw backend/provider/Stripe string; route every message through a mapper.**
Known → friendly copy; unknown → generic fallback; raw always logged (Sentry) and available behind "Show details." Backend emits a structured message contract `{class, code, severity, owner, message_key, detail}`. *Rationale:* #5341's highest-leverage recommendation — it's copy review enforced in code.

**D-07 — Match the affordance to the owner.**
Network/timeout/server → Retry; user-fixable → Fix inline; Glific-owned/permission/suspended → Contact support (never Retry). *Rationale:* offering Retry on an unrecoverable error is a documented anti-pattern.

**D-08 — Adopt via gates, not a campaign.**
Five audit gates (Aware, Right place, Understandable, Actionable, Correct) go into the PR template + definition of done; a boy-scout ratchet brings each feature into compliance when it's next touched; the worksheet tracks % compliant per feature. *Rationale:* a one-off cleanup regresses; a standing gate sticks.

**D-09 — Build the persistent banner — the one missing UI primitive.**
Org-level Critical states (suspended, low balance, rate-limit) need a surface that persists. *Rationale:* today those states reach only a toast or only email.

**D-10 — Scope is web-only.**
*Rationale:* the operator product is the web app; mobile is out of scope for this pass.

**D-11 — One UI element set, tagged and documented.**
Inline field error, inline callout, toast, modal, object status badge, in-chat message state, page/section error, notification entry, activity entry, status tile, email, persistent banner — each tagged transient/persistent and blocking/non-blocking, with a decision order (timing → resolvable → stakes) for choosing between them. *Rationale:* a shared vocabulary prevents ad-hoc treatments.

**D-12 — Notifications centre = the v3 table; Activity = variation A.**
Readable copy, a Source column, dedup, pinned Critical, and filters behind a funnel control; a combo variant keeps Notifications, drops the Status tab, and shows status as a tile under the logo. *Rationale:* chosen after prototyping the alternatives side by side.

## 4 · What's still open (confirm before ratifying)

- Lock D-01…D-12 (or amend) and copy them into `design-decisions.md` in the repo's D-NN format with dates.
- Confirm the Notifications v3 / Activity A / Status-tab consolidation as the build target.
- Assign owners: a framework owner (taxonomy + component set + mapper), a copy owner/PM (the string library), and per-feature implementers.

## 5 · What comes next (priority order)

1. **Build the error-message mapper first** — highest leverage (spec in `deep-dive-crosscutting-and-hsm.md`).
2. **Write the copy/string library** — rewrite the real messages to the copy skeleton.
3. **Populate the classification worksheet** with the real errors — it becomes the live migration backlog and compliance tracker.
4. **Build the persistent banner.**
5. **Run Settings / 3rd-party errors through the framework** — feeds the Status tab.
6. **Pre-empt fixes** — HSM create-time validators, chat blocked-composer, AI runtime fallback, and inbound silent-failure notifications (the highest-risk gap).

## 6 · Governance

Add the five-gate check to the PR template, the definition of done, and design review. Track % compliant per feature in the worksheet. Log ratified decisions into `design-decisions.md` (D-NN, dated, with rationale) and propose reusable patterns into `design-patterns.md` (approval-gated).

---

*Companion to `index.html` (the browsable hub) and `HANDOFF-CHECKLIST.md` (the step-by-step handoff).*
