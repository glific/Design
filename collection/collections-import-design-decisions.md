# Design Decisions — Collections: Bulk Import

Feature: redesign of Glific's bulk contact upload / import, relocated to Collections.
Format: `D-NN` — decision, rationale, alternatives rejected.
Prototype: `collection-bulk-import.html`

---

## D-01 · Bulk import belongs with Collections
**Date:** 2026-07-20
**Decision:** Treat bulk upload/import as a Collections feature, reachable from the Collections list and from inside a collection — not buried under Contacts.
**Rationale:** A destination collection is already a required input to today's import. The official docs even file the whole "Bulk Import and Update" section inside the Collections page, while the product puts it under Contacts — the IA and the mental model already disagree. Import is, in practice, "populate a collection from a spreadsheet."
**Alternatives rejected:** Keep it under Contacts (fights the user's mental model); duplicate it in both places with two implementations (drift risk).
**Nuance retained:** Creating brand-new contact identities (phone, opt-in, language) is a contacts-level concern; the collection is the destination, not the essence. Resolved by D-02.

## D-02 · Destination = the collection you're in (UI only)
**Date:** 2026-07-20 (revised)
**Decision:** The destination is the collection the user launched from (pre-filled and locked); at list level they pick or create one. There is **no `collection` column** in the CSV — everyone in one file joins one collection. Multi-collection routing is done by importing into each collection separately, or via flow Add-to-collection nodes.
**Rationale:** The one, visible answer to "where do these people go?" is the UI selection. An "optional" `collection` column only works if it's shipped in the template or hand-added — and Glific's non-technical PM will not hand-edit CSV columns, so the power path was effectively dead weight. Dropping it also removes header-detection ambiguity and (see D-06) the bare-shell-collection problem.
**Superseded approach:** An earlier version allowed an optional `collection` column to add per-row memberships. Rejected after recognising (a) the discoverability gap for the persona and (b) that file-named collections would be auto-created without staff assignment.
**Alternatives rejected:** Bake the column into every template (keeps power but still creates staff-less collections and complicates the common case); file-column-driven destinations (invisible until the file is opened).

## D-03 · One door, not two
**Date:** 2026-07-20
**Decision:** Replace the two entry points ("Add new contacts" / "Update contacts") with a single **Import contacts** flow.
**Rationale:** The two-door split forced users to classify data they can't see (are these people already in Glific?) — a prediction the system can make itself by matching on phone. The split was drawn on a database axis (INSERT vs UPDATE), not a user-intent axis ("get these people into this collection"). It also produced a two-trip dead end: import new → discover overlap → leave → open the *other* tool → re-upload. One task should not require two tools.
**Alternatives rejected:** Keep two doors with clearer naming (rename treats the symptom, not the disease); a segmented toggle inside one modal (still asks the user to pre-classify).

## D-04 · Let the system reconcile new vs existing; gate only what's destructive
**Date:** 2026-07-20
**Decision:** On upload, the system sorts rows into new / already-existing / errors and *reports* it. The user is never asked to pre-declare it. Friction is reserved for genuinely destructive actions.
**Rationale:** Sorting "new vs existing" maps cleanly onto "safe vs destructive": adding someone to a collection or creating a new contact is safe and additive; overwriting an existing contact's fields is the only destructive act. Once seen this way, reconciliation becomes feedback, not a forced fork.
**Alternatives rejected:** Gate every import behind a mandatory review of the full reconciliation (reintroduces a heavy wizard for no safety benefit on simple files).

## D-05 · A fixed 3-step wizard, same steps for every case
**Date:** 2026-07-20 (revised twice)
**Decision:** Import is a fixed wizard: **1 Upload → 2 Review changes → 3 Done**. The three steps are the same for every file. Step 2 always shows an explicit **"These changes will be made"** summary — how many new contacts will be created, how many existing will be added, how many rows will be skipped — plus the "update existing fields" toggle and skip download *when those apply*. Only after the user sees this summary and clicks **Import** does anything commit.
**Rationale:** Two properties matter and the wizard delivers both. **Predictability:** the step sequence never changes, so the user always knows there's a review-before-commit — no invisible branch. **Explicit consequences:** a bulk action that creates/modifies many records should state exactly what it will do *before* doing it; a fixed review step guarantees the change summary is never skipped. Aligning the steps across all use cases means training, docs and the mental model are identical regardless of the file.
**Evolution of this decision:** (1) conditional Review that appeared only for risky files — rejected: the branch was invisible and unpredictable; (2) single screen with inline analysis — rejected: better than conditional, but a bulk change deserves a deliberate, separated confirmation step rather than a summary blended into the upload form. The fixed wizard is the resolution.
**Alternatives rejected:** Conditional review (unpredictable); one-screen inline summary (change summary too easy to overlook next to the upload controls).
**Note:** The "use cases" are a *validation lens for the design team*, never a user-facing chooser. The prototype's sample-data dock only loads different files; the 3-step wizard it drives is identical every time — only Step 2's numbers differ.

## D-06 · Import never creates collections
**Date:** 2026-07-20 (revised)
**Decision:** Import cannot create collections. New collections are made only through the proper **Create a new collection** form — which enforces a Title and, critically, **staff assignment**. Import routes into the collection selected in the UI (which may itself be created via that form, e.g. "+ Create new collection" in the picker).
**Rationale:** The Create-collection form exists to capture Title, Description and *assigned staff* ("assigned staff are responsible to chat with contacts in this collection"). A collection spawned from a name typed in a spreadsheet would have no staff and no description — an unowned shell. Since the `collection` column is dropped (D-02), import has no way to name collections anyway.
**Superseded approach:** An earlier version let import create collections named in the file after one confirmation. Rejected because it bypasses staff assignment.
**Alternatives rejected:** Auto-create from the file (staff-less shells); create-with-confirmation (still skips staff assignment).

## D-07 · Existing contacts are added, not overwritten, by default
**Date:** 2026-07-20
**Decision:** When a row matches an existing contact, they're added to the collection but their name/language/fields are kept. Overwriting fields from the file requires an explicit opt-in ("Also update these contacts' fields").
**Rationale:** Membership is safe and additive; field overwrites can clobber good data. Default to the non-destructive behavior; make the destructive one a deliberate choice.
**Alternatives rejected:** Always overwrite (can silently destroy data); skip existing contacts entirely (old Add-new behavior — leaves people out of the collection they belong in).

## D-08 · Rules exposed as guidance, not a manual — with essentials + a link
**Date:** 2026-07-20
**Decision:** Surface the documentation's rules as (a) one-line contextual hints where the decision is made, (b) a compact "Good to know" block, and (c) a "View full guide" link to the docs. The exhaustive ruleset is one click away, never dumped inline.
**Rationale:** The docs list all rules as a flat "Important Notes" block at the *bottom* of the page — after the user has acted. Rules a user must read-and-remember get skipped. Prefer behaviour (defaults, the sample template) over prose; show only what's needed at the moment it's needed.
**Alternatives rejected:** Full guidelines dumped inline (wall of text, clutters the happy path); rules only in external docs (users won't leave the flow to read them).

## D-09 · Modal popup, two-column, single view
**Date:** 2026-07-20
**Decision:** Present the flow as a centered modal (not a side drawer), using a two-column "action left / quiet meta right" layout modelled on the existing Manage Knowledge Base modal. Primary action ("Proceed") is disabled until a file is added.
**Rationale:** Matches an established in-product pattern, reduces visual weight, and fits the whole flow on roughly one screen. Consistency with a component users already know lowers the learning cost.
**Alternatives rejected:** Right-hand drawer (heavier, full-height, less focused); dense single-column form (clunky, more scrolling).

## D-10 · Opt-in stays a genuine user choice; results carry the process rules
**Date:** 2026-07-20
**Decision:** Keep opt-in as an explicit checkbox (it's a real consent decision, not a system inference). Replace "check your Notifications" instructions with an actual result screen: created / added / skipped counts plus a downloadable error-rows file.
**Rationale:** Opt-in has legal/consent weight and can't be defaulted safely. Process rules ("fix errors and re-upload") become the flow itself rather than instructions to remember.
**Alternatives rejected:** Auto-opt-in on import (consent risk); rely solely on the Notifications page for outcomes (silent success/failure; PMs assume "nothing happened" = "it worked").

---

## Proposed pattern candidates (for approval before adding to `design-patterns.md`)

These generalise beyond this feature. Proposing, not writing — pending Noopur's approval.

- **P — Reconcile, don't pre-classify.** When an action can target new *or* existing records, don't make the user declare which. Let the system match and report; expose one door, not one-per-record-state.
- **P — Map user-facing splits to safe-vs-destructive.** Before surfacing a fork, check whether it's really an implementation detail (insert/update). Reserve user friction for destructive operations only; treat safe/additive ones as defaults.
- **P — Conditional steps, proportional to input risk.** Show confirmation steps only when the specific input warrants them. Simple inputs get a single screen; risky inputs earn exactly the confirmations they need.
- **P — Prefer behaviour over prose for rules.** Turn format rules into the template, validation into feedback, and defaults into behaviour. Keep only judgment-risk warnings visible; put the full ruleset one click away.
- **P — Action-left / meta-right file modal.** For file-upload operations, put the action (file, destination, key toggle) on the left and quiet reference (formats, limits, guidance, link) on the right; gate the primary CTA on a file being present.
