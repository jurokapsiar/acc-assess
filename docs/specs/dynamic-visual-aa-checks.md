# Dynamic and visual WCAG 2.2 AA checks

This specification covers Point 4 of the validation review: [proposals #9, #5 and #4](../../new-tools.md#proposed-tooling). It defines the behavior of three opt-in Playwright checks. It does not specify screen reader integration, journey synthesis, or an implementation sequence.

## Current behavior

| Gap | Current coverage and relevant code |
| --- | --- |
| Form error flows | The [coverage matrix](../../skills/accessibility-assessment/references/criteria-coverage.md#L62-L69) relies on agent review for 3.3.1, 3.3.3 and 4.1.3. The companion skill's [analyser](../../skills/screen-reader-validation/scripts/lib/analyse.mjs#L268-L299) compares DOM changes with actual speech; the main assessment does not generate form-error cases. |
| 200% text resize | [1.4.4 coverage](../../skills/accessibility-assessment/references/criteria-coverage.md#L29) is axe's meta-viewport check plus manual zoom. [Reflow](../../skills/accessibility-assessment/scripts/assess.mjs#L380-L407) uses a separate 320×640 viewport for 1.4.10. [`textSpacingCheck`](../../skills/accessibility-assessment/scripts/lib/checks.mjs#L337-L382) compares overflow in clipping containers before and after spacing overrides, caps evidence at eight nodes, and captures it while overrides are still applied; it does not compare overlapping boxes. |
| Hover/focus content | [1.4.13](../../skills/accessibility-assessment/references/criteria-coverage.md#L34) is agent-reviewed. [`escapeCheck`](../../skills/accessibility-assessment/scripts/lib/checks.mjs#L253-L269) tests an already-open scoped overlay, may move focus before pressing Escape, and emits an APG suggestion; it does not test how content opens or behaves on hover/focus. |

## Common contract

- Add `form-error-flow`, `text-resize` and `hover-focus-content` to the explicit comma-separated `assess.mjs --checks` list. Preserve the existing [default list](../../skills/accessibility-assessment/scripts/assess.mjs#L53-L56). These are assessment phases, not new [modality rules](../../skills/accessibility-assessment/scripts/lib/modality-rules.mjs); they do not change journey replay or require `--modality` or a screen reader.
- Each check runs on the selected screen × state × viewport after the target is reached. Use an isolated context and replay the declared target plan, as [`withFreshPage`](../../skills/accessibility-assessment/scripts/assess.mjs#L501-L516) does. Do not use a reused page or shared context for these probes; report a skip if fresh isolation is unavailable. Reset to the same starting state between independent interactions. A missing configured scope must be an evidence gap, not a reason to scan the full document. Scope applies to the form/trigger/text being assessed; a related error summary or portalled popup outside that DOM subtree can provide evidence.
- Keep [results schema v1](../../skills/accessibility-assessment/references/results-schema.md) with additive fields. The new check keys also serve as finding `source` and `context.phase`. Each finding has one primary criterion, the existing `kind`, target, scoped nodes with stable selectors where available, and reproduction steps. Add optional `finding.probeId` to distinguish the same rule and node under different variants. Add optional `config.dynamicChecksVersion: 1` when any new check or the shared spacing overlap detector is selected; normal `config.checks` records which checks were requested. No new flags for resize factors, timeouts or thresholds in v1.
- Add optional `target.checks[check].cases[]` using the shape below. Define each eligible or explicitly configured probe before executing it, retain reason codes for uncovered cases (including candidate limits), and never convert a replay error or interrupted interaction into a negative finding. `ok` means the check ran, not that it proved conformance; `skipped` means no case could be assessed, and `error` means the check could not execute reliably. `observed` means the case ran to the stated observation boundary, whether or not it produced a finding; `inconclusive` means it did not collect enough evidence for a decision.

```text
CheckResult = { status: "ok" | "skipped" | "error", reason?, error?, cases?: Case[] }
Case = {
  id, variant, selector?,                         // deterministic per target/check
  outcome: "observed" | "not-applicable" | "inconclusive" | "skipped",
  reason?, observations?,                        // bounded, check-specific facts below
  shots?: [{ label, file }]                       // paths relative to the run directory
}
```

- Capture evidence before altering or closing the probe state, using [`captureNodes`](../../skills/accessibility-assessment/scripts/lib/evidence.mjs#L25-L64) and phase-specific screenshots. Do not plot modified-state boxes on the main screenshot. For a popup or error that disappears, keep the pre-action image and anchor the finding to the surviving trigger or field. A missing crop does not manufacture a failure. Paths and HTML/text shown in reports must use the existing path validation and escaping conventions; form probes have stricter capture rules below.
- Use the existing [report failure/review grouping](../../skills/accessibility-assessment/scripts/report.mjs#L35-L47) and [fix metadata](../../skills/accessibility-assessment/scripts/fixes.mjs#L535-L565). Within a rule, retain each variant and its evidence even when the same element appears in more than one case. Show automated evidence and its limits, including skips and inconclusive cases, per target and check. The existing [criteria table](../../skills/accessibility-assessment/scripts/report.mjs#L147-L155) derives “checked” from top-level `coverage`; these scoped probes must not put a criterion there merely because a probe ran. Preserve independent existing coverage (including axe for 1.4.4). Show findings under their criteria and label clean cases as limited observations rather than criteria passes.
- [Verification](../../skills/accessibility-assessment/scripts/lib/verify.mjs#L17-L38) recognizes the new phases and uses the matching check in `--quick`. Fix metadata preserves the probe identity, phase and policy version (and the form configuration digest where applicable). A verify subprocess must use the same check configuration and match the same case, subject and rule. An unresolved trigger/field, changed policy or configuration, skipped or inconclusive case, or a candidate replaced by a different one makes the result unverified. If the accessible fix removes the triggering behavior entirely (e.g. moves tooltip text inline), allow human confirmation rather than treating “popup not reproduced” as automatic proof. Findings initially classified as review still require human confirmation. Apply the same comparable-case requirement to new regressions. Historical results and fix files without the optional fields keep their current semantics.

## #9 — Form error-flow fuzzer

**Goal:** Expose barriers in client-side error handling for explicitly chosen forms using deterministic negative inputs. [3.3.1 Error Identification](https://www.w3.org/WAI/WCAG22/Understanding/error-identification.html) (A) requires a detected error to be identified and described in text. [3.3.3 Error Suggestion](https://www.w3.org/WAI/WCAG22/Understanding/error-suggestion.html) (AA) applies when corrections are known and disclosure does not jeopardize security or the purpose of the content. [4.1.3 Status Messages](https://www.w3.org/WAI/WCAG22/Understanding/status-messages.html) (AA) applies to qualifying messages presented without a change of context. 3.3.4 (listed in proposal #9) is out of this spec: deliberately invalid submissions cannot assess confirmation, reversibility or protection of legal, financial or data-changing actions.

### Configuration and execution

In addition to selecting the check, the caller supplies `--form-error-config <file>`, a versioned JSON file. Missing config skips this phase with `no-form-config`; a supplied malformed config, invalid selector syntax or unknown selected-case shape is a usage error before browser launch. Select cases by exact target key with no implicit opt-in from markup. Require unique case IDs and CSS locators; ambiguous or missing controls in a reached case are inconclusive. Example:

```json
{
  "version": 1,
  "targets": {
    "<resolved target key>": [{
      "id": "contact-email",
      "form": "#contact",
      "submit": "#send",
      "field": "#email",
      "variants": ["empty-required", "type-mismatch"],
      "errorScope": "#contact-errors"
    }]
  }
}
```

The file identifies owner-approved, non-production test forms on a disposable app/data environment. `errorScope` is optional. Record its path relative to the run directory and a content digest, not its contents; verification must forward the resolved file and check its digest. Do not discover arbitrary submit buttons, send real or user-supplied form values, or test authentication, payment, deletion, file upload or other side-effectful flows. Fresh browser contexts do not reset server state.

After trusted setup/replay and before changing inputs, the form probe must fail closed unless the browser can contain the interaction: block network egress for the entire perturbation (including form navigations and requests from newly opened pages), block service workers, and prohibit persistent transports from replay or during the probe. Close the context on unexpected navigation, popup or attempted outbound operation; if containment can't be guaranteed, skip. This boundary is in addition to, not a replacement for, the disposable environment. Server-side validation, or client-side validation depending on a blocked request, is inconclusive, not a missing-error finding.

Use a visible enabled submit control associated with the named form and a visible editable field. Use normal input/change/blur and submit actions; never use `form.submit()` or bypass native constraint validation. Test one named field at a time with other inputs left in the declared neutral test state. Supported variants: clear a required text-like field (`empty-required`); use a fixed synthetic malformed email/URL accepted by the control but failing its type constraint (`type-mismatch`); or use a representable number one permitted step outside a declared min/max bound (`out-of-range`). Skip unsupported or sanitized values, disabled submit, missing neutral setup, and competing invalid fields that prevent attributing the response. Cap at eight configured variants per target; report excess cases as skipped, not as executed.

Use `<configured case id>:<variant>` as the case identity. Observe input, blur and submit through a bounded 2 s window after each action; record which action revealed the error. Compare to baseline so existing messages and unrelated mutations do not count. Record constraint flags (not values), focus change, whether identification text is new/changed and visibly associated, native validation outcome, linked descriptions/errors, and whether a qualifying live/status update occurred. Treat a native invalid event and browser-provided message as evidence of the native route, not failure for missing author markup. Do not save form values, request payloads, cookies, raw DOM or arbitrary screenshots of populated forms. Any saved form crop must mask controls and unrelated content, and be omitted if sensitive or echoed data cannot be reliably excluded; structured facts and selector/role are enough to report a case. This restriction applies to verification evidence and error logs too.

| Rule | Kind and decision boundary |
| --- | --- |
| `form-error-not-identified` — 3.3.1 | **Failure** only when the app demonstrably detects and signals the named field's error (e.g. a new explicit invalid state) but neither native UI nor visible text identifies and describes it after settling. **Review** if text is present but field attribution or adequacy is ambiguous. A silent abort or blocked network is not proof of detection. |
| `form-error-suggestion-review` — 3.3.3 | **Review** when the observed error has a known correction (e.g. numeric range) but no clear suggestion appears in the message or relevant instructions. Account for a description that is already actionable; do not demand suggestions for security-sensitive cases. |
| `form-status-semantics-review` — 4.1.3 | **Review** for a qualifying new error summary/status shown without a context change where expected status semantics are absent or questionable. Check role/aria-live and whether the region existed before the text appeared. If focus moves to a context that exposes the feedback, do not require a live region for the same update. This is a DOM observation, not speech verification. |

`aria-invalid`, `aria-describedby`, `aria-errormessage`, focus movement and live-region updates are evidence, not a required combination. Accept field identification via a clear summary, surrounding text or native feedback; generic copies of labels and CSS class names alone do not prove a message exists.

## #5 — Text resize to 200%

**Goal:** Find likely loss of text or functionality at 200% under [1.4.4 Resize Text](https://www.w3.org/WAI/WCAG22/Understanding/resize-text.html) (AA). Captions and images of text are excluded; ordinary labels and text on controls are not. The probe is distinct from 1.4.10 Reflow and does not fail horizontal scrolling on its own.

### Perturbations and shared geometry

Run each variant against the same reached target with fonts settled; stabilize repeated geometry samples before comparing. Keep the target viewport name unchanged and record the actual viewport per capture. Stop with an inconclusive case if the plan or scoped content cannot be reproduced, the page is unstable, or the text variant does not verifiably double the sampled text.

| Variant | Contract |
| --- | --- |
| `text-only-200` | At the original CSS viewport, measure computed font sizes and apply a temporary 2× size to scoped text owners and controls, including fixed CSS sizes. Measure from the unmodified state so inheritance never multiplies text twice. Preserve other authored properties; unsupported text surfaces (e.g. canvas, closed shadow roots, unresolved pseudo-content) are explicit limitations. This is a synthetic text-only stress test, not proof of browser zoom support. |
| `zoom-layout-200` | At roughly half the original CSS **width and height** (round down to whole pixels), replay the target to examine responsive layout under the CSS viewport pressure of 200% page zoom. Keep DPR/settings otherwise unchanged; neither this nor a DPR change simulates browser zoom exactly. Compare equivalent content, not changed breakpoint-specific markup by position alone. Real browser zoom remains the manual reference. |

Both resize variants and [the existing spacing override](../../skills/accessibility-assessment/scripts/lib/checks.mjs#L334-L381) use the same geometry collector/comparator for overlap. The shared detector produces facts, not WCAG criteria; each caller classifies findings under its own perturbation. Keep the existing spacing clipping rule, evidence hook and default invocation unchanged; add only newly introduced qualifying overlap as `text-spacing-overlap` (1.4.12, **review**) when spacing runs, even in the legacy default list. Identify the spacing overlap case as `spacing-overlap` and record the same probe policy version for this additional rule, so a historical run predating the detector is not a comparable overlap baseline.

1. Collect painted text fragment rectangles (e.g. rendered text ranges), text-bearing control rectangles and effective clip bounds. Store stable owner/fragment identities, rects, visibility and relevant clipping axes. Include the scope element itself; use document coordinates for comparable snapshots. Use container scroll metrics as supporting evidence, not sole proof that a given label was clipped.
2. Compare baseline vs. modified snapshots by owner identity (selector plus stable content/role where available). Emit a collision candidate when previously distinct, non-nested owners now intersect by more than 2 CSS px on both axes, covering at least 10% of the smaller fragment/control rectangle. For clipping, require effective clipping on the relevant axis and a newly clipped fragment by more than 2 CSS px, or a newly truncated control label. Record identities, baseline/modified rectangles, changed axes and variant. Use bounded spatial comparison, and report truncation of the candidate set explicitly.
3. Ignore ancestor/descendant box intersections, line wrapping within one owner, intentional visual layering without text obstruction, offscreen-but-scrollable content and baseline clipping/overlap; do not mistake sticky UI crossing content during a scroll for persistent loss. For responsive replacements, check equivalent visible text/control or another reachable presentation (such as a disclosure); if equivalence or reachability is uncertain, send to review instead of calling it loss. Box intersection does not prove glyphs are obscured.
4. Identify each geometry case by its variant and match subjects by recorded owner identities, not by rectangle coordinates. Capture labeled before/after crops at comparable anchors, with the effective settings and changed geometry in evidence. A responsive breakpoint is not itself a failure. The variant and baseline must remain separately identifiable in the report and in repro instructions.

| Rule | Kind and decision boundary |
| --- | --- |
| `text-resize-clipping` | **Review**, newly clipped text or control label with cause and affected clip bound; confirm loss at actual 200% zoom and whether an equivalent presentation exists. |
| `text-resize-overlap` | **Review**, newly intersecting distinct text/control owners likely to obscure text or interaction; inspect the before/after evidence. |
| `text-resize-content-unavailable` | **Review**, a previously available text item or control is no longer observable and an equivalent reachable replacement was not established. Do not infer failure from viewport scroll or changed selector alone. |

## #4 — Hover/focus content tester

**Goal:** Probe author-controlled additional content that appears on hover or keyboard focus under [1.4.13 Content on Hover or Focus](https://www.w3.org/WAI/WCAG22/Understanding/content-on-hover-or-focus.html) (AA). Check the criterion's dismissible, hoverable and persistent conditions separately.

### Candidate discovery and probe conditions

- Find visible in-scope triggers with `aria-describedby`, `aria-controls` or `popovertarget` relationships to candidate content; also consider tooltip/popover markup and focusable triggers in the target. A declared relationship only prioritizes a candidate. `title` alone is browser-controlled and excluded; `[popover]` does not prove a relation or hover activation. Already-visible descriptions, click-only content and focus styling are not applicable. CSS-only or portalled content can qualify when the same isolated trigger causes an attributable visible transition; multiple unrelated changes are inconclusive.
- Test pointer hover and keyboard focus independently from a neutral starting state. Use genuine pointer movement and reachable Tab/Shift+Tab focus, not synthetic DOM events or `.focus()` as proof of keyboard behavior. Use an observed warm-up window of up to 1.5 s after activation; if attribution or a delayed appearance is uncertain, report the observation limit rather than claiming the popup does not exist. Do not initiate touch interactions; skip hover on targets without actual hover support and still check keyboard focus when reachable. Bound discovery to 20 triggers per target and keyboard travel to the existing `--max-tabs` budget; report missing reachability/overflow explicitly.
- Identify each case by trigger, activation mode and tested condition. Record trigger and popup identities (or reason attribution failed), initial and resulting focus, pointer coordinates, appearance/dismissal timestamps and visible state. Use independent replays for dismissibility, hover transfer and idle persistence so a dismissal cannot contaminate either subsequent assertion.

| Rule | Probe and decision boundary |
| --- | --- |
| `hover-focus-dismissal-review` | Test Escape while keeping pointer and focus on the opening trigger; check that the popup stays closed after settling rather than immediately reopening. A mechanism other than Escape may satisfy the criterion. Content communicating an input error or not obscuring/replacing other content is exempt **from dismissibility only**. If Escape does not work, emit **review** only when obscuring/replacement is plausible and no alternative is established. |
| `hover-focus-not-hoverable` | For pointer-triggered content, move the pointer continuously from trigger to a hit-tested point on the popup using plausible direct routes; check that it remains visible when the pointer reaches it. **Failure** only when the popup repeatably vanishes during verified movement, the geometry is stable, all plausible paths are ruled out, and there is no unrelated change or attribution ambiguity; **review** for uncertain geometry, moving targets or an untested plausible route. Do not merely teleport the pointer. |
| `hover-focus-not-persistent` | Hold the pointer over the trigger, then (in a separate hoverable case) the popup, or keep keyboard focus on the trigger. Take a 1 s initial idle sample and observe up to 5 s to catch short timers. **Failure** for repeatable disappearance while activation remains valid with no user dismissal or evidence that the information became invalid; **review** if persistence conditions cannot be separated from updates or time-limited validity. Survival within the sampled window is not proof of indefinite persistence. |

Do not use disappearance after moving away, changing focus, a user dismissal, or the information becoming invalid as evidence of a failure. A popup shown via one mode but not the other does not alone fail 1.4.13.

## Acceptance examples

| Probe | Expected result |
| --- | --- |
| Native required email vs. custom invalid border with no descriptive text | Native feedback does not produce a missing-author-markup finding; the confirmed custom omission produces the 3.3.1 finding. A dynamic summary with appropriate status semantics does not produce the 4.1.3 review. |
| No form configuration; server-only validation; blocked egress; control echoes synthetic input | No interaction without config; no conformance verdict from the blocked/server-only case; no payload, populated input crop or echoed value in stored evidence. |
| Fixed-pixel control label vs. fluid text at doubled size | Only new loss is flagged; equivalent content across a responsive breakpoint is not flagged on selector changes alone. Baseline overlap, deliberate layering and scrollable text are not evidence of new loss. The spacing variant uses the same overlap facts but labels the result 1.4.12, not 1.4.4. |
| Keyboard and pointer tooltip, Escape alternative, native title, and pointer-leave/idle variants | A working alternative does not fail dismissal; native title is excluded; a hover transfer failure is separate from auto-timeout without pointer movement. Error/non-obscuring content is still eligible for hoverability and persistence. |
| Existing defaults and old artifacts; new fix rerun skips the original case | Defaults do not run new probes; existing artifacts still load. An absent, skipped, changed or unmatchable case does not verify the fix. |

## Open questions

- Which disposable fixture environments will be approved for app-specific form cases that depend on a local validation service? v1 excludes these unless a future policy defines a safe test boundary.
- Should a future version add a supported native browser-zoom runner, and on which browser/OS combinations? The v1 probes are labeled approximations.
- Which fixture examples justify tuning pointer observation windows or geometry thresholds later? Keep the v1 defaults fixed so repeated runs are comparable.
