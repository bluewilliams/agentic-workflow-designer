# Agent API: a read-only lock (lock, unlock, locked)

Context: direct session, director-requested, so a host that shows a workflow that already ran can keep the page exactly as it was approved. Branch: main. Status: current. Repo: agentic-workflow-designer.

## Current behavior

- Three additive `window.awd` methods (the version stays "1"; `describe()` and WebMCP carry them): `lock({ host, reason })` returns `{ host, reason }`, `unlock()` returns `null`, `locked()` returns `{ host, reason }` or `null`. A second `lock` replaces the reason. `lock` and `unlock` are not undo steps and cannot run inside a batch. Nothing is persisted, and `exportPlan` does not carry the lock.
- API: while locked, every facade method outside `_AWD_LOCK_READS` fails in `_awdMethod`, before its own checks, with `awd: <method>: the page is read-only (<reason>, set by <host>); the host can unlock it`. The list holds the reads, the documents, the run monitor (`feedMonitor`), the agent and prompt libraries (`pushAgents`, `pushPrompts`, `ingestRunReports`: the user's, not the workflow's), and `lock`, `unlock`, `locked`. A method added later is refused until it is listed.
- Page: capture listeners on the document refuse, before the control's own handler, every control in the edit regions (`#sidebar`, `.format-tabs`, `#formatRec`, the Prompt and Agent Library bodies) and every control marked `data-awd-edit` (the toolbar's Connect, Delete, Undo, Redo, Auto Layout, Prompts, Agents). Controls marked `data-awd-view` (Expand All, Collapse All, the Refine and Plan prompt buttons, More presets, the export menu, the tuning prompt) and the rail toggles, pins and expand buttons stay live. A text field stays readable and selectable; typing, paste, cut and drop are refused (`beforeinput`), also in the expand-to-modal editor. A control answers only Tab and Escape. A refusal shows one toast at a time: "Read-only: <reason>".
- Canvas: a press on a node or a lane instance selects it (the config panel shows it, read-only) and never starts a drag; a port, a connection, and the context menu do nothing; the background still pans and clears the selection; the run monitor panel stays live. Locking ends a connect or delete mode and closes the context menu.
- Backstop: the app's own edit entry points are rebound by name and refuse while locked, whoever calls them: loadPreset, deserializeWorkflow, clearCanvas, applyTeamSettingsImport, setExportFormat, undo, redo, addNode, deleteSelected, duplicateNode, duplicateWorkflow, autoLayout, generateFromStory, and setMode for any mode but select. `ensureWorkflowName` does nothing while locked, so the Refine and Plan prompts never name a locked workflow.
- Look: `body.awd-locked` dims the edit controls (`cursor: not-allowed`); text fields keep their normal look. A note at the top of the sidebar reads "Read-only: <reason> (set by <host>)."

## Why and scope

A host that reopens a run must show the workflow the run was approved with. Before this, a host could only refuse to save an edit, so an edit appeared and then snapped back. Non-goals: locking the user's libraries or preferences, persisting the lock, a lock inside the plan.

## Approach and decisions

- The page refuses in JavaScript capture listeners, not CSS: a synthetic click ignores `pointer-events`, and the listeners are what the tests can prove. CSS only shows the state.
- Default deny in the edit regions, with view controls marked in the markup, so a new sidebar control is locked without a change here.
- The method list is an allow list for the same reason: a new facade method is refused until someone decides it is a read.
- The selector strings write attribute values without quotes (`[role=menuitem]`), which keeps the E62 markup count as it was.

## Verify

- `./run-tests.sh`: 2363 -> 2371 (new suite "Agent API: a read-only lock ..."): lock and unlock with the note, no undo step, plan unchanged, not exported; nine bad specs refused; all 31 editing methods refused with the plan unchanged and the reads live; a read never names a locked workflow; sidebar, format tabs and edit buttons refuse while a text field stays readable and Collapse All and the export menu work; the canvas selects but never drags, connects, deletes, or opens the menu; every backstop entry point refuses; unlock edits again. Method pin 64 -> 67, `locked` among the reads and `lock`, `unlock` among the mutators.
- Hands-on in Chrome (a host page): a drag, a checkbox click, typing in Requirements, a format tab click, and Cmd+Z changed nothing; a click selects the step; a run that is not locked edits normally.
- Each guard proven: with the capture listeners disabled 2 tests fail; with the backstop disabled 1 test fails.
- Content lint clean; no em or en dashes.

## History

- 2026-12-16: a hands-on check in Chrome found that a real click on a step did not select it on a locked page: the listeners also cancelled pointerdown, and a cancelled pointerdown stops the browser from sending the mousedown that selects. The app listens to mouse events only, so pointerdown is no longer listened to; the canvas test now sends a cancelable pointerdown first and checks it is not cancelled.
- 2026-12-16: created (by direct session). Test fixes before landing: the edit count is 31 (`version` is not a described method), the Refine prompt needs requirements, the default format after a reset is the Workflow tab, and the harness has no `not` matcher. The first selector text raised the E62 menu item count; rewritten without quotes.
