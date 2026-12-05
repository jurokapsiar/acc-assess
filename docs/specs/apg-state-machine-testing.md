# Spec: State-Machine APG Testing, Report State Diagrams, and Precision/Recall Eval Suite

- **Status:** Draft specification (spec only — no implementation or implementation plan)
- **Covers:** Validation review Point 5 (`new-tools.md` #1 — APG keyboard conformance runner; `TODO.md` — precision/recall eval suite & multi-model validation) + Juraj's architectural direction for pushable per-pattern state machines, post-analysis journey compounding, and report state diagrams with issue highlighting
- **Target repository:** `jurokapsiar/acc-assess`
- **Primary references:**
  - Stately MBT docs: `https://stately.ai/docs/model-based-testing`
  - Stately MBT skill: `https://github.com/statelyai/skills/blob/main/skills/model-based-testing/README.md` (`SKILL.md`)
  - WAI-ARIA APG scraped cache: `skills/accessibility-assessment/knowledge/apg/*.md`
  - Existing contracts: `skills/accessibility-assessment/references/results-schema.md`, `skills/accessibility-assessment/references/inventory.md`, `skills/scope-definition/references/schema.md`, `skills/fix-verify/references/decisions.md`

---

## 1. Purpose, Scope, and Non-Goals

### 1.1 Purpose
Today, WCAG 2.1.1 (Keyboard) and 4.1.2 (Name, Role, Value) for interactive ARIA widgets rely on static axe rules, basic focusability/overlay checks (`checks.mjs`), and manual agent review (`references/criteria-coverage.md`). Ad-hoc key-press scripts miss order-dependent defects (for example: opening a dialog, opening a combobox inside it, pressing `Escape` once, and having the dialog close along with the combobox; or pressing `ArrowRight` past the last tab and failing to wrap).

This specification defines three tightly coupled capabilities:
1. **Per-pattern APG state machines & journey-driven compounding** using XState model-based testing (`@xstate/test`). Canonical pattern machines ship with the skill; project-specific overrides and compounded journey machines live in the target app repository (`.a11y/machines/`) so teams can commit, diff, visualize in Stately, and run them in CI.
2. **Report state diagrams with issue highlighting** rendered as self-contained, offline, accessible inline SVGs in `report.html`, visually highlighting failed, review, and uncovered states and transitions and linking them directly to findings and fix files.
3. **A precision/recall evaluation suite** built on a labeled positive/negative HTML fixture corpus to measure false-positive and false-negative rates across automated engines (including `apg`) and across LLM models (`claude plugin eval` compatible).

### 1.2 Scope (v1)
- **7 priority APG patterns** from `skills/accessibility-assessment/knowledge/apg/`:
  `dialog-modal`, `menu-button`, `tabs`, `combobox`, `listbox`, `accordion`, `disclosure`.
- **Compound journey state machines** composed from `inventory.json`, `journeys.json`, and discovered widget instances after initial analysis.
- **New `assess.mjs` check phase** `--checks ...,apg` emitting `source: "apg"` findings into `results.json` (`schemaVersion: 1`, additive fields only), plus `fixes.mjs` and `verify.mjs` integration.
- **Offline inline SVG state diagrams** in `report.mjs` / `lib/render.mjs` with `check-report.mjs` validation.
- **Eval harness and labeled fixture corpus** for engine precision/recall/F1 and agent/model evaluation.

### 1.3 Non-Goals
- **Not replacing `axe-core`, `AbleDOM`, or screenshot/visual checks.** Consistent with Stately's `model-based-testing` skill (*"Tests the model cannot express, such as screenshots or accessibility audits, stay as they are"*), state machines test stateful keyboard/focus/ARIA interaction sequences only.
- **Not covering all 29 scraped APG patterns in v1.** Remaining patterns (`grid`, `treegrid`, `treeview`, `carousel`, `menubar`, `slider`, etc.) use the same registry contract and can be added incrementally.
- **Not requiring Stately cloud or Stately MCP at runtime.** Stately Studio / MCP is optional at authoring and review time; `assess.mjs`, `report.mjs`, `verify.mjs`, and `eval` run 100% locally and offline.
- **Not covering screen-reader narration** (handled by the optional `screen-reader-validation` skill).

---

## 2. Stately / XState Model-Based Testing Engine & Constraints

### 2.1 Dependency & Wrapper Strategy
Per `https://stately.ai/docs/model-based-testing`:
- **XState v6 beta + `@xstate/test@beta` (2.0 beta)** provides `testPaths()`, `cover.requirements`, `checkUnhandled`, `assertTestCoverage()`, `createPlaywrightSut()`, `strictReplay`, and `propertyTest()`.
- **XState v5 stable + `xstate/graph`** provides `getShortestPaths` / `getSimplePaths` without beta dependencies, but lacks `checkUnhandled`, `cover.requirements`, `assertTestCoverage`, and `createPlaywrightSut`.

**Design decision:** Use `xstate@beta` (v6) and `@xstate/test@beta` (2.0 beta) pinned to exact tested versions in `skills/accessibility-assessment/package.json`, isolated behind a single internal adapter `scripts/lib/apg-mbt.mjs`. No other script in `acc-assess` imports `xstate` or `@xstate/test` directly, so beta API shifts or a future stable v6 upgrade are contained to one module.

- Use `@xstate/test/paths` (`testPaths`, `assertTestCoverage`) for deterministic `assess.mjs` and `verify.mjs` runs (`@xstate/test/paths` does not require `fast-check`).
- Import the main `@xstate/test` entry (`propertyTest`, `failures` store) only when `--apg-mode property` is explicitly requested (`fast-check` as an optional/dev dependency).

### 2.2 Mandatory Authoring & Execution Rules (from Stately MBT `SKILL.md`)
Every built-in and generated machine MUST obey these rules so path generation, coverage gates, and diagrams stay sound (including workarounds for known `@xstate/test@2.0.0-beta.3` issues):

1. **Observable-only states:** Model only what a keyboard/AT user can observe (visibility, focus location/zone, `aria-expanded`, `aria-selected`, `aria-activedescendant`, `aria-modal`, active panel/option). Never model internal React/framework state.
2. **Literal transition targets:** Write every `target` string literally inside transitions (never returned from a helper), and start conditional transition functions with their `if`, so static graph extraction and Stately visualization draw every branch.
3. **Distinct target states for branching functions:** Because a function transition (`E: ({ context }) => ...`) shares one transition coverage ID across branches, give each branch a distinct target state and gate on `stateNodes: 1` as well as `transitions: 1`.
4. **Non-waiting `read()` projection:** `projectModel(snapshot)` and the Playwright SUT's `read()` MUST return the exact same JSON shape. `read()` MUST use non-waiting DOM calls (`evaluate`, `count`, `getAttribute`, `isVisible` with zero wait) so missing UI produces a fast observation mismatch instead of a Playwright timeout.
5. **Deterministic `settle()` and pointer neutralization:** After every key event, `settle()` waits for animation frames / microtasks (bounded, e.g. 150 ms max, never fixed long sleeps). Move the pointer to a neutral position `(0, 0)` after every non-hover event so incidental hover states never contaminate keyboard assertions.
6. **Pre-flight path counting:** Before launching browser contexts, call `testPaths(machine)` without a SUT to count generated paths, validate coverage reachability, and enforce `--max-apg-paths` budgets.
7. **Coverage gate semantics:** Gate pattern machine definitions (in unit tests / authoring) with `assertTestCoverage(coverage, { transitions: 1, stateNodes: 1, unknown: 'fail', sutComparisons: 1 })`. During live assessment of an app under test, a failing path does not abort the whole target — it records the failure on the failing node/edge and continues remaining independent paths.

---

## 3. Per-Pattern APG State Machines (Pushable to Repo)

### 3.1 Two-Tier Machine Storage
1. **Built-in canonical machines** (shipped with the skill):
   ```text
   skills/accessibility-assessment/knowledge/apg/machines/
     index.mjs                  # registry: slug -> machine factory + discovery metadata
     dialog-modal.machine.mjs
     menu-button.machine.mjs
     tabs.machine.mjs
     combobox.machine.mjs
     listbox.machine.mjs
     accordion.machine.mjs
     disclosure.machine.mjs
   ```
   Each file records `apgHash` (SHA-256 of the corresponding `knowledge/apg/<slug>.md`) so `fetch-knowledge.mjs` can flag drift when W3C APG docs change.

2. **Repo-local machines** (in the target app repository, committable & pushable):
   ```text
   .a11y/machines/
     config.json                # optional declarative variant overrides per screen/selector
     <pattern-or-widget>.machine.mjs     # custom or overridden pattern machine
     <journey-id>.compound.mjs           # compounded journey state machine (Section 4)
     <journey-id>.graph.json             # pre-extracted static graph metadata
   ```
   **Resolution precedence:** Repo-local `.a11y/machines/<id>.machine.mjs` > `.a11y/machines/config.json` variant override on built-in machine > built-in canonical machine with auto-detected variant.

### 3.2 Pattern Machine Module Contract
Every `*.machine.mjs` exports:

```js
export const patternMeta = {
  slug: 'tabs', // APG slug or custom id
  version: 1,
  apgUrl: 'https://www.w3.org/WAI/ARIA/apg/patterns/tabs/',
  apgHash: '<sha256-of-knowledge-apg-tabs.md>',
  wcag: ['2.1.1', '2.4.3', '4.1.2'],
  discovery: {
    rootRole: 'tablist',
    childRoles: ['tab'],
    relatedRoles: ['tabpanel'],
  },
  defaultVariant: {
    orientation: 'horizontal', // 'horizontal' | 'vertical'
    activation: 'automatic',   // 'automatic' | 'manual'
    wrap: true,
    deletable: false,
  },
};

/**
 * Returns an XState v6 machine whose states/transitions carry `meta.apg`:
 * { reqId, rule, kind: 'failure' | 'review' | 'suggestion', wcag: string[], optional?: boolean }
 */
export function createPatternMachine(variant = {}, context = {}) { /* ... */ }

/**
 * Projects a model snapshot to the exact shape returned by the Playwright SUT's `read()`.
 */
export function projectModel(snapshot) { /* ... */ }

/**
 * Events that must be no-ops in states where the model does not handle them
 * (passed to `@xstate/test` `checkUnhandled` in a dedicated pass).
 */
export function unhandledEvents(variant = {}) { /* ... */ }
```

### 3.3 Canonical v1 Pattern Specifications
All 7 built-in machines are derived directly from `skills/accessibility-assessment/knowledge/apg/<slug>.md` and aligned with `TODO.md` / `rules.md` severity conventions (notably: Escape-to-close on overlays stays `suggestion` with `wcag: []`, per `TODO.md`).

| Pattern (`slug`) | Discovery Root | Variants | Modeled States | Key Events & Assertions | `checkUnhandled` (Negative) |
|---|---|---|---|---|---|
| `dialog-modal` | `[role="dialog"][aria-modal="true"]`, `dialog[open]` (modal) | `{ hasTrigger: boolean, closeButton: boolean }` | `closed`, `open.initial`, `open.cyclingForward`, `open.cyclingBackward`, `closed.returned` | Open moves focus inside dialog (`apg-focus-not-moved`, 2.4.3). `TAB` at last tabbable wraps to first; `SHIFT_TAB` at first wraps to last; focus never enters inert background (`apg-focus-escaped-modal`, 2.4.3/2.1.1). `ESCAPE` closes dialog (`apg-escape-no-close`, `suggestion`, `wcag: []`) and returns focus to trigger (`apg-focus-not-returned`, 2.4.3). | `TAB` / `SHIFT_TAB` when `open` must never focus an element outside dialog container. |
| `menu-button` | `button[aria-haspopup="menu"]`, `[role="button"][aria-haspopup="menu"\|"true"]` | `{ focusStrategy: 'roving' \| 'activedescendant', openWithArrows: boolean }` | `closed`, `open.firstItem`, `open.nextItem`, `open.lastItem`, `closed.returned` | `closed`: `aria-expanded="false"`. `ENTER`/`SPACE` opens menu (`aria-expanded="true"`, `apg-aria-state-mismatch`, 4.1.2) and focuses first `menuitem` (`apg-focus-not-moved`, 2.1.1). `ARROW_DOWN`/`ARROW_UP` cycle items (`apg-key-no-effect`, 2.1.1). Optional `HOME`/`END`, `ARROW_DOWN`/`ARROW_UP` from closed (`apg-optional-key-unsupported`, `suggestion`). `ESCAPE` closes (`suggestion`) & returns focus to trigger (`apg-focus-not-returned`, 2.4.3). `TAB` closes menu & moves focus out. | `ARROW_LEFT`/`ARROW_RIGHT` on standalone menu-button (not in menubar) must not unexpectedly close or jump focus. |
| `tabs` | `[role="tablist"]` | `{ orientation: 'horizontal' \| 'vertical', activation: 'automatic' \| 'manual', wrap: boolean }` | `outside`, `focused.activeTab`, `focused.movedTab`, `focused.wrappedTab`, `focused.panel` | `TAB` enters `tablist` on the active `tab` (`aria-selected="true"`). Horizontal: `ARROW_RIGHT`/`ARROW_LEFT` move focus and wrap (`apg-key-no-effect`, 2.1.1). Vertical: `ARROW_DOWN`/`ARROW_UP`. Automatic mode updates `aria-selected="true"` + visible `tabpanel` (`apg-aria-state-mismatch`, 4.1.2); manual mode moves focus only until `ENTER`/`SPACE`. `TAB` leaves `tablist` directly to `tabpanel` or next control, not next `tab` (`apg-focus-not-moved`, 2.4.3). Optional `HOME`/`END` (`suggestion`). | Horizontal tablist: `ARROW_UP`/`ARROW_DOWN` must NOT change active/focused tab (preserves page scroll per `tabs.md` Note 3 → `apg-unhandled-key-side-effect`, `review`). |
| `combobox` | `[role="combobox"]` | `{ autocomplete: 'none' \| 'list' \| 'both' \| 'inline', popupRole: 'listbox' \| 'grid' \| 'tree' \| 'dialog' }` | `collapsed`, `expanded.noActiveOption`, `expanded.optionHighlighted`, `collapsed.selected` | `collapsed`: `aria-expanded="false"`. `ARROW_DOWN` / `ALT_ARROW_DOWN` opens popup (`aria-expanded="true"`, `aria-controls` target visible; `apg-aria-state-mismatch`, 4.1.2). `ARROW_DOWN`/`ARROW_UP` updates `aria-activedescendant` while DOM focus remains on the combobox input (`apg-focus-not-moved`, 2.1.1/4.1.2). `ENTER` commits option and collapses. `ESCAPE` collapses popup without leaving combobox (`suggestion`). | `TAB` while expanded closes popup and moves focus to next page control (must not trap focus). |
| `listbox` | `[role="listbox"]` (not owned by a combobox) | `{ orientation: 'vertical' \| 'horizontal', multiselectable: boolean, focusStrategy: 'roving' \| 'activedescendant' }` | `outside`, `focused.firstOption`, `focused.nextOption`, `focused.toggled` | `TAB` focuses selected or first `option`. `ARROW_DOWN`/`ARROW_UP` (or `LEFT`/`RIGHT` if horizontal) moves active option (`apg-key-no-effect`, 2.1.1). Single-select updates `aria-selected="true"` on active option (`apg-aria-state-mismatch`, 4.1.2); multi-select toggles `aria-selected` on `SPACE`. Optional `HOME`/`END` (`suggestion`). `TAB` exits listbox. | Perpendicular arrow keys must not alter selection (`apg-unhandled-key-side-effect`, `review`). |
| `accordion` | Group of ≥2 `[aria-expanded][aria-controls]` buttons inside headings (`h1`–`h6` or `[role="heading"]`) | `{ allowMultiple: boolean, allowCollapseAll: boolean }` | `allCollapsed` / `oneExpanded`, `header1Expanded`, `header2Expanded`, `bothExpanded` | `ENTER`/`SPACE` on collapsed header sets `aria-expanded="true"` and makes controlled panel visible (`apg-key-no-effect`, `apg-aria-state-mismatch`, 2.1.1/4.1.2). On expanded header, collapses unless `!allowCollapseAll` (in which case `aria-disabled="true"` is checked). `TAB`/`SHIFT_TAB` traverses headers and visible panel focusables. Optional `ARROW_DOWN`/`ARROW_UP`/`HOME`/`END` (`suggestion`). | If `!allowCollapseAll`, `ENTER`/`SPACE` on the sole expanded header must leave it expanded. |
| `disclosure` | `button[aria-expanded]` (or `[role="button"][aria-expanded]`) not matching `menu-button` or `accordion` | `{ hasAriaControls: boolean }` | `collapsed`, `expanded` | `collapsed`: `aria-expanded="false"`, controlled content hidden. `ENTER` and `SPACE` both toggle to `expanded` (`aria-expanded="true"`, controlled content visible) and back (`apg-key-no-effect`, `apg-aria-state-mismatch`, 2.1.1/4.1.2). Focus remains on the disclosure button. | `ESCAPE` is NOT required by APG disclosure (must not be flagged if ignored). |

---

## 4. Compounding State Machines from User Journeys

### 4.1 Workflow: Analysis → Composition → Push → Run
Per Juraj's direction, pattern machines are authored once per pattern, then **compounded based on user journeys after analysis**:

1. **Analysis pass:** `scope-definition` produces `scope.json` + `journeys.json` (or `inventory.json` screens/states with `parent`, `steps`, `patterns`), and an initial `assess.mjs` discovery pass identifies concrete widget instances on each screen/state (selectors, roles, detected variants).
2. **Composition (`apg-compose.mjs`):**
   ```sh
   node scripts/apg-compose.mjs \
     --inventory .a11y/inventory.json \
     [--scope .a11y/scopes/<id>/scope.json] \
     [--run .a11y/reports/<timestamp>] \
     --out .a11y/machines/
   ```
   Generates one compound XState v6 module per journey (`.a11y/machines/<journey-id>.compound.mjs`) plus a static graph JSON (`.a11y/machines/<journey-id>.graph.json`).
3. **Human/Agent Review & Commit:** The agent can visualize the generated compound machine in Stately (via Stately MCP if connected) or inspect it in `report.html`, refine variant flags if needed, and **commit/push `.a11y/machines/` into the target repo**.
4. **Execution & Regression:** `assess.mjs --checks apg` and `verify.mjs` load `.a11y/machines/*.compound.mjs` (or run standalone per-pattern machines if no compound machine exists for a target).

### 4.2 Composition Semantics (Hierarchical & Parallel XState Machines)
A compound journey machine is an XState v6 hierarchical statechart with three structural rules:

1. **Journey segments as outer compound states:** Each segment in `journeys.json` (screen or screen+state) becomes a top-level state node (`screen__state`). The segment's `steps[]` become the transition event (`JOURNEY_STEP_<n>`) entering that state.
2. **Discovered widgets as inner sub-machines:**
   - A single widget on a screen mounts as a child compound state inside the screen state.
   - Multiple independent widgets on the same screen mount as sibling child states (or a `type: 'parallel'` state only when their interactions are mutually dependent, e.g., a `dialog-modal` containing a `combobox` or `tabs` containing an `accordion`).
3. **Cross-pattern precedence & handoff rules** (generated automatically when DOM containment or `parent` links show nesting):
   - **Nested Escape precedence:** When an inner popup widget (`combobox`, `menu-button`) is in its `expanded`/`open` state inside an outer `dialog-modal` in its `open` state, `ESCAPE` MUST transition ONLY the inner widget to `collapsed`/`closed` while the outer `dialog-modal` remains `open`. A second `ESCAPE` closes the outer `dialog-modal` and returns focus to the page trigger. If a single `ESCAPE` closes both, emit `apg-nested-escape-bleed` (`failure`, 2.1.1 / 2.4.3).
   - **Widget-to-screen trigger handoff:** When a `menu-button` item or `dialog` button matches a child screen's `trigger` in `inventory.json`, activating that item transitions the outer journey state to the child screen state (and closing the child screen asserts focus return to the originating widget/trigger).
   - **Sibling Tab-order handoff:** When a `tabs` widget's active `tabpanel` contains an `accordion` or `listbox`, `TAB_OUT` of `tablist` asserts focus enters the inner widget's entry point.

### 4.3 State-Space Explosion Controls
Compounding multiple widgets can grow the Cartesian product of states exponentially. `apg-compose.mjs` and `apg-mbt.mjs` enforce four hard bounds:
1. **Default decomposition:** Independent sibling widgets on the same screen are tested sequentially within the screen state (sum of paths: \(P_1 + P_2\)), NOT as a full parallel product (\(P_1 \times P_2\)). Parallel composition is enabled **only** for nested/coupled widgets (e.g., popup inside modal dialog, widget inside tabpanel) or when explicitly marked `"coupled": true` in `.a11y/machines/config.json`.
2. **`cover.requirements` priority:** Path generation uses `testPaths(machine, { cover: { requirements } })` targeting all required APG transitions + cross-pattern handoff requirements first, rather than exhaustive simple-path enumeration.
3. **Context bounding:** Pass `serializeState` / `stopWhen` to collapse equivalent item indices (model a 3-item canonical abstraction: `first`, `middle`, `last` regardless of whether a listbox has 50 items).
4. **Hard path budget:** `--max-apg-paths` (default `25` per standalone widget, `50` per compound journey). Pre-flight path counting runs before browser execution; if a machine exceeds the budget, the runner executes the prioritized requirement paths up to the budget and emits `apg-path-inconclusive` (`review`) disclosing the uncovered transitions.

---

## 5. Playwright SUT, Isolation, Rules, and Pipeline Integration

### 5.1 CLI Surface (`assess.mjs`)
- `--checks ...,apg`: Opt-in check phase in v1 (not in the default `axe,abledom,keyboard,overlay,reflow,text-spacing` list until eval precision meets the release bar in §7.4).
- `--apg-machines <dir>`: Directory of repo-local machines (default: `<inventory-dir>/machines`, i.e. `.a11y/machines`).
- `--apg-patterns <slug,slug>`: Filter which APG patterns run (default: all 7 v1 patterns).
- `--max-apg-widgets <n>`: Max auto-discovered widgets per target (default: `10`; explicit `screen.patterns` widgets are prioritized first).
- `--max-apg-paths <n>`: Max paths per widget/compound machine (default: `25` / `50`).
- `--apg-mode paths|property`: `paths` (default, deterministic `@xstate/test/paths`) or `property` (shrinking randomized sequences via `propertyTest`).

### 5.2 Playwright SUT Adapter & Isolation
- **Fresh context per path (or clean state reset):** Each generated path runs in a fresh Playwright browser context using the target's `storageState` and `emulate` options, replays the target's `plan` (from `inventory.mjs`), locates the widget root, and executes the path's keyboard events (`page.keyboard.press(...)`).
- **Scope & exclusion respect:** Widget discovery is restricted to `screen.scope` (when defined) and excludes elements inside `app.axeExclude`.
- **Destructive-action containment:** Before pressing `Enter` or `Space` on an item (e.g., `menuitem`, dialog confirm button), the SUT checks the element's accessible name against `scope-definition`'s `actionPolicy.forbid` verb list (`delete`, `remove`, `submit`, `pay`, `purchase`, `logout`, `sign out`, etc.). Matching controls are NOT activated unless explicitly allowed by `scope.json`; the transition is recorded as `skipped` and emits `apg-step-skipped` (`review`).
- **Event logging:** Every key press and observed projection is appended to `<run>/steps.jsonl` using the existing `steps-log.mjs` format (`{ ts, target, step, key, pageUrl, focused, outcome }`) with optional `apg: { machineId, pathId, stateId }`.

### 5.3 APG Rule Catalog (`source: "apg"`)
All findings use the standard `results.json` finding shape (`id`, `target`, `source: "apg"`, `rule`, `kind`, `impact`, `wcag`, `title`, `description`, `fix`, `nodes[]`, `context: { phase: "apg" }`, plus optional `apg` metadata).

| Rule ID | Kind | Impact | WCAG | Trigger Condition |
|---|---|---|---|---|
| `apg-focus-not-moved` | `failure` | `serious` | `2.1.1`, `2.4.3` | Opening a modal/menu or pressing a required navigation key did not move focus (or `aria-activedescendant`) to the expected target zone. |
| `apg-focus-escaped-modal` | `failure` | `critical` | `2.4.3`, `2.1.1` | `Tab` or `Shift+Tab` inside a modal dialog moved focus outside the dialog container into inert background content. |
| `apg-focus-not-returned` | `failure` | `serious` | `2.4.3` | Closing a modal dialog or menu-button did not return focus to the still-present invoking trigger. |
| `apg-key-no-effect` | `failure` | `serious` | `2.1.1` | Required APG key (`Enter`, `Space`, arrow key along pattern axis) produced no observable state/focus/selection change. |
| `apg-aria-state-mismatch` | `failure` | `serious` | `4.1.2` | Observed ARIA state (`aria-expanded`, `aria-selected`, `aria-activedescendant`, `aria-modal`) contradicts visible/focused state after a transition. |
| `apg-nested-escape-bleed` | `failure` | `serious` | `2.1.1`, `2.4.3` | In a compound machine, pressing `Escape` in an inner popup (`combobox`, `menu-button`) also dismissed the enclosing `dialog-modal`. |
| `apg-unhandled-key-side-effect` | `review` | `moderate` | `2.1.1`, `3.2.2` | `checkUnhandled` detected an unexpected state/focus change on a key the APG pattern says must be ignored (e.g., `ArrowDown` switching a horizontal tablist). |
| `apg-variant-ambiguous` | `review` | `minor` | `[]` | Discovered widget could match multiple conflicting APG variants (e.g., ambiguous accordion vs disclosure); agent/human confirmation needed. |
| `apg-step-skipped` | `review` | `moderate` | `[]` | Transition skipped because the control matched the destructive-action guard (`actionPolicy.forbid`). |
| `apg-path-inconclusive` | `review` | `minor` | `[]` | Path budget (`--max-apg-paths`) or reset failure left one or more modeled transitions uncovered. |
| `apg-escape-no-close` | `suggestion` | `minor` | `[]` | `Escape` did not close a dialog/menu/combobox (APG convention only; no WCAG SC per `TODO.md`). |
| `apg-optional-key-unsupported` | `suggestion` | `minor` | `[]` | Optional APG key (`Home`, `End`, `ArrowDown` on closed `menu-button`, arrow keys between accordion headers) had no effect. |

### 5.4 Additive `results.json` Schema (`schemaVersion: 1`)
All new fields are optional so existing `results.json` files and runs without `--checks apg` remain 100% valid and byte-identical:

- **`results.engines`**: optional `xstate: "<ver>"`, `'@xstate/test': "<ver>"`.
- **`results.config.apg`**: `{ patterns: string[], machinesDir: string | null, maxPaths: number, maxWidgets: number, mode: 'paths' | 'property', machineHashes: Record<string, string> }`.
- **`target.checks.apg`**: `{ status: 'ok' | 'partial' | 'skipped', widgetsFound: number, widgetsTested: number, capped: boolean }`.
- **`target.stateMachines[]`** (widget-level machines) and **`results.stateMachines[]`** (cross-screen compound journey machines):
  ```jsonc
  {
    "id": "sm-invite-dialog-modal-1",
    "kind": "pattern",                        // "pattern" | "compound"
    "pattern": "dialog-modal",                // APG slug, or null for compound
    "journeyId": null,                        // journey id for compound, else null
    "target": "invite-dialog__default__desktop", // or null for cross-target compound
    "targets": ["invite-dialog__default__desktop"],
    "widget": { "selector": "[role=dialog][aria-label=\"Invite\"]", "name": "Invite", "role": "dialog" },
    "variant": { "hasTrigger": true, "closeButton": true },
    "sourcePath": "knowledge/apg/machines/dialog-modal.machine.mjs",
    "machineHash": "<sha256>",
    "nodes": [
      { "id": "closed", "label": "Closed", "parent": null, "type": "atomic", "initial": true,
        "status": "passed", "findingIds": [] },
      { "id": "open", "label": "Open", "parent": null, "type": "compound", "initial": false,
        "status": "failed", "findingIds": ["F0012"] }
    ],
    "edges": [
      { "id": "e1", "from": "closed", "to": "open", "event": "OPEN", "label": "Click / Enter trigger",
        "optional": false, "status": "passed", "findingIds": [] },
      { "id": "e2", "from": "open", "to": "open", "event": "TAB_WRAP", "label": "Tab (last → first)",
        "optional": false, "status": "failed", "findingIds": ["F0012"],
        "observed": { "key": "Tab", "expected": "focus inside dialog", "actual": "focus moved to a.nav-link outside dialog" } }
    ],
    "coverage": {
      "stateNodes": { "covered": 4, "total": 4 },
      "transitions": { "covered": 5, "total": 6 },
      "unknown": [],
      "sutComparisons": 14
    },
    "paths": [
      { "id": "p1", "events": ["OPEN", "TAB_WRAP"], "status": "failed", "failedAtStep": 1, "findingId": "F0012" }
    ]
  }
  ```
- **`finding.apg`** (on `source: "apg"` findings):
  ```jsonc
  {
    "machineId": "sm-invite-dialog-modal-1",
    "pattern": "dialog-modal",
    "stateId": "open",
    "edgeId": "e2",
    "pathEvents": ["OPEN", "TAB_WRAP"],
    "expected": { "focusZone": "inside-dialog" },
    "observed": { "focusZone": "outside-dialog", "focusedSelector": "a.nav-link" }
  }
  ```
- **Validator (`lib/results.mjs`):** When `stateMachines` is present, validate: unique `id`s; every `edge.from` and `edge.to` references an existing `node.id` in the same machine; every `findingIds[]` entry references an existing `results.findings[].id`; `coverage` counts are non-negative integers with `covered <= total`; `node.status` ∈ `passed | failed | review | suggestion | uncovered | unreached`; `edge.status` ∈ `passed | failed | review | suggestion | uncovered | skipped`.
- **Coverage reporting rule:** Passing `apg` checks on uncapped targets adds `2.1.1`, `2.4.3`, and `4.1.2` to `results.coverage` (contributing to *No issues detected*, never *Pass*, and still downgraded to *Not evaluated* on partial runs or when `target.checks.apg.capped === true`).

### 5.5 `fixes.mjs` and `verify.mjs` Integration
- `lib/verify.mjs`: Add `apg: ['apg']` to `QUICK_DEPS`, `apg: 'apg'` to `PHASE_TO_CHECK`, and `'apg'` to `ENGINE_CHECKS`.
- `fixes.mjs`: For `source: "apg"` findings, include `apg: { machineId, machineHash, pattern, pathEvents, edgeId }` in the `a11y-verify` JSON block and render the minimal failing key sequence in the fix markdown instructions.
- `verify.mjs` replay & decision rules:
  1. **Version/machine check:** Compare `fixMeta.config.apg.machineHashes[machineId]` against the current machine hash; mismatch returns `unverified (incompatible: apg-machine)` unless `--accept-plan-change` is passed.
  2. **Targeted replay:** Run the exact failing `pathEvents` via `testPaths(machine, { fromEvents: [pathEvents], strictReplay: true })` AND the full pattern transitions for that widget so fixing one key doesn't break another.
  3. **Outcome:** Follows the existing 7 rules in `skills/fix-verify/references/decisions.md`. If the widget cannot be relocated or the path is `inconclusive` / `skipped`, verdict is `unverified`, never `fixed`.

---

## 6. Report State Diagrams with Issue Highlighting (`report.html`)

### 6.1 Offline, Accessible Inline SVG Architecture
`report.html` is a single self-contained HTML file opened via `file://` and gated by `check-report.mjs` (zero `pageerror`s, zero external network loads, zero axe violations). Therefore:
- **No external CDN libraries** (no Mermaid CDN, no Stately iframe).
- **Build-time layout in Node:** A new module `skills/accessibility-assessment/scripts/lib/state-diagram.mjs` computes deterministic 2D node/edge geometry (layered Sugiyama/DAG layout supporting nested compound state boxes and self-loop arcs, using either pure-JS layout code or a bundled local dependency) and emits static inline `<svg data-state-diagram="1" data-nodes="<N>" data-edges="<M>" viewBox="0 0 <W> <H>">`.
- **Zero JS required to view; tiny progressive-enhancement script for filtering/fullscreen** matching `render.mjs`'s existing pattern.

### 6.2 Visual Encoding & Issue Highlighting (Never Color Alone)
Status encoding reuses `render.mjs`'s existing CSS custom properties (`--c-fail`, `--c-fail-ink`, `--c-review`, `--c-review-ink`, `--c-pass`, `--c-manual`, `--ink`) and pairs color with stroke geometry and an explicit glyph + text label (WCAG 1.4.1 & 1.4.11 >= 3:1 contrast):

| Status | Node / Edge Fill & Stroke | Stroke Pattern | Badge Glyph | Accessible Label Suffix |
|---|---|---|---|---|
| `failed` | Fill `var(--k-failure)` / Stroke `var(--c-fail-ink)` (2.5 px) + outer halo ring | Solid thick + double border | `×` (with finding count, e.g. `×1`) | `"— failed (1 issue: F0012)"` |
| `review` | Fill `var(--k-review)` / Stroke `var(--c-review-ink)` (2 px) | Dashed (`6 3`) | `!` | `"— needs review (F0015)"` |
| `suggestion` | Fill `var(--k-suggestion)` / Stroke `var(--muted)` (1.5 px) | Dash-dot (`6 2 2 2`) | `i` | `"— suggestion (F0018)"` |
| `passed` | Fill `var(--k-fixed)` / Stroke `#2d6a3e` (1.5 px) | Solid | `✓` | `"— passed"` |
| `uncovered` / `unreached` / `skipped` | Fill `var(--c-track)` / Stroke `var(--muted)` (1.2 px) | Dotted (`2 3`) | `○` | `"— uncovered"` / `"— skipped"` |

- **Initial state marker:** Filled dot (`●`) with arrow pointing into the initial state node (standard statechart notation).
- **Compound states:** Rendered as rounded container rectangles with a header bar (`Screen: Invite dialog`), enclosing child pattern state nodes inside.
- **Interactive issue links:** Every `failed`, `review`, or `suggestion` node and edge label is wrapped in an SVG `<a href="#issues-<slug>">` (or `#review-<slug>` / `#suggestions-<slug>`) with `<title>` and `aria-label`, jumping directly to the corresponding finding card. Hover/focus shows a high-contrast focus ring (`:focus-visible`).

### 6.3 Accessibility & Text Fallback
Each diagram is rendered inside:
```html
<figure class="state-diagram" id="sm-<id>" aria-labelledby="sm-<id>-cap">
  <figcaption id="sm-<id>-cap">
    <strong>Dialog (Modal)</strong> — Invite dialog (`invite-dialog__default__desktop`)
    <span class="sm-pills">5/6 transitions · 1 failure</span>
  </figcaption>
  <div class="sm-controls">
    <!-- Filter toggles (All / Issues only / Uncovered) + Expand fullscreen <dialog> button -->
  </div>
  <div class="sm-canvas">
    <svg data-state-diagram="1" data-nodes="..." data-edges="..." role="group" aria-labelledby="sm-<id>-cap" ...>
      <!-- Legend, compound containers, edges with arrowheads, state nodes, clickable issue badges -->
    </svg>
  </div>
  <!-- CSS-only disclosure() table listing all states, transitions, expected vs observed, and finding links -->
</figure>
```
- The CSS-only `disclosure()` (reusing `render.mjs`'s checkbox pattern, never `<details>` with nested links) contains a semantic `<table>` of all transitions, statuses, expected vs. observed focus/ARIA values, and links to findings — guaranteeing full keyboard and screen-reader parity.
- **No-op guarantee:** When a run has no `stateMachines`, `report.mjs` omits the `#state-machines` section and nav entry completely; existing reports remain byte-identical.

### 6.4 Placement in `report.html`
1. **Top-level `#state-machines` section** (added to `stickyNav` with count = total machines, accent `--t-states`):
   - **Compound journey diagrams** first (also cross-linked from `#journeys` via *"View state diagram"* links).
   - **Per-target widget pattern diagrams** grouped by screen/target.
   - Summary bar showing aggregate transition coverage, state coverage, and count of failing machines.
   - Each diagram has an **Expand** button opening a full-screen `<dialog>` (Escape-closable, reusing `scopeSection`'s dialog pattern) for large compound statecharts.
2. **Inline trace on APG finding cards** (in `#issues`, `#review`, `#suggestions`):
   - Renders the failing event path as a compact step trail: `closed` → `OPEN` → `open` → `TAB_WRAP` → `× failed (focus escaped to a.nav-link)` plus a *"View in state diagram"* anchor link (`#sm-<machineId>`).

### 6.5 `check-report.mjs` Validation Extensions
Extend `expectationsFor()` and `checkReport()` in `skills/accessibility-assessment/scripts/check-report.mjs`:
- `expectationsFor()` adds `stateDiagrams: countOfMachines`.
- `checkReport()` inspects every `svg[data-state-diagram]`:
  1. Count of `svg[data-state-diagram]` matches `expect.stateDiagrams`.
  2. Drawn `.sm-node` count equals `Number(svg.dataset.nodes)` and drawn `.sm-edge` count equals `Number(svg.dataset.edges)`.
  3. Every `.sm-node rect` has finite positive `x`, `y`, `width > 0`, `height > 0`; every `.sm-edge path` has a non-empty `d` attribute with no `NaN`/`undefined`.
  4. Every `<a href="#...">` inside `.state-diagram` resolves to an existing element ID in the document.
  5. At least one `.state-diagram button.expand` opens its `<dialog>` and closes cleanly with `Escape`.

---

## 7. Precision / Recall Evaluation Suite (`TODO.md`)

### 7.1 Goals & Two-Track Design
Pair the APG runner (and existing checks) with a reproducible, labeled benchmark to measure false-positive and false-negative rates across:
1. **Track A — Automated Engine Eval (`npm run eval:engines`):** Deterministic, headless, CI-runnable evaluation of `assess.mjs` (`axe`, `abledom`, `keyboard`, `overlay`, `reflow`, `text-spacing`, `apg`) against labeled local HTML fixtures.
2. **Track B — Agent & Multi-Model Eval (`evals/plugin-evals/`):** Structured eval cases compatible with `claude plugin eval` (per `TODO.md`) to compare models (e.g., Sonnet vs Opus) on end-to-end manual review, `agent-findings.json` schema validity, `annotations.json` precision, and custom state-machine authoring.

### 7.2 Benchmark Corpus Layout
```text
evals/
  fixtures/
    apg-positive/              # intentionally broken widgets (expected failures)
      dialog-no-trap.html
      dialog-no-focus-return.html
      menu-button-no-aria-expanded.html
      tabs-arrow-broken.html
      tabs-vertical-wrong-axis.html
      combobox-focus-stolen.html
      listbox-no-arrow-nav.html
      accordion-missing-expanded.html
      disclosure-div-no-key.html
      compound-dialog-combobox-escape-bleed.html
    apg-negative/              # WAI-ARIA APG compliant widgets (expected 0 APG failures)
      dialog-modal-compliant.html
      menu-button-roving-compliant.html
      menu-button-activedescendant-compliant.html
      tabs-automatic-horizontal-compliant.html
      tabs-manual-vertical-compliant.html
      combobox-list-compliant.html
      listbox-multiselect-compliant.html
      accordion-single-open-compliant.html
      disclosure-compliant.html
      compound-dialog-combobox-compliant.html
    core-checks/               # positive + negative fixtures for axe/abledom/keyboard/overlay/reflow/ts
  labels/
    <fixture-id>.label.json
  plugin-evals/                # Track B prompts, inventories, and rubrics for `claude plugin eval`
  baselines/
    engines-v1.scorecard.json  # committed baseline for CI regression gating
  run-eval.mjs                 # Track A runner + scorer
```

### 7.3 Ground-Truth Label Schema (`*.label.json`)
```jsonc
{
  "schemaVersion": 1,
  "fixtureId": "apg-positive/dialog-no-trap",
  "category": "apg-positive",            // "apg-positive" | "apg-negative" | "core-positive" | "core-negative"
  "inventory": "fixtures/apg-positive/dialog-no-trap.inventory.json",
  "checks": ["axe", "abledom", "keyboard", "overlay", "apg"],
  "expectedFindings": [
    {
      "id": "E1",
      "rules": ["apg-focus-escaped-modal", "modal-focus-escaped"], // canonical equivalence set
      "wcag": ["2.4.3"],
      "kind": "failure",
      "selector": "[role=\"dialog\"]",
      "required": true,
      "notes": "Tabbing past the last button moves focus to the background link."
    }
  ],
  "mustNotFlag": [
    {
      "rules": ["apg-focus-not-returned", "apg-aria-state-mismatch"],
      "reason": "Focus return and aria-modal are implemented correctly in this fixture."
    }
  ]
}
```

### 7.4 Matching, Metrics, and Release Gates
- **Bipartite matching:** Predicted findings (with `kind === 'failure'` for primary precision/recall; `review` and `suggestion` scored in a separate secondary table) are matched 1-to-1 against `expectedFindings` when:
  1. `predicted.rule` is in `expected.rules` (or matches the same rule group when `--match-by wcag` is selected for cross-engine/agent comparison), AND
  2. `expected.selector` is omitted or matches at least one `predicted.nodes[].selector` (or `widget.selector`).
- **Metrics computed overall, per check (`source`), per APG pattern, and per WCAG SC:**
  - `TP`: matched `required: true` expected findings.
  - `FP`: unmatched predicted `failure` findings (with `hardFP` count for hits against `mustNotFlag`).
  - `FN`: unmatched `required: true` expected findings.
  - `Precision = TP / (TP + FP)` (1.0 if `TP + FP === 0`).
  - `Recall = TP / (TP + FN)` (1.0 if `TP + FN === 0`).
  - `F1 = 2 * Precision * Recall / (Precision + Recall)`.
  - `FPR_negative = negativeFixturesWithAnyFailure / totalNegativeFixtures`.
  - `ReviewNoise = unmatchedReviewFindings / totalFixtures` (tracks over-conservative `review` noise without penalizing failure precision).
- **CI Regression Gate (`--baseline`):**
  - Fails non-zero if any `hardFP > 0`, or if `Precision` or `Recall` drops below the committed baseline beyond a configurable tolerance (default `0.00` for deterministic Track A).
- **Promotion bar for `--checks apg`:** Before `apg` is added to the default `--checks` list, Track A MUST achieve `Precision >= 0.95`, `Recall >= 0.90`, and `FPR_negative === 0` across all 10 `apg-negative` compliant fixtures.

### 7.5 Track B (Multi-Model Agent Eval)
Each Track B case specifies:
- A fixture + `assess.mjs` baseline `results.json`.
- A task prompt (e.g., *"Review this assessment run, write `agent-findings.json` and `annotations.json`, and author a custom state machine for the multi-step wizard"*).
- Automated grading checks reusing `validateAgentFiles()` (`lib/results.mjs`), `testPaths()` syntax/coverage validation for authored machines, and the same `expectedFindings` / `mustNotFlag` bipartite scorer.
- Output writes the same `scorecard.json` schema tagged with `{ model, skillVersion, commitSha, timestamp }` so models can be compared side by side.

---

## 8. Acceptance Examples

### Example 1: Modal Dialog with Broken Focus Trap (Pattern Machine)
- **Setup:** `dialog-no-trap.html` has `<button id="open">Invite</button>` opening `<div role="dialog" aria-modal="true" aria-labelledby="dlg-h">` with 2 focusable buttons; pressing `Tab` on the second button focuses `<a class="bg-link">` outside the dialog.
- **Run:** `assess.mjs --checks apg` discovers `dialog-modal`, runs `testPaths` on `dialog-modal.machine.mjs`.
- **Expected output:**
  - `results.findings` contains `F0001` (`source: "apg"`, `rule: "apg-focus-escaped-modal"`, `kind: "failure"`, `wcag: ["2.4.3", "2.1.1"]`, `apg.pathEvents: ["OPEN", "TAB", "TAB"]`).
  - `target.stateMachines[0]` marks edge `TAB_WRAP` as `status: "failed"`, `findingIds: ["F0001"]`.
  - `report.html` renders `#sm-dialog-modal-1` with the `TAB_WRAP` edge in `--c-fail-ink`, thick stroke + `×1` badge linked to `#issues-apg-focus-escaped-modal`, and passes `check-report.mjs`.

### Example 2: Nested Combobox Inside Modal Dialog (Compound Journey Machine)
- **Setup:** Journey opens `invite-dialog` (`dialog-modal`) containing a role selector (`combobox`). Pressing `Escape` while the combobox listbox is expanded closes both the listbox AND the modal dialog.
- **Run:** `apg-compose.mjs` builds `.a11y/machines/invite-flow.compound.mjs` mounting `combobox` inside `dialog-modal.open`. `assess.mjs --checks apg` runs the compound machine.
- **Expected output:**
  - Path `["OPEN_DIALOG", "OPEN_COMBOBOX", "ESCAPE"]` expects `{ dialogOpen: true, comboboxExpanded: false }` but observes `{ dialogOpen: false, comboboxExpanded: false }`.
  - Emits `apg-nested-escape-bleed` (`failure`, `wcag: ["2.1.1", "2.4.3"]`).
  - `report.html` draws the compound diagram with `dialog-modal.open` enclosing `combobox.expanded` and highlights the `ESCAPE` transition as failed.

### Example 3: Compliant Horizontal Manual Tabs (Negative Control)
- **Setup:** `tabs-manual-horizontal-compliant.html` implements WAI-ARIA APG manual tabs (`aria-orientation="horizontal"`, `ArrowRight`/`ArrowLeft` move focus with wrap, `Enter`/`Space` activates panel, `ArrowDown` ignored).
- **Run:** `assess.mjs --checks apg` executes both `cover` paths and `checkUnhandled` (`ArrowDown`, `ArrowUp`).
- **Expected output:**
  - `0` APG findings (`failure`, `review`, or `suggestion`).
  - `target.stateMachines[0].coverage` reports `transitions: covered === total`, `stateNodes: covered === total`, `unknown: []`.
  - Eval harness scores `FP = 0`, `FPR_negative = 0`.

### Example 4: Fix Verification of an APG Failure
- **Setup:** Developer fixes the focus trap in Example 1 and runs `verify.mjs <fix-file>`.
- **Expected output:**
  - `verify.mjs` checks `machineHash`, replays `["OPEN", "TAB", "TAB"]` with `strictReplay: true` plus full `dialog-modal` transitions.
  - All transitions pass with 0 new APG regressions → verdict `fixed`.

---

## 9. Open Questions for Review (with Recommended Defaults)

1. **XState v6 beta (`@xstate/test@beta`) vs. XState v5 stable (`xstate/graph`):**
   - *Tradeoff:* v6 beta provides `checkUnhandled`, `cover.requirements`, `assertTestCoverage`, and `createPlaywrightSut` out of the box (matching the Stately MBT skill), at the cost of beta pinning. v5 stable avoids beta risk but requires writing custom path-coverage and unhandled-event runners.
   - *Recommended default:* Pin exact tested `xstate@beta` + `@xstate/test@beta` versions behind `scripts/lib/apg-mbt.mjs`.
2. **SVG diagram layout engine:**
   - *Tradeoff:* A small pure-JS layered layout in `scripts/lib/state-diagram.mjs` adds zero npm dependencies; bundling `@dagrejs/dagre` (pure JS, MIT, offline) gives cleaner edge routing for compound statecharts with nested boxes.
   - *Recommended default:* Bundle `@dagrejs/dagre` (or equivalent pure-JS offline layout) in `skills/accessibility-assessment/package.json` for compound-node routing, with zero runtime network requests.
3. **Opt-in vs. default `--checks apg`:**
   - *Recommended default:* Opt-in (`--checks ...,apg`) in v1 until Track A evals hit `Precision >= 0.95`, `Recall >= 0.90`, and `FPR_negative === 0`; then promote to default.
4. **Repo-local machine authoring format (`.a11y/machines/`):**
   - *Recommended default:* ES modules (`*.machine.mjs`, `*.compound.mjs`) exporting XState v6 machines directly (compatible with Stately Studio / MCP and Node without a build step), plus an optional declarative `.a11y/machines/config.json` for teams that only need variant overrides.
5. **Eval corpus location:**
   - *Recommended default:* Top-level `evals/` directory (shared across `accessibility-assessment`, `scope-definition`, and optional `screen-reader-validation`) rather than nested inside a single skill.
