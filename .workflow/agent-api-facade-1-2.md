# Agent API facade 1.2 (every sidebar option, a read-back, settings a host manages)

Context: direct session, director-requested, for a host that opens the designer for its own runs (a local bridge page) and must keep a few settings fixed while the director edits the workflow. Branch: main. Status: current. Repo: agentic-workflow-designer.

## Current behavior

- `setOptions` takes 14 more keys, all additive after the first release's keys: `openSpecArtifacts`, `artifactPath`, `verifyFailRun`, `telemetryEnabled`, `telemetryEndpoint`, `telemetryService`, `telemetryUser`, `telemetryTags`, `mcpAtlassian`, `mcpCodeSearch`, `mcpDatadog`, `mcpBrowser`, `mcpGithub`, `mcpCustom`. It stays all-or-nothing: every key and value is checked before any applies. `openSpecArtifacts` true needs `durableRecord` true (the sidebar rule), and the call fails otherwise. `telemetryUser` now rides the undo step.
- `getOptions()` returns the current value of every `setOptions` key as one plain JSON object, in the catalog's key order. `setOptions(getOptions())` takes no undo step.
- `manage(spec)` lets a host hold options at fixed values, hide parts (`memory`: the Memory & Durable Record section; `telemetry`: the run telemetry switch and fields), and limit the format tabs. A note in place of each hidden part names the host ("Run telemetry: set by ..."). A later call merges like an object spread: only the named options change, a `null` option unlocks that key, `hide` and `formats` replace their list only when present. The first call must name `host`. The held value is what the app holds after the apply, so a cleaned value is reported as `coerced` and held cleaned. Not an undo step; not allowed inside a batch. `manage(null)` or `{ release: true }` releases everything; values stay; parts show again.
- Set back and show: while managed, the outermost call of `loadPreset`, `deserializeWorkflow`, `applyWorkflowContext`, `clearCanvas`, `applyTeamSettingsImport`, `setExportFormat`, `undo` or `redo` is followed by a check that sets back any held option that moved (and the format, when it left the list) and logs `{ key, from, to, reason }`. `managed()` returns `{ host, options, hide, formats, setBacks }` or `null`. `setOptions` with a different value for a held key, or a format outside the list, fails with an `awd:` error naming the host.
- `manage({ delivery: 'uncommitted' })` holds delivery, for a host that delivers the work itself after its own checks. `outCfg` resolves every code Output node (Default, Commit, Pull Request) to Leave Uncommitted while held, so every reader emits the no-commit text; the stored node does not change and delivers as before once released, and a portable export (exportPlan, the awd:meta fence) stores the delivery the node has with no hold (`outCfgUnheld`). The Output panel offers Leave Uncommitted, Report and Documentation with a "Delivery: set by" note, the sidebar Default Delivery row hides behind a note, and Explain names the host. Report and Documentation pass through unchanged. `managed()` and a plan's `managed` carry `delivery` only while held, so the 1.2 shape is unchanged for a host that never holds it; `loadPlan` restores it.
- Unmanaged, nothing changes: no class, no note, all five tabs; each guard returns at once. Nothing is persisted.

## Why and scope

A host that drives runs needs some settings to stay true for every run (the run telemetry and the record settings), even after the director loads a preset or imports a workflow, and needs the director to see that the host set them rather than find them silently changed. It also needs to read the current values before it sends a partial update. Scope: the facade block, one id on the telemetry switch row, three CSS lines, tests, README, this record. Non-goals: a partial (best-effort) mode for setOptions; managing sources (setSources) or workflow defaults (delivery, eval home, pins); persisting the managed spec; restricting `generate` to the offered formats (a read changes nothing).

## Approach and decisions

- Rebinding by name, as the facade already does for undo and redo, so every caller (a click, a shortcut, a confirm callback, the facade) passes the guard without touching the app's functions. Only the outermost guarded call checks, so a workflow load logs "workflow load", not the "workflow context" step inside it.
- Quiet apply: managed values never push an undo entry (an undo would only be set back) and never run the guard during their own apply (a second manage call would otherwise be checked against the spec it replaces).
- Merge semantics chosen over replace: a host can change one held value without restating the rest, and read the current spec with managed() first.
- A set-back that throws is logged as a warning and never turns the app call into an error.

## Verify

- `./run-tests.sh`: 2322 -> 2334 (new suite "Agent API facade 1.2": every new key through its control, the prompt carries them, one undo restores them; getOptions copy and round trip; refusals apply nothing; an unmanaged page shows every part; manage hides, notes, limits tabs, no undo step; spread merge, null unlock, list replace; cleaned value held and reported; ten bad specs refused with nothing changed; setOptions refuses a held key and a hidden format; set-back and log after a workflow load, New Workflow, a team import, a format change, undo and redo; release by null and by the tool input; not in a batch). The facade suite's method pin migrated deliberately from 37 to 40.
- Content lint clean on the touched files; no em or en dashes.

## History

- 2026-12-16: `hide` takes every sidebar section by its id and the New Workflow button; the behavior is in .workflow/agent-api-hide-any-section.md.
- 2026-12-16: `manage` takes `fields` (a held text field, today the workflow name) and `duplicateWorkflow` joined the guarded entry points; the behavior is in .workflow/agent-api-held-fields.md.
- 2026-12-06: review found that a portable export (exportPlan, the awd:meta fence) resolved an Output node on Default through the held resolver, so a held page wrote Leave Uncommitted into the saved job. Exports now use outCfgUnheld; a test proves the exported node equals the unheld export (it failed before the fix). 2359 -> 2360.
- 2026-12-06: delivery hold added for a host whose own gates deliver the work (the director asked that its pipeline keep honoring the deliverable while delivery stays with the host). Read-time, not set-back: 16 presets store Default, so a set-back would log on every preset load. 2355 -> 2359; the main test proves every preset in all five formats emits the Leave Uncommitted text while held and its original text after release. One test mistake fixed first (defaultDelivery is a team setting, not a setOptions key).
- 2026-12-05: created (by direct session) - 14 option keys, getOptions, manage, managed, tests, README. Two defects found by its own tests and fixed before landing: nested guards logged the inner reason; the redo test exercised the wrong undo entry (test fix).
