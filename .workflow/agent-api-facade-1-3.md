# Agent API facade 1.3 (plans, analysis, documents, imports, libraries, graph helpers, the run monitor)

Context: direct session, director-requested, so a host that boots the page headless (a local bridge) uses only `window.awd` and keeps no copy of designer behavior. Branch: main. Status: current. Repo: agentic-workflow-designer.

## Current behavior

- 24 new methods, all additive (the version stays "1"; `describe()` and WebMCP carry them): `exportPlan`, `loadPlan`, `advise`, `runPlan`, `explainReport`, `handoffBundle`, `openSpecSchema`, `exportWorkflow`, `importWorkflow`, `tuningPrompt`, `ingestRunReports`, `estimateTokens`, `scanSecrets`, `listPromptLibrary`, `renderLibraryPrompt`, `addAgentFromLibrary`, `refinePrompt`, `planPrompt`, `acceptanceCriteria`, `addBranch`, `setResearchMode`, `setRouteBack`, `autoLayout`, `feedMonitor`. `explain(format, nodeId)` gives one step's rows.
- A plan is `{ version: 1, name, requirements, context, options, sources, workflow, managed? }`. `loadPlan` checks everything first (options and sources with the setOptions and setSources rules, node types, the record rules), releases any hold, restores in one undo step, then applies the plan's managed spec and set-back log. `loadPlan(exportPlan())` gives identical output in all five formats.
- `importWorkflow(text)` follows Import (paste): designer JSON (raw or fenced; a `format` other than the designer's is refused), an `awd:meta` schema, a foreign OpenSpec schema (`artifacts:`). A team settings file or a run report is refused with the method to use.
- `refinePrompt` / `planPrompt` return the button prompts (`buildRefinePromptText`, `buildPlanPromptText`, factored out of the buttons); `renderLibraryPrompt` fills a Prompt Library prompt (`fillLibPrompt`, factored out of the dialog). No prompt text changed.
- `feedMonitor` shows a run from pushed files as a `fed` watch: never scanned, never saved as a picked folder, LIVE while fed.
- `setOptions` takes `telemetryEndpointFromClaudeSettings`, also the **Blank endpoint: also read the Claude Code settings** checkbox in the run telemetry fields (off by default, saved in the preferences). On with a blank endpoint: the prompt reads `OTEL_EXPORTER_OTLP_LOGS_ENDPOINT` from the environment, else that one key from the `env` block of the Claude Code settings file. Off (the default): unchanged.
- Fix: `setOptions` with `verifyFailRun` refreshes the verify status line, as the sidebar switch does.
- `loadPlan`, `ingestRunReports`, `feedMonitor` cannot run inside a batch.
- Fix: `addNode` and `updateNode` check a config as the panel would set it (`_awdNodeConfig`): `effort` is `''` or a level the Effort select offers, `depth` is `''` or `exhaustive`, `maxTurns` is a whole number 0 or more, `prompt` and `notes` are strings, and a key no node config holds (`_AWD_CONFIG_KEYS`) is refused. `updateNode` accepts a key the node already carries, so a node's own config always goes back unchanged. `pushAgents` keeps its coerce contract. Before this, `effort: "galactic"` was stored and emitted as is, and a typo key was stored and never read.

## Why and scope

A bridge kept its own wrappers for each of these; two implementations drift. The telemetry switch lets a host send step events to the collector Claude Code already exports to without writing the URL into a plan (a committed artifact). Non-goals: new UI, new prompt text with the switch off, persisting the switch.

## Approach and decisions

- Reads return copies and change nothing; mutators are one undo step through `_awdStep`.
- The telemetry switch first shipped host-only, because the frozen guards (E16, E20, E61, E62) pin the sidebar controls and saved keys. The director then asked for the checkbox, so the guards were migrated deliberately (see History).
- Refactors copied a downstream host's identical factoring so its next port merges clean; one comment names the agent API.
- `setSources` validation moved into `_awdCheckSources` so `loadPlan` checks sources the same way.

## Verify

- `./run-tests.sh`: 2334 -> 2349 (new suite "Agent API facade 1.3": plan round trip identical in five formats and one undo step; managed spec and log ride the plan; seven bad plans refused with nothing changed; advise, runPlan, explain per step; documents equal Export; imports by kind with one undo step each; refusals; run reports; Prompt Library fill and missing input; library agent; Refine and Plan prompts; graph helpers; fed monitor; telemetry switch off, on, with an endpoint, never saved, no control; status line refresh). The reads test now runs the 12 new reads on every preset with every format byte-identical. Method pin 40 -> 64.
- Config checks: 2350 -> 2355 (bad effort, depth, maxTurns, prompt, notes and keys refused with nothing changed; every offered value accepted and emitted; every node config of every preset, review loop, eval and research fork goes back through updateNode and addNode unchanged; a carried legacy key kept; pushAgents still coerces).
- Content lint clean; no em or en dashes.

## History

- 2026-12-05: a downstream host's end-to-end test found `updateNode` storing `effort: "galactic"`, which reached the prompt; canvas edits now get the panel's value checks and a known-key check. First test run failed on a test mistake (addEval needs an inputId when a preset has two inputs).
- 2026-12-05: the director asked for the telemetry switch as a sidebar checkbox for standalone users: added in the run telemetry fields, off by default, saved and restored with the preferences, synced when setOptions sets it. Guard migration, deliberate and limited to the new control: GOLD controls 38 -> 39 (E16, E20), prefs gain telemetryEndpointFromClaudeSettings (E16, E20, E61), ui input 27 -> 28 (E62). Also: the fork error reads "is not a parallel fork (its type is agent)". 2349 -> 2350.
- 2026-12-05: created (by direct session). Two test mistakes fixed before landing (a const not exposed to the test iframe; an agent that already had a loop).
