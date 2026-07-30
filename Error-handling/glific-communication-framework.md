# Glific System Communication Framework

*(evolved from the "Error Handling Framework" — errors are now one class within it)*

**Status:** Draft for review
**Owner:** _(to be named — see Roles)_
**Companion files:** `error_framework_worksheet.xlsx` (classification worksheet), `glific-documented-errors.html` (the Error-class catalogue)

---

## Why the reframe

We began by trying to fix error handling. Once "Information" notifications entered the picture — notifications that aren't errors — it became clear the real subject is **how the system communicates state to its operators**. Errors are the highest-stakes class of that communication, not the whole of it. The machinery already built (the funnel, the five treatments, the severity ladder, the ownership model, the copy skeleton) was never error-specific; it applies to any system message. So this document widens the frame to match what we were actually designing.

## Scope — and the boundary that keeps it tractable

**In scope:** system → operator communication. Everything Glific says to the PM / staff about what is happening: errors, warnings, informational status, success confirmations, and progress of async processes.

**Out of scope:** org → beneficiary communication (HSM content, flows, broadcasts). That is a different axis and would swallow the project. This framework governs how Glific talks to the people *running* it, not the messages they send *out*.

---

## The problem

System feedback across Glific is scattered and inconsistent — each feature does its own thing. Most of it collects in the Notifications tab, which mixes three types (Critical, Warning, and Information) with only a loose filter between the first two. Because the tab holds genuine errors **and** throwaway informational/success messages together, the signal-to-noise is poor, so operators stop looking. When they do look, the messages are in system/technical language they can't act on, so they raise a support ticket. The result is silent failures, buried signals, and avoidable ticket load.

## Why a framework (and why that alone isn't enough)

A framework is the right call — the scatter is every feature making ad-hoc choices. But a framework that lives only in a doc gets re-scattered within months, especially in an open-source codebase with rotating contributors. So this has two halves: the **framework** (what good looks like) and the **adoption model** (how it survives inattention). The second half determines success.

---

## Message classes (the layer that makes this a communication framework)

Every system→operator message is one of five classes. Class is the first thing to decide, because it drives whether the message even persists.

| Class | What it is | Persists? | Default treatment |
|---|---|---|---|
| **Error** | Something failed | Yes, until resolved | Inline / object banner / push (per funnel) |
| **Warning** | Something may fail or needs attention soon | Yes, until addressed | Inline warning or object banner |
| **Information / status** | FYI, no action ("template synced", "category reclassified") | No (transient) | Toast or inline note; quiet log entry at most |
| **Success / confirmation** | An action completed | No (transient) | Inline confirmation or toast |
| **Progress / async status** | State of a longer-running process ("submitted to Meta — pending") | While running | Object-level status indicator |

**The rule that fixes the Notifications tab:** *Information and Success are transient by default* — inline confirmations or toasts — and should almost never sit in a persistent log. Today the tab mixes them with errors, which is why it's noise. Route each class to where it belongs and the log is left for what genuinely persists (errors, warnings, unresolved async).

---

## The framework spine (unchanged — it was always message-agnostic)

**The reframe:** messages surface where the operator is already acting. The Notifications tab becomes a structured log of things that persist, not the delivery channel.

**Two passes per message, both captured on one worksheet row:**

**Step 1 — Audit (five gates).** For any existing message, ask five yes/no questions; any "No" is a failure mode, and the count is the fix priority.

1. **Aware** — does the operator know it happened? (No = silent)
2. **Right place** — is it visible where they act? (No = buried)
3. **Understandable** — can they make sense of it? (No = jargon)
4. **Actionable** — can they act on it, not just understand it? (No = powerless → ticket)
5. **Correct** — is the right, root message even reported? (No = generic/symptom, not cause — routes to engineering)

**Step 2 — Classify.** First assign the **message class** (above). Then run the funnel:

1. **Timing** — sync (operator is on the screen) or async (happens later)?
2. **Resolvable** — can the operator act on it themselves?
3. **Stakes** — does it block them or risk money/delivery?

These route to one of **five canonical treatments**: inline error, inline warning/confirmation, object state banner/badge, proactive push + banner, or passive system status.

**Cross-cutting rules:**

- **Severity ladder** — Critical / Attention / Info / Success, each with a fixed colour, placement, and push behaviour. (This ladder was already a communication ladder — Info and Success are not errors.)
- **Ownership, made visible** — for errors and warnings, name who owns the fix: *You* (loud fix path), *External: Meta/BSP* (named plainly), or *Glific* (neutral, no self-blame). This is the primary ticket-reduction lever. (Info/Success rarely need an owner.)
- **Copy skeleton** — what happened → what it means for you → what to do next (a button) → technical detail behind "Show details". For Info/Success, often just the first line plus an optional next step.
- **Proactive push** — a treatment reserved for the Critical tier; which specific messages earn it is a later mapping pass.

---

## End-to-end: how a message flows through the framework

Read top to bottom, this is the whole path a single message travels:

1. **A message exists** — either newly emitted by a feature, or an existing one being migrated.
2. **Assign its class** — Error / Warning / Info / Success / Progress. This decides whether it persists at all (Info and Success are transient).
3. **Audit it** (for existing messages) — the five gates; the count of failures is its fix priority.
4. **Run the funnel** — timing, resolvable, stakes → one of the five treatments.
5. **Tag severity and owner** — Critical…Success on the ladder; You / External / Glific for the fix.
6. **Copy review** — rewrite the wording to the skeleton; the copy owner signs it off (see below).
7. **Implement** — render through the shared component, keyed to the message contract, on the right surface (inline / object / push / passive / log).
8. **Enforce and track** — the PR gate confirms it passed; the worksheet records per-feature compliance.

Steps 2–6 are exactly the columns of the worksheet, in order — so the tool *is* the flow.

---

## Copy review

Technical wording is half of why messages get escalated to support, so rewriting it is a defined step, not an implied one. It is the *remediation* for anything gate A3 ("Understandable") flags — the audit diagnoses, the copy review fixes.

**Who** — the copy owner (a PM), not the engineer who emitted the message. Engineers reference a message key; they do not author the user-facing string. This is the single control that stops copy drifting back to API-speak.

**When** — two triggers: (1) a gate on any new or changed message, at the same PR checkpoint as the rest of the framework; and (2) a dedicated pass over the migration backlog, prioritised by gates-failed count.

**Against what** — the copy skeleton (what happened → what it means for you → what to do next → technical detail hidden), plus a plain-language bar: no jargon, names the owner, offers a real next action. Because PMs often work in Hindi or a regional language, the string library must be **localisable**, not English-only.

**Where** — the three "Copy" columns of the worksheet are the drafting surface; the string library (keyed by message code) is where approved copy lives.

**Worked before → after:**

| Today (as documented) | Rewritten to the skeleton |
|---|---|
| "Character policy violated" | "Remove the * and _ from your button labels — WhatsApp doesn't allow formatting characters here." |
| "Invalid element_name" | "A Template ID can only use lowercase letters, numbers and underscores. It can't be changed after you submit — double-check it now." |
| "balance is not present" | "Messages have stopped — your Gupshup wallet is empty. Top up to resume sending. [Top up]" |
| "Unknown error or empty content" (sheet sync) | "This sheet couldn't sync — it's empty, missing a Key column, or too large to read. [If large, move it to BigQuery.]" |

Each keeps the raw technical string behind "Show details" for power users and support-ticket prefill.

---

## The adoption model

The concern this exists to address: changes to existing infrastructure need sustained intent, and if the ball is dropped they get missed. The fix is to stop relying on drive and embed the framework so it applies even when no one is pushing.

**1. Make it a gate, not a campaign.** Embed the five audit questions into checkpoints the team already passes: a PR-template checkbox, the definition of done, a design-review step. Compliance then happens without anyone remembering.

**2. Distribute ownership by role, not by hero.** Three transferable roles: a **framework owner** (taxonomy + components), a **copy owner** (the string library, PM-held), and **feature implementers** (their own feature's messages). Roles survive people leaving.

**3. Turn the retrofit into a ratchet.** Never schedule "fix everything". Instead: a Boy-Scout rule (any PR touching a feature brings that feature's messages into compliance) plus a prioritised backlog seeded from the audit's gates-failed count. Critical silent-failures become tickets now.

**4. Make a dropped ball visible.** Track % of messages compliant per feature. The worksheet is that tracker — every message scored is both a diagnosis and a backlog item.

---

## Backend/frontend contract (the technical spine)

Messages originate in the Elixir backend but render in React. If each layer decides treatment independently, inconsistency returns. The durable fix is a shared **message contract**: every message the backend emits carries structured metadata —

`class · code · severity · owner · user-message key · technical detail`

— and the frontend renders it through one of the five treatments. Compliance becomes a function call rather than a per-message discipline, which is what scales across an open-source codebase.

---

## Suggested sequencing

1. **Lock the framework** — approve this doc and the message-class taxonomy; name the three role holders.
2. **Audit the known messages** — run the documented set (errors first — see the catalogue) through Steps 1–2 in the worksheet; gates-failed counts produce the backlog.
3. **Fix Critical silent-failures first** — wallet-empty, BSP-disconnect, sheet-sync wipe.
4. **De-noise the Notifications tab** — move Info/Success off the persistent log to transient treatments; this is high-value and low-risk.
5. **Ship the shared components + message contract.**
6. **Wire in the gates** — PR template, definition of done, design review.
7. **Let the ratchet run**, tracked by per-feature compliance %.

---

## Open decisions

- **Push channel mapping** — which specific Critical messages earn proactive push, and over which channel. Deferred to a dedicated pass.
- **Gate 5 ownership** — confirm engineering owns message-instrumentation quality (root-cause vs symptom vs generic).
- **Role holders** — name framework owner, copy owner, and how feature-implementer accountability is enforced in an open-source model.
- **Async/progress treatment depth** — how much of the progress class (e.g., Meta review status) to build now vs later, given Glific's limited visibility into external pipelines.

---

## Success measures

- Reduction in support tickets, especially for user-fixable errors and "I didn't know" reports.
- % of messages compliant per feature trending up.
- Zero Critical silent-failures — every Critical message surfaces where the operator will see it.
- A Notifications tab that is a clean, low-volume log of things that persist — not a dumping ground of mixed classes.
