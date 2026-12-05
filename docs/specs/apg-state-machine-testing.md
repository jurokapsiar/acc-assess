# Spec: State-Machine APG Testing, Report State Diagrams, and Precision/Recall Eval Suite

- **Status:** Draft specification (spec only — no implementation or implementation plan)
- **Covers:** Validation review Point 5 (`new-tools.md` #1 — APG keyboard conformance runner; `TODO.md` — precision/recall eval suite & multi-model validation) + Juraj's architectural direction for pushable per-pattern state machines, post-analysis journey compounding, and report state diagrams with issue highlighting
- **Target repository:** `jurokapsiar/acc-assess`
- **Primary references:**
  - Stately MBT docs: `https://stately.ai/docs/model-based-testing`
  - Stately MBT skill: `https://github.com/statelyai/skills/blob/main/skills/model-based-testing/README.md` (`SKILL.md`)
  - WAI-ARIA APG scraped cache: `skills/accessibility-assessment/knowledge/apg/*.md`
  - Existing contracts: `skills/accessibility-assessment/references/results-schema.md`, `skills/accessibility-assessment/references/inventory.md`, `skills/scope-definition/references/schema.md`, `skills/fix-verify/references/decisions.md`, `rules.md`

---

## 1. Purpose, Scope, and Non-Goals

### 1.1 Purpose
Today, WCAG 2.1.1 (Keyboard), 2.1.2 (No Keyboard Trap), 2.4.3 (Focus Order), and 4.1.2 (Name, Role, Value) for interactive ARIA widgets rely on static axe rules, basic focusability/overlay checks (`checks.mjs`), and manual agent review (`references/criteria-coverage.md`). Ad-hoc key-press scripts miss order-dependent defects (for example: opening a dialog, opening a combobox inside it, pressing `Escape` once, and having the dialog close along with the combobox; or pressing `ArrowRight` past the last tab and losing focus).

This specification defines three coupled capabilities:
1. **Per-pattern APG state machines & journey-driven compounding** using XState model-based testing (`@xstate/test`). Canonical pattern machines ship in tracked skill files; project-specific overrides and compounded journey machines live in the target app repository (`.a11y/machines/`) as declarative JSON so teams can commit, diff, visualize in Stately, and run them in CI without arbitrary code execution.
2. **Report state diagrams with issue highlighting** rendered as self-contained, offline, accessible inline SVGs in `report.html`, visually highlighting failed, review, suggestion, and uncovered states/transitions and linking them directly to per-occurrence finding anchors and fix files.
3. **A precision/recall evaluation suite** built on a broad labeled fixture corpus (official W3C APG examples, mainstream UI libraries, accessible non-APG controls, and single-fault mutations) to measure precision, recall, F1, false-positive rate, and flakiness across automated engines and LLM models.

### 1.2 Scope (v1)
- **7 priority APG patterns** from `skills/accessibility-assessment/knowledge/apg/`:
  `dialog-modal`, `menu-button`, `tabs`, `combobox` (listbox popup only in v1), `listbox`, `accordion`, `disclosure`.
- **Compound journey state machines** composed from `inventory.json`, `journeys.json`, and discovered widget instances after initial analysis.
- **New opt-in `assess.mjs` check phase** `--checks ...,apg` emitting `source: "apg"` findings into `results.json` (`schemaVersion: 1`, additive fields only), plus `fixes.mjs` and `verify.mjs` integration.
- **Offline inline SVG state diagrams** in `report.mjs` / `lib/render.mjs` with extended `check-report.mjs` validation (including zero external network loads and zero axe violations on `report.html`).
- **Eval harness and labeled fixture corpus** for engine precision/recall/F1/flakiness and agent/model evaluation.

### 1.3 Non-Goals
- **Not replacing `axe-core`, `AbleDOM`, or screenshot/visual checks.** Consistent with Stately's `model-based-testing` skill (*"Tests the model cannot express, such as screenshots or accessibility audits, stay as they are"*), state machines test stateful keyboard/focus/ARIA interaction sequences only.
- **Not covering all 29 scraped APG patterns in v1** (or `combobox` grid/tree/dialog popups, shadow DOM, or cross-origin iframes). Remaining patterns use the same registry contract and can be added incrementally.
- **Not requiring Stately cloud or Stately MCP at runtime.** Stately Studio / MCP is optional at authoring and review time; `assess.mjs`, `report.mjs`, `verify.mjs`, and `eval` run 100% locally and offline.
- **Not covering screen-reader narration** (handled by the optional `screen-reader-validation` skill).

---

## 2. Stately / XState Model-Based Testing Engine & Adapter Contract

### 2.1 Dependency Pinning & Wrapper Isolation
Per `https://stately.ai/docs/model-based-testing`:
- **XState v6 beta + `@xstate/test@beta`** provides `testPaths()`, `cover.requirements`, `checkUnhandled`, `assertTestCoverage()` (including `transitionTargets`), `createPlaywrightSut()`, `strictReplay`, and `propertyTest()`.
- **XState v5 stable + `xstate/graph`** avoids beta dependencies but lacks `checkUnhandled`, `cover.requirements`, `assertTestCoverage`, and `createPlaywrightSut`.

**Decision:** Pin exact tested versions — `xstate@6.0.0-beta.8` and `@xstate/test@2.0.0-beta.5` (committed in `skills/accessibility-assessment/package.json` and `package-lock.json`) — behind a single internal adapter `skills/accessibility-assessment/scripts/lib/apg-mbt.mjs`. No other module imports `xstate` or `@xstate/test`.
- Deterministic runs (`assess.mjs`, `verify.mjs`) import `@xstate/test/paths` only. Because peer dependencies (`fast-check`, `vitest`, `zod`, `effect`) are optional, `@xstate/test/paths` adds only `xstate`.
- `--apg-mode property` imports `@xstate/test` (`propertyTest`) and requires `fast-check` (optional dependency; missing `fast-check` exits with an actionable error).

### 2.2 Execution & Authoring Rules (Adapter Contract)
`apg-mbt.mjs` and all machines MUST enforce these rules (aligned with `@xstate/test@2.0.0-beta.5` and Stately MBT `SKILL.md`):

1. **Plan-once, execute-per-path error collection:** `testPaths()` throws `ModelTestFailureError` on the *first* failing path. To evaluate all edges and populate `stateMachines[].paths[]` without aborting on the first failure:
   - First, plan paths **without a SUT** (`testPaths(machine, { pathGenerator, ... })`).
   - Second, execute each planned path individually inside `try/catch` via `testPaths(machine, { paths: [p], sut })`. Because each call returns its own per-path coverage object, `apg-mbt.mjs` merges all per-path coverage results (unioning covered `stateNodes`, `transitions`, `transitionTargets`, `unknown`, and summing `sutComparisons`) into a single aggregate `coverage` object for `stateMachines[].coverage` and the `assertTestCoverage` unit-test gate.
   - On `ModelTestFailureError`, map the failing step index to the exact `(stateId, edgeId)` pair.
   - **Cascade deduplication:** One broken transition fails every planned path that shares that prefix. Emit **one** finding per `(widget, first diverging edgeId)`, skip or short-circuit remaining paths sharing that failed prefix, and mark downstream edges `unreached` (never `failed`).
   - **Confirm-before-reporting:** Re-run any failing path once in a fresh context. If the failure does not reproduce, downgrade it to `apg-path-inconclusive` (`review`) rather than emitting a flaky failure.
2. **Path generator selection:**
   - **Standalone pattern machines** MUST pass `pathGenerator: 'edges'` explicitly (the default `'shortest'` skips transitions returning to previously visited states, such as wrap-around, `Escape` close, and toggle-back).
   - **Unhandled-key checks** run in a separate `testPaths(machine, { checkUnhandled, sut })` pass (which implies `'edges'`; whether `checkUnhandled` can be combined with `cover` is to be verified against `@xstate/test@2.0.0-beta.5` during implementation, so running it as a separate pass is the safe default).
   - **Compound journey machines** use `cover` (`cover: { requirements }`) to prioritize required transitions and cross-pattern handoffs. Because `cover` is an experimental planner whose `cover.maxPaths` *throws before creating a session* rather than truncating, `apg-mbt.mjs` plans without `cover.maxPaths` (or catches overflow and falls back to `'edges'`) and applies its own deterministic priority truncation up to `--max-apg-paths`:
     `required APG transitions > cross-pattern handoffs > optional APG transitions > unhandled-key probes`.
   - Each requirement in `meta.apg.reqId` is also written to `meta.requirements` (for `coverage.requirements`) and compiled by `apg-mbt.mjs` into `cover.requirements` step predicates (`({ event, snapshots }) => ...`).
3. **`createPlaywrightSut` configuration:**
   - Default Playwright oracles fail steps on console errors, page errors, unhandled rejections, and any HTTP `>= 400` (which would turn a 404 favicon into an APG failure). `apg-mbt.mjs` MUST set `oracles: false` and log any console/page/HTTP errors to a non-finding diagnostic field on the run.
   - `createPlaywrightSut(page)` wraps a single `page`; therefore context lifecycle (`reset` via fresh context or clean reload — see §5.2) is owned by `apg-mbt.mjs`, not by `createPlaywrightSut`.
   - **Custom `settle()`:** Do NOT rely on `waitForLoadState('load')` or a fixed 150 ms sleep (which flakes on 200–300 ms CSS transitions or async option rendering). Poll `read()` until two consecutive animation frames produce an identical projection, capped at `--apg-settle-ms` (default `1000` ms). Emulate `reducedMotion: 'reduce'` on the APG context unless the target's `state.emulate` specifies otherwise.
   - **Non-waiting `read()`:** `projectModel(snapshot)` and `read()` MUST return identical JSON shapes. `read()` uses strictly non-waiting DOM calls (`evaluate`, `count`, `getAttribute`) so missing elements yield fast observation mismatches rather than 30 s timeouts.
   - **Pointer neutralization:** Move the pointer to `(0, 0)` after every non-hover event on the unguarded APG page so incidental hover states never contaminate keyboard assertions.
4. **Observable-only states & literal targets:**
   - Model only user-observable UI/focus/ARIA state. Write every `target` string literally (never computed dynamically).
   - Gate built-in machine definitions in unit tests with `assertTestCoverage(coverage, { transitions: 1, stateNodes: 1, transitionTargets: 1, unknown: 'fail', sutComparisons: 1 })`.
5. **`propertyTest` mode:** Findings produced under `--apg-mode property` are capped at `kind: 'review'` (non-deterministic shrinking traces) and `verify.mjs` never uses `propertyTest`.

---

## 3. Per-Pattern APG State Machines (Pushable to Repo)

### 3.1 Two-Tier Machine Storage
1. **Built-in canonical machines** (committed & shipped inside the skill — **NOT** under gitignored `skills/accessibility-assessment/knowledge/`):
   ```text
   skills/accessibility-assessment/apg-machines/
     index.mjs                     # registry: slug -> fragment builder + discovery metadata
     dialog-modal.machine.mjs
     menu-button.machine.mjs
     tabs.machine.mjs
     combobox.machine.mjs
     listbox.machine.mjs
     accordion.machine.mjs
     disclosure.machine.mjs
   ```
   Each built-in machine records `apgSectionHash`: SHA-256 of ONLY the normalized *Keyboard Interaction* and *WAI-ARIA Roles, States, and Properties* sections of `knowledge/apg/<slug>.md`. When `fetch-knowledge.mjs` refreshes `knowledge/apg/`, a hash mismatch emits a **warning** (never a run failure) so maintainers know W3C APG guidance changed.

2. **Repo-local machines** (in the target app repository, committable & pushable):
   ```text
   .a11y/machines/
     config.json                   # human-edited variant overrides, activation opt-ins, coupling flags
     <widget-id>.machine.json      # declarative JSON custom/override pattern machine (default)
     <journey-id>.compound.json    # generated declarative JSON compound journey machine (§4)
   ```
   **Why declarative JSON by default (not `.mjs`):** A `.mjs` file inside `<app>/.a11y/machines/` cannot resolve `import 'xstate'` when the target app does not install `xstate@beta` (or uses XState v5), executes arbitrary repo code during `assess.mjs`/`verify.mjs`, and couples committed files to beta JS syntax. Declarative JSON (`formatVersion: 1`, defined below) is compiled into XState v6 machines by `apg-mbt.mjs`, serves directly as the static graph for `state-diagram.mjs` (no duplicate `.graph.json` file), and hashes deterministically.

   **Escape hatch for complex custom logic:** If a team explicitly needs JS guards/projections, `.a11y/machines/<id>.machine.mjs` is supported ONLY when `--allow-machine-code` is passed; it MUST NOT import `xstate` directly and instead exports `export const formatVersion = 1; export function createFragment({ createMachine }, opts) { ... }`.

   **Resolution precedence:** Repo-local `.a11y/machines/<id>.machine.json` (or `.mjs` with `--allow-machine-code`) > `.a11y/machines/config.json` variant override on built-in machine > built-in canonical machine with auto-detected variant.

#### 3.1.1 Declarative JSON Schema (`formatVersion: 1`)
Both `.machine.json` and `.compound.json` use a closed, non-executable schema validated by `apg-mbt.mjs`:
- **DOM binding (`widget`):** `{ root: Locator, parts: { [partName]: Locator } }`, where `Locator` is either a CSS selector string or `{ role, name?, nth? }` (resolved via Playwright `locator()` / `getByRole()`).
- **Event mapping (`events`):** Maps event names to actions. In `.machine.json`, actions are **keyboard-only** (`{ key: "<Playwright key>" }`, e.g., `"ArrowDown"`, `"Shift+Tab"`, `"Alt+ArrowDown"`, `"Escape"`). In `.compound.json`, segment transitions may additionally use `{ journeyStep: "<stepId>" }` (executed via `lib/steps.mjs`). No arbitrary JS or `page.mouse.*` actions are allowed.
- **Expected observation per state (`expect`):** Fixed vocabulary evaluated by `apg-mbt.mjs`'s non-waiting `read()` and matched against `projectModel`:
  - `focusOn`: `"<partName>"` | `"inside:<partName>"` | `"outside:<partName>"`
  - `expanded`: `boolean` (on `root`) or `{ part: "<partName>", value: boolean }`
  - `selected`: `"<partName>"` | `boolean`
  - `visible`: `{ [partName]: boolean }`
  - `activeDescendant`: `"<partName>"` | `null`
- **Declarative guards (`guard`):** No JS expressions. Transitions may specify `{ "notIn": "<stateId>" }` or `{ "in": "<stateId>" }`, compiled by `apg-mbt.mjs` to `({ snapshot }) => !snapshot.matches(...)` / `snapshot.matches(...)`.
- **Fragment references in `.compound.json` (`widgets[]`):** Compound files reference built-in or repo-local pattern fragments by `{ id, use, variant?, widget, nestedIn? }` instead of inlining all pattern states, plus `segments[]` referencing `journeys.json` steps.

**Complete `.machine.json` example** (`.a11y/machines/faq-disclosure.machine.json`):
```json
{
  "formatVersion": 1,
  "id": "faq-disclosure",
  "pattern": "disclosure",
  "widget": {
    "root": { "role": "button", "name": "Shipping details" },
    "parts": {
      "trigger": { "role": "button", "name": "Shipping details" },
      "panel": "#shipping-panel"
    }
  },
  "events": {
    "ENTER": { "key": "Enter" },
    "SPACE": { "key": "Space" }
  },
  "unhandledEvents": ["ESCAPE"],
  "initial": "collapsed",
  "states": {
    "collapsed": {
      "expect": { "focusOn": "trigger", "expanded": false, "visible": { "panel": false } },
      "on": {
        "ENTER": {
          "target": "expanded",
          "meta": { "requirements": ["disclosure.open.enter"], "apg": { "reqId": "disclosure.open.enter", "rule": "apg-key-no-effect", "kind": "failure", "wcag": ["2.1.1"] } }
        },
        "SPACE": {
          "target": "expanded",
          "meta": { "requirements": ["disclosure.open.space"], "apg": { "reqId": "disclosure.open.space", "rule": "apg-key-no-effect", "kind": "failure", "wcag": ["2.1.1"] } }
        }
      }
    },
    "expanded": {
      "expect": { "focusOn": "trigger", "expanded": true, "visible": { "panel": true } },
      "on": {
        "ENTER": {
          "target": "collapsed",
          "meta": { "requirements": ["disclosure.close.enter"], "apg": { "reqId": "disclosure.close.enter", "rule": "apg-key-no-effect", "kind": "failure", "wcag": ["2.1.1"] } }
        },
        "SPACE": {
          "target": "collapsed",
          "meta": { "requirements": ["disclosure.close.space"], "apg": { "reqId": "disclosure.close.space", "rule": "apg-key-no-effect", "kind": "failure", "wcag": ["2.1.1"] } }
        }
      }
    }
  }
}
```

**Complete `.compound.json` example** (`.a11y/machines/invite-flow.compound.json`):
```json
{
  "formatVersion": 1,
  "_generated": true,
  "id": "invite-flow",
  "journeyId": "invite-teammate",
  "sourceHash": "sha256:9f3c...a1b2",
  "initial": "team__default",
  "segments": [
    {
      "id": "team__default",
      "target": "team__default__desktop",
      "next": { "event": "JOURNEY_STEP_1", "journeyStep": "open-invite-modal", "target": "invite-dialog__open" }
    },
    {
      "id": "invite-dialog__open",
      "target": "invite-dialog__open__desktop",
      "widgets": [
        {
          "id": "inviteModal",
          "use": "dialog-modal",
          "variant": { "hasTrigger": true, "startOpen": false },
          "widget": { "root": "[role=\"dialog\"][aria-modal=\"true\"]", "parts": { "trigger": { "role": "button", "name": "Invite" } } }
        },
        {
          "id": "roleCombo",
          "use": "combobox",
          "variant": { "autocomplete": "list", "focusStrategy": "activedescendant", "requiresInput": false },
          "widget": { "root": "[role=\"combobox\"]", "parts": { "listbox": "[role=\"listbox\"]" } },
          "nestedIn": "inviteModal.open"
        }
      ],
      "guards": {
        "inviteModal.open.ESCAPE": { "notIn": "inviteModal.open.roleCombo.expanded" }
      }
    }
  ]
}
```

### 3.2 Composable Pattern Module Contract
Because XState cannot mount a finished machine as a child state node and single-machine traversal does not explore invoked child actors, every built-in pattern module exports a **state-node fragment** and **projection fragment** (wrapped into a standalone machine only for single-widget runs):

```js
export const patternMeta = {
  slug: 'tabs',
  version: 1,
  apgUrl: 'https://www.w3.org/WAI/ARIA/apg/patterns/tabs/',
  apgSectionHash: '<sha256-of-keyboard-and-aria-sections>',
  discovery: {
    rootRole: 'tablist',
    childRoles: ['tab'],
    relatedRoles: ['tabpanel'],
    exclusions: [], // selectors/roles that must NOT match this pattern
  },
  defaultVariant: {
    orientation: 'horizontal', // 'horizontal' | 'vertical'
    activation: 'automatic',   // 'automatic' | 'manual'
    wrap: true,
    itemCountClass: 'multi',   // 'single' | 'pair' | 'multi' (canonical 1/2/3+ mapping)
  },
};

/**
 * Returns a composable XState v6 state-node config `{ initial, states }` (no outer `createMachine`).
 * Event names and state IDs are scoped by `idPrefix` when composed into a compound machine.
 * Every transition carries `meta: { requirements: [reqId], apg: { reqId, rule, kind, wcag, optional? } }`.
 */
export function createPatternStates(variant, { idPrefix = '', widgetKey = 'root' } = {}) { /* ... */ }

/**
 * Extracts this widget's slice of the observable projection from a compound or standalone snapshot.
 * Compound machines merge fragments into `{ [widgetKey]: projectPattern(snapshot, widgetKey) }`.
 */
export function projectPattern(snapshot, widgetKey = 'root') { /* ... */ }

/** Standalone convenience wrapper: `createMachine({ id, ...createPatternStates(...) })`. */
export function createPatternMachine(variant = {}) { /* ... */ }

/** Events that must be no-ops in states where the model does not handle them. */
export function unhandledEvents(variant = {}) { /* ... */ }
```

### 3.3 Canonical v1 Pattern Specifications & Discovery Rules
Discovery assigns each candidate widget a `confidence` (`high | medium | low`). Low-confidence or ambiguous matches emit `apg-variant-ambiguous` (`review`, `wcag: []`) and **never** emit `failure` findings.

All 7 built-in patterns handle **1-item and 2-item widgets** explicitly (`itemCountClass: 'single' | 'pair' | 'multi'`):
- `single` (1 item): skip arrow-cycling/wrap transitions; assert open/close, initial focus, and ARIA state only.
- `pair` (2 items): model `first` ↔ `last` (no `middle` state).
- `multi` (≥ 3 items): canonical 3-item abstraction (`first`, `middle`, `last`) regardless of whether a listbox has 50 items; disabled tabs/options are excluded from the navigable item list.

| Pattern (`slug`) | Discovery Root & Exclusions | Variants & Special Handling | Key Events & Rule Mapping | `checkUnhandled` |
|---|---|---|---|---|
| `dialog-modal` | `[role="dialog"][aria-modal="true"]`, `dialog[open]` (verified modal via `::backdrop` or inert background). Excludes non-modal dialogs/drawers/popovers. | `{ hasTrigger: boolean, startOpen: boolean }`. When the target `plan` already opens the dialog (`startOpen: true`), omit `closed`/`OPEN` and start in `open`. | Open moves focus inside dialog (`apg-focus-not-moved`, 2.4.3). `TAB`/`SHIFT_TAB` must not land on a **page element outside the dialog** (native `<dialog>.showModal()` moving focus to browser chrome / `document.body`, focus-guard sentinels, and portalled popups owned via `aria-controls`/`aria-owns` are NOT modal escapes; `apg-focus-escaped-modal`, 2.4.3). `ESCAPE` closes (`apg-escape-no-close`, `suggestion`, `wcag: []`). After close: focus lost to `body` → `apg-focus-lost-on-close` (`failure`, 2.4.3); focus on another valid control instead of trigger → `apg-focus-not-returned-to-trigger` (`suggestion`, `wcag: []`). | `TAB`/`SHIFT_TAB` while `open` never focuses an inert page element outside dialog. |
| `menu-button` | `button[aria-haspopup="menu"]`, `[role="button"][aria-haspopup="menu"\|"true"]` controlling a `[role="menu"]`. Excludes triggers inside `[role="menubar"]`. | `{ focusStrategy: 'roving' \| 'activedescendant' }`. Default **non-activating**: do NOT press `Enter`/`Space` on `menuitem`s unless `allowActivate: true` in `config.json`. | `ENTER`/`SPACE` opens menu (`aria-expanded="true"` contradiction → `apg-aria-state-mismatch`, 4.1.2) and focuses first `menuitem` (focus left outside menu → `apg-menu-initial-focus-outside`, `review`, `wcag: []`, matching `initial-focus-outside-overlay` in `rules.md`). `ARROW_DOWN`/`ARROW_UP` cycle items (`apg-key-no-effect` if unreachable by any key, else `apg-arrow-nav-missing` `suggestion`). Optional `HOME`/`END`, `ARROW_DOWN`/`ARROW_UP` from closed (`apg-optional-key-unsupported`, `suggestion`). `ESCAPE` closes (`suggestion`). `TAB` closes and exits (trapped → `apg-keyboard-trap`, 2.1.2). | `ARROW_LEFT`/`ARROW_RIGHT` on standalone menu-button must not unexpectedly close or jump focus (`review`, `wcag: []`). |
| `tabs` | `[role="tablist"]` with ≥ 1 `[role="tab"]`. | `{ orientation: 'horizontal' \| 'vertical', activation: 'automatic' \| 'manual', dir: 'ltr' \| 'rtl', wrap: boolean }`. In `dir="rtl"`, `ArrowLeft` is next and `ArrowRight` is previous. | `TAB` enters `tablist` on active `tab` (`aria-selected="true"`; landing on another tab → `apg-tabs-entry-not-active`, `suggestion`, `wcag: []`). Axis arrows move focus (automatic updates `aria-selected` + visible `tabpanel`; manual waits for `ENTER`/`SPACE`). If arrows fail: `failure` (2.1.1) ONLY if other tabs are also unreachable via `Tab`; if tabs are all-tabbable (accessible non-APG), emit `apg-arrow-nav-missing` (`suggestion`, `wcag: []`). `TAB` exits `tablist` to `tabpanel`/next control. Optional `HOME`/`END` (`suggestion`). | Horizontal tablist: `ARROW_UP`/`ARROW_DOWN` must NOT switch tabs (`apg-unhandled-key-side-effect`, `review`, `wcag: []`). |
| `combobox` | `[role="combobox"]` whose popup is `[role="listbox"]` (v1). `select`-only or `grid`/`tree`/`dialog` popups emit `apg-variant-ambiguous` (`review`, no failures). | `{ autocomplete: 'none' \| 'list' \| 'both' \| 'inline', focusStrategy: 'activedescendant' \| 'roving', requiresInput: boolean }`. Both `aria-activedescendant` (focus stays on input) and roving DOM focus into the listbox are valid implementations. If `requiresInput` (empty listbox until typing), type a configured probe string from `config.json` or mark `apg-variant-ambiguous`. Default **non-submitting**: do not press `Enter` inside a `<form>` unless `allowActivate: true`. | `ARROW_DOWN`/`ALT_ARROW_DOWN` opens listbox (`aria-expanded="true"`, contradiction → `apg-aria-state-mismatch`, 4.1.2). `ARROW_DOWN`/`ARROW_UP` advances active option per `focusStrategy` (`apg-key-no-effect` if options unreachable by any key, else `apg-arrow-nav-missing` `suggestion`). `ESCAPE` collapses (`suggestion`). `TAB` exits without trapping (`apg-keyboard-trap`, 2.1.2). | `TAB` while expanded must not trap focus inside the combobox/popup. |
| `listbox` | `[role="listbox"]` not referenced by a `[role="combobox"]`. | `{ orientation: 'vertical' \| 'horizontal', multiselectable: boolean, focusStrategy: 'roving' \| 'activedescendant' }`. | `TAB` focuses selected/first `option`. Axis arrows move active option (`apg-key-no-effect` if unreachable by any key, else `apg-arrow-nav-missing` `suggestion`). Single-select updates `aria-selected="true"`; multi-select toggles on `SPACE` (`apg-aria-state-mismatch`, 4.1.2). `TAB` exits (`apg-keyboard-trap`, 2.1.2). | Perpendicular arrows must not alter selection (`apg-unhandled-key-side-effect`, `review`, `wcag: []`). |
| `accordion` | ≥ 2 sibling/grouped `[aria-expanded][aria-controls]` buttons each wrapped in `h1`–`h6` or `[role="heading"]`. | `{ allowMultiple: boolean, allowCollapseAll: boolean }`. | `ENTER`/`SPACE` on collapsed header sets `aria-expanded="true"` and reveals panel (`apg-key-no-effect` 2.1.1, `apg-aria-state-mismatch` 4.1.2). Collapses on second press unless `!allowCollapseAll`. `TAB`/`SHIFT_TAB` traverses headers and visible panel controls. Optional header arrows / `HOME` / `END` (`suggestion`). | If `!allowCollapseAll`, `ENTER`/`SPACE` on the sole expanded header keeps it expanded. |
| `disclosure` | `button[aria-expanded]` (or `[role="button"][aria-expanded]`) NOT inside a `nav`/menubar, NOT carrying `aria-haspopup="menu"\|"listbox"\|"dialog"`, NOT a `treeitem`, and NOT part of an `accordion`. | `{ hasAriaControls: boolean }`. Native `<details>/<summary>` is excluded from custom ARIA checks (or treated as compliant negative). | `ENTER` and `SPACE` toggle `aria-expanded` (`true`/`false`) in sync with controlled content visibility (`apg-key-no-effect` 2.1.1, `apg-aria-state-mismatch` 4.1.2). Focus remains on button. | `ESCAPE` is NOT required by APG disclosure (ignored `ESCAPE` is never flagged). |

---

## 4. Compounding State Machines from User Journeys

### 4.1 Workflow: Analysis → Composition → Review → Push → Run
Per Juraj's direction and Stately MBT `SKILL.md` steps 1 & 3:
1. **Analysis pass:** `scope-definition` produces `scope.json` + `journeys.json` (or `inventory.json` screens/states with `parent`, `steps`, `patterns`), and an initial `assess.mjs` discovery pass identifies concrete widget instances on each screen/state.
2. **Composition (`apg-compose.mjs`):**
   ```sh
   node scripts/apg-compose.mjs \
     --inventory .a11y/inventory.json \
     [--scope .a11y/scopes/<id>/scope.json] \
     [--run .a11y/reports/<timestamp>] \
     --out .a11y/machines/ [--check]
   ```
   Generates `.a11y/machines/<journey-id>.compound.json` (declarative JSON, `formatVersion: 1`, `_generated: true`, `sourceHash` of inventory + journeys + config).
   - **Regeneration hygiene:** Human customizations go in `.a11y/machines/config.json` ONLY — never hand-edit `_generated: true` files. `apg-compose.mjs --check` exits non-zero in CI if generated compound files are stale relative to `inventory.json` / `journeys.json` / `config.json`.
   - **Agent-authored custom machines** (when a user asks an agent to model a custom app widget): write the model from requirements/APG specs first (not by reading implementation code), mark any parts inferred from code, and confirm the visualized model (in Stately Studio / MCP or `report.html`) before committing it to `.a11y/machines/`.
3. **Commit & Run:** Commit `.a11y/machines/` into the target app repo. `assess.mjs --checks apg` and `verify.mjs` load and execute them automatically.

### 4.2 Composition Semantics (Hierarchical Statecharts & Escape Precedence)
Compound machines are compiled by `apg-mbt.mjs` from `.compound.json` by assembling pattern state-node fragments (`createPatternStates`) into one XState v6 machine:

1. **Journey segments as outer compound states:** Each segment in `journeys.json` (`screen__state`) becomes a top-level state node. Its `JOURNEY_STEP_<n>` transition executes the segment's compiled `steps[]` using `skills/accessibility-assessment/scripts/lib/steps.mjs` (`runStep`).
   - If a segment step is mouse-only or forbidden by `actionPolicy` / `DESTRUCTIVE_DEFAULT_FORBID`, the transition is marked `skipped` (`apg-step-skipped`, `review`) and downstream states in that branch are marked `unreached`.
2. **Nested widgets & Escape precedence recipe:**
   - When DOM containment or `parent` links show an inner popup (`combobox`, `menu-button`) inside a `dialog-modal`, `apg-compose.mjs` **nests** the inner widget's state fragment as a child of `dialog.open` (e.g., `dialog.open.innerCombobox.collapsed` / `dialog.open.innerCombobox.expanded`), rather than using two unguarded `parallel` regions.
   - Because XState bubbles events from innermost to outermost state, `ESCAPE` in `dialog.open.innerCombobox.expanded` is consumed by the inner `combobox` (transitioning to `dialog.open.innerCombobox.collapsed` while `dialog.open` stays active), and a *second* `ESCAPE` bubbles to `dialog.open` to close the modal. If a single `ESCAPE` closes both, `read()` observes `{ dialogOpen: false }` when `{ dialogOpen: true, comboboxExpanded: false }` was expected → emits `apg-nested-escape-bleed`.
   - Where two genuinely independent regions must be `parallel`, the outer dialog region's `ESCAPE` transition carries an explicit declarative guard `{ "notIn": "<innerRegion>.expanded" }` in `.compound.json` (compiled by `apg-mbt.mjs` to `({ snapshot }) => !snapshot.matches({ [innerRegion]: 'expanded' })`).
3. **Viewport & target ownership:**
   - Compound machines run on **non-touch viewports only** (skipped on `hasTouch: true` / mobile viewports, recorded as `skipped` in `target.checks.apg`).
   - Because `validateResults()` requires every `finding.target` to be an existing target key in `results.targets`, each finding emitted by a compound machine sets `finding.target` to the exact segment's `<screen>__<state>__<viewport>` key where the divergence occurred, while `results.stateMachines[]` records the full `targets[]` list for the compound diagram.

### 4.3 State-Space Explosion Controls
1. **Sequential default for independent siblings:** Sibling widgets on the same screen are tested sequentially (sum of paths \(P_1 + P_2\)), NOT as a parallel product (\(P_1 \times P_2\)). Nesting/parallel composition applies ONLY to parent-child nested widgets or pairs explicitly marked `"coupled": true` in `.a11y/machines/config.json`.
2. **Canonical item abstraction:** `first` / `middle` / `last` (1-, 2-, and 3+-item classes, §3.3) bounds context size regardless of list length.
3. **Priority-ordered budget truncation:** `--max-apg-paths` (default `25` standalone / `50` compound) is enforced by `apg-mbt.mjs` in priority order (`required > cross-pattern > optional > unhandled`). Unexecuted paths leave their unique transitions marked `uncovered` and emit `apg-path-inconclusive` (`review`).

---

## 5. Playwright SUT, Isolation, Rules, and Pipeline Integration

### 5.1 CLI Surface (`assess.mjs`)
- `--checks ...,apg`: Opt-in in v1 (not in default `--checks` until Track A evals meet the release bar in §7.4).
- `--apg-machines <dir>`: Repo-local machines directory (default `<inventory-dir>/machines`, i.e. `.a11y/machines`).
- `--apg-patterns <slug,slug>`: Filter active patterns (default: all 7 v1 patterns).
- `--max-apg-widgets <n>`: Max auto-discovered widgets per target (default `10`; explicit `screen.patterns` prioritized).
- `--max-apg-paths <n>`: Max paths per widget / compound machine (default `25` / `50`).
- `--apg-widget-timeout-ms <ms>`: Per-widget wall-clock budget (default `30000`).
- `--apg-timeout-ms <ms>`: Per-target wall-clock cap for the `apg` phase (default `120000`; exceeding it marks `target.checks.apg.status = 'partial'` and stops remaining widgets on that target).
- `--apg-settle-ms <ms>`: Max settle polling window per step (default `1000`).
- `--apg-mode paths|property`: `paths` (default) or `property` (`review`-only findings).
- `--allow-machine-code`: Opt-in flag required to execute repo-local `.mjs` machine escape hatches (§3.1).

### 5.2 Isolation, Coexistence with `modality.mjs`, and Cost Control
- **Unguarded APG page:** `lib/modality.mjs` forbids `page.mouse.*`, `click`, `focus`, and `evaluate` under `--modality keyboard`. The `apg` check phase runs in its own unguarded Playwright context/page (separate from `modality.mjs` replays), drives widgets exclusively via `page.keyboard.press(...)` (with `(0, 0)` pointer reset on the unguarded page), and uses `evaluate()` strictly for read-only projections. When both `--modality keyboard` and `--checks apg` are passed, they execute as independent phases.
- **Reset & cost control:**
  - Default to a **fresh browser context per path** so storage/DOM state never leaks across paths. Only when the target explicitly opts in with `planIdempotent: true` in `inventory.json` (or `.a11y/machines/config.json`) does `apg-mbt.mjs` reuse one context per widget and reset via `page.reload()` + plan replay (still using a fresh context for failure confirmation retries).
  - Server-side state is not reset by a browser context: APG paths MUST be non-mutating by default; apps with mutating widgets must provide a reset hook in `--setup` or keep `allowActivate: false`.
- **Default non-activating & destructive guard:**
  - Even without `scope.json`, `apg-mbt.mjs` enforces `DESTRUCTIVE_DEFAULT_FORBID` (currently a non-exported `const` in `skills/scope-definition/scripts/lib/explore.mjs`; implementation will export it or move it to a shared module).
  - By default (`allowActivate: false`), the SUT **never activates** terminal `menuitem`s, dialog action buttons, or `Enter` in a combobox inside a `<form>` — it tests opening, navigation, ARIA state, and dismissal only. Activating a control requires explicit opt-in in `.a11y/machines/config.json` or `scope.json`.
- **Logging:** Every key event and observed projection is appended to `<run>/steps.jsonl` (`steps-log.mjs` format) with optional `apg: { machineId, pathId, stateId }`.

### 5.3 APG Rule Catalog (`source: "apg"`) & Deduplication
All findings use the standard `results.json` finding shape (`context: { phase: "apg" }`). WCAG criteria are attached ONLY where a WCAG 2.2 A/AA failure is demonstrated; APG-only conventions carry `wcag: []`.

| Rule ID | Kind | Impact | WCAG | Trigger Condition |
|---|---|---|---|---|
| `apg-focus-not-moved` | `failure` | `serious` | `2.4.3` | Opening a **modal dialog** leaves focus outside the dialog (mirrors `focus-not-moved-into-dialog` in `rules.md`). |
| `apg-focus-escaped-modal` | `failure` | `critical` | `2.4.3` | `Tab`/`Shift+Tab` inside a modal dialog lands on a **page element outside the dialog** (excluding browser chrome/`body` on native `<dialog>.showModal()`, focus-guard sentinels, and portalled popups owned by the dialog). |
| `apg-focus-lost-on-close` | `failure` | `serious` | `2.4.3` | Closing a modal dialog or menu-button drops focus to `document.body` / disconnected node (mirrors `focus-not-restored` in `rules.md`). |
| `apg-keyboard-trap` | `failure` | `critical` | `2.1.2` | `Tab` cannot exit an expanded `combobox`, `menu-button`, `listbox`, or non-modal widget. |
| `apg-key-no-effect` | `failure` | `serious` | `2.1.1` | Required operation (`Enter`/`Space` on disclosure/accordion/menu-button, or composite items unreachable by **any** keyboard path — neither arrows nor Tab). |
| `apg-aria-state-mismatch` | `failure` | `serious` | `4.1.2` | Explicit contradiction between ARIA state and observed UI (e.g., `aria-expanded="false"` while panel is visible; `aria-selected="false"` on active tab; `aria-activedescendant` pointing to non-existent/hidden ID). Never triggered by absent optional attributes (`aria-controls`, `aria-modal` on native `<dialog>`). |
| `apg-nested-escape-bleed` | `review` (`failure` if focus lost) | `moderate` | `[]` (`2.4.3` if focus lost) | In a compound machine, `Escape` in an inner popup also closed the enclosing `dialog-modal`. Escalates to `failure` (2.4.3) only if focus is also lost to `body`. |
| `apg-menu-initial-focus-outside` | `review` | `moderate` | `[]` | Opening a `menu-button` leaves focus outside the first `menuitem` (mirrors `initial-focus-outside-overlay` `review` in `rules.md`). |
| `apg-unhandled-key-side-effect` | `review` | `moderate` | `[]` | `checkUnhandled` detected an unexpected state/focus change on a key the pattern says should be ignored (e.g., `ArrowDown` switching a horizontal tablist). |
| `apg-variant-ambiguous` | `review` | `minor` | `[]` | Low-confidence widget discovery or unsupported v1 variant (e.g., `combobox` with grid/tree/dialog popup). |
| `apg-step-skipped` | `review` | `moderate` | `[]` | Transition skipped by destructive guard (`DESTRUCTIVE_DEFAULT_FORBID`), non-activating default, or mouse-only journey step. |
| `apg-path-inconclusive` | `review` | `minor` | `[]` | Path/time budget exceeded, reset failed, or failing path did not reproduce on confirmation retry. |
| `apg-tabs-entry-not-active` | `suggestion` | `minor` | `[]` | `Tab` into a `tablist` lands on a tab other than the active (`aria-selected="true"`) tab (APG convention only). |
| `apg-arrow-nav-missing` | `suggestion` | `minor` | `[]` | Composite items (tabs/options/menuitems) are reachable via `Tab`, so 2.1.1 is satisfied, but APG arrow-key navigation is not implemented. |
| `apg-escape-no-close` | `suggestion` | `minor` | `[]` | `Escape` did not close a dialog/menu/combobox (APG convention only, no WCAG SC per `TODO.md`). |
| `apg-focus-not-returned-to-trigger` | `suggestion` | `minor` | `[]` | Closing a dialog/menu moved focus to a valid control rather than the invoking trigger (mirrors `focus-not-returned-to-trigger` in `rules.md`). |
| `apg-optional-key-unsupported` | `suggestion` | `minor` | `[]` | Optional APG key (`Home`, `End`, `ArrowDown` on closed `menu-button`, arrow keys on accordion headers) had no effect. |

**Deduplication with existing `overlay` / `keyboard` checks:**
When both `overlay` (or `keyboard`) and `apg` run on the same target, `finalizeResults()` deduplicates overlapping defects on the same `(target, widgetSelector)` using a canonical equivalence map — keeping the `apg` finding (which carries the state-machine trace) and suppressing the redundant `overlay` finding **only when the `apg` finding is conclusive** (if `apg` emitted `apg-path-inconclusive` or was `partial`/`skipped` on that widget, keep the `overlay` finding):
- `focus-escapes-modal` ↔ `apg-focus-escaped-modal`
- `focus-not-moved-into-dialog` ↔ `apg-focus-not-moved`
- `initial-focus-outside-overlay` ↔ `apg-menu-initial-focus-outside`
- `escape-does-not-close` ↔ `apg-escape-no-close`
- `focus-not-restored` ↔ `apg-focus-lost-on-close`
- `focus-not-returned-to-trigger` ↔ `apg-focus-not-returned-to-trigger`

### 5.4 Additive `results.json` Schema (`schemaVersion: 1`)
All additions are optional; runs without `--checks apg` remain byte-identical:
- **`results.engines`**: optional `xstate: "6.0.0-beta.8"`, `'@xstate/test': "2.0.0-beta.5"`.
- **`results.config.apg`**: `{ patterns, machinesDir, maxPaths, maxWidgets, timeoutMs, settleMs, mode, adapterVersion, machineHashes }`.
- **`target.checks.apg`**: `{ status: 'ok' | 'partial' | 'skipped', reason?, widgetsFound, widgetsTested, capped }`.
- **`target.stateMachines[]`** (widget-level) and **`results.stateMachines[]`** (cross-target compound):
  - `id`, `kind: 'pattern' | 'compound'`, `pattern`, `journeyId`, `target`, `targets[]`, `widget`, `variant`, `sourcePath`, `machineHash` (SHA-256 of machine JSON + resolved variant + `adapterVersion`).
  - `nodes[]`: `{ id, label, parent, type, initial, status, findingIds[] }`.
  - `edges[]`: `{ id, from, to, event, label, optional, status, findingIds[], observed? }`.
  - `coverage`: `{ stateNodes: { covered, total }, transitions: { covered, total }, transitionTargets: { covered, total }, unknown: [], sutComparisons }`.
  - `paths[]` (capped to all failing/inconclusive paths + at most 10 passing paths to bound file size): `{ id, events[], status, failedAtStep?, findingId? }`.
- **`finding.apg`**: `{ machineId, pattern, stateId, edgeId, pathEvents[], expected, observed }`.
- **`finalizeResults()` resolution:** Just as `areas[].finding` resolves object references to `F0001` IDs after sorting, `finalizeResults()` MUST resolve `stateMachines[].nodes[].findingIds`, `edges[].findingIds`, and `paths[].findingId` to assigned `F0001..` IDs.
- **Validator (`lib/results.mjs`):** Validates unique machine IDs, valid `edge.from`/`edge.to` node refs, valid `findingIds` refs, non-negative `coverage` with `covered <= total`, and allowed status enums (`passed | failed | review | suggestion | uncovered | unreached | skipped`).
- **Coverage rule:** Passing `apg` checks does **not** independently add `4.1.2` or `2.4.3` to `results.coverage` (testing ≤ 10 widgets across 7 patterns does not establish criterion-wide coverage). Existing `keyboard` already covers `2.1.1`/`2.4.3` (`assess.mjs`).

### 5.5 `fixes.mjs` and `verify.mjs` Integration
- `lib/verify.mjs`: Add `apg: ['apg']` to `QUICK_DEPS`, `apg: 'apg'` to `PHASE_TO_CHECK`, and `'apg'` to `ENGINE_CHECKS`.
- `fixes.mjs`: Include `apg: { machineId, machineHash, pattern, pathEvents, edgeId }` in the `a11y-verify` JSON block and render the minimal failing key sequence in the fix instructions.
- `verify.mjs` replay & decision rules:
  1. **Machine compatibility:** Compare `fixMeta.config.apg.machineHashes[machineId]` (which covers definition + variant + `adapterVersion`) against current hash. Mismatch returns `unverified (incompatible: apg-machine)` unless `--accept-machine-change` (or `--accept-plan-change`) is passed.
  2. **Targeted replay:** Replay the exact failing sequence via `testPaths(machine, { fromEvents: pathEvents, strictReplay: { allowUnhandled: isExpectedNoOp }, sut })` (note: `fromEvents` takes a flat event array, not nested), followed by the widget's full `'edges'` paths to catch regressions. Never uses `propertyTest`.
  3. **Outcome:** Follows the 7 rules in `skills/fix-verify/references/decisions.md`. Unrelocated widgets, skipped steps, or inconclusive paths return `unverified`, never `fixed`.

---

## 6. Report State Diagrams with Issue Highlighting (`report.html`)

### 6.1 Offline, Deterministic Inline SVG Architecture
- **Zero external network loads:** Build-time layout in `skills/accessibility-assessment/scripts/lib/state-diagram.mjs` using bundled pure-JS `@dagrejs/dagre` (1 dependency, MIT, build-time only) emits static inline `<svg data-state-diagram="1" data-nodes="<N>" data-edges="<M>" viewBox="0 0 <W> <H>">`.
- **Deterministic layout:** Sort nodes and edges by ID before layout, use fixed font metrics, and forbid `Math.random()` so `report.test.mjs` snapshots are stable.
- **Size cap & drill-down:** Machines with `> 40` nodes render top-level screen/widget containers collapsed with click/keyboard drill-down into per-widget diagrams so SVGs remain legible.

### 6.2 Render-Time Status Recomputation (Annotations & Scope Parity)
`report.mjs` MUST compute diagram node/edge statuses and finding links **at render time** from `mergeAgentInput(results.findings, extra, annotations)` (excluding `isOutOfScope()` findings):
- If an annotation dismisses a finding or marks it `potentially-out`, that finding is removed from the node/edge's active links and the node/edge status is recomputed from remaining in-scope findings (falling back to `passed` if none remain).
- If an annotation promotes a `review` to `failure` (or demotes `failure` to `review`), the node/edge highlight updates to match.
- Result: a dismissed or out-of-scope finding never leaves a stale red edge or dead anchor link.

### 6.3 Visual Encoding, Forced Colors, and Accessibility
Reuses `render.mjs` CSS tokens and adds `--t-states:#e4ecf7` + `.t-states{--sec:var(--t-states)}` to `render.mjs`'s section palette and sticky nav. Never relies on color alone (WCAG 1.4.1 / 1.4.11):

| Status | Fill / Stroke | Stroke Style | Badge Glyph (≥ 24×24 px hit target, 2.5.8) |
|---|---|---|---|
| `failed` | `var(--k-failure)` / `var(--c-fail-ink)` (2.5 px) | Solid thick + double border | `×` + count (`×1`) |
| `review` | `var(--k-review)` / `var(--c-review-ink)` (2 px) | Dashed (`6 3`) | `!` |
| `suggestion` | `var(--k-suggestion)` / `var(--muted)` (1.5 px) | Dash-dot (`6 2 2 2`) | `i` |
| `passed` | `var(--k-fixed)` / `#2d6a3e` (1.5 px) | Solid | `✓` |
| `uncovered` / `unreached` / `skipped` | `var(--c-track)` / `var(--muted)` (1.2 px) | Dotted (`2 3`) | `○` |

- **Forced-colors support:** Include `@media (forced-colors: active)` rules mapping SVG node/edge strokes to `CanvasText`, fills to `Canvas`, and interactive/failed badges to `Highlight` / `LinkText` (preserving stroke-dash patterns and glyphs).
- **Accessible links & scrolling:**
  - Each clickable issue badge/edge uses `<a href="#finding-<F0001>" aria-label="...">` (use `aria-label` ONLY — not both `<title>` and `aria-label`, to avoid double screen-reader announcements).
  - Add per-occurrence anchors `id="finding-<F0001>"` on rendered occurrences in `lib/render.mjs` (in addition to existing group IDs like `#issues-apg-apg-focus-escaped-modal`), so diagram links jump to the exact occurrence.
  - Enforce a minimum readable font size (≥ 12 px at 1:1 scale; horizontal scroll wrapper `<div class="sm-canvas" tabindex="0" role="region" aria-label="...">` so wide diagrams scroll instead of shrinking text below legibility and remain keyboard-scrollable).
- **Text/table fallback:** Each `<figure class="state-diagram">` includes a CSS-only `disclosure()` (reusing `render.mjs`'s checkbox pattern) containing a semantic `<table>` of all states, transitions, statuses, expected vs. observed values, and links to `#finding-<id>`.
- **Placement & no-op guarantee:**
  - Dedicated `#state-machines` section (compound journey diagrams first, cross-linked from `#journeys`, then per-target widget diagrams) with All / Issues-only / Uncovered filters and an Escape-closable fullscreen `<dialog>`.
  - Inline failing event trail + *"View in state diagram"* link (`#sm-<machineId>`) on each `source: "apg"` finding card.
  - When a run has no `stateMachines`, `#state-machines` and its nav item are omitted completely (byte-identical reports).

### 6.4 `check-report.mjs` Validation Extensions
Extend `expectationsFor()` and `checkReport()` in `skills/accessibility-assessment/scripts/check-report.mjs`:
1. **Zero external network requests:** Attach `page.on('request', ...)` and fail if any request URL is not `file:` or `data:`.
2. **Zero axe-core violations on `report.html`:** Run `@axe-core/playwright` (`AxeBuilder`) against the rendered report page and fail on any violation (directly gating the new inline SVG + link markup).
3. **State diagram integrity:** Verify `svg[data-state-diagram]` count matches `expect.stateDiagrams`; drawn `.sm-node` / `.sm-edge` counts match `data-nodes` / `data-edges`; all node boxes are finite positive and edge `d` paths contain no `NaN`/`undefined`; every `<a href="#...">` inside `.state-diagram` resolves to an existing DOM element (catching dead links after `annotations.json` dismissal); fullscreen `<dialog>` opens and closes with `Escape`.

---

## 7. Precision / Recall Evaluation Suite (`TODO.md`)

### 7.1 Two-Track Architecture & Ownership
- **Corpus location:** Top-level `evals/` directory (shared across skills).
- **Runner & dependencies:** Owned by `skills/accessibility-assessment` (`npm run eval:engines` in `skills/accessibility-assessment/package.json` runs `node scripts/eval-engines.mjs --corpus ../../evals`, reusing `skills/accessibility-assessment/node_modules`). Local HTML fixtures are served via `tests/serve.mjs`.
- **CI integration:** Because `.github/workflows` does not yet exist (open `TODO.md` Distribution item), `npm run eval:engines -- --baseline ../../evals/baselines/engines-v1.scorecard.json` runs locally today and plugs directly into the planned GitHub Action once created.

### 7.2 Broad Benchmark Corpus (Avoiding Overfitting)
To make `Precision >= 0.95` statistically meaningful and prevent overfitting to self-authored HTML, the corpus comprises four strata:
1. **Official W3C APG example pages (negatives):** Vendored snapshots of the official W3C APG reference examples for all 7 v1 patterns (`dialog`, `menu-button-actions`, `menu-button-actions-active-descendant`, `tabs-automatic`, `tabs-manual`, `combobox-autocomplete-list`, `listbox-scrollable`, `accordion`, `disclosure-faq`), committed with the W3C Software and Document Notice and License (`evals/fixtures/apg-negative/w3c/LICENSE-W3C.txt`).
2. **Mainstream widget libraries (negatives):** Minimal fixtures using 3–4 real-world libraries (Radix UI, React Aria, MUI, Headless UI) committed as prebuilt static HTML/JS bundles so `npm run eval:engines` runs 100% offline with zero build steps or network fetches, covering portalled dialogs/popovers, focus-guard sentinels, and `aria-activedescendant` vs roving tabindex.
3. **Accessible non-APG controls (negatives):** Valid WCAG-compliant widgets that do NOT follow optional APG conventions — native `<dialog>.showModal()`, `<details>/<summary>`, native `<select>`, tabs without wrap, all-tabbable tabs — verifying zero false `failure` findings.
4. **Single-fault mutated positives:** Derived by injecting **one isolated defect** into a compliant negative fixture (e.g., removing focus trap, removing `aria-expanded` toggle, breaking `Escape` nesting, dropping focus to `body` on close), guaranteeing every positive fixture has a matched negative control (mirroring Stately `SKILL.md` parity step 6). Plus representative positive/negative fixtures for existing `axe`, `abledom`, `keyboard`, `overlay`, `reflow`, and `text-spacing` checks.

### 7.3 Label Schema (`evals/labels/<fixture-id>.label.json`)
```jsonc
{
  "schemaVersion": 1,
  "fixtureId": "apg-positive/dialog-no-trap",
  "derivedFrom": "apg-negative/w3c-dialog-modal",
  "category": "apg-positive",
  "inventory": "fixtures/apg-positive/dialog-no-trap.inventory.json",
  "checks": ["axe", "abledom", "keyboard", "overlay", "apg"],
  "expectedFindings": [
    {
      "id": "E1",
      "rules": ["apg-focus-escaped-modal", "focus-escapes-modal"],
      "wcag": ["2.4.3"],
      "kind": "failure",
      "selector": "[role=\"dialog\"]",
      "required": true,
      "notes": "Single-fault mutation: removed Tab wrap listener from W3C dialog example."
    }
  ],
  "mustNotFlag": [
    {
      "rules": ["apg-focus-lost-on-close", "apg-aria-state-mismatch"],
      "reason": "Close focus restoration and aria-modal remain intact."
    }
  ]
}
```

### 7.4 Matching, Metrics, Flakiness, and Release Gate
- **Bipartite matching:**
  - Findings are deduplicated by `finalizeResults()` first (§5.3) so `overlay` + `apg` do not double-count.
  - Multi-node findings match an `expectedFinding` if **any** node's selector (or `widget.selector`) matches `expected.selector` (1-to-1 per expected defect).
  - Primary precision/recall evaluates `kind === 'failure'` ONLY: a predicted `review` where a `failure` was expected counts as **FN** (not TP). `review` and `suggestion` findings are tracked in a separate `ReviewNoise` table.
- **Metrics (micro-averaged overall + macro-averaged across patterns/checks):**
  - `Precision = TP / (TP + FP)` — reported as `n/a` (never `1.0`) when `TP + FP === 0`.
  - `Recall = TP / (TP + FN)` — reported as `n/a` when `TP + FN === 0`.
  - `F1 = 2 * Precision * Recall / (Precision + Recall)` (or `n/a`).
  - `FPR_negative = negativeFixturesWithAnyFailure / totalNegativeFixtures`.
  - `hardFP`: count of predicted failures hitting any `mustNotFlag` entry.
  - `Flakiness`: each fixture executes **3 times**; any fixture whose finding set differs across the 3 runs increments `flakyFixtures`.
- **Promotion bar for `--checks apg`:** Across the full 4-stratum corpus: `Precision >= 0.95` (micro), `Recall >= 0.90` (micro), `FPR_negative === 0`, `hardFP === 0`, and `Flakiness === 0`.

### 7.5 Track B — Agent & Multi-Model Eval (`evals/plugin-evals/`)
- Benchmarks different LLM models (e.g., Sonnet, Opus, per `TODO.md`) on manual-review findings, `agent-findings.json` / `annotations.json` validity (`validateAgentFiles`), and custom state-machine authoring (`testPaths` validity + coverage).
- Uses the same `expectedFindings` / `mustNotFlag` scorer and outputs `scorecard.json` tagged with `{ model, skillVersion, commitSha, timestamp }`.
- *Note:* Exact `claude plugin eval` harness file format is **TBD** and will be confirmed against the installed Claude CLI spec during implementation planning.

---

## 8. Acceptance Examples

### Example 1: Modal Dialog with Broken Focus Trap (Pattern Machine)
- **Setup:** Single-fault mutation of W3C `dialog-modal` (`dialog-no-trap.html`): pressing `Tab` on the last button moves focus to `<a class="bg-link">` outside the dialog.
- **Run:** `assess.mjs --checks overlay,apg` discovers `dialog-modal`, plans `'edges'` paths, executes each in `try/catch`, confirms failure on retry, and deduplicates `focus-escapes-modal` in favor of `apg-focus-escaped-modal`.
- **Expected output:**
  - `results.findings` contains `F0001` (`source: "apg"`, `rule: "apg-focus-escaped-modal"`, `kind: "failure"`, `wcag: ["2.4.3"]`, `apg.pathEvents: ["OPEN", "TAB", "TAB"]`).
  - `target.stateMachines[0]` marks edge `TAB_WRAP` as `failed` (`findingIds: ["F0001"]`) and downstream unvisited edges as `unreached`.
  - `report.html` renders `#sm-dialog-modal-1` linking the `TAB_WRAP` badge directly to `#finding-F0001` (with group anchor `#issues-apg-apg-focus-escaped-modal`), passes `check-report.mjs` (0 external requests, 0 axe violations, all anchors valid).

### Example 2: Nested Combobox Inside Modal Dialog (Compound Journey Machine)
- **Setup:** Journey opens `invite-dialog` (`dialog-modal`) containing a `combobox` (listbox popup). Pressing `Escape` while the combobox is expanded closes both the listbox and the dialog, dropping focus to `document.body`.
- **Run:** `apg-compose.mjs` nests `combobox` state fragments inside `dialog.open` in `.a11y/machines/invite-flow.compound.json`. `assess.mjs --checks apg` runs prioritized `cover` paths.
- **Expected output:**
  - Path `["OPEN_DIALOG", "OPEN_COMBOBOX", "ESCAPE"]` expects `{ dialogOpen: true, comboboxExpanded: false }` but observes `{ dialogOpen: false, comboboxExpanded: false, focused: "body" }`.
  - Emits `apg-nested-escape-bleed` (escalated to `failure`, `wcag: ["2.4.3"]` because focus was lost to `body`), owned by `finding.target = "invite-dialog__default__desktop"`.
  - `report.html` draws `dialog.open` enclosing `combobox.expanded` and highlights the `ESCAPE` edge.

### Example 3: Compliant Horizontal Manual Tabs + Native `<dialog>` (Negative Controls)
- **Setup:** W3C manual horizontal tabs (`tabs-manual-horizontal-compliant.html`) and a native `<dialog>.showModal()` fixture.
- **Run:** `assess.mjs --checks apg` executes `'edges'` + `checkUnhandled` (`ArrowDown`, `ArrowUp` on horizontal tabs).
- **Expected output:**
  - `0` APG failures on both fixtures (native `<dialog>` moving focus to browser chrome on Tab is NOT flagged).
  - Eval harness scores `FP = 0`, `FPR_negative = 0`, `Flakiness = 0`.

### Example 4: Fix Verification & Dismissed-Finding Diagram Sync
- **Setup:** Developer fixes Example 1 and runs `verify.mjs <fix-file>`; separately, an agent dismisses a `review` finding via `annotations.json` and re-runs `report.mjs`.
- **Expected output:**
  - `verify.mjs` checks `machineHash`, replays `fromEvents: ["OPEN", "TAB", "TAB"]` with `strictReplay` plus full `'edges'` paths → verdict `fixed`.
  - `report.mjs` recomputes diagram status from merged findings → the dismissed edge renders without a red/yellow highlight or dead link, and `check-report.mjs` passes.

---

## 9. Open Questions for Review (with Recommended Defaults)

1. **XState v6 beta (`xstate@6.0.0-beta.8` + `@xstate/test@2.0.0-beta.5`) behind `scripts/lib/apg-mbt.mjs`:**
   - *Default:* Exact version pins + lockfile, isolated in `apg-mbt.mjs`, declarative JSON for committed machines so repo files never depend on beta JS syntax.
2. **SVG diagram layout engine:**
   - *Default:* Bundle `@dagrejs/dagre` (pure JS, 1 dependency, MIT, build-time only) with deterministic sorted inputs and a 40-node collapse cap.
3. **Opt-in vs. default `--checks apg`:**
   - *Default:* Opt-in (`--checks ...,apg`) until Track A hits `Precision >= 0.95`, `Recall >= 0.90`, `FPR_negative === 0`, `hardFP === 0`, `Flakiness === 0` across the 4-stratum corpus (W3C APG + UI libraries + accessible non-APG + single-fault mutations).
4. **Repo-local machine format (`.a11y/machines/`):**
   - *Default:* Declarative JSON (`formatVersion: 1`) compiled by `apg-mbt.mjs`, with `.mjs` factory (`{ createMachine }`) strictly gated behind `--allow-machine-code`.
5. **Eval corpus location & runner ownership:**
   - *Default:* Top-level `evals/` corpus with runner (`npm run eval:engines`) and dependencies owned by `skills/accessibility-assessment`.
