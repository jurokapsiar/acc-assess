# Spec: optional screen-reader integration in the assessment pipeline

Status: draft for review · Scope: point 1 of the validation review (`new-tools.md` #2, "finish
the screen-reader merge") · No implementation yet.

## 1. Summary

`screen-reader-validation` already writes findings in the assessment finding shape
(`source: "screen-reader"`), but they stay in `.a11y/sr-runs/<run>/` and `sr-report.html`.
`report.mjs`, `fixes.mjs`, `summary.mjs` and `verify.mjs` in `accessibility-assessment` never see
them, so the 17 `sr-*` rules (1.1.1, 1.3.1, 1.3.2, 2.4.1, 2.4.3, 3.3.1, 4.1.2, 4.1.3) are outside
the report → fix file → verify loop.

This spec adds an **opt-in link** between one assessment run and one or more screen-reader runs.
A linked run shows screen-reader findings in `report.html`, generates fix files for them and can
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
   rule: `kind`, `dismissed`, `scope`, `fix`, `changes`, `reviewed`).
3. G3. `fixes.mjs` writes `fix-*.md` files for them, with a verify block a screen-reader replay can
   use.
4. G4. `verify.mjs` verifies those fix files by re-running only the affected journeys with the
   same reader, and decides `fixed | not fixed | regressed | unverified | needs review` with rules
   that match the existing decision rules.
5. G5. Journeys can state what a step should announce (`expect`), and a new rule reports a
   mismatch.
6. G6. Everything works, and is tested, with no screen reader installed (mock driver on Linux CI).

## 3. Non-goals

- Running a screen reader from `assess.mjs`. Screen-reader runs stay a separate command
  (`sr.mjs run`), started by a person or agent on a suitable desktop.
- Making the screen-reader skill, Guidepup, NVDA or VoiceOver a dependency of
  `accessibility-assessment` or `fix-verify`.
- Merging screen-reader data into the assessment's `results.json`. It stays a separate,
  separately validated file (see §5).
- Re-verifying engine fix files with a screen reader, or screen-reader fix files with the
  engines. Each fix file is verified by its own source (§8.6).
- Orca/Linux, mobile readers (TalkBack, iOS VoiceOver) and braille.
- Changing the existing `sr-*` heuristics, except where §9 and §10 say so.

## 4. Optionality contract

These are hard requirements; each one gets a test (see §12).

| # | Requirement |
|---|---|
| O1 | `accessibility-assessment` has no new `dependencies` / `optionalDependencies` and never `import`s from `skills/screen-reader-validation`. It reads only the files the link writes into its own run dir (§5), whose schema it owns. |
| O2 | With no `<run>/screen-reader/` directory, `report.html`, `fix-*.md`, `fixes-manifest.json`, `summary.mjs` output and `verify.mjs` behaviour are byte-identical to today's for the same input. |
| O3 | The sibling skill missing, Guidepup missing, or the wrong OS never fails `report.mjs`, `fixes.mjs` or `summary.mjs`, and never fails `verify.mjs` on an engine fix file. |
| O4 | A screen-reader fix file that cannot be verified on this machine ends `unverified` with a reason naming what is missing (`screen reader not available: <reason>`). Exit code `2`, never `1`, never a crash. |
| O5 | Mock (`simulated`) narration is never evidence: `link` refuses a mock run unless `--allow-simulated` is passed (tests and demos only); a report built from one carries a "Simulated narration" banner on every page, and a mock verify run can never decide `fixed` (§8.5). |
| O6 | One real screen-reader session at a time (skill hard rule 4). `verify.mjs --workers n` never runs a screen-reader replay in parallel with anything else. |
| O7 | Screen-reader data copied into the assessment run keeps every existing redaction (typed values, masked sensitive fields) and adds no new data. |

## 5. Linking a screen-reader run to an assessment run

### 5.1 Command (screen-reader skill)

```bash
node <sr-skill>/scripts/sr.mjs link <srRunDir> --assessment <assessmentRunDir> [--allow-simulated] [--force]
node <sr-skill>/scripts/sr.mjs unlink <srRunName> --assessment <assessmentRunDir>
node <sr-skill>/scripts/sr.mjs run --scope <scope.json> … --link <assessmentRunDir>   # run, then link
```

The screen-reader skill owns the translation from its own `results.json` (schema v2) into the
assessment's import file, because it already depends on the assessment skill and knows its own
schema. The assessment skill only reads the import file. The dependency direction stays
one-way (screen-reader → assessment), as today.

`link`:

1. Validates the screen-reader run (`tool === "screen-reader-validation"`, `schemaVersion` 2 or
   later, `findings[]` present) and the assessment run (`validateResults`).
2. Checks that both runs used the same scope and inventory (§5.4). A mismatch is refused (exit 3)
   unless `--force`, which records the mismatch and makes the report show it.
3. Refuses `simulated: true` runs unless `--allow-simulated` (O5).
4. Copies the screen-reader run (`results.json`, `sr-report.html`, `shots/`) to
   `<assessmentRun>/screen-reader/<srRunName>/`, so the assessment run stays self-contained and
   still renders after `.a11y/sr-runs/` is cleaned.
5. Writes or updates `<assessmentRun>/screen-reader/findings.json` (§5.2) from **all** linked runs.
   Linking is idempotent: linking the same run again (for example after `sr.mjs analyse`)
   replaces its entries.
6. Prints the number of findings it mapped to assessment targets and the number it could not map.

`unlink` removes the copy and its entries. Neither command touches `results.json`,
`annotations.json`, `agent-findings.json` or any fix file; the next `report.mjs` / `fixes.mjs` run
picks the change up. Stale fix files are then removed by `fixes.mjs`'s existing manifest logic.

### 5.2 Import file: `<assessmentRun>/screen-reader/findings.json`

Owned and validated by the assessment skill (`lib/results.mjs`, new `validateScreenReaderFile`,
documented in `references/results-schema.md`). Loaded by `loadRunInputs` only when present, and
invalid content fails closed like an invalid `agent-findings.json` (exit 1, nothing rendered).

```jsonc
{
  "schemaVersion": 1,
  "runs": [{
    "name": "20261205-013700Z-nvda",            // directory under screen-reader/
    "results": "20261205-013700Z-nvda/results.json",
    "resultsSha256": "…",                        // of the copied file, checked on load
    "reader": { "name": "nvda", "label": "NVDA (Windows)", "kind": "real", "version": "2024.4" },
    "simulated": false,
    "env": { "os": "win32", "guidepup": "0.40.0", "browser": "…", "locale": "en-US", "settle": 1200 },
    "scope": { "id": "…", "file": "../../scopes/<id>/scope.json", "journeysSha256": "…", "inventorySha256": "…" },
    "match": { "scope": true, "inventory": true, "forced": false },
    "summary": { "journeys": 3, "journeysComplete": 3, "journeysPartial": 0, "journeysBlocked": 0,
                 "steps": 17, "capture": { "captured": 17 }, "probesIncomplete": 0 },
    "coverage": ["4.1.2", "4.1.3", "2.4.3"],      // see §6.3
    "linkedAt": "…"
  }],
  "findings": [{
    "id": "SR-20261205-013700Z-nvda-3",          // stable: run name + the run's own sr-<n>; never contains "#"
    "source": "screen-reader",
    "run": "20261205-013700Z-nvda",
    "rule": "sr-control-without-name",
    "kind": "failure", "impact": "serious", "wcag": ["4.1.2"],
    "title": "…", "description": "…", "fix": "…",
    "target": "invite-dialog__default__desktop",  // assessment target key, or null (§5.3)
    "srTarget": "invite-flow~sr-keyboard#5",       // the screen-reader run's own target
    "journey": { "id": "invite-flow", "key": "invite-flow~sr-keyboard", "title": "…", "step": 5,
                 "description": "Press Tab", "modality": "sr-keyboard", "viewport": "desktop" },
    "probe": null,                                 // or { "id": "p1", "sweep": "reading" }
    "repro": ["…"],
    "nodes": [{
      "selector": "#icon-btn", "html": "<button …>", "summary": "Announced: \"button\".",
      "identity": { "tag": "button", "role": "button", "name": "" },   // §9.2
      "box": { "x": 0, "y": 0, "width": 0, "height": 0 },               // in the step screenshot
      "screenshot": "screen-reader/20261205-013700Z-nvda/shots/j1-s5.png" // relative to the assessment run
    }],
    "evidence": { "narration": ["button"], "expected": "…", "simulated": false,
                  "capture": "captured", "confidence": null, "reader": "nvda" }
  }]
}
```

Rules for the importer (in `sr.mjs link`) and the validator:

- Every `nodes[].screenshot` is rewritten to a path inside the assessment run and must exist.
- `kind`, `impact`, `wcag`, `repro`, `evidence` are copied unchanged. Downgraded findings keep
  `evidence.confidence` / `evidence.capture`.
- `target`, when not null, must be a key of the assessment run's `targets[]`.
- Ids are unique across all linked runs.

### 5.3 Mapping a screen-reader step to an assessment target

Assessment targets are `screen__state__viewport`. A screen-reader finding points at a journey
step (`<journeyKey>#<n>`) or a probe (`p<n>`). To map them:

- `lib/journeys.mjs` (screen-reader skill) records, on every plan step, the target key of the
  segment the step belongs to: start-plan steps → `<start.screen>__default__<vp>`; steps of a
  `screen` segment → `<screen>__default__<vp>`; steps of a `state` segment →
  `<screen>__<state>__<vp>`; required feature-state steps → the segment that required them. For
  an inventory-only scope (no journeys), the journey key already is the target key. The replay
  copies it to `steps[].targetKey` in its `results.json` (additive field; older runs lack it).
- A probe maps to its journey's start target.
- A finding whose key is not a target of the assessment run (the screen was not assessed, the
  run used another viewport, or an older screen-reader run without `targetKey`) gets
  `target: null`. It is still a finding (§6), it just has no screen in the Scope section.

The segment is where the step's effect lands, which is where a user would look for the issue (the
dialog that was not announced, the error that appeared). The report always also shows the
journey and step, so the anchor never has to carry the whole location.

### 5.4 Run compatibility

`link` compares the screen-reader run's scope with the assessment run's `results.scope`:

| Check | Source | Mismatch |
|---|---|---|
| Scope id | `results.scope.id` both sides | Refuse, unless `--force` |
| Journeys file hash | `journeysSha256` (screen-reader `results.json` gains `scope.journeysSha256` and `scope.inventorySha256`, additive) | Refuse, unless `--force` |
| Inventory hash | `inventorySha256` vs the assessment's inventory sha256 | Warning, recorded in `match` |
| App `baseUrl` | `app.baseUrl` both sides | Refuse, unless `--force` |

An assessment run without a scope can be linked when both runs used the same inventory and
`baseUrl`; the screen-reader run then must be an inventory-only replay of the same targets, or
`--force` is needed. `--force` sets `match.forced: true` and the report shows a "Screen-reader run
from a different scope" banner.

## 6. Report (`report.mjs`, `lib/render.mjs`, `check-report.mjs`)

### 6.1 Merging

`loadRunInputs` returns `screenReader` (`{ runs, findings }`, empty when absent). `report.mjs`
merges `[...results.findings, ...screenReader.findings, ...agent]` through the existing
`mergeAgentInput`, so annotations by id or rule, `dismissed`, re-kinding and scope triage apply
unchanged. Screen-reader findings have no `scopeSignal`, so they triage as in scope unless the
agent sets `scope: "potentially-out"`.

Grouping stays `groupFindings` with key `screen-reader:<rule>`. An `sr-*` rule and an engine rule
on the same element stay separate groups: different evidence and a different way to verify. When
both hit the same element on the same target (same `elementKey`) the occurrence shows "Also
flagged by `axe: button-name`" with a link to that card. No deduplication across sources.

### 6.2 Rendering

- **Header / banners.** "Screen reader: NVDA 2024.4 (Windows), 1 run, 3 of 3 journeys complete"
  in the header meta. Banners for: a partial or blocked screen-reader run ("Screen-reader run
  incomplete: criteria it would have checked are not counted as checked"), a forced link,
  simulated narration, and steps whose capture was not `captured`.
- **Issue cards.** Badge `screen-reader: <rule>` (existing) plus a reader badge. Each occurrence
  shows: where (assessment target if mapped, always journey › step n "description", modality
  badge), the narration heard vs expected (`evidence.narration`, `evidence.expected`), capture
  health, `confidence` for downgraded findings, repro steps, and the step screenshot cropped to
  `box` (existing `thumbHtml` crop logic, using the screenshot's own size). Never a box drawn on
  the assessment target screenshot: the step screenshot is a different image.
- **Summary.** Issues/occurrence counts include screen-reader findings. "Screens with issues"
  counts only mapped findings.
- **Scope section.** Unchanged geometry. Mapped screen-reader findings add to the rail badge
  count of their target and appear in the dialog's issue list, without an overlay box.
- **New "Screen reader" section** (nav entry after "Interaction modalities", only when linked):
  one row per run (reader, version, OS, Guidepup, journeys complete/partial/blocked, capture
  health counts, incomplete probe sweeps) and a link to that run's own `sr-report.html` copy for
  the full session log.

### 6.3 Criteria

- Screen-reader failures and reviews mark their criteria `fail` / `review` exactly like engine
  findings, mapped or not.
- `coverage` (criteria shown as "No issues detected"): a run contributes the criteria of the
  `sr-*` rules that could fire on its captured steps and complete probe sweeps, and only when the
  run is real, all its journeys are `complete` and no step has capture health other than
  `captured`. Otherwise it contributes nothing and the banner says so. A screen-reader run never
  turns an assessment "Not evaluated (partial run)" into "No issues detected".
- Simulated runs never contribute coverage, even with `--allow-simulated`.

### 6.4 Report check

`expectationsFor` adds `screenReader: { linked, incomplete, simulated, forced }` and
`check-report.mjs` checks that each implied banner and the Screen reader section are present,
and that every screen-reader screenshot loads.

## 7. Fix files (`fixes.mjs`)

- Screen-reader findings are included by default when linked; `--kinds` and `--only` apply as
  today. New `--sources engine,agent,screen-reader` filter (default all).
- Files are split per rule, per component and **per reader**:
  `fix-<kind>-screen-reader-<rule>[--<component>]--<reader>.md`. A fix verified with NVDA needs
  a Windows desktop and one verified with VoiceOver needs a Mac, so mixing readers in one file
  would make it unverifiable on any single machine.
- Components: screen-reader nodes have no source tracking. A node gets a `source` when the
  agent's annotation sets `sourceFile`, or when an engine finding on the same target has a node
  with the same `elementKey` (borrowed source, shown as "source from `<engine finding id>`").
  Otherwise it stays in the rule-only file.
- The Markdown body adds, per occurrence: journey › step, modality, narration heard vs expected,
  and capture health. Repro steps are the journey steps. The Verify section explains that
  verification needs the same reader on a suitable desktop and shows the command.
- `issue` key: `<kind>:screen-reader:<rule>[@<file>[#<component>]]~<reader>`.

### 7.1 Verify block for screen-reader fix files

```jsonc
{
  "issue": "failure:screen-reader:sr-control-without-name~nvda",
  "kind": "failure", "source": "screen-reader", "rule": "sr-control-without-name", "wcag": ["4.1.2"],
  "baseline": ".",
  "screenReader": {
    "reader": "nvda", "readerVersion": "2024.4", "os": "win32", "guidepup": "0.40.0",
    "settle": 1200, "locale": "en-US",
    "run": "screen-reader/20261205-013700Z-nvda/results.json",
    "scope": { "file": "../../scopes/<id>/scope.json", "journeysSha256": "…" }
  },
  "journeys": [{
    "key": "invite-flow~sr-keyboard", "id": "invite-flow", "viewport": "desktop", "modality": "sr-keyboard",
    "planHash": "…",                               // §8.2
    "nodes": [{
      "id": "SR-20261205-013700Z-nvda-3#0", "step": 5, "target": "invite-dialog__default__desktop",
      "selector": "#icon-btn", "identity": { "tag": "button", "role": "button", "name": "" },
      "before": "screen-reader/20261205-013700Z-nvda/shots/j1-s5.png",
      "narration": ["button"]
    }]
  }],
  "probes": [],                                     // { id, journey, sweep } for probe findings
  "informational": { "files": {} }
}
```

`parseFixFile` is unchanged; `verify.mjs` dispatches on `meta.source === "screen-reader"`.

## 8. Verification (`verify.mjs` + `sr.mjs verify`)

### 8.1 Flow

1. `verify.mjs` splits its arguments into engine fix files (unchanged path) and screen-reader fix
   files. Engine files are verified first, as today.
2. For screen-reader files it looks for the sibling skill
   (`../screen-reader-validation/scripts/sr.mjs`). Missing → each file `unverified (screen reader
   not available: screen-reader-validation skill not installed)` (O4).
3. Otherwise, one file at a time (O6), it spawns
   `node sr.mjs verify <fix.md> --out <baseline>/verify/<ts>-sr-<reader> --json [--accept-plan-change] [--channel c]`
   with the app root as cwd. `sr.mjs verify` checks preconditions, replays, decides and prints one
   decision JSON object. It writes only its own run dir.
4. `verify.mjs` appends the attempt to `fix-report.json` (single writer, same attempt shape plus
   `kind: "screen-reader"` and `reader`) and re-renders `fix-report.html`.
5. The `agent-verdicts.json` / `--render-only` route works unchanged for `needs review` attempts.

`--quick` has no effect on screen-reader files (the replay is already limited to the affected
journeys). `--workers` applies to engine files only.

### 8.2 Preconditions and version policy (checked before any replay)

| Check | Mismatch |
|---|---|
| Sibling skill present, `@guidepup/guidepup` installed, `sr.mjs preflight --reader <reader>` ready | `unverified (screen reader not available: <first failing preflight check>)` |
| `os` / reader name equal to the baseline's (`nvda` on `win32`, `voiceover` on `darwin`) | `unverified (screen reader not available: needs <reader> on <os>)` |
| Baseline run is real (`simulated: false`) | Allowed only with `--allow-simulated`, and then never `fixed` (§8.5) |
| Guidepup major.minor | Hard-fail `unverified (incompatible: guidepup)` |
| Reader version (NVDA / macOS VoiceOver build) | Warning |
| Journey `planHash` (sha256 of the built journey plan with `rec` and `expect` removed, per journey key) | Hard-fail `unverified (incompatible: journey plan)` unless `--accept-plan-change` |
| `expect` of the affected steps (only for `sr-expect-*` fix files) | Hard-fail like `planHash` |
| Scope file missing | `unverified (scope file not found)`, as today |
| `journeysSha256` | Warning (`planHash` catches changes that matter), as today |
| `settle`, locale, browser version | Warning |

### 8.3 Replay

Re-run only the journeys listed in the fix file, each with its recorded viewport and modality,
the same reader, settle time and scope (`sr.mjs run --scope <same> --journey <ids> --viewport v
--modality m --reader r --settle s`). Probe findings re-run the probe of their journey's start
page. Steps keep their numbers because the plan is unchanged (§8.2).

### 8.4 Decision rules (first match wins)

Mirrors `fix-verify/references/decisions.md`; the screen-reader version is added there as its own
table.

| # | Condition | Result |
|---|---|---|
| 1 | A precondition or version-policy hard-fail (§8.2) | `unverified (<reason>)` |
| 2a | A listed journey is not `complete` in the verify run, or a listed probe sweep did not end `end` / `cap` / `repeat` | `unverified (journey not complete: <key> – <status>)` |
| 2b | A listed step did not run (`ok: false`) or its capture health is not `captured` | `unverified (screen-reader evidence gap: step <n> <health>)` — silence on an uncaptured step proves nothing |
| 2c | Modality step outcome `skipped`, `blocked` or `inconclusive` for a listed step | `unverified (modality evidence gap)`, like rule 2e |
| 3 | The same rule fires again on a listed step (journey key + step number + rule; for probes: probe + sweep + rule) | `not fixed` |
| 4 | The step fires no listed rule but its acted-on or focused element can't be matched to the baseline node (tier 1 selector + tag, or tier 3 role + tag; the name is **not** required, because a naming fix changes it) | `unverified (node unresolved)` |
| 5 | New screen-reader **failures** on any step of the listed journeys (or the listed probes) that match no baseline failure (rule + step + node tier 1/3) | `regressed` |
| 6 | The issue is `kind: review` (including findings downgraded for capture or confidence) and has no `agent-verdicts.json` entry | `needs review` (a human listen-through) |
| 7 | Otherwise | `fixed` |

The attempt's proof table shows per node: before/after screenshots and narration heard before
vs now.

### 8.5 Simulated runs

With `--allow-simulated` (mock reader, tests only) rules 1–6 apply, and rule 7 becomes
`unverified (simulated narration is not evidence)`. This is what lets CI exercise every rule
without letting a mock ever "prove" a fix.

### 8.6 What a screen-reader verify does not do

It does not re-run axe, AbleDOM or keyboard checks; an engine regression caused by the same
change is caught by verifying the engine fix files of those targets. The fix-report says so in
the attempt's regression-scope sentence ("Regressions checked: screen-reader rules on journeys
…").

### 8.7 Exit codes

Unchanged meaning: `0` all fixed, `1` any `not fixed` / `regressed`, `2` any `unverified` /
`needs review` (including "screen reader not available"), `3` usage. `sr.mjs verify` itself exits
`0` when it printed a decision, `1` on an internal error, `3` on usage.

## 9. Changes to the screen-reader skill output (additive, `results.json` stays v2)

1. `scope.journeysSha256`, `scope.inventorySha256`, `reader.version` (when Guidepup or the OS
   reports it, else `null`).
2. Finding nodes gain `identity { tag, role, name }` and `box` from the step's DOM facts (already
   recorded as `facts.after.focus` or the acted-on target); probe nodes keep `box` from the sweep
   item when present. Needed for relocation (§8.4 rule 4) and cropping (§6.2).
3. `steps[].targetKey` (§5.3) and, per journey, `planHash` (§8.2) so `link` and `verify` don't
   recompute them differently.
4. `sr.mjs link`, `unlink` and `verify` commands; `run --link`.

Older v2 runs without these fields still link: findings get `target: null` and no identity, and
their fix files verify by journey + step + rule only (rule 4 is skipped and the attempt carries
the warning "baseline has no node identity").

## 10. Expected-announcement assertions

### 10.1 Journey schema (scope-definition)

A step in `journeys.json` may carry `expect`:

```jsonc
{ "action": "press", "key": "Tab",
  "expect": {
    "announce": ["Invite teammate", "/dialog/i"],   // each must appear in the step's narration (+ late phrases)
    "notAnnounce": ["/blank|unlabell?ed/i"],        // none may appear
    "role": "button", "name": "/^Close/", "states": { "expanded": false },
    "evidence": "user: \"the close button must say Close\"",   // or { "assumption": "…" }
    "level": "failure"                               // failure | review (default review)
  } }
```

- Strings match like the existing lenient `match()` (case-, whitespace- and punctuation-
  insensitive substring); `/…/flags` strings are regular expressions.
- `role` / `name` / `states` are checked against the announced role/state words (`announcedState`)
  and the focused element's spoken name.
- `evidence` follows the scope-definition rule: required, verbatim from the prompt or an
  explicit `assumption`; assumptions are listed in `proposal.md` for the approver.
- `scope.mjs` validates `expect` (`validateScope`), strips it with `rec` when compiling journeys
  for `assess.mjs`, and excludes it from the assessment `planHash` / `policyHash`. Adding an
  expectation must not invalidate existing engine fix files.

### 10.2 Rules (screen-reader skill)

| Rule | Kind | WCAG | Fires when |
|---|---|---|---|
| `sr-expect-not-announced` | `expect.level` (default review) | 2.4.6 for `name`, 4.1.2 for `role` / `states`, none for free `announce` text | An `announce`, `role`, `name` or `states` expectation is not met on a captured step |
| `sr-expect-unwanted-announcement` | `expect.level` | as above | A `notAnnounce` pattern matched |

- Only evaluated on steps whose capture health is `captured` (or simulated in mock runs); an
  expectation on any other step is reported once as a review "expectation not checked: capture
  <health>".
- A `failure` level is downgraded to `review` when the reader locale is not English and the
  expectation uses role/state words (same limit as today's word lists, §11).
- They go through link, report, fixes and verify like every other `sr-*` rule. Their `evidence`
  shows the expectation and what was heard.
- `rules.md`, `references/heuristics.md`, `lib/rules.mjs` and the guide catalogue gain both rules.

## 11. Language limit

`analyse.mjs` matches English role and state words. The link records `env.locale`, and the
report's Screen reader section shows it. When it does not start with `en`, the existing name,
role and state rules (`sr-control-without-name`, `sr-missing-role`, `sr-missing-state`,
`sr-blank-announcement`) are imported as `review` with `confidence: "non-English reader
locale"`. Localised word lists are out of scope.

## 12. Acceptance criteria

1. A1 (O2). With no `screen-reader/` directory, golden outputs of the existing report, fixes,
   summary and verify tests are byte-identical before and after the change.
2. A2 (O1). The assessment skill's `package.json` and import graph contain nothing from the
   screen-reader skill (a test walks its imports).
3. A3 (O3, O4). With the sibling skill removed, `report.mjs` / `fixes.mjs` / `summary.mjs` succeed
   on a linked run, and `verify.mjs` on a screen-reader fix file exits `2` with
   `unverified (screen reader not available: …)`, while engine fix files in the same call are
   verified normally.
4. A4. Link → report → fixes → verify works end to end on Linux with the mock driver and
   `--allow-simulated`: findings appear in the right sections, mapped and unmapped findings render
   correctly, every banner shows, the report check passes, and verify reaches every decision rule
   1–6 plus the simulated rule-7 outcome.
5. A5. `link` refuses: a mock run without `--allow-simulated`, a different scope id or journeys
   hash or `baseUrl` without `--force`, an invalid screen-reader `results.json`. Linking twice gives
   the same `findings.json`.
6. A6. An invalid `screen-reader/findings.json` (bad target key, missing screenshot, sha256
   mismatch, duplicate id) makes `report.mjs` / `fixes.mjs` / `summary.mjs` exit 1 with the problem
   listed and write nothing.
7. A7. Coverage: a complete, fully captured real-run fixture adds its rules' criteria as "No issues
   detected"; a partial or uncaptured one adds none and shows the banner.
8. A8. `expect` validation, stripping from assessment plan hashes (an existing engine fix file
   still verifies after adding an expectation), and both new rules, including the capture and
   locale downgrades.
9. A9. One real-reader run each on Windows (NVDA) and macOS (VoiceOver) of the repo's fixture app:
   link, report, fixes and a `fixed` and a `not fixed` verification, recorded in the PR.
10. A10. README, `rules.md`, `new-tools.md` #2, `criteria-coverage.md` (new `sr` legend entry),
    both SKILL.md files, `fix-verify/references/decisions.md`, `results-schema.md` and the guide
    (`node guide/build-guide.mjs`) describe the integration as optional.

## 13. Open questions (defaults chosen)

1. **Who writes the import file?** Default: the screen-reader skill (`sr.mjs link`), keeping the
   dependency one-way. Alternative: `report.mjs --sr <dir>` reading screen-reader `results.json`
   directly, which would put screen-reader schema knowledge in the assessment skill.
2. **Copy or reference the screen-reader run?** Default: copy into the assessment run (a few MB of
   screenshots) so the report and fix files keep working after `.a11y/sr-runs/` is cleaned.
3. **Anchor target for a step.** Default: the segment the step belongs to (§5.3). Alternative:
   the segment the user is on when acting, which differs for the last step of a segment.
4. **Fix files per reader.** Default: yes (§7), so each file can be verified on one machine.
5. **Default `expect.level`.** Default `review`, because a mismatch between authored text and the
   narration is often a wording difference rather than a defect; authors opt in to `failure`.
6. **2.4.6 mapping** for name expectations only; free-text `announce` expectations have no
   criterion and count as suggestions when `level` is not set.
