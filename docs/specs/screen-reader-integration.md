# Spec: optional screen-reader integration in the assessment pipeline

Status: draft, revision 2 (after review) · Scope: point 1 of the validation review
(`new-tools.md` #2, "finish the screen-reader merge") · No implementation yet.

## 1. Summary

`screen-reader-validation` already writes findings in the assessment finding shape
(`source: "screen-reader"`), but they stay in `.a11y/sr-runs/<run>/` and `sr-report.html`.
`report.mjs`, `fixes.mjs`, `summary.mjs` and `verify.mjs` in `accessibility-assessment` never see
them. So the 21 screen-reader rules in `screen-reader-validation/scripts/lib/rules.mjs` (18
`sr-*` rules and 3 review-only `srnav-*` rules, covering 1.1.1, 1.3.1, 1.3.2, 2.4.1, 2.4.3, 3.2.1,
3.3.1, 4.1.2, 4.1.3) are outside the report → fix file → verify loop.

This spec adds an **opt-in link** between one assessment run and one or more screen-reader runs.
A linked run shows screen-reader findings in `report.html`, generates fix files for them, and can
verify those fixes by replaying the same journeys with the same screen reader. It also adds
per-step **expected-announcement assertions** (the remaining part of `new-tools.md` #2).

**Optional is the main requirement.** A real screen reader needs Windows or macOS, an unlocked
interactive desktop, a headed browser in the foreground and the optional `@guidepup/guidepup`
package. None of that may become a prerequisite of the assessment pipeline. Without a link,
every existing command behaves and outputs exactly as today.

## 2. Goals

1. G1. Linked screen-reader findings appear in `report.html` (Summary, Criteria, Issues / Needs
   review / Suggestions) next to engine and agent findings, with the narration as evidence.
2. G2. `annotations.json` and `agent-findings.json` work on them the same way (by finding id or
   rule: `kind`, `dismissed`, `scope`, `fix`, `changes`, `reviewed`), and ids stay stable when a
   screen-reader run is re-analysed and re-linked.
3. G3. `fixes.mjs` writes `fix-*.md` files for them, with a verify block a screen-reader replay can
   use.
4. G4. `verify.mjs` verifies those fix files by re-running only the affected journeys with the
   same reader, and decides `fixed | not fixed | regressed | unverified | needs review` with rules
   that match the existing decision rules and account for timing-dependent narration.
5. G5. Journeys can state what a step should announce (`expect`), and new rules report a
   mismatch.
6. G6. Everything works, and is tested, with no screen reader installed (mock driver on Linux CI).

## 3. Non-goals

- Running a screen reader from `assess.mjs`. Screen-reader runs stay a separate command
  (`sr.mjs run`), started by a person or agent on a suitable desktop.
- Making the screen-reader skill, Guidepup, NVDA or VoiceOver a dependency of
  `accessibility-assessment` or `fix-verify`.
- Merging screen-reader data into the assessment's `results.json`. It stays a separate,
  separately validated file (§5).
- **Criteria coverage from screen-reader runs** (v1). A run adds failures and reviews, never
  "No issues detected" (§6.3).
- Re-verifying engine fix files with a screen reader, or screen-reader fix files with the
  engines. Each fix file is verified by its own source (§8.7).
- Orca/Linux, mobile readers (TalkBack, iOS VoiceOver), braille and localised role/state word
  lists.
- Changing the existing `sr-*` heuristics, except where §9 and §10 say so.

## 4. Optionality contract

These are hard requirements; each one gets a test (§12).

| # | Requirement |
|---|---|
| O1 | `accessibility-assessment` has no new `dependencies` / `optionalDependencies` and never `import`s from `skills/screen-reader-validation`. It reads only the files the link writes into its own run dir (§5), whose schema it owns, and the JSON `sr.mjs verify` prints (§8.1), whose schema it also owns. |
| O2 | The trigger is the file `<run>/screen-reader/findings.json`. Without it (including a `screen-reader/` directory that has no `findings.json`), `report.html`, `fix-*.md`, `fixes-manifest.json`, `fix-report.*`, `summary.mjs` output and `verify.mjs` behaviour are byte-identical to today's for the same input. This includes the assessment-side `expect` stripping (§10.1): journeys without `expect` hash exactly as today. |
| O3 | The sibling skill missing, Guidepup missing, or the wrong OS never fails `report.mjs`, `fixes.mjs` or `summary.mjs`, and never fails `verify.mjs` on an engine fix file. |
| O4 | A screen-reader fix file that cannot be verified on this machine ends `unverified` with a reason naming what is missing (`screen reader not available: <reason>`). Exit code `2`, never `1`, never a crash. O4 covers availability only: an invalid baseline `results.json` or `findings.json` is a data error and stays exit `1` for the whole call, as today. |
| O5 | Mock (`simulated`) narration is never evidence. `link` refuses a mock run unless `--allow-simulated` (tests and demos only). A report built from one shows a "Simulated narration" banner. A mock verify never decides `fixed`, and its `not fixed` / `regressed` attempts are flagged `simulated` and count as exit `2`, not `1` (§8.5). |
| O6 | One real screen-reader session at a time (skill hard rule 4). `verify.mjs --workers n` never runs a screen-reader replay in parallel with anything else. |
| O7 | Screen-reader data copied into the assessment run keeps every existing redaction (typed values, masked sensitive fields) and adds no new data. |

## 5. Linking a screen-reader run to an assessment run

### 5.1 Commands (screen-reader skill)

```bash
node <sr-skill>/scripts/sr.mjs link <srRunDir> --assessment <assessmentRunDir> [--allow-simulated] [--force] [--replace] [--reader-language <bcp47>]
node <sr-skill>/scripts/sr.mjs unlink <runName> --assessment <assessmentRunDir>
node <sr-skill>/scripts/sr.mjs run --scope <scope.json> … --link <assessmentRunDir>   # run, then link
```

The screen-reader skill owns the translation from its own `results.json` (schema v2) into the
assessment's import file, because it already depends on the assessment skill
(`deps.mjs`/`importSiblingLib`) and knows its own schema. The assessment skill only reads the
import file. The dependency direction stays one-way (screen-reader → assessment), as today.

Hard rule 1 of the screen-reader skill ("writes only to `<app>/.a11y/sr-runs/<run>/`") is amended:
`link` / `unlink` also write `<assessmentRun>/screen-reader/`, and `verify` writes
`<assessmentRun>/verify/<ts>-sr-<reader>/`. Nothing else outside its own run dir.

`link`:

1. Validates the screen-reader run (`tool === "screen-reader-validation"`, `schemaVersion` 2 or
   later, `findings[]` present) and the assessment run (`validateResults`). Invalid → exit 1.
2. Checks run compatibility (§5.4). A refusal exits 3 unless `--force`, which records the mismatch
   and makes the report show it. Inventory differences are warnings only.
3. Refuses `simulated: true` runs unless `--allow-simulated` (O5).
4. Derives the run name from the screen-reader run directory name, sanitised to
   `[A-Za-z0-9._-]` (other characters, including `#`, `~` and spaces, become `-`). A name already
   linked from a **different** source directory is refused (exit 3); the same source directory is
   a re-link.
5. Allows one linked run per reader per journey key. Linking a second run of the same reader that
   covers an already-linked journey key is refused unless `--replace`, which unlinks the older
   run first. Runs of different readers (NVDA and VoiceOver) can be linked side by side.
6. Writes atomically: copies the run (`results.json`, `sr-report.html`, `shots/`) to
   `<assessmentRun>/screen-reader/.tmp-<pid>/`, renames it to `screen-reader/<runName>/`
   (replacing an earlier copy of the same run), then writes `findings.json` from **all** linked
   runs through a temp file + rename, last. An interrupted link leaves either the previous
   `findings.json` or none, never a half-written one; stray `.tmp-*` directories are ignored and
   removed by the next `link`.
7. Prints the number of findings it mapped to assessment targets and the number it could not map.

Re-linking the same run (for example after `sr.mjs analyse`) replaces its entries and keeps
finding ids stable (§5.2). `unlink` removes the copy and its entries; unlinking the last run
removes `screen-reader/` entirely. Neither command touches `results.json`, `annotations.json`,
`agent-findings.json` or any fix file; the next `report.mjs` / `fixes.mjs` run picks the change up,
and `fixes.mjs`'s manifest logic removes stale fix files on its next full run.

### 5.2 Import file: `<assessmentRun>/screen-reader/findings.json`

Owned and validated by the assessment skill (`lib/results.mjs`, new `validateScreenReaderFile`,
documented in `references/results-schema.md`). `loadRunInputs` loads it only when present and
returns `screenReader: { runs, findings }` (empty otherwise). Invalid content fails closed like an
invalid `agent-findings.json` (exit 1, nothing rendered).

```jsonc
{
  "schemaVersion": 1,
  "runs": [{
    "name": "20261205-013700Z-nvda",            // sanitised directory name under screen-reader/
    "source": "../../../sr-runs/20261205-013700Z-nvda",   // original dir, relative to this file (re-link detection)
    "results": "20261205-013700Z-nvda/results.json",
    "resultsSha256": "…",                        // of the copied file, checked on load
    "reader": { "name": "nvda", "label": "NVDA (Windows)", "kind": "real", "version": "2024.4",
                "language": "en", "languageSource": "driver" },   // driver | flag | unknown (§11)
    "browser": { "name": "chromium", "version": "…", "channel": null },
    "pairing": "supported",                      // supported | limited (§6.2)
    "simulated": false,
    "env": { "os": "win32", "guidepup": "0.40.0", "locale": "en-US", "settle": 1200 },
    "scope": { "id": "…", "file": "../../scopes/<id>/scope.json", "journeysSha256": "…", "inventorySha256": "…" },
    "match": { "scope": true, "journeys": true, "baseUrl": true, "inventory": true, "forced": false, "warnings": [] },
    "journeys": [{ "key": "invite-flow~sr-keyboard", "id": "invite-flow", "status": "complete",
                   "viewport": "desktop", "modality": "sr-keyboard", "planHash": "…", "steps": 9,
                   "capture": { "captured": 9 } }],
    "summary": { "journeys": 3, "journeysComplete": 3, "journeysPartial": 0, "journeysBlocked": 0,
                 "steps": 17, "capture": { "captured": 17 }, "probesIncomplete": 0 },
    "linkedAt": "…"
  }],
  "findings": [{
    "id": "SR-3f9a1c07e2",                       // content id, see below; never contains "#"
    "source": "screen-reader",
    "run": "20261205-013700Z-nvda",
    "reader": "nvda",
    "rule": "sr-control-without-name",
    "kind": "failure", "impact": "serious", "wcag": ["4.1.2"],
    "title": "…", "description": "…", "fix": "…",
    "target": "invite-dialog__default__desktop",  // assessment target key, or null (§5.3)
    "srTarget": "invite-flow~sr-keyboard#5",       // the screen-reader run's own target
    "journey": { "id": "invite-flow", "key": "invite-flow~sr-keyboard", "title": "…", "step": 5,
                 "description": "Press Tab", "modality": "sr-keyboard", "viewport": "desktop" },
    "probe": null,                                 // or { "id": "p1", "sweep": "reading" | "headings" | "landmarks" }
    "repro": ["…"],
    "nodes": [{
      "selector": "#icon-btn", "html": "<button …>", "summary": "Announced: \"button\".",
      "identity": { "tag": "button", "role": "button", "name": "" },   // §9 item 2; absent on older runs
      "box": { "x": 0, "y": 0, "width": 0, "height": 0 },               // in the step screenshot, or null
      "screenshot": "screen-reader/20261205-013700Z-nvda/shots/j1-s5.png"  // relative to the assessment run, or null
    }],
    "evidence": { "narration": ["button"], "expected": "…", "simulated": false,
                  "capture": "captured", "confidence": null }
  }]
}
```

Finding ids. `analyse.mjs` numbers findings `sr-<n>` in output order, so re-analysis can
renumber them. The import uses a content id instead: `SR-` + the first 10 hex characters of
`sha1(runName | rule | journey key | step, or probe id + sweep | node selector)`. The same run,
rule, step and element always get the same id, so id-keyed annotations and fix-file node ids
survive `sr.mjs analyse` + re-link. On a hash collision `link` appends `-2`, `-3` in a deterministic
order (sorted by the original `sr-<n>`). The original id is kept as `evidence.srId` for traceability.

Validation rules:

- `nodes[].screenshot` is either `null` (the step's screenshot failed; `session.mjs` records
  `null` then) or a path inside the assessment run that exists and is a PNG. `box`, when not
  null, must have finite, positive size and fit inside that PNG.
- `kind`, `impact`, `wcag`, `repro`, `evidence` are copied from the screen-reader finding, except
  where §6.2 (pairing) and §11 (language) downgrade a failure to review; a downgrade sets
  `evidence.confidence`.
- `target`, when not null, must be a key of the assessment run's `targets[]`.
- Ids are unique across all linked runs; `resultsSha256` must match the copied file.

### 5.3 Mapping a screen-reader step to an assessment target

Assessment targets are `screen__state__viewport`. A screen-reader finding points at a journey
step (`<journeyKey>#<n>`) or a probe (`p<n>`). To map them:

- `screen-reader-validation/scripts/lib/journeys.mjs` records, on every plan step, the target key
  of the segment the step belongs to: start-plan steps → `<start.screen>__default__<vp>`; steps of
  a `screen` segment → `<screen>__default__<vp>`; steps of a `state` segment →
  `<screen>__<state>__<vp>`; required feature-state steps → the segment that required them. For
  an inventory-only scope (no journeys), the journey key already is the target key. The replay
  copies it to `steps[].targetKey` in its `results.json` (additive field; older runs lack it).
  Every screen has a `default` state (`inventory.mjs`), so these keys are always well-formed.
- A probe maps to its journey's start target.
- A finding whose key is not a target of the assessment run (the screen was not assessed, the run
  used another viewport, or an older screen-reader run without `targetKey`) gets `target: null`.
  It is still a finding, it just has no screen in the Scope section (§6.2).

The segment is where the step's effect lands, which is where a user would look for the issue (the
dialog that was not announced, the error that appeared). The report always also shows the journey
and step, so the anchor never has to carry the whole location.

### 5.4 Run compatibility

| Check | Source | Mismatch |
|---|---|---|
| Scope id | `results.scope.id` on both sides | Refuse, unless `--force` |
| Journeys file hash | `scope.journeysSha256` (screen-reader `results.json` gains it, additive) vs the assessment's | Refuse, unless `--force` |
| App `baseUrl` | `app.baseUrl` on both sides | Refuse, unless `--force` |
| Inventory hash | `scope.inventorySha256` (additive) vs the assessment's inventory sha256 | Warning in `match.warnings`, consistent with `verify.mjs` |

An assessment run without a scope can be linked when both runs used the same inventory and
`baseUrl` and the screen-reader run is an inventory-only replay; otherwise `--force` is needed.
`--force` sets `match.forced: true`, and the report shows a "Screen-reader run from a different
scope" banner.

## 6. Report (`report.mjs`, `lib/findings.mjs`, `lib/render.mjs`, `check-report.mjs`)

### 6.1 Merging and grouping

`report.mjs` merges `[...results.findings, ...screenReader.findings, ...agent]` through the
existing `mergeAgentInput`, so annotations by id or rule, `dismissed`, re-kinding and scope
triage apply unchanged. Screen-reader findings have no `scopeSignal`, so they triage as in scope
unless the agent sets `scope: "potentially-out"`.

Groups: `groupFindings` keeps the key `screen-reader:<rule>`. An `sr-*` rule and an engine rule on
the same element stay separate groups (different evidence, different verification). Two keys are
added to `lib/findings.mjs`; existing behaviour for engine and agent findings does not change:

- **Occurrence key** for screen-reader findings: `elementKey(n)` + `|` + journey key + `#` + step
  (or probe id + sweep). The same element on two steps is two occurrences, so no journey step is
  lost; `also` lists other occurrences of the same element on other steps of the same group
  ("Also on: Invite flow step 7, Checkout step 3"), and works for `target: null`.
- **Cross-source key** (`crossKey`): target key + opening tag with generated ids and
  `id`/`for`/`aria-*` reference attributes stripped (the tag part of `elementKey`, **without**
  `summary`). Two findings on the same non-null target match when their cross keys are equal, or
  when both have a selector and the selectors are equal. Used for "Also flagged by `axe:
  button-name`" (a link to that card) and for borrowing a source location (§7). Not used for
  deduplication or counts.

### 6.2 Rendering

- **Header / banners.** Header meta: "Screen reader: NVDA 2024.4 on Windows with Chromium 131, 1
  run, 3 of 3 journeys complete". Banners for: an incomplete screen-reader run (any journey
  partial or blocked, or any probe sweep that did not end `end`): "Screen-reader run incomplete:
  its absence of findings proves nothing for the steps it did not reach"; a forced link; simulated
  narration; steps whose capture was not `captured`; reader language not verified (§11).
- **Issue cards.** The existing source badge (`screen-reader: <rule>`) plus a reader + browser
  badge on every card. Each occurrence shows: where (the assessment target when mapped, always
  journey › step n "description", modality badge), the narration heard vs expected
  (`evidence.narration`, `evidence.expected`), capture health, `confidence` for downgraded
  findings, repro steps, and the step screenshot cropped to `box` (existing `thumbHtml` crop,
  using the screenshot's own PNG size; full image when `box` is null; no image when the
  screenshot is null). Never a box drawn on the assessment target screenshot: the step
  screenshot is a different image.
- **Reader/browser pairing.** `screen-reader-validation/references/drivers.md` gains a pairing
  table with `supported` or `limited` per reader + browser. Initial table: NVDA + Chromium,
  Chrome or Edge = `supported`; VoiceOver + Chromium / Chrome for Testing = `limited` until a real
  run (A9) confirms it. Failures from a `limited` pairing are imported as `review` with
  `confidence: "reader/browser pairing not validated"`, because a narration gap there can be an AT
  or browser bug rather than an app defect.
- **Summary.** Issue and occurrence counts include screen-reader findings. "Screens with issues"
  counts only mapped findings.
- **Scope section.** Unchanged geometry. Mapped screen-reader findings add to their target's rail
  badge count and appear in the dialog's issue list, without an overlay box. Unmapped findings
  appear only in the issue cards and the Screen reader section.
- **New "Screen reader" section** (nav entry after "Interaction modalities", only when linked):
  one row per run (reader, version, language and where it came from, browser and pairing, OS,
  Guidepup, journeys complete/partial/blocked, capture health counts, incomplete probe sweeps),
  then one row per journey with its findings count, so a clean journey reads "No screen-reader
  issues on Invite flow (9 captured steps)". A link opens that run's own `sr-report.html` copy for
  the full session log.

### 6.3 Criteria

- Screen-reader failures and reviews mark their criteria `fail` / `review` exactly like engine
  findings, mapped or not.
- Screen-reader runs add **nothing** to `coverage`. `report.mjs` shows coverage as "No issues
  detected" for the whole assessment, while a screen-reader run only covers its journey steps and
  one probe page per journey, with one reader. The per-journey rows in the Screen reader section
  carry that positive information instead. A later version may add coverage with a per-rule
  static definition that requires every assessed target to be visited; it is out of scope here.

### 6.4 Report check

`expectationsFor` adds `screenReader: { linked, incomplete, simulated, forced, languageUnverified }`,
and `check-report.mjs` checks that each implied banner and the Screen reader section are present
and that every non-null screen-reader screenshot loads. Narration text can legitimately contain
words such as "undefined" or "NaN", so narration is rendered inside elements marked
`data-verbatim`, which the visible-text check skips.

## 7. Fix files (`fixes.mjs`)

- Screen-reader findings are included by default when linked; `--kinds` and `--only` apply as
  today. New `--sources engine,agent,screen-reader` filter (default all). Like `--only` and
  `--kinds`, any `--sources` run is a partial run for `fixes-manifest.json`: it only adds files and
  never deletes stale ones.
- Files are split per rule, per component and **per reader**:
  `fix-<kind>-screen-reader-<rule>[--<component>]--<reader>.md`. A fix verified with NVDA needs a
  Windows desktop and one verified with VoiceOver needs a Mac. Annotations keyed by rule apply to
  the files of every reader; `changes` routing per component is unchanged.
- Components: screen-reader nodes have no source tracking. A node gets a `source` when the
  agent's annotation sets `sourceFile`, or when an engine finding on the same target matches it by
  `crossKey` (§6.1) and has a `source` (borrowed source, shown as "source from `<engine finding
  id>`"). Otherwise it stays in the rule-only file.
- The Markdown body adds, per occurrence: journey › step, modality, narration heard vs expected,
  capture health, and reader + browser. Repro steps are the journey steps. The Verify section
  explains that verification needs the same reader on a suitable desktop and shows the command.
- `issue` key: `<kind>:screen-reader:<rule>[@<file>[#<component>]]~<reader>`.

### 7.1 Verify block for screen-reader fix files

Keeps every field the existing consumers read (`version`, `status`, `issue`, `source`, `rule`,
`component`, `kind`, `wcag`, `baseline`, `config`, `targets`, `informational`), so
`loadAllFixes`, `fixesOverviewTable`, `criteriaTable` and `summary.mjs` work unchanged, and adds
`screenReader` and `journeys`:

```jsonc
{
  "version": 1,
  "status": "draft",
  "issue": "failure:screen-reader:sr-control-without-name~nvda",
  "source": "screen-reader", "rule": "sr-control-without-name", "component": null,
  "kind": "failure", "wcag": ["4.1.2"],
  "baseline": ".",
  "config": { "level": "AA", "checks": [], "maxTabs": null, "viewports": {}, "engines": {}, "inventory": { … }, "sourceRoot": "…" },
  "targets": [{ "key": "invite-dialog__default__desktop", "nodes": [] }],   // mapped targets only, for summaries; empty nodes
  "screenReader": {
    "reader": "nvda", "readerVersion": "2024.4", "language": "en", "os": "win32", "guidepup": "0.40.0",
    "browser": "chromium 131", "settle": 1200,
    "scope": { "file": "../../scopes/<id>/scope.json", "journeysSha256": "…" }
  },
  "journeys": [{
    "key": "invite-flow~sr-keyboard", "id": "invite-flow", "viewport": "desktop", "modality": "sr-keyboard",
    "run": "screen-reader/20261205-013700Z-nvda/results.json",   // per journey (§5.1 step 5)
    "planHash": "…",
    "nodes": [{
      "id": "SR-3f9a1c07e2#0", "step": 5, "target": "invite-dialog__default__desktop",
      "selector": "#icon-btn", "identity": { "tag": "button", "role": "button", "name": "" },
      "before": "screen-reader/20261205-013700Z-nvda/shots/j1-s5.png",
      "narration": ["button"]
    }]
  }],
  "probes": [],                                     // { id, journey, sweep, run } for probe findings
  "informational": { "files": {} }
}
```

`parseFixFile` is unchanged; `verify.mjs` dispatches on `meta.source === "screen-reader"`.
`summary.mjs` reads fix-file screens from the parsed block's `targets[].key` instead of a regex
over every `"key"` in the file, so journey keys never appear as screens (same output for engine
files). In `byScreen` / `byTarget`, unmapped findings are counted under `journey:<journeyKey>`.

## 8. Verification (`verify.mjs` + `sr.mjs verify`)

### 8.1 Flow

1. `verify.mjs` parses all arguments first (as today), then verifies engine fix files (unchanged
   path), then screen-reader fix files.
2. It locates the sibling skill: `--sr-skill <dir>`, else `A11Y_SR_SKILL_DIR`, else
   `../screen-reader-validation` next to the assessment skill (plugin installs may place skills
   elsewhere). Missing → each screen-reader file is `unverified (screen reader not available:
   screen-reader-validation skill not found)` (O4).
3. Otherwise, one file at a time (O6), it spawns
   `node sr.mjs verify <fix.md> --out <baseline>/verify/<ts>-sr-<reader> --json [--accept-plan-change] [--channel c] [--allow-simulated]`
   with the app root as cwd and a timeout (`--sr-timeout`, default 30 minutes). `sr.mjs verify`
   checks preconditions, replays, decides and prints one decision object. It writes only its own
   run dir.
4. The decision object has its own schema, owned by the assessment skill
   (`references/results-schema.md`, `validateSrDecision` in `lib/verify.mjs`):
   ```jsonc
   { "schema": "sr-verify-decision", "version": 1,
     "status": "fixed", "reason": null, "warnings": [], "simulated": false,
     "run": "verify/<ts>-sr-nvda/results.json",          // relative to the baseline dir, or null
     "replays": 2,                                       // §8.4 confirmation
     "nodes": [{ "id": "SR-3f9a1c07e2#0", "journey": "invite-flow~sr-keyboard", "step": 5,
                 "after": "clear", "before": "…/j1-s5.png", "afterShot": "verify/<ts>-sr-nvda/shots/j1-s5.png",
                 "narrationBefore": ["button"], "narrationAfter": ["Close, button"], "warning": null }],
     "counts": { "before": 1, "after": 0 },
     "regressions": [{ "journey": "…", "step": 7, "rule": "sr-status-not-announced",
                       "finding": { /* import-file finding shape, §5.2 */ } }] }
   ```
   A non-zero exit, a timeout, output that is not exactly one JSON object, or an object that fails
   validation → `unverified (screen-reader verify failed: <reason>)`.
5. `verify.mjs` appends the attempt to `fix-report.json` (single writer). The attempt has the
   existing fields plus `kind: "screen-reader"`, `reader`, `simulated`, `replays`, per-node
   `narrationBefore` / `narrationAfter`, and `regressions[].finding` stored inline (the shape is not
   an assessment `results.json`, so `renderFixReport` must not resolve it through `loadRun`).
6. `renderFixReport` changes: "Scope of verified targets (after run)" uses the latest attempt
   **without** `kind: "screen-reader"` (or none); screen-reader regressions render from the inline
   findings with `groupFindings` + `groupHtml` and a journey-step `where`; the proof table shows
   narration before vs after next to the screenshots; simulated attempts carry a "Simulated" badge.
7. The `agent-verdicts.json` / `--render-only` route works unchanged for `needs review` attempts.

`--quick` has no effect on screen-reader files (the replay is already limited to the affected
journeys). `--workers` applies to engine files only.

### 8.2 Preconditions and version policy (checked before any replay)

| Check | Mismatch |
|---|---|
| `@guidepup/guidepup` installed and `sr.mjs preflight --reader <reader>` ready | `unverified (screen reader not available: <first failing preflight check>)` |
| `os` / reader name equal to the baseline's (`nvda` on `win32`, `voiceover` on `darwin`) | `unverified (screen reader not available: needs <reader> on <os>)` |
| Baseline run is real (`simulated: false`) | Allowed only with `--allow-simulated` (§8.5) |
| Guidepup major.minor | Hard-fail `unverified (incompatible: guidepup)` |
| Reader version, reader language, browser version, `settle` | Warning |
| Journey `planHash` (§9 item 3) | Hard-fail `unverified (incompatible: journey plan)` unless `--accept-plan-change` |
| `expect` of the affected steps (only for `sr-expect-*` fix files) | Hard-fail like `planHash` |
| Scope file missing | `unverified (scope file not found)`, as today |
| `journeysSha256` | Warning (`planHash` catches changes that matter), as today |

### 8.3 Replay

Re-run only the journeys listed in the fix file, each with its recorded viewport and modality,
the same reader, settle time and scope (`sr.mjs run --scope <same> --journey <ids> --viewport v
--modality m --reader r --settle s`). Probe findings re-run the probe of their journey's start
page. With an unchanged plan (§8.2), step numbers identify the same action as in the baseline.

### 8.4 Decision rules (first match wins)

Mirrors `fix-verify/references/decisions.md`; the screen-reader version is added there as its own
table. "Captured step" means `ok: true` and capture health `captured`.

| # | Condition | Result |
|---|---|---|
| 1 | A precondition or version-policy hard-fail (§8.2) | `unverified (<reason>)` |
| 2a | A listed journey is not `complete`, or a listed probe sweep ended other than `end` (for `sr-reading-order`, `cap` is incomplete too; for headings/landmarks, `cap` and `repeat` are accepted) | `unverified (journey not complete: <key> – <status>)` |
| 2b | A listed step is not a captured step | `unverified (screen-reader evidence gap: step <n> <health>)` — silence on an uncaptured step proves nothing |
| 2c | Modality outcome `skipped`, `blocked` or `inconclusive` on a listed step | `unverified (modality evidence gap)`, like rule 2e |
| 2d | The rule fires on speech being **present** (`sr-verbose`, `sr-duplicate-announcement`, `sr-symbol-noise`, `sr-expect-unwanted-announcement`) and a listed step's narration (capture + late phrases) is empty | `unverified (no narration captured on step <n>)` |
| 3 | The same rule fires again on a listed step (journey key + step number + rule; for probes: probe + sweep + rule), confirmed by a second replay (below) | `not fixed` |
| 4 | The listed step itself could not run because its own target no longer resolves | covered by 2b (`ok: false`); no separate node-identity gate |
| 5 | New screen-reader **failures** on any captured step of the listed journeys (or the listed probes) that match no baseline failure by rule + journey key + step, confirmed by a second replay | `regressed` |
| 6 | The issue is `kind: review` (including findings downgraded for capture, pairing, language or confidence, and every `srnav-*` rule) and has no `agent-verdicts.json` entry | `needs review` (a human listen-through) |
| 7 | Otherwise | `fixed` |

- **No node-identity gate.** The step is pinned by `planHash` + step number, and the usual fix for
  `sr-missing-role` or `sr-control-without-name` replaces a `div`/`span` with a `<button>`, which
  changes tag, selector and name. When the focused or acted-on element differs from the baseline
  node (tag, role or selector), the node row gets a warning ("element changed: `div` → `button`")
  but the verdict is unaffected.
- **Confirmation replay.** Narration depends on timing. When a first replay would decide rule 3
  or rule 5, `sr.mjs verify` replays the affected journeys once more. Rule 3 needs the rule to fire
  on the listed step in both replays; rule 5 needs the same new failure (rule + step) in both.
  When the two replays disagree, the result is `unverified (unstable narration: <step>)`.
  `replays` in the decision records 1 or 2.

The attempt's proof table shows per node: before/after screenshots and narration heard before
vs now.

### 8.5 Simulated runs

With `--allow-simulated` (mock reader, tests only) rules 1–6 apply and rule 7 becomes
`unverified (simulated narration is not evidence)`. Attempts are stored with `simulated: true`
and a "Simulated" badge, and `exitCodeFor` counts a simulated `not fixed` / `regressed` as exit
`2`, so mock speech can exercise every rule in CI without failing anything or proving a fix.

### 8.6 Exit codes

Unchanged meaning: `0` all fixed, `1` any real `not fixed` / `regressed`, `2` any `unverified` /
`needs review` (including "screen reader not available" and simulated results), `3` usage.
`sr.mjs verify` itself exits `0` when it printed a decision, `1` on an internal error, `3` on usage.

### 8.7 What a screen-reader verify does not do

It does not re-run axe, AbleDOM or keyboard checks; an engine regression caused by the same change
is caught by verifying the engine fix files of those targets. The fix-report says so in the
attempt's regression-scope sentence ("Regressions checked: screen-reader rules on journeys …").

## 9. Changes to the screen-reader skill output (additive, `results.json` stays v2)

1. `scope.journeysSha256`, `scope.inventorySha256`, `reader.version` and `reader.language` (when
   Guidepup, the reader or the OS reports them, else `null`), and `browser`.
2. Finding nodes gain `identity { tag, role, name }` and `box` from the step's DOM facts (already
   recorded as `facts.after.focus` or the acted-on target); probe nodes keep `box` from the sweep
   item when present. Used for the cross-source key, warnings and cropping.
3. `steps[].targetKey` (§5.3) and, per journey, `planHash`: sha256 of the built journey plan
   (`buildJourneyPlans` output) with `rec` and `expect` removed, plus viewport size and modality.
   `journeys.mjs`'s own `stripRec` keeps `expect` in the plan (the analyser needs it) and only the
   hash excludes it.
4. Commands `sr.mjs link`, `unlink`, `verify`; `run --link`.

Older v2 runs without these fields still link: findings get `target: null` and no identity, the
link computes `planHash` from the copied scope, and the report shows "older screen-reader run:
no target mapping".

## 10. Expected-announcement assertions

### 10.1 Journey schema and ownership

A step in `journeys.json` may carry `expect`:

```jsonc
{ "action": "press", "key": "Tab",
  "expect": {
    "announce": ["Invite teammate", "/dialog/i"],   // each must appear in the step's narration (+ late phrases)
    "notAnnounce": ["/blank|unlabell?ed/i"],        // none may appear
    "role": "button", "name": "/^Close/", "states": { "expanded": false },
    "wcag": ["2.5.3"],                               // optional override, see §10.2
    "evidence": "user: \"the close button must say Close\"",   // or { "assumption": "…" }
    "level": "review"                                // failure | review | suggestion, see §10.2
  } }
```

- Strings match like the existing lenient `match()` in `analyse.mjs` (case-, whitespace- and
  punctuation-insensitive substring); `/…/flags` strings are regular expressions.
- `role` / `name` / `states` are checked against the announced role/state words
  (`announcedState`) and the focused element's spoken name.
- `evidence` follows the scope-definition rule: required, verbatim from the prompt or an explicit
  `assumption`; assumptions are listed in `proposal.md` for the approver.

Ownership:

- **Assessment skill** (`accessibility-assessment/scripts/lib/scope.mjs`, which scope-definition
  and `assess.mjs` both use): `validateScope` validates `expect`; `stripRec` drops `expect` along
  with `rec` when `compileJourneys` builds the overlay, so it never reaches the inventory plan,
  `planHash` or `policyHash`. Covered by O2: a journey without `expect` hashes exactly as today,
  and adding an expectation does not invalidate engine fix files.
- **Scope-definition skill**: documents `expect` in `references/schema.md` and keeps it through
  `scope.mjs step` / `propose` unchanged.
- **Screen-reader skill**: `journeys.mjs` keeps `expect` on plan steps and excludes it from its
  `planHash` (§9 item 3); `analyse.mjs` evaluates it.

### 10.2 Rules (screen-reader skill)

| Rule | Fires when |
|---|---|
| `sr-expect-not-announced` | An `announce`, `role`, `name` or `states` expectation is not met on a captured step |
| `sr-expect-unwanted-announcement` | A `notAnnounce` pattern matched on a captured step |

Criterion and kind:

| Expectation | Default `wcag` | Default kind | Allowed `level` |
|---|---|---|---|
| `role`, `states` | 4.1.2 | review | failure, review, suggestion |
| `name` | 4.1.2 (override with `wcag`, e.g. 2.5.3 when a visible label exists, 1.1.1 for images, 2.4.6 when the point is that the label is not descriptive) | review | failure, review, suggestion |
| `announce`, `notAnnounce` without `wcag` | none | suggestion | review, suggestion (never failure) |
| `announce`, `notAnnounce` with `wcag` | as given | review | failure, review, suggestion |

- An expectation on a step that is not a captured step is reported once as a review
  "expectation not checked: capture <health>".
- A `failure` level is downgraded to `review` under the language rule (§11) when the expectation
  uses `role` or `states`.
- Both rules go through link, report, fixes and verify like every other `sr-*` rule; their
  `evidence` shows the expectation and what was heard. `sr-expect-unwanted-announcement` is a
  presence rule for §8.4 rule 2d.
- `rules.md`, `references/heuristics.md`, `lib/rules.mjs` and the guide catalogue gain both
  rules (23 screen-reader rules in total).

## 11. Language

`analyse.mjs` matches English role and state words, so the reader's speech language matters, not
Node's `Intl` locale (`env.locale`): NVDA can speak another language on an `en-US` process.

- The driver records `reader.language` when the reader or synthesiser reports it
  (`languageSource: "driver"`). Otherwise `link --reader-language <bcp47>` records what the person
  running the reader states (`languageSource: "flag"`). Otherwise it is `unknown`.
- Known and not `en*`: `sr-control-without-name`, `sr-missing-role`, `sr-missing-state`,
  `sr-blank-announcement` and role/state expectations are imported as `review` with
  `confidence: "non-English reader language"`.
- Unknown: findings keep their kind, but each of those rules' cards carries
  `confidence: "reader language not verified"`, and the report shows the "reader language not
  verified" banner. `en` from `env.locale` is never treated as proof.

## 12. Acceptance criteria

1. A1 (O2). Golden outputs (`report.html`, `fix-*.md`, `fixes-manifest.json`, `fix-report.json` /
   `.html`, `summary.mjs --json`) are captured from `main` for the existing test fixtures **before
   any code change**, and stay byte-identical with no `findings.json`, including with an empty
   `screen-reader/` directory and with journeys that carry no `expect`.
2. A2 (O1). The assessment skill's `package.json` and import graph contain nothing from the
   screen-reader skill (a test walks its imports).
3. A3 (O3, O4). With the sibling skill removed, `report.mjs` / `fixes.mjs` / `summary.mjs` succeed on
   a linked run, and `verify.mjs` on a screen-reader fix file exits `2` with `unverified (screen
   reader not available: …)` while engine fix files in the same call are verified normally.
4. A4. Link → report → fixes → verify works end to end on Linux with the mock driver and
   `--allow-simulated`: mapped and unmapped findings render in the right sections with journey
   steps, every banner shows, the report check passes, and verify reaches rules 1–6, the
   confirmation-replay disagreement, and the simulated rule-7 outcome, all with exit `2`.
5. A5. `link` refuses a mock run without `--allow-simulated`; a different scope id, journeys hash or
   `baseUrl` without `--force`; a second run of the same reader on the same journey key without
   `--replace`; a name collision; an invalid screen-reader `results.json`. An inventory mismatch
   only warns. Linking twice, and `analyse` + re-link, give the same finding ids.
6. A6. An invalid `findings.json` (bad target key, missing screenshot file, bad box, sha256 mismatch,
   duplicate id) makes `report.mjs` / `fixes.mjs` / `summary.mjs` exit 1 with the problem listed and
   write nothing. A `null` screenshot is valid. An interrupted link (killed before `findings.json`
   is renamed) leaves the previous state renderable.
7. A7. Linking never changes `coverage` or turns any criterion into "No issues detected".
8. A8. Grouping: the same element on two journey steps gives two occurrences; a screen-reader and
   an axe finding on the same element of the same target show "Also flagged by"; a borrowed
   source puts the screen-reader node in the engine finding's component file.
9. A9. `expect`: validation, stripping from assessment hashes (an existing engine fix file still
   verifies after adding an expectation), both rules with every row of the §10.2 table, and the
   capture and language downgrades.
10. A10. `fix-report.html` renders a mix of engine and screen-reader attempts: the Scope section
    comes from the latest engine attempt, screen-reader regressions and narration before/after
    render, and `summary.mjs` lists screen-reader fix files without journey keys as screens.
    Malformed, non-zero or timed-out `sr.mjs verify` output gives `unverified`.
11. A11. One real-reader run each on Windows (NVDA) and macOS (VoiceOver) of the repo's fixture app:
    link, report, fixes and a `fixed` and a `not fixed` verification, recorded in the PR; the
    VoiceOver pairing row in `drivers.md` is updated from the result.
12. A12. README, `rules.md` (rule counts), `new-tools.md` #2, `criteria-coverage.md` (new `sr`
    legend entry), the three SKILL.md files (assessment, fix-verify, screen-reader, including the
    amended hard rule 1), `fix-verify/references/decisions.md`, `results-schema.md`,
    scope-definition `references/schema.md` and the guide (`node guide/build-guide.mjs`) describe
    the integration as optional.

## 13. Open questions (defaults chosen)

1. **Who writes the import file?** Default: the screen-reader skill (`sr.mjs link`), keeping the
   dependency one-way. Alternative: `report.mjs --sr <dir>` reading screen-reader `results.json`
   directly, which would put screen-reader schema knowledge in the assessment skill.
2. **Copy or reference the screen-reader run?** Default: copy into the assessment run (a few MB of
   screenshots) so the report and fix files keep working after `.a11y/sr-runs/` is cleaned.
3. **Anchor target for a step.** Default: the segment the step belongs to (§5.3). Alternative: the
   segment the user is on when acting, which differs for the last step of a segment.
4. **Fix files per reader.** Default: yes (§7), so each file can be verified on one machine.
5. **Confirmation replay.** Default: one extra replay only for `not fixed` / `regressed`
   candidates (§8.4). Alternative: always two replays, which doubles verify time for every fix.
6. **Coverage.** Default: none in v1 (§6.3). Revisit once per-rule coverage can be defined against
   the assessed targets.
