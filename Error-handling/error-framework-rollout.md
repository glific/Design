# Glific Error-Handling Framework — Rollout Plan

**Status:** Draft for review
**Owner:** _(to be named — see Roles)_
**Companion file:** `error_framework_worksheet.xlsx` (audit + classification worksheet)

---

## The problem

Error handling across Glific is scattered — each feature does its own thing, with no shared pattern. Most errors end up in the Notifications tab, which has only a loose split between warnings and urgent alerts. Users largely ignore it: going there isn't a natural behaviour, and there's a working hypothesis that people can't find it or don't think to look. Even when they do, the errors are written in technical/API language they can't act on, so they open a support ticket instead. The net effect is silent failures, buried alerts, and avoidable ticket load.

## Why a framework (and why that's not enough on its own)

A framework is the right call — the scatter is a symptom of every feature making ad-hoc choices. But a framework that lives only in a doc gets re-scattered within months, especially in an open-source codebase with rotating contributors. So this plan has two halves: the **framework** (what good looks like) and the **adoption model** (how it survives inattention). The second half is the one that actually determines success.

---

## The framework, in brief

**The reframe:** errors surface where the user is already acting. The Notifications tab becomes a structured log, not the delivery channel.

**Two passes per error, both captured on one row of the worksheet:**

**Step 1 — Audit (five gates).** For any existing error, ask five yes/no questions. Any "No" is a failure mode, and the count of Nos is the fix priority.

1. **Aware** — does the user know an error occurred? (No = silent failure)
2. **Right place** — is it visible where they act? (No = buried in notifications)
3. **Understandable** — can they make sense of it? (No = jargon)
4. **Actionable** — can they *act* on it, not just understand it? (No = powerless → ticket)
5. **Correct error** — is the right, root error even reported? (No = generic "something went wrong" or a symptom, not the cause)

Gate 5 is different in kind from the other four: it's about the quality of error *instrumentation at the source*, which is an engineering concern upstream of any design decision. It routes to engineering, not to a copy or placement fix.

**Step 2 — Classify (the funnel).** Three questions route each error to a fix:

1. **Timing** — sync (user is on the screen) or async (happens later)?
2. **Resolvable** — can the user fix it themselves?
3. **Stakes** — does it block them or risk money/delivery?

These route to one of **five canonical treatments**: inline error, inline warning, object state banner/badge, proactive push + banner, or passive system status.

**Cross-cutting rules:**

- **Severity ladder** — Critical / Attention / Info / Success, each with a fixed colour, placement, and push behaviour (replaces the loose warning-vs-urgent split).
- **Ownership, made visible** — every error names who owns the fix: *You* (loud fix path), *External: Meta/BSP* (named plainly), or *Glific* (neutral, no self-blame). This is the primary ticket-reduction lever.
- **Copy skeleton** — every error, any feature, same shape: what happened → what it means for you → what to do next (a button) → technical detail hidden behind "Show details."
- **Proactive push** — defined as a treatment with a fixed bar (Critical tier only); which specific errors earn push is a later mapping pass, not a commitment now.

---

## The adoption model

The concern this plan exists to address: change to existing infrastructure needs sustained intent, and if the ball is dropped it gets missed. The fix is to stop relying on drive and instead embed the framework so it applies even when no one is actively pushing. Four mechanisms.

### 1. Make it a gate, not a campaign

A campaign needs a champion and dies when attention moves; a gate catches everything passively. Embed the five audit questions into checkpoints the team already passes through:

- a checkbox in the **PR template** ("does every new/changed error pass the five gates?")
- a line in the **definition of done**
- a step in **design review** for any feature touching errors

Compliance then happens without anyone remembering to make it happen.

### 2. Distribute ownership by role, not by hero

Three standing roles (hats people wear, not new headcount). Roles transfer when people leave; a hero doesn't.

| Role | Owns | Typical holder |
|---|---|---|
| **Framework owner** | The taxonomy, the five treatments, the shared components; reviews proposed changes; keeps the worksheet/library current | Design + a tech lead |
| **Copy owner** | The user-facing string library, keyed by error code; ensures copy stays in plain language | PM |
| **Feature implementer** | Bringing their own feature's errors into compliance when they touch it | Whoever owns the PR |

### 3. Turn the retrofit into a ratchet, not a project

Never schedule "fix all the errors" — that's the line item that gets cut. Instead:

- **Boy-Scout rule** — any PR that touches a feature must bring *that feature's* errors into compliance.
- **Prioritised backlog** — seeded from the audit's "gates failed" count. Critical + high-gates-failed errors (silent failures like wallet-empty and BSP-disconnect) become real tickets now; everything else migrates opportunistically.

Progress becomes continuous and self-healing rather than one big push that can stall.

### 4. Make a dropped ball visible

What isn't measured quietly dies. Track **% of errors compliant per feature**. The audit worksheet *is* this tracker — every error scored is both a diagnosis and a backlog item — so no separate reporting overhead. When a feature's compliance stops moving, it's visible.

---

## Backend/frontend contract (the technical spine)

Errors originate in the Elixir backend (BSP webhooks, flow runtime, billing) but render in React. If each layer decides treatment independently, inconsistency returns at the boundary. The durable fix is a shared **error contract**: every error the backend emits carries structured metadata —

`code · severity · owner · user-message key · technical detail`

— and the frontend renders it through one of the five components. Compliance then becomes a function call rather than a per-error discipline, which is what makes it scale across an open-source codebase with external contributors.

---

## Suggested sequencing

1. **Lock the framework** — approve the worksheet model and this plan; name the three role holders.
2. **Audit the known errors** — run the product person's error list through Step 1 in the worksheet; the gates-failed counts produce the backlog.
3. **Fix the Critical silent-failures first** — wallet-empty, BSP-disconnect, and similar; these are the highest-value, most-broken cases.
4. **Ship the shared components + error contract** — so new errors have a compliant path that's easier than the old one.
5. **Wire in the gates** — PR template, definition of done, design review.
6. **Let the ratchet run** — opportunistic migration, tracked by per-feature compliance %.

---

## Open decisions

- **Push channel mapping** — which specific Critical errors earn proactive push, and over which channel (in-app, email, WhatsApp). Deferred to a dedicated pass.
- **Gate 5 ownership** — confirm engineering owns error-instrumentation quality (root-cause vs symptom vs generic), since design can't fix a wrong error.
- **Role holders** — name the framework owner, copy owner, and how feature-implementer accountability is enforced in an open-source contribution model.

---

## Success measures

- Reduction in error-related support tickets (especially for user-fixable errors).
- % of errors compliant per feature trending up over time.
- Zero Critical silent-failures (every Critical error is surfaced where the user will see it).
- Drop in "nothing happened / I didn't know" reports from PMs.
