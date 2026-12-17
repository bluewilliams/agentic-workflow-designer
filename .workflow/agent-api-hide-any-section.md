# Agent API: a host hides any sidebar section and the New Workflow button (manage hide)

Context: direct session, director-requested, so a host that shows its own job on the page can take away the controls that have no meaning there. Branch: main. Status: current. Repo: agentic-workflow-designer.

## Current behavior

- `manage({ hide })` takes every sidebar section by its collapse id: `requirements`, `workflow-context`, `default-model`, `repositories`, `add-nodes`, `presets`, `app-under-test`, `workflow-management`, `mcp-integrations`, `run-reports`, `node-config`. The Memory & Durable Record section keeps `memory`, its first name, and has no second one. Additive: the version stays "1".
- A hidden section leaves the page, and a note where it was reads "<its heading>: set by <host>." The heading is read from the page, so a renamed section needs no change here.
- Two names hide a part of a section: `telemetry` (as before) and `newWorkflow`, the New Workflow button (it now has the id `newWorkflowBtn`). A part with `note: false` leaves no note: a button holds no setting to explain.
- Hiding is the page only. The method behind a hidden control still works (`newWorkflow()` runs with the button hidden), and no value is held: a host that needs a value fixed holds it with `options` or `fields`.
- An unknown name, a section named a second way (`memory-durable-record`), or a value that is not a name fails with `awd: manage: unknown part ... (one of ...)` and the full list. `describe()` lists the same names in the `hide` schema.
- The rest is as it was: `hide` replaces its list when present, a release shows everything again, and `exportPlan` and `loadPlan` carry the list.

## Why and scope

A host could hide two parts. A host that shows one of its own jobs on the page has more controls with the wrong meaning there: New Workflow empties the job (its steps, its requirements, its repositories) while the page still shows that job. Two names per request does not scale, so every section is hideable by the id it already has. Non-goals: hiding single inputs inside a section, toolbar and menu items (Save, Clone, Import), and refusing the method of a hidden control (`lock` refuses edits; `hide` only removes a control from view).

## Approach and decisions

- Section names are the collapse ids the page already uses for folding and pins, so there is one vocabulary and no table to keep in step: `_awdSectionParts` reads the sections from the page.
- The named parts stay in `_AWD_MANAGED_PARTS`, for a part that is not a whole section. `memory` stays the only name of its section, so one section is never hidden twice with two notes.
- The suite pins the full list of names. A new sidebar section changes that list and fails the test, which is the moment to decide whether its id reads well as a public name.

## Verify

- `./run-tests.sh`: 2383 -> 2388 (new suite "Agent API: a host hides any sidebar section and the New Workflow button (manage hide)"): every section has a name and `describe()` lists them; all sections hidden with a note each, the list replaced, the release; the button hidden with no note while its method works; four bad parts refused with the list; `loadPlan` hides a plan's parts.
- Each guard proven: with the guard removed, a test of the suite fails (no note for the button, one name for the memory section, the section lookup).
- Content lint clean; no em or en dashes.

## History

- 2026-12-16: created (by direct session).
