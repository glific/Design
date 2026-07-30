# Deep Dive — Cross-cutting Layer & HSM

*A framework analysis of two slices of issue #5341. Cross-cutting first (the foundation every feature inherits), then HSM (the first feature to go deep on).*

---

# Part 1 — The cross-cutting layer

## Why this is the place to start

Every error a feature throws eventually renders through one of three frontend primitives: the **toast** (`setNotification`), the **modal** (`setErrorMessage → ErrorHandler`), and the **ErrorBoundary / ErrorPage** pair. Those three *are* the cross-cutting layer. Fix how they behave and what they say, and every feature inherits the fix. It's a small, contained surface — roughly a dozen files — with product-wide reach, which is why it should be its own workstream, done before the per-feature passes.

## The three primitives — what each is for, and what changes

**Toast** — transient, non-blocking, auto-dismiss 5s. Today it's the catch-all: success, warnings, and most non-fatal failures all land here. *Change:* keep it for success and genuinely transient, recoverable failures only. Stop using it for Critical or org-level states (those need a persistent surface). Ensure the severity colour matches the severity ladder.

**Modal** — blocking, must acknowledge. Today it renders GraphQL error arrays and network errors, and it's where raw strings leak most. *Change:* reserve it for cases where continuing would be wrong (validation-error arrays on publish, destructive confirmations). Genericise the body — the network modal should say "Please check your connection and try again", not the raw "Failed to fetch".

**ErrorBoundary / ErrorPage** — full-screen crash and failed-load states. Today these are actually good: ErrorBoundary never exposes a stack trace, ErrorPage offers Refresh. *Change:* almost nothing — just soften the copy from a dead-end "contact the team" to a reassuring "Something went wrong on our end — try again, or contact support if it keeps happening."

## The keystone — the error-message mapper

This is the single highest-leverage fix in the whole audit, and it belongs *here*, at the cross-cutting layer, not per feature. It's one function every primitive calls before it renders anything.

**What it does:** takes whatever the backend returned (a structured error, a GraphQL `errors[]` array, or a raw string) and returns a clean, user-safe object — while always logging the raw detail.

```
function toUserMessage(err):
    e = normalize(err)                       // extract {class, code, severity, owner, detail}
    entry = COPY[e.code]                      // 1. exact match from the string library
          or COPY_BY_CLASS[e.class]           // 2. fall back to a class-level message
          or GENERIC[e.class]                 // 3. last resort: "Something went wrong on our end…"
    log_to_sentry(e.detail)                   // ALWAYS keep the raw detail in monitoring
    return {
      title:    entry.title,
      body:     entry.body,
      action:   affordanceFor(e),             // Retry | Fix | ContactSupport | none
      severity: e.severity,
      details:  e.detail                       // shown only behind "Show details"
    }
```

**Why it's so leveraged:** every raw-string leak in #5341 (Chat terminate-flow, Flow translation, Notifications export, AI Evals, Raise-to-Gupshup, Contact upload, the chat-bubble tooltip) is closed by routing through this one function. It is copy review embodied in code.

**The backend half that makes it robust:** today GraphQL almost always returns HTTP 200 with `errors: [{key, message}]`, so the mapper is stuck string-matching `message`. If the backend instead emitted a **message contract** — `{class, code, severity, owner, message_key, detail}` — the mapper keys on a stable `code`, not a fragile string. The frontend mapper is the near-term fix; the message contract is the durable one.

## Recoverable vs unrecoverable — the affordance default

Gate A4 in the audit is "Retry offered when Retry won't help." Most of this can be a default set at the cross-cutting layer, keyed on error class:

| Error class | Default affordance | Why |
|---|---|---|
| Network / timeout / 5xx / transient | **Retry** | Often self-heals; RetryLink already tries |
| Auth 401 | Silent refresh → re-login | Already handled; don't surface unless refresh fails |
| Permission | **No retry** — hide the action; else "Contact admin" | Retrying never changes a role |
| Validation / user-fixable 4xx | **Fix** (feature supplies the path) | The user can correct it |
| Unexpected raise / Glific-owned | **Retry + Contact support** | Not the user's fault, may be transient |
| Feature-flag off | Hide the UI, no error | Prevent over report |

The division of labour: the global layer decides the *mechanical* classes (network, crash, auth, generic server); the feature supplies the *domain-specific* recoverability and the corrective path. That boundary is what keeps the per-feature reviews small.

## The #5341 global errors, mapped

| Global error | Today | Framework verdict | Fix |
|---|---|---|---|
| Token expired | silent refresh → logout | Auto-recovery done right | Keep |
| No network | modal + raw "Failed to fetch" | A3 fail | Genericise body via mapper |
| Uncaught JS crash | ErrorBoundary, no stack trace | Good | Soften copy only |
| Unexpected backend raise | raw exception in modal | A3 fail | Generic "on our end" + Show details |
| Permission denied | raw GraphQL error | A3 + prevention gap | Hide action; else mapped copy |
| Data load fails | ErrorPage + Refresh | Good | Keep |
| Feature flag off | route hidden / error | Prevention | Always hide, never error |

## The ownership risk

This layer is owned by no feature team, so it's exactly where the ball gets dropped over time. The **framework-owner role** should explicitly own the three primitives and the mapper. Without a named owner, the cross-cutting layer rots and the raw strings creep back.

## Cross-cutting, in one line

Small, mostly Glific-owned, already half-right; the whole workstream is essentially *add the mapper, fix three primitives' copy, encode the affordance default* — and it shrinks every per-feature review that follows.

---

# Part 2 — HSM Templates

## The HSM error landscape (grouped)

HSM has more distinct errors than any other feature, but they fall into a few clean groups:

**A. Local pre-submit validation** *(sync · You · already caught before the API call)*
Invalid Category / Language / Element Name / Button Type / Buttons / Call-to-Action type; "Quick Reply Button Titles are empty"; "Message and Sample Message does not match"; field length/format ("Element name is required", "Maximum 1024 characters", "Footer at most 60", "Shortcode ≤ 8"). These are the system working well — validated locally, fail fast, no wasted Meta round-trip.

**B. Content rejections decided by Meta** *(async · External · NOT pre-empted today)*
Short URL → "Invalid format"; emoji in buttons → rejected; GIF attachment → rejected; mixed languages → rejected. Documented, mechanical, predictable — but currently only learned *after* a 2–48hr Meta round-trip.

**C. Provider/submission failures** *(async · External)*
Generic "Something went wrong, not able to submit the template for approval" (with a "Raise to Gupshup" path); "Sorry, failed to sync HSM updates"; Raise-to-Gupshup surfaces the raw `error.message`.

**D. Bulk CSV apply** *(mix)*
Wrong file type (validation); "Templates were processed with errors — check the csv" (partial failure, returns annotated CSV); malformed format (validation); cancel mid-upload (info: "may still finish in the background").

**E. Media & defensive** — header media upload fail (external, retry); "UUID not found" (defensive guard).

**F. Immutability** — rejected templates can't be edited/resubmitted; approved templates can't be changed. Not an error to report — a permanence constraint.

## Framework read

- **Dominant classes:** *Validation* (group A, sync, You), *External dependency* (groups B/C, async, Meta/Gupshup), *Partial failure* (group D).
- **Gates failing:** **A3** — Raise-to-Gupshup shows the raw message, and Meta rejection reasons are technical; **A5** — "Something went wrong, not able to submit" is a generic mask over a specific cause; **A4** — a rejected template can't be fixed in place, only recreated.
- **Ownership:** clean split — group A is *You*, groups B/C are *External* (name Meta/Gupshup), the underlying fix for B is still *You* (edit and recreate).

## The three big HSM moves

**1. Pre-empt the content rejections (group B) — the biggest avoidable win in the feature.**
Group A is already validated before submit; group B is not, yet it's just as mechanical. Add create-time validators:
- *Short URL* → detect non-absolute / known-shortener links in URL buttons and body → inline warning: "Use a full https:// link — short links get rejected by Meta."
- *Emoji in buttons* → emoji regex on button text → inline warning.
- *GIF attachment* → block `.gif` on upload: "GIFs aren't supported — use an image or video."
- *Mixed language* → soft heuristic warning at compose time.
This converts an async external rejection (2–48hr wait, then recreate) into a sync inline fix. Highest value because it removes the error *and* the wait.

**2. Make rejection a state on the object, with mapped copy — not a raw notification.**
Today a rejection lands in the notifications tab with a technical reason. It should be an **object status badge** on the template itself (red, "Rejected"), with the Meta reason run through the mapper into plain copy, plus an "Edit & recreate" action. Async + External owner → name Meta in the copy.

**3. Partial-failure treatment for bulk CSV (group D).**
This is already partly right — it returns an annotated CSV. Standardise it as the partial-failure pattern: an object-level summary ("X of Y applied"), per-row reasons in the annotated file, and a retry-the-failed-subset path.

## A rendering nuance worth flagging (§14.6)

Template-submission failures come back as a **2-element list** `["BSP", "Couldn't submit for approval: …"]`, which the middleware reshapes to `{key: "BSP", message: …}`. The `key` is a *domain tag*, not a form field. So the frontend must route this to a **form-level banner/callout**, not try to attach it to a Formik field. Small detail, but it's a real trap for whoever implements HSM error rendering.

## Surface mapping (using the UI handling framework)

| HSM error group | Surface | Affordance |
|---|---|---|
| A · field validation | Inline field error | Fix inline |
| A · sample mismatch | Inline callout / modal | Fix |
| B · content rejection (pre-empted) | Inline warning at create | Fix before submit |
| B · rejection (from Meta) | Object status badge + mapped reason | Edit & recreate |
| C · submit/sync failure | Toast + "Raise to Gupshup" | Retry / escalate |
| D · bulk CSV partial | Object summary + annotated CSV | Retry failed subset |
| approval success | Success toast / badge (never the log) | Use in flow |

## Avoidability tiers for HSM

- **Preventable / pre-emptable:** group A (done), group B (not done — *do this*).
- **Auto-recoverable:** sync/submit transient failures (retry).
- **Unavoidable:** a genuine Meta content-policy rejection needing human judgment; a Gupshup outage. These are the residual that flow through the communication framework.

## HSM top fixes, ranked

1. **Create-time content validators** (short URL, emoji, GIF, mixed language) — removes the highest-frequency avoidable rejections and their 2–48hr wait.
2. **Rejection as an object badge with mapped copy** — moves it off the notification tab, names Meta, gives a clear recreate path.
3. **Route "BSP" submission errors to a form banner + genericise** — fixes the A3 leak and the field-mapping trap.
4. **Standardise the bulk-CSV partial-failure UX** — mostly there; formalise the summary + retry-subset.

## How HSM leans on the cross-cutting layer

Notice that fixes #2 and #3 both depend on the **mapper** existing. That's the dependency the whole review keeps surfacing: build the cross-cutting mapper first, and HSM's copy fixes become configuration (add entries to the string library) rather than bespoke work. HSM is a good proof case — its worst A3 leaks are closed by the same global fix, and its biggest win (group B pre-emption) is feature-specific work that sits cleanly on top.
