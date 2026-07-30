# Import Contacts — Use-Case Test Scenarios

Purpose: pressure-test the single-door **Import contacts** flow across real Programme-Manager situations, from clean happy paths to messy migrations. For each case we trace what the user does, whether the **Review** screen should appear, and a verdict on whether the design holds or exposes a gap.

**Flow recap.** A fixed 3-step wizard, identical for every case: **1 Upload → 2 Review changes → 3 Done**. Step 2 always summarises exactly what will change (new created, existing added, rows skipped) with the update-fields toggle and skip link shown *when relevant*. The steps never change between cases (D-05); only Step 2's numbers and which optional elements appear differ.
**Note.** These use cases are a **validation lens for us**, not a user-facing feature — a real user never picks a "case." We use them to confirm the one wizard handles every data shape correctly.

---

## Case 1 — Onboard a fresh cohort *(happy path)*
**Situation:** PM has a clean spreadsheet of 200 brand-new beneficiaries (name, phone) from an enrolment drive. Wants them all in "11th Admissions notifs".
**File:** name, phone. All new numbers. No `collection` column. No field data.
**Through the flow:** Open from inside the collection → destination pre-filled → add file → (opt-in as appropriate) → Proceed. Nothing to confirm → **Review is skipped** → processing → result: "200 created, added to 11th Admissions notifs."
**Verdict:** ✅ Holds. This is the 80% case and it's a single screen. Validates the core promise: simple data = no wizard.

---

## Case 2 — Add a list where some already exist
**Situation:** PM uploads 500 people for a new campaign; unknown to them, 40 are already Glific contacts.
**File:** name, phone. 460 new, 40 existing. No `collection` column. No field data.
**Through the flow:** Add file → Proceed. New contacts are created; the 40 existing are simply *added to the collection* (safe, additive) with their info untouched. → **Review skipped** → result: "460 created · 40 added to collection."
**Verdict:** ✅ Holds — and this is the payoff of killing the two-door split: the user never had to know or declare that 40 already existed. The old design would have skipped those 40 and sent the user to a second tool.
**⚠️ Open question (A):** Is it acceptable that "40 already existed" is only revealed in the *result*, with no pre-commit heads-up? For a plain add we think yes. Flag for confirmation.

---

## Case 3 — Bulk-update a field on existing contacts
**Situation:** PM needs to set `language = Hindi` for 500 people already in Glific (they were imported earlier with the wrong default).
**File:** phone, language. All existing. No new collections.
**Through the flow:** Add file → Proceed. The file carries field data for existing contacts → this is a potential **overwrite** → **Review appears**. The "Also update existing contacts' fields" toggle is **off by default**; the PM must turn it **on** for the language change to apply.
**Verdict:** ✅ Holds — the destructive action (changing saved data) is gated behind a deliberate opt-in (D-07).
**⚠️ Open question (B):** If the PM *forgets* to toggle it on, the language column is silently ignored and the result says "500 added to collection" — technically true, but they may think the update happened. Does the Review need a clearer "your file has field updates that are currently switched off" nudge?

---

## Case 4 — Route people to several different collections
**Situation:** PM has a mixed list and wants some in "Survey done", some in "Needs follow-up".
**Resolved by design:** There is **no per-row `collection` column** (D-02). One file = one destination collection. So this is done as **two separate imports** — filter the list, import batch A into "Survey done", batch B into "Needs follow-up" — or by using flow Add-to-collection nodes for rule-based routing.
**Verdict:** ✅ Resolved, deliberately. We traded one-file-many-collections power for a single, always-visible destination and no invisible file-driven behavior. This removed the earlier open question about whether a `collection` column should force a Review, and the risk of import spawning staff-less collections.
**Trade-off to accept:** Power users who relied on the old comma-separated `collection` column now run multiple imports. Flagged as the known cost of D-02.

---

## Case 5 — The complex mixed import *(flagship)*
**Situation:** PM uploads a program roster into "11th Admissions notifs": some brand-new people, some existing, plus a `language` field that would change existing contacts' saved language.
**File:** name, phone, language. Mixed new/existing. 40 rows with bad phones.
**Through the flow:** Add file → Proceed → **Review appears** with everything to confirm:
- Stats: 1,180 new · 260 existing · 40 will skip
- All contacts are added to **11th Admissions notifs**
- ☐ Also update the 260 existing contacts' fields *(the destructive action — off by default)*
- Download the 40 skipped rows
→ Confirm → result.
**Verdict:** ✅ Holds — this is where the conditional Review earns its place: the field-update risk and the skipped rows *summon* the review, in one screen, not a 4-step wizard. With the `collection` column dropped (D-02), destination is unambiguous and there are no staff-less collections to worry about — the review is now purely about the one destructive choice (overwrite fields) plus the skip report.

---

## Case 6 — Migration from another CRM *(scale + mess)*
**Situation:** PM migrates 5,000 contacts from an old system. Data quality is poor: some phones missing country codes, some blank names, duplicate rows within the file, several target collections.
**File:** name, phone, `collection`, custom fields. 5,000 rows, ~600 problematic.
**Through the flow:** Review appears; stats show a large "will skip" count; the guidance line ("import in small batches") is relevant here; skipped rows are downloadable.
**Verdict:** ⚠️ Partially holds, surfaces two gaps:
1. **Scale vs "small batches."** We *advise* small batches but don't enforce or help chunk a 5,000-row file. A migration PM will paste all 5,000. Should the flow warn/soft-cap at a threshold?
2. **In-file duplicates.** Two rows with the same phone — which wins? The design has never specified de-duplication *within* a single upload (only against existing contacts). Needs a rule.
**Recovery loop (6b):** PM downloads the ~600 skipped rows, fixes country codes, re-uploads just those → clean import. ✅ The download-and-re-upload loop is the right recovery model, and it works because errors never block the good rows.

---

## Open questions these cases surface

| # | Question | Raised by | Status |
|---|---|---|---|
| A | Is a *result-only* reveal of "N already existed" enough, or is a pre-commit heads-up needed for plain adds? | Case 2 | open |
| B | When field-update is toggled off but the file has field columns, is it clear those changes were *not* applied? | Case 3 | open |
| C | ~~Should a `collection` column always trigger a Review?~~ | Case 4 | **resolved — column dropped (D-02)** |
| D | At what row count do we warn about batch size — and should we help chunk large files? | Case 6 | open |
| E | How are duplicate rows *within one file* resolved (last-wins, first-wins, error)? | Case 6 | open |

## What the spectrum confirms

- The single door **holds cleanly** for Cases 1–3 and 5 — the majority of real usage, including the flagship complex file.
- The conditional-Review rule (**confirm only what's risky**) is validated: simple files stay one screen; risky files summon exactly the confirmations they need.
- Dropping the `collection` column (D-02) closed the biggest seam (Question C) and removed the staff-less-collection risk entirely.
- The remaining unresolved seams are about **field-update visibility** (B) and **scale/quality mechanics** (D, E) — not the door count or the destination model. The structural decisions are sound; what's left is edge-case polish.
