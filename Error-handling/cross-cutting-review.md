# Cross-cutting Errors — Review with Source Traceability

*Each row maps to a section in issue #5341 and the actual code file, so any item can be traced to the code. Repos: `glific` (Elixir/Phoenix backend), `glific-frontend` (React).*

**A note on fidelity:** #5341's own "§2 Cross-cutting" section lists only Group A's seven items. Groups B and C are reorganized here from other sections of the same audit (the shared middleware in §1 and the mails in §12) because they are generated centrally and recur in every feature — they are not labelled "cross-cutting" in the source. Every item still traces to a real place in #5341.

---

## A · Infrastructure / global

| Error | Handled today | Needs to change | Source (#5341) | Code file(s) |
|---|---|---|---|---|
| Session expired | Silent refresh, then logs you out (console note only) | Friendly "session expired, log in again" | §1.3 · §2 | `config/apolloclient.ts`, `AuthService.tsx` (TokenRefreshLink → `/logout/session`) |
| Login / OTP failure | Real error inline on login form | Say which: wrong code vs wrong password | §1.1 | `plugs/api_auth_error_handler.ex` (401 / 422) |
| No network | Modal + raw "Failed to fetch" | "Check your connection and try again" | §1.3 · §2 | `config/apolloclient.ts` (errorLink / RetryLink), `common/notification.ts` (ErrorHandler) |
| Request timed out | Retried; async ones only in Notifications | User-facing "took too long — retry" | §4 · §1.3 | webhooks (`Webhooks.TimeoutError`); RetryLink in `apolloclient.ts` |
| App crashed | Full-screen page, no stack trace (good) | Soften the copy; keep the rest | §2 · §1.2 | `components/errorboundary/ErrorBoundary.tsx` |
| Unexpected server error | Raw backend exception in a modal | "Something went wrong on our end" + hide raw | §1.1 · §2 | SafeResolution middleware (`schema.ex` wiring) |
| Page failed to load | Error page with Refresh (good) | Keep; make copy consistent | §2 · §1.2 | `components/UI/ErrorPage/ErrorPage.tsx` |
| Feature turned off | Sometimes hidden, sometimes errors | Always hide the option — never error | §2 | RequireFeatureFlag middleware |

## B · Recurring patterns (every feature)

| Error | Handled today | Needs to change | Source (#5341) | Code file(s) |
|---|---|---|---|---|
| Required field missing | Usually caught inline (good) | Catch inline on every form, not after submit | §1.1 | `middleware/changeset_errors.ex`; frontend Yup schemas |
| Field value invalid | Mixed — some inline, some raw backend | Inline and friendly everywhere | §1.1 | `middleware/changeset_errors.ex` / `query_errors.ex` |
| Duplicate value | "Name: has already been taken" | "That name is already in use — pick another" | §1.1 · §11 | `middleware/changeset_errors.ex` (uniqueness) |
| Already in progress / edit clash | Some messages; concurrent edits overwrite silently | "Changed elsewhere — refresh"; stop silent overwrite | §11 · §4 | `contacts/import.ex` ("import in progress"); `flows.ex` (concurrent edit / revision) |
| Not found / no access | Generic toast, sometimes raw id | "This no longer exists" — no raw id | §4 · §11 | `flows.ex` ("Flow not found"); `contacts.ex` ("Contact not found" + tenant guard) |
| Permission denied | Raw error; action not hidden | Hide the action; else "ask an admin" | §1.1 · §2 | Authorize middleware (`schema.ex` wiring) |
| Rate limit | Local invisible (good); org-level only emails | Org-level needs a persistent banner | §14.1 · §14.2 | `providers/gupshup/worker.ex` (ExRated snooze); `providers/gupshup/response_handler.ex` (`process_errors`, code 471) |

## C · Automatic side-effects

| Error | Handled today | Needs to change | Source (#5341) | Code file(s) |
|---|---|---|---|---|
| Critical error | Emails admin + logs to Notifications | Also a persistent in-app banner | §1.1 · §12 | `Glific.log_error/1` (lib/glific); `mails/notification_mail.ex` (`critical_mail`) |
| Warning | Emails + logs to Notifications | Keep, but don't drown in noise | §12 | `mails/notification_mail.ex` (`warning_mail`); `notifications/notification.ex` |
| Monitoring | Everything logged to Sentry / AppSignal (good) | Keep — always log raw even when UI is generic | §1.1 · §1.2 | AppSignal (backend); `common/notification.ts` `setLogs` (Logflare / Sentry) |

---

## The two real gaps (not just copy)

1. **A persistent global banner** for org-level states (suspended, low balance, rate-limit paused) — the one missing UI primitive. *(§14.2, §6)*
2. **Stop the silent overwrite** when two people edit the same object — surface a conflict instead. *(§4)*

## How the §-IDs map

- **§1** — how errors flow (middleware, primitives, auth/network handling)
- **§2** — the cross-cutting / global error table
- **§4** — Flows  ·  **§11** — Contacts & Collections  ·  **§12** — error/info emails
- **§14** — provider / message-send runtime errors (14.1 pipeline, 14.2 Gupshup codes)

Open the matching section in #5341 to see the full context and the exact file/line the audit cited.
