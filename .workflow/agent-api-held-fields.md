# Agent API: text fields a host holds (manage fields)

Context: direct session, director-requested, so a host that keys its own state on the workflow name can keep the name on the page, visible and fixed. Branch: main. Status: current. Repo: agentic-workflow-designer.

## Current behavior

- `manage(spec)` takes one more key, `fields`: an object of field names and the text to hold, for example `manage({ host, fields: { name: "run-7" } })`. Additive: the version stays "1", and `describe()` and WebMCP carry it. The holdable fields are the entries of `_AWD_MANAGED_FIELDS`; today that is `name` (the workflow name input).
- Page: a held field shows the held text and is read-only (`readOnly`, so the text can still be selected and copied; class `awd-managed-field`). It looks held: a muted fill and no focus highlight. A note under it names the host ("Workflow name: set by <host>."). No other field changes.
- API: `setName` with other text fails with `awd: setName: name is managed by <host> (held at "<text>"); the host can change it with manage()`, alone or inside a batch; the held text passes.
- Set back and show: a workflow load, a clone, New Workflow, undo or redo that moves a held field is set back at once and logged in `managed().setBacks` as `{ key, from, to, reason }`, in the same log as the options. `duplicateWorkflow` is now a guarded entry point (reason "workflow clone"): it renames the workflow after its own load.
- Merge and release: a later `manage` call that names no field keeps the held ones; `fields: { name: null }` unlocks one; `manage(null)` releases all. The text stays as it is.
- The held text is what the input keeps (a one-line input drops a line break); the reply reports the difference as `coerced` with the key `fields.<name>`.
- `managed()` and a plan's `managed` have the `fields` key only while a field is held, the same rule as `delivery`, so a host that holds none sees the earlier shape. `exportPlan` and `loadPlan` carry it. `loadPlan` checks a plan's `fields` before it changes the page (a field this page cannot hold is refused with nothing changed) and returns the summary of the page it leaves, so the held text when the plan's own name differs.
- `ensureWorkflowName` does nothing while the name is held, so the Refine and Plan prompts never put a generated name in a field a host holds empty.

## Why and scope

A host that runs the workflow reads the memory folder and the record by the workflow name, and its users find the run's branch and folders by that same name. `manage` could hold an option or hide a part, but the name is neither, so a rename on the page sent the run's agents to a folder the host did not read. Hiding the name was the only tool, and the director needs to see which run the page shows. Non-goals: holding Requirements or Workflow Context (no host needs it; each has more writers to guard, the expand editor and the Session Bridge among them), a general read-only switch for any control (`lock` covers the whole page), and a path key apart from the name (considered and left out: one visible name that matches the folders is what lets a person find them).

## Approach and decisions

- A key of `manage`, not a new method: a held field is one more thing a host manages, and it shares the merge rule, the set-back log, the release, and the plan.
- `fields` is a map, as `options` is, so a host holds one field or several in one call; a table names the holdable fields, so a new one is a table entry plus the guards its own writers need.
- `readOnly` on the input, not capture listeners: the browser already refuses typing, paste, cut and drop on a read-only input, and assistive technology reads the state.
- The set-back reuses `_awdEnforce` and the guarded entry points, after the options, so one action logs its option and field set-backs together with one reason. A field's set-back key is its bare name, as an option's is, so a holdable field must never take the name of a `setOptions` key.
- Known and accepted: Clone on a page that holds the name still reports "cloned as X (copy)" and then keeps the held name, so the next Save writes the original entry. A host that holds the name owns the name; Clone has no use there.

## Verify

- `./run-tests.sh`: 2372 -> 2383 (new suite "Agent API: text fields a host holds (manage fields)"): the held name on the page, in `managed()`, the plan and the generated prompt, with no undo step; the earlier shape when no field is held; `setName` refused alone and in a batch; set back and logged after a workflow load, a clone, undo, redo and New Workflow; unlock and release; four bad specs refused with nothing changed; the coerced report; `loadPlan` with and without fields, with a plan name that differs from the held text, and with three sets of fields it must refuse with the page unchanged; an empty held name stays empty.
- Each guard proven: with the guard removed, a test of the suite fails (the setter check, the clone guard, the field set-back, the empty-name guard, read-only on hold, read-only off on release, the plan's fields, the held text taken from the input).
- Content lint clean; no em or en dashes.

## History

- 2026-12-17: a hands-on check in a real browser showed that the held field looked like one that takes text (only its text color changed), so a click and typing did nothing with no visible reason beyond the note. It now has a muted fill and no focus highlight (a dashed edge was tried and dropped as more than the look needs); a test compares its fill with the Requirements field.
- 2026-12-16: an independent review found that `loadPlan` checked a plan's fields only after it had released the hold and replaced the page, and returned a summary taken before the held text was typed. The fields are now checked first (`_awdCheckFields`, shared with `manage`) and the summary is taken last. Redo joined the set-back test. 2381 -> 2383.
- 2026-12-16: created (by direct session).
