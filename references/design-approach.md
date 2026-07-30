# Design Approach

## How this project works

Design for Glific happens through **iterative high-fidelity HTML prototypes** — not Figma, not wireframes. Every design decision is built directly as a working prototype in HTML/CSS/JS, then refined through iteration with the PM (Noopur). This means:

- The prototype IS the spec — it shows exact layout, interaction, edge cases, and copy
- Changes are made live in the file, reviewed in the browser, and iterated immediately
- Design decisions are documented in a separate markdown file as they are made
- The goal is always: something a developer can implement directly from the prototype

---

## File structure

Design work lives under `/Users/noopurvarma/Glific/Glific-design/`, organised by feature area. **Always read/write from the correct subfolder, never the root.**

**HSM Templates — `design/`**

| File | What it is |
|---|---|
| `hsm-list.html` | HSM Templates listing page — table, filters, expand rows, hover tooltips, template library modal |
| `hsm-create-hifi.html` | Create new template form — all fields, validation states, AI Assist, live preview panel, template picker modal |
| `add-hsm-language.html` | Add / view / fix a language version — two-card layout, tabbed language table, reapply flow |
| `template-library.html` | Pre-built template library / picker |
| `design-decisions.md` | Every HSM design decision with date, rationale, alternatives rejected. Updated at end of each session. |
| `hsm-redesign.md` | Full interaction reference: all flows, component behaviours, state transitions, data model |

**Flow Editor — `design/Flow-editor/`** — redesign of the visual flow (chatbot) builder canvas

| File | What it is |
|---|---|
| `flow-canvas-v1.html` | Main canvas prototype |
| `behaviour-canvas-node-states.html` | Node state behaviours on the canvas |
| `flow-concept-b.html`, `flow-concept-b-entry-concepts.html` | Alternative concept B and its entry-point concepts |
| `flow-editor-design-decisions.md` | Node taxonomy, naming/vocabulary, canvas decisions |
| `flow-editor-approach-comparison.md`, `flow-concept-b-decisions.md` | Approaches weighed and concept-B decisions |

**System→Operator Communication framework — `Error-handling/`** — how Glific communicates state (errors, warnings, info, success, progress) to operators. Grounded in code-audit issue #5341.

| File | What it is |
|---|---|
| `index.html` | Browsable hub — entry point linking every prototype and reference |
| `glific-communication-framework.md` | The framework: 5 message classes, 4-tier urgency ladder, 3 surfaces, error mapper, adoption model |
| `process-and-decision-log.md` | How the work was done + proposed decisions D-01…D-12 |
| `error_framework_worksheet.xlsx` | Classification worksheet — the live migration backlog + compliance tracker |
| various HTML | Notification-centre variants, activity surfaces, blocked composer, persistent banner, status tiles, coverage matrix, UI element set |

**GitHub repo:** `github.com/noopurvarma/design-glific`  
**Live previews:** `https://noopurvarma.github.io/design-glific/design/[filename].html`

---

## Design principles (established through this project)

These principles emerged from working on the HSM redesign and apply broadly to Glific product design:

**1. Transparency over fake progress**
Glific has no visibility into Meta's review pipeline. Never show a progress bar or real-time status for external processes. Instead: tell the user exactly what we know, what we don't, and what to expect (e.g., "usually 24–48 hours; we'll notify you").

**2. Permanent decisions need visible friction**
The Template ID cannot be changed after submission. Design must make this impossible to miss — not just a tooltip, but a prominent callout before the first submission, and a locked read-only state afterwards.

**3. Multi-lingual is first-class**
Language is the second field in the create form (not buried in settings). Language chips appear on the list page. Adding a language version is a primary CTA, not an advanced feature. Most templates will have 1 language, but the design should make 5+ feel natural too.

**4. Error states, not silent failures**
Never strip invalid characters from inputs silently — show an error state and leave the input intact. Never suppress a field error — show it visibly. PMs assume "nothing happened" means "it worked".

**5. Separate inspect from act**
Clicking a rejected language row opens a locked read-only view (inspect). "Edit & Re-apply" opens the editable form (act). These are different intents and must be different affordances. Do not pre-emptively open an edit form when the user might just be reading.

**6. Secondary actions belong in overflow menus**
Low-frequency utility actions (Copy UUID, Duplicate template) live in the 3-dot overflow menu. High-frequency actions (Add language, View) live as visible icon buttons. Delete is never in a casual overflow menu — it requires a deliberate flow.

**7. WhatsApp preview = no metadata**
WA-style preview bubbles show message content only: body, footer, buttons, media placeholder. Never show timestamps ("9:41 AM") or read-ticks (✓✓) in a template preview — those belong to a sent message, not a template definition.

---

## Principles from the System Communication (error) framework

These emerged from the `Error-handling/` project and apply to any feature that surfaces system feedback:

**8. Class before treatment**
Every system→operator message is one of five classes — Error, Warning, Information/status, Success/confirmation, Progress/async. Decide the class first, because it decides whether the message even persists. Information and Success are transient by default (toast or inline confirmation) and should almost never sit in a persistent log. Mixing classes into one channel is what made the Notifications tab noise.

**9. Urgency, not category, sets loudness**
A four-tier ladder: Silent → Passive → Prominent → Blocking. Reserve the loud tiers; email is the reach channel when the operator is away. The bell badge counts errors and warnings only — never info/success, or people learn to ignore it.

**10. Match the affordance to the owner**
Network/timeout/server → Retry. User-fixable → Fix inline. Glific-owned / permission / suspended → Contact support (never Retry). Offering Retry on an unrecoverable error is an anti-pattern.

**11. Never render a raw system string**
Route every backend/provider/Stripe message through a mapper: known → friendly copy, unknown → generic fallback, raw always logged and available behind "Show details." This is copy review enforced in code.

**12. Surfaces are separated by purpose**
Notifications (errors/warnings — the bell), Activity (info/success — quiet, no badge), and Status/monitoring (3rd-party connections, wallet, messaging health). Org-level Critical states (suspended, low balance, rate-limit) need a persistent banner — the one UI primitive Glific was missing.

**13. Adoption via gates, not a one-off cleanup**
Five audit gates — Aware, Right place, Understandable, Actionable, Correct — go into the PR template and definition of done; a boy-scout ratchet brings each feature into compliance when next touched. A framework that lives only in a doc re-scatters within months.

## Principles from the Flow Editor

From the `design/Flow-editor/` project:

**14. Name nodes for the PM's intent, not the developer's**
"Branch by [x]" (not "Split by [x]"); "Track response" (not "Track"/"Analytics"). Consistent prefixes make the node flyout scannable. Vocabulary is sourced from Glific's own documentation, and one node should never have two names across surfaces.

**15. Group by intent, keep labels quiet**
Long node lists are sub-grouped by who/what is affected (e.g. Act → Contact · Track response · Integrations · Flow · Ask for help). Sub-group labels are visible but de-emphasised (small grey caps) so they aid scanning without adding noise. A label is placed by what it acts on — "Label incoming message" tracks the message, so it lives under Track response, not Contact.

---

## Documentation rhythm

**During a session:**
- Build and iterate in the HTML prototypes
- Note decisions as they happen (can be captured informally in conversation)

**At the end of each session:**
- Update `design-decisions.md` with new decisions (D-NN format, date, rationale, alternatives rejected)
- Update `hsm-redesign.md` if any interaction, flow, or component behaviour changed

This keeps the documentation in sync with the prototype and means any new session can load the docs and have full context without re-reading code.

---

## How to work on a prototype file

1. **Always `Read` the file before editing** — never assume the current state
2. **Use `Edit` for targeted changes** — not full rewrites unless the change is sweeping
3. **Check for ripple effects** — e.g., removing a column from a table requires updating the colgroup, thead, tbody row render, expand sub-rows, and colspan values
4. **Test in browser** — after each change, open the file to verify visually
5. **Update docs** — design-decisions.md and hsm-redesign.md at end of session

## CSS conventions in the prototypes

- Colours: green `#119656` (primary), amber `#d97706` (warning), red `#dc2626` (error), `#e4f7b0` (WA bubble)
- Font: Heebo (Google Fonts, loaded via CDN)
- Tooltips: CSS `data-tip` pseudo-elements (not native `title` attributes)
- Dropdowns that need to overflow card boundaries: parent card must have `overflow:visible`, not `overflow:hidden`
- WA preview panels: dark green gradient background, `#e4f7b0` bubble — no timestamp, no read-ticks
