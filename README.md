# Agentic Workflow Designer

Turn any Jira ticket, user story, or task description into a production-quality agentic workflow in seconds. The generated prompts handle the details you'd forget to include: tool selection, upstream dependencies, success criteria, output format, decision gates with revision loops. Every agent gets exactly the right instructions without you having to think of everything.

Design multi-agent pipelines visually, configure each agent's role, model, and tools, then export optimized prompts ready to paste into Claude Code, Claude.ai, or the Anthropic Agent SDK.

**[Try it live](https://bluewilliams.github.io/agentic-workflow-designer/)** - zero install, runs entirely in-browser. No account, no paywall, no "request access."

![Agentic Workflow Designer - visually design a multi-agent workflow with parallel execution and review loops, then export ready-to-run prompts](docs/screenshot.png)

## Quick Start

If you just want to get work done, this is the whole path:

1. **Open it** - the [live link](https://bluewilliams.github.io/agentic-workflow-designer/), or `index.html` in any browser.
2. **Paste your requirements** - a Jira URL, a user story, or a plain sentence describing the task, into the Requirements box.
3. **Pick a preset** - click one that matches the work (Feature Build, Bug Fix, Documentation, ...). It drops a ready-made pipeline on the canvas. (Or click **Auto Workflow** to auto-build one from your text.)
4. **Copy the prompt** - hit **Copy** on the **Sub-Agents** tab (the default for Claude Code). The banner above the tabs will point you to a different tab if your workflow fits one better.
5. **Send it to Claude** - paste into Claude Code and let the agents run.

That is the core loop. Everything below is optional polish - tweaking agents, adding review loops, turning on memory, and so on.

## Design Philosophy

Three principles govern every decision in this tool, and a fourth earned its place through use:

**1. Radically simple.** One HTML file. No frameworks, no build step, no server, no dependencies, no account, no drama. Open it in a browser and it works. Deploy it to GitHub Pages and it works. Send it to a colleague and it works. All data stays in your browser (localStorage) - your requirements, prompts, and workflows never leave your machine unless you copy them yourself. No telemetry, no analytics, no server to phone home to even if it wanted to. Every feature must pay for itself against this bar.

**2. The engineer directs.** You stay the director: everything the tool generates is visible, editable, and yours before it runs. The deepest rule here: configuration only ever GRANTS, never restricts - selecting a tool signals intent, and absence never forbids. The tool sharpens your judgment; it never substitutes for it.

**3. Set Claude up to succeed, then get out of the way.** The effort goes into the craft Claude receives - grounded context, durable memory, honest verification contracts, review discipline baked into the prompts - and then the agent is trusted, not micromanaged. When confidence is needed, the tool asks for EVIDENCE (the live monitor, run health, verification steps) instead of adding restrictions. Help Claude; never cage it.

**4. The truth is the product.** The durable record, its index, the live board, and the health row all exist so that what the artifacts SAY always matches what the code DOES - with drift surfaced, never papered over.

## What It Does

1. **Paste your requirements** - a Jira URL, user story, task description, or any freeform text. Jira links are detected automatically and resolved via the Atlassian MCP server. Input validation catches bare ticket keys and guides you to paste the full URL
2. **Refine & plan** (optional) - click **Generate Refine Prompt** to have Claude interview you and sharpen vague requirements, then **Generate Plan Prompt** to generate a codebase-aware implementation blueprint
3. **Build a workflow** - auto-generate from your input, choose from the curated presets, or build one manually from the node palette
4. **Configure each agent** - model, tools, custom prompts (or use built-in templates), max turns
5. **Copy the prompt** from 5 output formats optimized for different execution environments
6. **Save & load workflows** by name, export/import as `.json` files for sharing
7. **Enable Memory Protocol** (optional) for compaction-resilient workflows with TOON notation
8. **Browse the Prompt Library** - high-impact prompts for code review, security audits, debugging, planning, and more. Copy and paste into Claude Code

## Prompt Output

The bottom panel generates a ready-to-copy prompt tailored to your execution environment. Pick the tab that matches where you'll run the workflow:

| Format | Best For | What You Get |
|--------|----------|--------------|
| **Workflow** | Planning, documentation, sharing | Structured markdown overview of the full pipeline |
| **Sub-Agents** | Claude Code (most common) | Ready-to-paste Task tool calls with self-contained agent prompts |
| **Agent Teams** | Claude Code Teams (experimental) | Team lead brief with TeamCreate/TaskCreate delegation |
| **Agent SDK** | Anthropic Agent SDK | Python skeleton with agent configs and async orchestration |
| **Claude.ai** | Claude.ai / API (no CLI tools) | Step-by-step role-based prompt for single-agent execution |

Not sure which to pick? The app tells you. A recommendation banner above the tabs analyzes your workflow shape and suggests the best fit. Simple 1-2 agent workflows get pointed to Claude.ai, parallel pipelines to Sub-Agents, and larger teams to Agent Teams. Click the suggestion to switch.

## OpenSpec Export

Beyond prompts, the **Export** menu's **OpenSpec schema** option exports your workflow as an OpenSpec custom schema (for the `@fission-ai/openspec` CLI) - a `.zip` with `schema.yaml` plus a template per step. Unzip it at your repo root and run `openspec schema validate <name>` to drive an OpenSpec run with the exact pipeline you designed.

It carries across everything the designer knows - each step's role/model/tools/turns, decision gates and review loops, parallel join strategy, the deliverable, and your Repo Context Paths - and gives every step a role-aware record template (a Backend step records files changed and how to verify; a Skeptic records its verdict). Re-import the `schema.yaml` to edit it visually and re-export. The designer is the visual authoring layer OpenSpec doesn't have. OpenSpec governs the spec/document flow; per-step model and turn limits forward as guidance, since it has no native slot to enforce them.

The two record toggles split cleanly here. **Ground in prior records** (the read side) flows in: when it's on, the first step is told to scan `.workflow/_index.md` before working, so a schema run inherits the decisions and gotchas your prompt-run workflows recorded (self-gating - nothing on a repo with no records). The compatibility runs both ways: prompt-run workflows ground in `openspec/` specs and active changes they find, so the two record systems inform each other's runs. **Keep a durable record** (the write side) does not flow in: OpenSpec writes one document per step, so a run leaves those per-step records rather than the single `.workflow` flywheel doc. You get clean per-step records either way. And for teams standardized on OpenSpec, the **Write OpenSpec artifacts** option (under the durable-record toggle) has the run leave FAITHFUL OpenSpec artifacts alongside the record: a change under `openspec/changes/` (proposal, tasks, design) archived at finalize per the repo's own convention, and specs under `openspec/specs/` updated by delta - first-class, unstamped, committable, archivable. Teams that commit `openspec/` and not `.workflow/` lose nothing: the record remains the run's working spine, and every future run (designer or OpenSpec) grounds on the committed artifacts as normal OpenSpec documents.

## Memory Protocol

Toggle **Enable workflow memory** in the sidebar to inject a compaction-resilient memory system into exported prompts. When enabled:

- Each agent reads memory files **before** starting work (step zero)
- Each agent writes progress + breadcrumb **after** completing work (final step)
- Compaction recovery is automatic. Agents detect missing breadcrumbs and re-read state from disk
- The orchestrator reads each step's full report from its memory file (the authoritative copy - inline results can truncate; files don't) and logs its own gate decisions to `shared.md`, so its history survives compaction too
- Inter-agent communication flows through `shared.md` using TOON notation
- Memory files: `shared.md` (append-only), `@{agent}.md` (per-agent)
- Duplicate agent labels are handled automatically with unique slug suffixes

Memory auto-enables for complex workflows (parallel forks, decision gate loops, or 5+ agents) when loading presets or generating from a story. You can always toggle it on or off manually.

No infra required. The memory protocol is embedded directly in the generated prompts. It just works.

### Durable Record (committable artifact)

Workflow memory is ephemeral agent scratch state under `~/.claude/` that keeps a run alive across compaction. When you also want a record the work can be **handed off and committed**, check **Keep a durable record** (it appears under the memory toggle, since a durable record builds on memory - it is a strict superset).

The durable system is exactly three surfaces - one record per change, `.workflow/_index.md`, and `.workflow/_timeline.md` - never any companion documents. Each record opens with a compact machine-readable `awd:record` JSON fence (slug, status `current|superseded`, date, files, exact verify commands, superseded-by link) and a present-tense **Current behavior** section: the living truth of the capability, updated on every change, so a reader gets the current spec in one read and descends into the change history below only for the why. Right under it, **How it works** lets the developer who did not write the change explain it without reading the code: a small Mermaid diagram (a flowchart, the keys and links of a schema, a lifecycle, a request and response) plus a few sentences, written at finalize from the shipped code, redrawn on every later change, and kept to the fewest lines that explain the solution: often one sentence, usually under 15 lines, never more than 30, with a second diagram only when one view cannot carry the idea. Superseded index entries move to an Archive section at the bottom of `_index.md`, keeping the active index lean forever. In a run that changes code, a **Review focus** section can follow it for whoever meets the code for the first time, the director and then the code reviewer. Its one job is to lower how much they must look at closely, so it appears on a large change or when something truly needs a closer look, and a small change with nothing of that kind gets no such section (usually well under ten lines, never more than 20): where to look and why (a file, a class, a behavior, the pieces that integrate with another system, with the file wherever that helps the reader find it), highlights (only truly noteworthy work), what is safe to skim and how it was produced, what the run did not verify, and the decisions left to a person. It is a reading order that points at the other sections and does not restate them. One short form rule keeps items apart, so a record does not collapse into one paragraph in a Markdown viewer: one-per-line items are list items (a checkbox for things that get ticked off, a bullet for the rest), an item that has an id starts with it in bold (`**R1**`, `**E1**`), several items written in a row inside a paragraph become list items, and a table is welcome except where a cell would hold a pipe character. The context line has one form (`Work item: ... | Branch: ... | Status: ...`), one sentence under it says what the change is for, and a scenario names its proof as `Verified by: ...`. It fixes form only; what the record says stays the orchestrator's judgment.

When enabled, the generated prompts instruct agents to maintain one persistent, human-readable document that is:

- the **resumable handoff doc** while work is in progress (an H1 title and one-line context, a Why-and-scope, a **Requirements** contract, the approach and decisions, a surface-area map of the files touched, a **work-breakdown task checklist** - the concrete coding/research/test tasks a developer tracks, not the workflow's agent steps - a Verify section with the real build/test commands and results, any risks/gotchas, plus a current-state/next-action note and a resume note), and
- the **committable artifact** when the work is done (the Requirements with their verifying tests, an outcome summary, the decisions, the completed work-breakdown checklist, a **Built-with provenance** line recording the workflow and the agent roles that produced the change, and branch/PR links).

The centerpiece is the **Requirements** section: each requirement is a normative MUST/SHALL statement of one behavior, followed by the Given/When/Then scenarios that define it - the happy path *and* the boundary, null, negative, and error cases - and the name of the test that verifies each scenario. That makes it both the spec and the acceptance criteria, and it is what a future agent or maintainer leans on to validate the system as they work. Alongside it sit a **Success criteria** block (measurable, technology-agnostic outcomes a non-technical stakeholder can read) and a **Spec quality check** (a short self-validation gate: requirements testable, scope bounded, no open clarifications, every scenario has a verifying test). The contents are deliberately at least on par with what spec-driven tools commit (requirements, approach, tasks, decisions, risks, migration), with things those tools tend to lack: per-scenario test traceability, a Verify section recording the real build/test results (so the artifact doubles as an eval substrate), a current-state/next-action handoff, and a Built-with provenance line. It stays one navigable document - a conditional Contents index links the sections once the record grows large, and small changes stay small (most sections are omit-when-empty). A future maintainer (human or agent) gets the what, the why, the contract, the how, the surface area, and how it was built in one place.

Three optional sections let a reader learn about a change without the code, and each is left out when it has nothing. **What changes** states the difference a user or a calling system sees, as before and after (omitted for a refactor nobody outside the code would notice). **Assumptions** lists what the run took as true and did not verify, such as the shape of an API the code is written against, each with what depends on it and how to check it. **Run anomalies** records the rare case where the run itself did not go smoothly: a disagreement between steps that evidence did not settle, a step that did something its brief did not ask for, a check that passed work a later step found broken. A revision loop that converged is not an anomaly, and most runs have none.

Two sections keep the record honest about verification and defects. The **Verification ledger** (present whenever the workflow runs a Verifier or repo verification mandates are configured) is one checkbox per verification act actually performed - suite runs, harnesses built and removed, UI flows driven, mandated external checks - ticked as performed, with re-runs annotating the existing line rather than duplicating it. A blocked required check stays as an unticked box with its reason, permanently visible, which is the politest possible way to make it impossible to ignore. And **Found bugs** records the pre-existing defects a run discovered but deliberately did not fix (symptom, location, evidence, why deferred) - so a deferred bug feeds the next grounding scan instead of dying with the run. With **Record director decisions** on (a toggle under Keep a durable record, on by default whenever the record is on, stored with your other settings and carried in team settings), a third section, **Director decisions**, appears only when a director answer changed what the run did: a waived step, an overridden gate, a failing criterion accepted, scope cut, a plan approved with modifications. One line each (what was asked, what was decided, what it changed), written by the orchestrator at the beat, never for a plain approval. It is the place to look when a run did something the plan did not say. A task the director waived is ticked as waived with the reason, and a skipped step in the run-report fence carries its reason too.

Any agent in the workflow keeps the record current by action, not by role: whoever makes a decision updates the decisions, whoever changes files updates the surface area, whoever runs the build or tests updates Verify, and the last (synthesizing) agent writes the outcome and strips the in-progress scaffolding for commit. The minute-to-minute step progress (which agent is running now) lives only in that scaffolding and is removed on commit, so the committed artifact stays clean while the durable provenance stays.

Set the **Artifact Path** to control where it lands. It defaults to a conventional in-repo path (`.workflow/{slug}.md`) so it versions with the code in the same PR. For work that spans multiple repositories, a record is written in **each** touched repo (describing that repo's slice) and the records cross-link through their shared work item plus sibling links, so every repo stays self-describing.

As records accumulate, the generated prompts also maintain a lightweight **breadcrumb index** at `.workflow/_index.md` - one structured entry per record (grouped by a stable capability slug, with facets for the files touched, work item, epic, status, and supersession lineage), written at finalize. Future workflows and people scan the index first to decide which records are worth opening, instead of reading them all; when a later change re-works a capability the old record is kept and marked superseded, so the index always points at current behavior with the history one hop away.

**Reading those records back is automatic.** A **Ground in prior records** toggle (on by default) injects a runtime-conditional instruction telling the planning step to scan `.workflow/_index.md` if it exists, open only the records relevant to the files and capability the change touches (preferring current ones), and fold their decisions and gotchas into the plan; it scans the index a second time once the files the change will touch are known (with or without a planning step), and checks a matched record against the code before relying on it, so the code wins when a record has gone stale - so accumulated records ground future work without anyone remembering to turn it on. The index (what touches X) is the default entry point; when recency matters (chasing a recent regression, onboarding onto an unfamiliar area, or resuming paused work) it also scans the chronological `.workflow/_timeline.md` (newest first) and opens what it points at, forming a three-tier lookup: timeline (when) leads to index (what) leads to the record (detail). It grounds in OpenSpec documents the same way: any `openspec/` directory it finds is scanned with the same bounded discipline (capability names first, grep to narrow, only the few matching specs and active change docs opened) - so repos run by OpenSpec-based tooling inform designer runs automatically, in every participating repository of a multi-repo workflow. It is self-gating (a no-op on greenfield repos), and if a planned change replaces a behavior a current record defines, the instruction has the planner reconcile against it and supersede it at finalize. Switch it off for clean-slate tasks. Producing a record is opt-in; benefiting from existing ones is automatic.

An optional **Clarify requirements first** toggle (off by default) adds a clarification gate. When checked, the planning step probes the requirements for material ambiguity across a structured taxonomy (under-specified or conflicting behavior, edge/null/error cases, data shapes and contracts, scope boundaries, and non-functional constraints), asks the director a focused set of questions in one round, waits for the answers, then folds each resolution into the plan and into the durable record as a resolved decision (so the spec quality check can confirm no open clarifications remain). It degrades gracefully when run non-interactively - in CI or an SDK pipeline it records the open questions as assumptions and risks and proceeds rather than blocking. It is the in-flow equivalent of a spec-driven tool's clarify step, and it raises the floor for less-experienced directors without taxing anyone who leaves it off.

**Comment discipline** rides with the step that writes the code, not the top of the prompt: the paragraph the prompt used to open its Conventions with (prefer self-describing code over comments, in tests as much as in production code; comment only where it earns its place; never restate the code; no ticket IDs in comments) is carried word for word in every code-changing step brief, because a dispatched step reads only its brief. Reviewers keep their own comment check, and their brief adds the gate mechanics: a few stray comments ride along on a revision the reviewer is already requesting, and a pattern of them sends the change back on its own, at every defect posture.

**Critical assumptions are surfaced, never asked.** When neither gate below is on, the orchestrator shows you at most three critical assumptions once, just before the first step that changes files: the option it is going with, the option it passed over, and what the choice decides. Critical means a wrong guess would change what the result does or the shape of the solution, and would be costly to undo. You can redirect one with a short reply; if you say nothing, the run continues, and when nothing is critical it says nothing at all.

An optional **Approve plan before build** toggle (off by default) adds a director checkpoint to the run. The orchestrator pauses once, right before the first step that changes files or produces the deliverable (Implementer, Fixer, Writer), after everything before it has finished, including a Skeptic gate on the plan when the shape has one, and presents a brief: approach, files or artifacts that will change, risks, out of scope, and the options that lost. One question, then it waits: approve as is, state modifications, or reject with direction. Modifications (bounded changes that keep the approach) are authoritative, applied to the plan and task list, recorded in the durable record when one is kept, and never relitigated with a Skeptic. A rejection with direction goes back to the step that owns the plan, which revises it (the Skeptic gate re-runs when the shape has one) and the brief returns for approval, three rounds at most; a plan rejected three times is not built. Once approved it never re-asks (a revise loop returning to the step does not ask again); a research run that ends in a Writer pauses before the Writer with the research in hand, a shape with no file-changing step at all pauses before its first step so you approve the approach, and a non-interactive run never blocks: it records the unapproved plan as a risk and proceeds. The Agent SDK export carries a real `_awd_approve_plan(brief)` hook returning `(text, kind)` (console by default, replaceable; it writes no memory or telemetry lines itself, and on a rejection it re-runs every step before the checkpoint as one unit). In the prose formats, with memory on, the orchestrator logs the wait and the answer to `shared.md` so the live monitor shows the run waiting on you.

The durable record holds the spec-and-state of the work in one place. The ephemeral memory keeps the run alive; the durable record makes it resumable by another engineer and auditable after the fact. Both are off by default and add nothing to a simple workflow.

### Handoff bundle

When a larger task needs to pass between engineers, choose **Export ▾ → Handoff package** to download a single self-contained Markdown package, `{slug}-handoff.md`. It contains:

- **How to resume** - numbered steps starting from the durable record (the live state), then how to re-run.
- **The durable record path** - where the spec-and-state lives (committed in the repo, or attached to the work item for cross-repo work).
- **The ready-to-run prompt** - the current generated prompt, so the receiving engineer can run immediately.
- **The workflow definition** - the serialized workflow, so they can import it back into the designer to edit the pipeline.

If a workflow was seeded only with a work-item URL, the prompt and definition are intentionally thin - the agent fetches the ticket at runtime, and the resolved context the previous engineer worked from lives in the durable record. The bundle says so, so the receiver trusts the durable record for the current spec and state. The handoff bundle pairs naturally with Durable Record; without a durable record there is no captured state to resume from, and the bundle says that too.

### Explain report

**Explain** and **Explain Step** are the map of WHY every lever is set; the **Explain Report** (Export menu, or the Export report button inside the Explain modal itself) turns that map into a committable audit document, `{slug}-explain.md`. It contains the workflow anatomy, then every node's lever rows - EMITTED or SKIPPED, the reason, and the emitted evidence - plus the requirements and the full workflow JSON embedded for lossless re-import (Import > From clipboard). Commit it beside the durable record and a future colleague can diagnose why a run failed or succeeded from the repo alone: the WHY (this report), the WHAT HAPPENED (the record and its run fence), and the exact workflow to reopen interactively.

## Run Reports (self-improvement loop)

Every generated workflow ends by asking the run to close with a small machine-readable fence (```` ```awd:run ````) summarizing how the process went: steps executed, turn caps hit, gate revise cycles and verdicts. When the durable record is on, the run copies the same fence into the record, so telemetry travels with the flywheel doc.

Feed a report back and the designer learns: drop the run's final response or its durable record onto **Import** (or connect a folder, below) and the stats aggregate per step in your browser (localStorage, aggregates only). Nodes with telemetry get a small badge above their top-left corner: gray while healthy (the run count, or a check mark on a gate that never sent work back), and once three or more runs show it, amber for a step hitting its turn cap or a gate averaging a revision cycle or more per run, red for a step that failed or a gate at its Max Revisions. One run is never a trend (a single reported failure is the one exception: amber, because failures are rare), and a send-back is the loop doing its job; hover the badge for the state in words. The config panel carries the same Run history line. The **Tuning Prompt** button in the Run Reports section (below the memory and durable-record toggles) then composes the accumulated stats plus the current workflow JSON into a prompt asking Claude to diagnose where the process struggled and return an improved workflow JSON you import straight back - the designer never analyzes anything itself; it composes the prompt and draws the badges.

**Connect Folder (Chromium)**: in the Run Reports section, connect a folder once via the browser's File System Access API - the designer then rescans it on every visit and auto-ingests any new run fences, no pasting. Recommended: connect `~/.awd` - every generated run appends its fence to `~/.awd/run-reports.md`, so one grant covers every workflow against every repo. Connecting a single repo (or its `.workflow` folder) works too when you only care about that repo's reports. Content-hash dedupe means rescans and repeat imports never double-count. The folder handle persists in IndexedDB; disconnect anytime. The picker remembers your last pick and reopens inside it, and dragging the folder from your file manager onto the Run Reports section connects it without the picker (replacing a live connection asks first). On browsers without the API the button simply does not appear and paste/drop remains the path. Step matching is by label slug, so renaming a node orphans its old stats (advisory data - acceptable).

**Run telemetry (OTLP logs)**: an opt-in toggle in the Run Reports section. When on, the generated prompt asks the orchestrator (the Teams lead, in a team) to post progress events as standard OpenTelemetry log records to an OTLP/HTTP collector: `run.start`, `step.start` and `step.done`, `task.confirmed`, `gate.verdict` (with the revision cycle), `verify.result`, `director.decision` (only when a director answer changes what the run does: a waived step, an overridden gate, an accepted failing criterion, cut scope, a plan approved with modifications), `run.finalize` (with the awd:run summary), and `run.failed`. Vendor-neutral by construction: the payload is the OTLP standard and the settings are the standard OpenTelemetry environment variables, so any OTLP-compatible collector works (an OpenTelemetry Collector, a relay, or an observability platform such as Datadog or Grafana). Leave the endpoint blank to use `OTEL_EXPORTER_OTLP_LOGS_ENDPOINT` from the environment of the machine that runs the workflow; `OTEL_EXPORTER_OTLP_HEADERS` is honored (values percent-decoded per the specification) for collectors that need credentials, which never enter the designer. Service name defaults to `agentic-workflow-designer`; the user attribute defaults to the signed-in Claude Code account email when a status command reports it (the same `user.email` facet Claude Code's own telemetry carries, so events join it; credential files are never opened), then the git email; `session.id` carries `CLAUDE_CODE_SESSION_ID`. Optional tags become attributes. Discipline copied from the run-report fence: the designer itself makes no network call, one writer posts fire-and-forget with a 5-second timeout and at most one retry, attribute values are short identifiers (never requirements text, prompt bodies, or file contents), and a failed post never changes the work.

**Record fields** (shape version 2, named in the OTLP scope): the body reads on its own in a log list or an alert (`step.done implementer done: retry added to the export job`), and each record carries `event`, `workflow`, `step`, `outcome`, `cycle`, `seq`, `user.email`, and `session.id`, plus your tags. `outcome` is the result word for the event (step.done: done, blocked, failed; gate.verdict: pass, revise; verify.result: pass, fail) and `-` otherwise; it is not named `status` because log backends read an attribute of that name as the log level. The level comes from the OTLP severity: INFO normally, WARN for a revise verdict, a failed check, or a blocked step, ERROR for a failed step or run. `cycle` is the attempt number from 1. `seq` numbers the run's events, so events in the same second keep their order and a lost event shows as a gap. `duration_s` (whole seconds) is sent on step.done, run.finalize, and run.failed. `seq` and `duration_s` are numbers, so a backend can sort and average them.

**Telemetry sink**: the same events can go to an MCP tool instead of, or as well as, the collector. Pick **Send to an MCP tool** (or **both**) under the toggle and name the tool the harness driving the run exposes (leave it blank and the prompt tells the orchestrator to use the tool the harness announces for run events). Each event becomes one tool call with the OTLP record as the tool input, so a harness receives events in-process with no network path, no credentials in the prompt and no curl. If the tool is not available in a session, the memory log line and the run-report fence are the fallback for the MCP-only sink, and the collector still gets every event for the both sink. Telemetry never changes the work: a failed post or call is ignored and never blocks a step. The facade sets the same two values through `setOptions({ telemetrySink, telemetryTool })`, and `catalog()` lists the sinks and the event set.

## Live Run Monitor

![Live Run Monitor mid-run: LIVE, 4 of 10 tasks confirmed, one awaiting confirmation, one in flight, each task tagged with its agent, and the agents' states (done, active, pending)](docs/monitor.png)

*Illustrative run: the task names are a sample feature, not a real project.*

The canvas can watch a run while it executes. **Monitor** (in the toolbar, Chromium only) watches folders through the File System Access API: pick the `workflow-memory` folder ONCE and the monitor follows whichever run is active (newest activity wins; a Run selector appears when several runs exist, and new runs show up without re-picking). The panel shows the task checklist ticking live, per-agent status chips, the shared-log change feed, and every memory file one click from view - while canvas nodes carry live status dots (blue running, green done, red blocked), matched by label slug. A **Record** tab (after Tasks) shows the run's durable record rendered and current, with no click: the repository file when that repository's `.workflow` folder is watched, else the copy the run keeps in its memory folder (`record.md`, refreshed after each step). Contents links jump inside the panel; a Mermaid block shows as source. Progress is two-tier by emission design: each sub-agent appends a `t: {task} done` line to its own memory file the moment a task completes (provisional, shown as a half-tick), and the orchestrator confirms tasks into `tasks.md` as step reports arrive (confirmed) - so you see work land mid-step instead of in end-of-step batches, with zero write contention (one writer per file, always). A blue pulsing row marks the task actually being worked: each agent also appends `t: {task} started` the moment it begins a task, and the row stays active until its done line lands or the agent stops (blue means running everywhere: canvas dot, chip, task row, bar; a complete tick awaiting finalization is violet, a finalized tick green). A multi-repo run needs only ONE watch for the live surface (the memory folder is shared across repos); add each repo's `.workflow` folder (up to four watches) and the same panel doubles as a durable-record browser - records render as markdown with a header chip (slug, status, date) from their `awd:record` fence. Polling-based by necessity (browsers ship no file-watch events), paused while the tab is hidden, read-only by construction; the watched handles persist in IndexedDB like Connect Folder. Memory lives under `~/.claude`, which folder pickers hide by default - the connect screen shows the exact path with a Copy button: press `Cmd+Shift+G` in the picker and paste it (or `Cmd+Shift+.` to show hidden folders); Chrome refuses the home folder itself, so pick the run's folder directly. Re-picks reopen at your last pick, and dragging a folder onto the monitor panel adds a watch without the picker. To watch code changes too, pick the narrowest folder that holds the work (a repo's `src` beats its root): the scan honors the project's own `.gitignore` and skips common build/dependency trees, but each tree also has a file budget - an over-budget tree is flagged **capped** and reports only modifications to files it has already seen (a partial sample cannot tell a new file from one it just had not reached yet).

## Explain This Workflow

Every generated prompt is a composition: role templates, tool lines, MCP hints, memory and record protocols, gates, delivery discipline - each with its own firing condition. **Explain** (next to Copy) shows the anatomy of the currently selected format at the orchestrator level; **Explain step** (beside it) shows the per-step anatomy for the node selected on the canvas: every part with emitted or skipped status, the reason (which toggle, which role set, which condition), and a snippet of the emitted text. Statuses come from calling the same helpers the generators call - never a parallel re-implementation - and agreement tests pin the explainer to the real output, so it cannot drift into flattery.

## Repo Context Paths

The **Repositories** list (top of the Multi-Repo & Context Paths sidebar section) names each repository the workflow touches with an optional **start branch**: agents check it out and pull before any work, so a hotfix off `release/2.3` begins there. Leave it empty and agents work on whatever branch that working tree already has checked out, as it is (no checkout, no pull, no fallback to a default branch). A repository with a start branch delivers back to it (its pull request targets it; under a branching strategy it is the base), so a hotfix needs only the start branch. The Output node's Target Branch covers repositories without one; empty, that is the repository's default branch, detected at run time and never assumed to be `main`. One repository is fine when the point is only the branch. The field takes a branch name, never a commit.

The **Repo Context Paths** area (inside the Multi-Repo & Context Paths sidebar section) lets you point agents at a repo's own rules and product docs, so generated workflows read and honor more than just the per-task spec. It captures path strings only (the designer never touches your filesystem); the agents do the reading. Verification instructions also take inline notes - type "mutation testing MUST keep the kill score >= 80%" straight into the box when the mandate has no file to live in; the MUST/SHOULD language classifies it exactly like a file-borne check. Three optional chip lists, each with a text input, an Add button, per-chip remove, Clear-all, and one-click quick-add suggestions:

- **Rules / constitution paths** (binding; CLAUDE.md already read) - paths whose rules and conventions are binding constraints on HOW you build. Quick-add: `.claude/rules`, `CONVENTIONS.md`, `CONTRIBUTING.md`. Every agent is bound by them, and in a run that changes code or tests each step that reviews code (a Reviewer, or a Skeptic on a code step) also checks the change against them: a broken rule is a material finding, and the review names the rule files it checked.
- **Product docs (PRD / ADR)** (goals/direction to honor) - paths describing the goals and direction the work must serve and not contradict. Quick-add: `docs/`, `ARCHITECTURE.md`, `docs/adr/`.
- **Verification instructions (verifier / tester owned)** - repo-mandated verification files: the checks a change must PROVE before it is done. Quick-add: `VERIFY.md`, `rules/E2E.md`.

Rules say how to build, product docs say why, the spec says what - and verification files say prove it. Teams keep standing mandates in files like `rules/E2E.md` ("push the suite to the device grid and run it there", "kill score stays above 80% under mutation testing") and often nest them next to the code they govern. List those filenames here and the generated prompts handle the rest: the orchestrator discovers the applicable files (a root-level match always applies; a nested one only when the change touches its subtree) and routes them to exactly ONE step - the workflow's owning verification step, meaning the Verifier when you have one, else the final Tester. One owner means an expensive check never runs twice; reviewers audit the reported outcomes rather than executing anything. The owner works through every applicable check and reports each one as executed-with-result, not-applicable-with-reason, or blocked-with-reason - and the **Unmet required verifications fail the run** checkbox (on by default, disabled until at least one path or note is configured - with no mandates there is nothing to enforce) decides whether a blocked required check fails the run or is merely recorded loudly. Either way it cannot silently pass: a check that could not run is reported in the run's `awd:run` fence under `blockedVerifications`, where the telemetry loop can count it. The mandates ADD to the owner's own verification method; they never replace its judgment, and they never restrict which tools it may use.

This is the **three-tier context model** the generated prompts make explicit:

1. **Constitution / rules** = how to build (binding). The repo CLAUDE.md is auto-loaded for free; these inputs capture extra rule paths on top of it.
2. **Product / architecture docs (PRD / ADR)** = goals and direction the work must serve and not contradict, and (when a durable record is kept) intent to snapshot into its Why and scope.
3. **Spec** = this task's contract - already the existing requirements/seed input, so it is not a separate field here.

When a list is non-empty, its hint is injected into all five export formats, instructing agents to read only what is listed (no blind-hunt), to use directory-vs-file discovery (a directory: discover relevant files by common name; a file: read it directly), and - in a multi-repo run - to resolve each path within each in-scope repository and never carry one repo's context into another's. The lists are **sticky**: they persist to localStorage and survive a New Workflow reset (only Clear-all empties them), because they are repo-level context that carries across workflows in the same repo. When both lists are empty, nothing is injected and output is unchanged.

### Multi-repo gotcha: CLAUDE.md only auto-loads for the launch repo

Worth knowing for multi-repo workflows: Claude Code auto-loads `CLAUDE.md` and `.claude/rules/` only for the **directory the session launched in** (its tree). A second repository cloned elsewhere is outside that tree, so **its `CLAUDE.md` is not loaded automatically** - and subagents inherit the launch repo's rules rather than re-scanning new directories. So an agent working in repo B can silently miss repo B's rules.

The generated multi-repo prompt handles this for you: it instructs each agent to **read every working repo's own `CLAUDE.md` / `CLAUDE.local.md` / `.claude/rules/` before changing it**, and your listed Rule Paths are resolved per-repo (which also covers files that never auto-load anywhere, like `CONVENTIONS.md` / `CONTRIBUTING.md`). So if you select three repos and list `.claude/rules` once, each repo's own rules are honored for changes made in that repo - you do not need a per-repo entry, and you do not need the environment variable below. It is an **optional** reliability boost that *also* makes Claude Code auto-load each added repo's `CLAUDE.md` at startup:

```bash
CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD=1 claude --add-dir ../repo-b ../repo-c
```

`--add-dir` grants file access to the extra repos; the env var makes their `CLAUDE.md` load at startup (and thus propagate to subagents). The explicit per-repo read in the prompt is the fallback that works no matter how the session was launched.

## Built-in Presets

Ready-made pipelines, each a strong opinion you can override.

- **Feature Build** - Planner > (Skeptic reviews the plan) > Implementer > Reviewer > Decision gate > Tester
- **Feature (fast)** - Planner > Implementer > Reviewer > Decision gate > Tester. Feature Build minus the plan-skeptic loop: the speed and cost variant for small, low-risk features. Pick Feature Build when a flawed plan would be expensive.
- **Bug Fix** - Investigator > Fixer > Tester > Verification gate
- **Full Stack** - Architect > parallel Backend + Frontend > Review > E2E Test
- **New Project** - for a net-new project of any shape (CLI, library, service or API, web app, mobile app, pipeline). Project Scout (decodes the brief into a shape and a first slice; finds the newest sibling to mirror or names the ecosystem default; verifies the official generator, current versions, and the one-command toolchain against current docs, never memory) > Foundation Architect (the decisions that are expensive to change, decided once: boring by default, less code and fewer parts, ONE way per cross-cutting concern, generate then prune, the first end-to-end slice defined per shape, the conventions file future runs ground on, an explicit not-in-v1 list, and why the losing options lost) > (Skeptic doubts the foundation before the first commit) > Scaffolder (official generator, then prune every file a stranger would ask about; one command each for install, format, lint, type check, test, build, run; pinned versions and a tracked lockfile; `.env.example`; README as a literal quickstart; proves the EMPTY project passes every gate) > Slice Builder (the code the project is judged by: thin and complete, reads top-down, less code, errors at the boundary, why-comments only, tests that are proven to discriminate) > Foundation Reviewer (reviews as the inheriting engineer: no speculative structure, one pattern everywhere, no generator residue, secrets always Critical) > Fresh-Copy Verifier (copies exactly what version control will carry into a temp path, since the delivery step commits at the end, and follows the README word for word, runs the slice as its user would, checks the tree and CI parity, evidence table with MANUAL never silently passed). The bar the crafts name: an experienced engineer opens the repo and thinks it is cleaner than they would have set it up themselves.
- **Code Review** - Analyzer > Reviewer > Improver > Validator
- **Parallel Research** - mode-aware. Codebase-internal: Codebase Explorer + Doc Researcher + Pattern Analyzer > Synthesizer. Landscape/advisory: Current-State Inventory + Options Researcher + Fit & Tradeoff Analyzer > Advisor (writes ADVISORY.md)
- **Review Swarm** - parallel Security + Quality + Performance + Architecture audit > Aggregate > Report Builder > Audit Report (read-only, never touches code)
- **Changeset Risk Map** - for a pull request or branch too large or too risky to read line by line. Parallel Work Item Researcher + Linked Docs Researcher + Change Mapper + Risk Scout > Review Architect (plans the review) > parallel Seat 1-4 Reviewers + Second Reader + Skip Auditor > Findings Architect (Skeptic audits every entry) > Verifier (runs code only where a run can settle what reading could not, and may run nothing) > Map Writer > Review Map. The map names the few files that need a person and why, comments worth posting, what was proven by running, what the agents read, what is mechanical (with the check that proves it), and what nobody checked. Only a concrete failure, a gap against the work items, or a hard-to-reverse decision reaches the director; no entries is a normal result. The full map is saved uncommitted as `review-map-<workflow name>.md` at the root of each working directory. Read-only, and the slowest review preset by design
- **Delivery Swarm** - the showcase. Discovery fan-out (Codebase Cartographer + Requirements Analyst + Prior-Art Researcher) > Synthesize > Lead Planner (Skeptic doubts the plan) > parallel Backend + Frontend > Integrator (Verifier proves it runs) > Code Review gate > Test > Feature Delivered
- **Test Automation** - [Test Planner | UI Explorer] > parallel Feature Writer + Screen Objects + Step Definitions > Test Reviewer (with app source path + branch support)
- **UI Design & Development** - Design System Analyzer > UI Implementer > (Verifier proves it works in a browser) > UI Reviewer. The Analyzer's brief includes the product's visual identity (from the running app when one is already running and browser tools are available, from code otherwise; it never starts a server and the step is never a blocker) so new work looks like it belongs; the Reviewer adds an advisory design critique that never blocks on its own
- **Refactoring** - Planner > Code Analyzer > Refactorer > Reviewer > Decision gate > Tester
- **Documentation** - Planner > Researcher > Doc Writer (Writer: Technical) > (Skeptic reviews the docs)
- **Analysis & Forecast** - Data Gatherer (Analyst) > Analyst > (Skeptic checks the arithmetic, units, and assumptions) > Report Writer (Writer: Business) - measurement and forecasting with visible methodology
- **Incident RCA** - Investigator (anti-anchoring, writes the failing repro) > (Verifier proves the root cause by execution) > RCA Writer - a root cause is demonstrated, never assumed
- **DevOps** - Planner > DevOps Engineer > Reviewer > Decision gate > Tester
- **Cross-Repo Change** - Contract Architect (writes the seam once - shapes, names, shared literals - with every consumer listed, plus an expand-contract plan ACROSS repositories) > (Skeptic doubts the contract before anyone builds against it) > a **per-repository lane**: Repo Implementer > Repo Tester, run once per repository listed under Multi-Repo & Context Paths with instances named `{step}-{repo}` (the run monitor pools them under their step) > Collect > Integration Verifier (proves the seam consumer-against-producer, evidence table per contract item per repository) > Decision gate > Reviewer (contract fidelity across repos, then each repository's own conventions) > Decision gate. The lane uses the Parallel node's **Per Repository** strategy, available on any parallel node from Node Configuration: the lane box shows one solid node per listed repository below each lane step (tagged with the repo slug, with its own live status dot and the same curves a real sibling gets), the caption carries the count, and the run fans out to however many repositories you listed - all derived from the Multi-Repo list at render time (the canvas follows the list as you add, remove, or edit repositories), so the shape itself stays static.
- **Platform Provisioning** - Estate Surveyor (mines precedents, templates, pinned versions, and the naming grammar - greenfield succeeds by matching what already ships) > Provisioning Planner (name cascades, cross-repo contract literals written once, environment matrix, lead-time register, automated-vs-manual split) > (Skeptic doubts the plan before anything is created) > Provisioner (generate over clone over invent; steps needing human permissions become copy-ready manual handoffs, never blockers) > Convention Reviewer > Deploy Verifier (per-deliverable, per-environment evidence table: builds green, deploys healthy, gates hold, packages install). For standing up new repos, IaC, pipelines, registries, and access wiring on any host - connected MCPs do the remote creation the run can reach.
- **Performance** - Planner > Profiler > Optimizer > Reviewer > Decision gate > Tester
- **Testing** - Planner > Code Analyzer > Test Suite Writer > Reviewer > Decision gate > Tester
- **Data Migration** - Researcher first (data-topology recon: FK graph, constraint inventory, orphan/null/duplicate probes - repository-first, read-only) > Planner (risk register: every destructive or windowed operation carries its bracket, guard, fallback, and proof; a Done Means reconciliation suite defines delivery) > (Skeptic doubts the register before anything touches a schema - the roster's most expensive plan to get wrong) > Migration Engineer (expand-contract, bracketed key/constraint windows - dropping and re-applying stays legitimate craft, never banned; orphans surfaced, never silently deleted; engine bulk paths for large volumes) > Register-fidelity Reviewer (every register row's bracket located; any unregistered destructive operation is the finding) > Decision gate > Tester (the verification ladder: an ephemeral database it creates itself > seeded edge cases proving each bracket closed, the reconciliation suite run, timings scaled into a production-window estimate > engine dry-run/static checks > a copy-ready manual runbook - and it only ever mutates disposable databases; a found connection string counts as real data)

**Amend an existing deliverable** - a separately-labeled group pinned to the bottom of the preset list (always visible, below the More presets fold). Every other preset starts new work; these two change work that already shipped and keep the durable artifacts telling the truth about it:

- **Touch-Up** - Touch-Up Scoper (grounds in the existing durable record or `openspec/` spec, defines the smallest delta plus the behaviors that must NOT move) > Amender > Delta Reviewer (gates on regressions; lists every artifact statement the change made untrue) > Decision gate > Artifact Steward (amends the record IN PLACE with a History line, refreshes the index and timeline, updates openspec specs - never a new record for a tweak). For post-run adjustments, PR feedback, and small behavior changes to a delivered capability - including one delivered by SDD/OpenSpec tooling.
- **Record Sync** - Drift Auditor (proves with file:line evidence where records or specs stopped matching the working tree; refute-first, so unproven drift never makes the list) > Artifact Steward > Decision gate. Artifacts only - no code changes by contract; where the CODE broke the truth, the item is flagged for a Touch-Up run instead of being papered over. Both presets self-gate on which artifact surfaces exist and work per-repository on multi-repo workflows. The unit of work goes in the Requirements box (its placeholder and each canvas's input node say what to put there, and validation warns if another workflow's template is still in it); left empty, the auditor scopes to the current branch's diff against its base. For one unit in the session you are already in, the Prompt Library's **Sync Durable Artifacts** entry (Post-Work) is the single-prompt form: same grounding, same audit-then-amend discipline, one question up front. Picking either preset retargets the Requirements box to ask for the change plus a target hint (capability name, record slug, spec or change name, ticket, or files) - the Scoper treats a named target as its primary signal and verifies it against the index.

## Node Types & Configuration

Click any node on the canvas to open its configuration panel. Each node type has unique settings:

### Agent
The core building block. Every agent can be individually configured:
- **Agent Type** - Planner, Architect, Coder, Frontend, Backend, Reviewer, Tester, Debugger, Researcher, Writer, General, Analyst, plus **App Explorer** and **Design Analyzer** (context specialists: they consume the always-present App Under Test and UI Context sidebar sections respectively; App Explorer maps structure, surfaces, and contracts generally, and mines UI selectors when the work is test automation), plus **Skeptic** and **Verifier** (the review-loop roles - see [Review Loops](#review-loops-skeptic--verifier-one-click)). Each type has a built-in prompt template that activates when you leave the prompt blank. Writer agents have a **Writing Style** selector (Technical, User Guide, Business, API Reference, Runbook) that auto-configures tools and prompt for each discipline. Hover a role in the dropdown for what it does. **Eval Author** writes a frozen, checkable definition of done from the requirements before any plan exists; the Verifier executes it (see Pre-registered eval under Review Loops). Two of them are easy to confuse: **Tester** writes and runs automated tests, **Verifier** exercises the real system (browser, API, CLI, data) and proves the outcome with evidence. Every dropdown in the panel works the same way: hover a model, an effort level, a depth, a strategy, a source, an output format, a branching strategy, or a tool chip for what it does.
- **Model** - Fable, Opus, Opus 4.8, Sonnet, Sonnet 4.6, and Haiku, plus 1M context variants for every family except Haiku. An unnumbered name is always the current release of that family (it emits the short alias and floats to each new release, so neither the label nor this README goes stale: Opus here is whatever Opus is today); a numbered name is the previous generation, kept so a step can be pinned to it deliberately. The default is Opus; set a different default in the sidebar or override per-node as needed. Max plan users get 1M context by default. API and Pro users can select 1M variants for research-heavy or long-running agents where the extra context window makes a difference. The newest model in each family emits the short alias (`opus`, `sonnet`, `fable`, `haiku`); older ones emit their full API id, so a step pinned to an earlier generation stays on it
- **Effort** - reasoning depth and token spend, set **per step** in Node Configuration right under Model, with a **Default Effort** in the sidebar that new nodes start from (exactly how Default Model works). Levels are Low, Medium, High, Extra high, Max, or Inherit; Inherit is the default and emits nothing, so the run uses whatever the runner defaults to (`high` on the API, `xhigh` in Claude Code). Set it and each step block names its level; the Agent SDK export sets it per step as a real `output_config` parameter. Claude Code applies effort per session (`claude --effort <level>`) rather than per Task call, so the generated prompt says so once instead of implying a per-step knob it cannot pull. Haiku 4.5 accepts no effort and Sonnet 4.6 has no Extra high, so the picker offers only what a step's model supports and any downgrade is named in the prompt rather than applied quietly
- **Depth** - orchestration depth inside one step, set **per step** in Node Configuration beside Effort. Standard (the default) is one pass, exactly as before. Exhaustive makes that step run as an orchestrated fan-out in the Claude Code formats (decompose, run the parts in parallel, verify every finding adversarially, synthesize) while still handing off one result through its normal contract: the canvas stays the team, depth is how hard one member works. It carries Claude Code's opt-in word for its orchestration tool only when a step is exhaustive, so a workflow with none emits identical output to before. Deliberate and costly, so reserve it for the step where one pass misses things (a review, an audit, a research sweep); validation warns on an exhaustive step inside a parallel branch or a per-repository lane (a double fan-out), and the advisor notes an exhaustive build step. Claude.ai skips it (no orchestration tool); the SDK export carries a comment per step. Preview-feature caveat: the hint states the intent, and a real run is the proof.
- **Tools** - Toggle individual tools on/off: Read, Write, Edit, Bash, Grep, Glob, WebSearch, WebFetch, Task, LSP. Presets assign sensible defaults (e.g. Reviewers get read-only tools, Coders get everything)
- **Agent Prompt** - Custom instructions. Leave blank to use the agent type's built-in template, or write your own
- **Agent Context** - extra context injected into this agent's prompt section (constraints, implementation details). The workflow-wide counterpart is the **Workflow Context** field in the sidebar
- **Max Turns** - Limits how many agentic turns the agent can take (default: 10)

### Decision
A conditional gate that loops agents back for revisions when criteria aren't met:
- **Condition** - The criteria to evaluate (e.g. "All tests pass and code review has no critical findings")
- **Yes/No Labels** - Customize the branch labels (default: Yes/No, presets use Pass/Revise)
- **Max Revisions** - Caps the revision loop to prevent infinite cycles (default: 3)

Decision criteria are automatically embedded into upstream agent prompts so agents know what they're being evaluated against.

### Task
A unit of work (not an agent step). Both fields flow into the generated prompt:
- **Description** - what the task does
- **Acceptance Criteria** - when present, emitted as the task's explicit "Done when:" criteria

Task nodes render as a **Tasks** section in every generator. Adding them changes nothing for workflows that have none (no preset uses Task nodes).

### Parallel Fork
Splits the workflow into concurrent branches. **Strategy** shapes the join semantics in every generator (the default reproduces today's output exactly; the other two only change output when chosen):
- **Wait for All** (default) - collect every branch before continuing
- **First Complete** - proceed with the first branch to finish (Agent SDK maps this to `asyncio.wait(..., FIRST_COMPLETED)`)
- **Race** - take the first useful result and stop waiting on the rest

### Input
- **Source** - how to frame the pasted input: **Freeform** (default, neutral), or **User Story** / **PRD**, which add a one-line framing hint telling agents how to read it. Jira handling is automatic and *content-driven* (independent of this selector): paste a Jira URL - bare or inline - and the orchestrator is instructed to read the ticket thoroughly (description, acceptance criteria, comments, attachments) and is given the agency to pull wider context (parent epic, sub-tasks, linked/related issues) when it would genuinely help - encouraged, never required. Plain text without a Jira URL is treated as the requirements as-is
- **Description** - Requirements text. Preset-specific placeholder templates guide you to provide the right information

### Output
The Output node's **Format** is the single delivery control - it decides what happens to the work at the end. Code changes are produced either way (even with no output node, changes are left uncommitted for review); the format only chooses the finish:
- **Default** - follows **Default Delivery**, the Delivery row of the sidebar's **Defaults** section beside Model and Effort (ships as Leave Uncommitted). Every code preset's Output node starts here, so a delivery you set once applies to every new workflow; pick any other Format on the node to override it for one workflow, and use *Make this my default delivery* on an overriding node to lift its settings into the sidebar
- **Leave Uncommitted** - make the changes, commit nothing
- **Commit** - feature branch, commit + push, no PR
- **Pull Request** - feature branch, commit + push, open a PR (git provider auto-detected: GitHub, Bitbucket, GitLab)
- **Report** - produce a written report; leave any code uncommitted
- **Documentation** - produce docs following the project's conventions; leave any code uncommitted

Other fields: **Deliverable** (what's produced), **Branch Name** (Commit and Pull Request), and **Target Branch** (Pull Request, and the base for Commit under a branching strategy). **Branching** (Commit and Pull Request) scales delivery to large work (an epic, or a long requirements document) without typing names: **Single branch** (default) uses the Branch Name field; **Per work item** and **Per logical chunk** let the planning step discover the work items (an epic's stories through the Atlassian MCP, or the pieces of the requirements, split into self-contained slices when it lists none), map each to the repositories it touches, and name one branch per unit and repository by that repository's own convention (teams differ, so repositories differ; a brand-new repository borrows from its nearest sibling in the run, then the run's most common convention). An optional **Branch pattern** with `{ticket}`, `{epic}`, `{story}`, `{slug}`, `{repo}` overrides the convention everywhere; **Integration branch** is inferred per repository (an epic branch only where the repo already works that way) or forced. The branch plan is written down and shown to the director before any branch exists (pair it with Approve plan before build so that is the plan gate); in chunk mode `{ticket}` means the epic key and `{chunk}` the chunk slug; units that touch one repository run one at a time on its checkout; a builder creates its unit's branch when it starts and only the delivery step pushes, one PR per branch with the work item keys or titles in the body. No preset defaults to Pull Request - commit/push/PR is always an explicit choice.

### Context Sections and Preset-Specific Settings

Two always-present sidebar sections feed the context specialists (each says which steps consume it):
- **App Under Test** - the local path to an app being explored, used by App Explorer steps and the Test Automation preset (DOM selectors, screen structure, locator patterns for Selenium, Playwright, etc.). An **Access** selector keeps that path read-only by default; flip it to Writable only when you deliberately want steps modifying the explored source, with every change declared
- **UI Context** - styling preferences and design system notes (e.g. "Use vanilla-extract + clsx, avoid SCSS"), used by Design Analyzer and UI-building steps

One preset reveals extra node settings:
- **Parallel Research** shows a **Research Mode** selector on the fork node (codebase-internal / landscape-advisory / hybrid), plus an **Options to Evaluate** slot and an **Evaluation Bias / Principle** field. Mode is inferred from your requirements (our own code vs external options) and can be changed at any time; the agents re-bake to match. Advisory mode does a current-state inventory (LSP stays available but the heavy call-hierarchy tracing is gated off), enumerates the full option space including status-quo and lighter-weight alternatives, scores every option on a shared rubric, and ends with an Advisor that writes ADVISORY.md (CTO-ready summary, scored matrix, follow-up tickets, open questions). Recommending the minimal or do-nothing option is a valid conclusion.

## Review Loops: Skeptic & Verifier (one-click)

The strongest workflows don't just produce work - they check it. Right-click any **Agent or Task** node and you get two one-click options that build a review-and-revise loop around that step in a single action (and remove it just as easily). Each one drops in a reviewer, a decision gate, and a back-edge that routes problems back to the step to fix, reusing the same revision-loop machinery the presets use - so it renders correctly in every output format. Both are undoable in one step.

- **Add skeptic review** - attaches a **Skeptic**: a refute-first critic that hunts for what is *wrong* by inspection. It runs a strict materiality bar - its default verdict is PASS, and it only loops work back for genuinely material defects (a correctness bug, a missing edge/null/error case, a requirement not met, a security issue, scope over-reach, a test that doesn't actually verify the behavior). It never sends work back for style or nitpicks, and it tailors what it scrutinizes to the kind of work under review (a plan, code, research, tests, docs, ...). Verdict: `PASS` / `NEEDS REVISION`.
- **Add verification** - attaches a **Verifier**: it proves the outcome actually *meets the objective*, with evidence, by exercising the work - running the tests, calling the API, driving the app in a browser, following the documentation steps to confirm they produce the stated outcome, reconciling the data, and so on. It climbs an evidence ladder and never fakes a pass: if something genuinely can't be verified, it says so rather than rubber-stamping. Verdict: `VERIFIED` / `NOT VERIFIED`, with failures looped back to fix.

- **Add eval** (right-click the **Input** node) - adds an **Eval Author** right after the requirements, and a Verifier loop on the last build step when the workflow has none, with its "Not verified" edge pointed at the nearest upstream step that changes the deliverable (the Implementer, not the Tester it wraps; the fork when that step is one branch of a parallel group), so a failed criterion re-runs fix, review, test, verify; change the target on the gate. Every Verifier loop routes this way, **Add verification** from the menu included; a Skeptic loop stays on the step whose output it critiques. The Eval Author is briefed with the requirements and repository context only, never a plan, and writes the eval before anyone builds: numbered criteria, each with the requirement it serves, its kind (automated, manual, rubric), the exact check, and the pass condition, with executable checks written as real tests in the project's conventions that are expected to fail until the work exists. The eval is then frozen (a hash line) and lives inside the durable record, compact: one line per criterion with its check, and the results as a dated block of verdicts, so the record stays the one concise artifact this tool promises. For an eval that outgrows the record (an epic with a service and new screens), **Defaults > Eval** in the sidebar (or the Eval Author node's **Eval lives in**, per workflow; a team settings file can carry a team's choice) moves it to a file beside the record (`.workflow/<slug>.eval.md`, committed with the change); the record then keeps a pointer, the hash, the counts, and one results line per run. With memory alone the eval lives in the memory directory. The **Verifier** executes every criterion at its turn and reports each as pass, fail, or blocked with evidence, in addition to its own verification; its gate fails when any criterion fails and routes back like any other loop. The node's **Open questions** select says what the author does with a question the requirements leave open: by default it decides and records what it can defend and asks the director only when the answer moves the pass bar; a team can make it always ask, or never interrupt. An Eval Author with no Verifier is a validation error with a one-click **Attach Verifier** fix, and the generated prompt tells the orchestrator to stop before Step 1 until it is fixed: an eval nobody runs is worse than none. Honest limit: requirements with no executable surface get a model-graded rubric, pre-registered and build-blind but a smaller win than on code with a test runner.

  **When to add one.** Work with a clear definition of done that is cheap to get wrong: a feature with acceptance criteria, an API or CLI change, a migration, anything a reviewer could argue about after the fact. Skip it for exploration and research workflows, where the deliverable is understanding rather than behavior. **What it is not**: it is not a suite of tests for the agent across many tasks. It is the acceptance eval for this run's deliverable, one trial, graded on outcome. The pass rate across runs lands in Run Reports, which is the regression signal over time.

  **How the practical checks happen.** The Verifier executes the eval with the method its role already has: it calls an API with curl against a local or dev instance, drives a web app in a browser when a browser-automation MCP is connected (turn on the Browser toggle under MCP Integrations), runs a CLI with real arguments, follows a runbook as a new reader. A criterion the environment cannot support (no credentials, no device, no network) is reported BLOCKED with the reason, never faked, and the Verifier's environment capability survey in the record says what this environment could and could not do.

  **Where it runs, and what keeps it safe.** The eval never widens what a run may touch. Criteria should be checkable in environments the run owns: the working tree, an ephemeral database or container the run creates, a disposable dev instance. A criterion that would need a shared or production environment belongs as a manual procedure with an exact observation, or as BLOCKED by design with the reason, never as a destructive command. The enforcement layer is the runner's permission mode and allowlist, not the prompt: a run that cannot execute `DROP` against a shared database cannot do it from an eval either, and an eval is one more reason to keep that layer tight.


The pattern they're built for is **doubt early, prove late**: put a Skeptic on the plan to catch the expensive errors before you build, and a Verifier on the final step to prove the outcome before you ship. You'll see this in the presets - Feature Build reviews the Planner with a Skeptic, Documentation reviews the Doc Writer with one, and UI Design verifies the built component with a Verifier.

**Route failures where they belong.** By default a loop sends problems back to the step it's attached to. But sometimes the real fix is upstream - if a Verifier near the end can't verify the outcome because the *plan* was incomplete, re-running the implementer won't help. Select the loop's decision gate and use **"On {failure}, route back to"** to send the failure branch to any earlier step (the Planner, say) instead. The back-edge redraws on the canvas to wherever you point it, so the routing is always visible. It defaults to the reviewed node, so you only touch it when you want to.

A few guardrails keep the graph sane: one review loop per node, and review nodes (Skeptics and Verifiers) can't themselves be reviewed - the one-click only offers what makes sense. (You can always wire an exotic graph by hand.) Both are also available as regular agent types in the node dropdown if you'd rather place them manually. Add a **Custom Note** to either one to give it task-specific acceptance criteria - they're strong out of the box without it.

## Refine & Plan

Two optional steps that dramatically improve output quality for complex tasks:

**Generate Refine Prompt** generates a discovery interview. Paste it into Claude Code and it asks you about edge cases, UX decisions, tradeoffs, and constraints using the `AskUserQuestion` tool, then writes a refined spec to `.claude/specs/{workflow-name}.md`. Paste the result back into Requirements.

**Generate Plan Prompt** generates a codebase analysis prompt. Claude explores your code (via a code-search MCP if available, for example Sourcegraph or Kilo Code, with a Glob/Grep/LSP fallback otherwise), identifies relevant files and patterns, and produces an implementation blueprint in `.claude/plans/{workflow-name}.md`. Paste the result into the Workflow Context field so agents know HOW to build, not just WHAT to build.

Both prompts tell Claude exactly what to do next, closing the loop back to the Workflow Designer.

A third option, the **Clarify requirements first** toggle (see [Memory Protocol](#memory-protocol)), does the same kind of clarification as Generate Refine Prompt but *inside* the workflow's planning step rather than as a separate up-front prompt. Rule of thumb: **Refine** sharpens the *what* (rough requirements to a spec), **Plan** sharpens the *how* (codebase-aware approach), and **Clarify** is the lighter in-flow version of Refine when you want a single self-contained prompt. They stack for a big task; flip on Clarify alone for a lighter touch.

## Prompt Library

Click the **Prompts** button in the toolbar for a curated collection of high-impact prompts across code review, security, architecture, debugging, testing, documentation, planning, DevOps, data migrations, and more. These aren't one-liners. Each prompt encodes expert methodology: structured review checklists, multi-phase audit frameworks, systematic debugging approaches. They produce better results than asking from scratch.

Prompts that need context (like "what file to analyze") show an input popup before copying so the prompt is ready to paste with no editing. Bigger prompts get real controls: the Software & Framework Upgrade prompt asks for the target and version, then hands you three dropdowns (how many dependencies may move, whether deprecated APIs get modernized, and how much report you want to read afterwards - down to none) plus a save-as-markdown-file checkbox - every default is the cautious one, so leaving them alone is a decision, not an accident. The Documentation prompts carry the same checkbox, so a generated guide can land in the repo instead of scrolling away in chat. Star your favorites and they float to the top.

**Add your own.** Click **+ Add your own** to save a custom prompt (title, optional description, prompt body); it lands in a **My Prompts** category with Edit/Delete on each card. Custom prompts live in your browser (localStorage) - nothing is uploaded. **Export mine** downloads them as JSON and **Import** reads one back, so you can back them up or share a pack with a teammate (import dedupes by title, so re-importing an updated pack overwrites in place). The file format is `{ "format": "awd-custom-prompts", "version": 1, "prompts": [ { "title": "...", "desc": "...", "prompt": "..." } ] }`; import also accepts a bare array of those prompt objects.

## Agent Library

Click the **Agents** button in the toolbar for reusable **agent presets**. Where the Prompt Library holds copy-paste text, an agent preset is a saved snapshot of an agent node's whole config - role, model, tools, prompt, and Agent Context - that you drop onto the canvas pre-wired. Build an agent that knows your API conventions (or your testing standards, or your migration playbook) once, and reuse it in every workflow.

Select an agent node and click **+ Save selected agent** to save it with a name and an optional, author-controlled **version**. Saved agents are grouped by source: **My Agents** (yours, with Edit/Delete) and **Org** packs (shared, Add-only). **Add to canvas** instantiates one as a normal agent node, and a search box filters by name once your library grows. **Star** an agent (the pin on its card) to surface it in a **Custom Agents** group right in the sidebar's **Node & Agent Palette** - your go-to agents become one-click building blocks while you design. The pin is your own preference (a separate favorites list), so it works for org agents too and survives pack re-imports.

**Sharing is built for teams.** **Export mine** downloads your agents as a pack; **Import pack** reads one back. Imports are **source-partitioned and never overwrite your own agents** - each agent has a namespaced id (`user:my-agent` vs `org:platform/api-agent`), so importing an org pack can only touch the org group. Re-importing is **version-aware**: a higher `version` updates in place, an equal or lower one is left alone (so an org can ship updates without clobbering local work). Everything is local (localStorage); the pack format is `{ "format": "awd-agent-pack", "version": 1, "source": "user|org", "agents": [ ... ] }`.

### Live Monitors

The Prompt Library includes a dedicated **Live Monitors** category with prompts that watch things for you over time, leveraging state across iterations to do things a single run can't:

- **PR Build Babysitter** - watch CI checks, summarize failures, stop when green
- **PR Review Watcher** - get notified of new comments, approvals, or merge without context-switching
- **Post-Deploy Canary Monitor** - continuously compare error rates and latency against pre-deploy baseline, escalate on regression
- **Test Flake Detector** - run your test suite repeatedly and statistically identify flaky tests by tracking pass/fail oscillation
- **Sprint Stale Work Alert** - monitor Jira for stories stuck in progress, unassigned blockers, and scope creep
- **Long-Running Task Companion** - start a migration, build, or data import and walk away; get alerted on errors, progress milestones, or completion
- **Code Review Soak Test** - continuously review your git diff as you code, flagging bugs and security issues in real-time while filtering out noise
- **Service Recovery Watcher** - during an incident, track recovery trend and confirm when the service is stable

Each prompt includes an **Exit** condition so the loop self-terminates when its job is done (build goes green, PR merges, service recovers, etc.) rather than running indefinitely.

## Recommended Setup

The Workflow Designer works standalone out of the box, but these optional integrations unlock significantly better results:

### MCP Servers

| MCP Server | What it enables | Install |
|------------|----------------|---------|
| **Atlassian** | Agents fetch Jira ticket and Confluence page details at runtime instead of needing content pasted in | Built into Claude Code. Enable in Settings or via `claude mcp add` |
| **Code search (MCP)** | Cross-repo code search with any compatible MCP server (for example Sourcegraph or Kilo Code; none required). Agents discover repos, browse trees, search code, and read files to explore your codebase, falling back to Glob/Grep/LSP when no such MCP is connected | Any code-search MCP works. Sourcegraph serves one from your instance at `/.api/mcp`: `claude mcp add -s user --transport http sourcegraph https://sourcegraph.example.com/.api/mcp`, then run `/mcp` in Claude Code for the browser sign-in (or pass `--header "Authorization: token $SOURCEGRAPH_ACCESS_TOKEN"` instead) |
| **Datadog** | Observability prompts query logs, metrics, traces, and monitors directly. Bug Fix workflows automatically check production error context during investigation when available | Install CLI: `curl -sSL https://coterm.datadoghq.com/mcp-cli/install.sh \| bash` then `datadog_mcp_cli login` then `claude mcp add -s user datadog -- ~/.local/bin/datadog_mcp_cli --endpoint-path "/api/unstable/mcp-server/mcp?toolsets=core,alerting,apm"` |

Toggle Atlassian and Code search (MCP) on/off in the sidebar. When enabled, prompt hints are injected into all exports so agents prefer these tools. The Prompt Library includes dedicated categories for cross-repo analysis (which works with any code-search MCP such as Sourcegraph) and Datadog (observability) prompts, with Chrome browser fallback when MCPs aren't installed.

### LSP (Language Server Protocol)

The **LSP** tool toggle on agent nodes gives agents access to go-to-definition, find-references, and type information. This produces significantly better results for code analysis, refactoring, and debugging prompts. LSP works automatically in Claude Code when your project has the appropriate language server installed:

| Language | LSP Server | Install |
|----------|-----------|---------|
| TypeScript/JavaScript | `typescript-language-server` | `npm i -g typescript-language-server typescript` |
| Python | `pylsp` or `pyright` | `pip install python-lsp-server` or `npm i -g pyright` |
| Go | `gopls` | `go install golang.org/x/tools/gopls@latest` |
| Rust | `rust-analyzer` | Install via rustup or your IDE |
| Java | `jdtls` | Typically bundled with IDE extensions |

LSP is enabled by default on most agent presets. Code-analysis prompts in the Prompt Library include guidance to use LSP tools when available.

## More Under the Hood

- **Smart story detection** auto-generates a bespoke workflow shape from your requirements: a 13-category keyword engine (inflection-tolerant, so "tests"/"endpoints"/"migrations" all count) routes build, research (read-only spike → report), review (read-only audit → report), and analysis (measure/forecast cost → report) intents, defaults to building under ambiguity (a read-only research/review/test/docs shape is only chosen when the task asks to *produce* a read-only deliverable, so a build task with test-heavy acceptance criteria still gets an implementer), wraps a Skeptic on the plan and a Verifier on complex builds, and tells you what it detected so you can rephrase or pick a preset
- **Acceptance criteria extraction** parses bullet/numbered criteria from requirements and uses them as decision gate conditions
- **Decision gates** are embedded as success criteria in upstream agent prompts, with explicit reasoning requirements and configurable revision limits
- **Multi-repository support** lets you specify multiple repos with branches; agents check out the right branch before starting
- **Pull Request creation** is an opt-in output format with git provider auto-detection (GitHub, Bitbucket, GitLab) and safety-first defaults
- **Secret scanner** checks all user inputs for API keys, credentials, and connection strings before copying to clipboard
- **Input validation** catches bare Jira ticket keys, URL-only input without Atlassian MCP, and insufficient keywords for generation
- **Found-defect protocol** in every building/testing agent's prompt: a pre-existing bug that blocks the task gets fixed with real test coverage; low-hanging fruit inside the code already being changed gets fixed in passing and tested like the agent's own work; everything else is reported for the record's Found bugs section. Working around a bug and undeclared drive-by fixes are both named violations, and reviewers are told a declared fix is in scope - judge its correctness, not its presence
- **Spot-mutation testing** closes every Tester's method: break the two or three most load-bearing behaviors briefly, confirm the suite actually goes red, revert, and report. A test you cannot make fail is not a test. (Full mutation tooling like Stryker stays a repo mandate for the Verification instructions list - the prompt default is the free 80%)
- **Workflow-aware prompts** include upstream dependencies (each tagged with the producing agent's type, e.g. "Mapper (Researcher)", so a step knows the role behind each input), downstream consumers, and the full requirements in every agent's instructions
- **Persistent preferences** for default model, memory toggle, MCP settings, output format, repositories, and prompt library favorites carry across sessions automatically

### Team settings (share the shop)

**Export, Team settings** writes one `.json` with what a team agrees on: the Defaults (Model, Effort, Delivery), the section pins, the repo context paths, the memory and MCP switches, the telemetry collector (endpoint, service, tags), plus every saved workflow, agent preset, and custom prompt. Machine-local values never travel (repository and app paths, the telemetry user). A teammate imports it through **Import, From file**. The import is adopt-only: a setting is taken only while it still sits at the app default, a workflow only when no saved workflow shares its slug (the saved name made file-safe), an agent as an org preset that never replaces a personal one, a prompt only when its title is new. The confirm dialog lists exactly what will be adopted and added; nothing already set is changed. Commit the file to your team's fork and every new install starts from the same place.

## Things You Might Not Notice

- **New Workflow and section pins**: The small "New Workflow" link at the top of the sidebar (next to Expand All / Collapse All) clears the job (canvas, name, Requirements, Workflow Context) and resets every sidebar section that is not pinned. Each shop section header (Defaults, Repositories, Repo Context Paths, App and UI Context, MCP integrations, Memory and durable record, Run gates) carries a pin at its right: pinned sections survive New Workflow and keep what you enter; unpinned ones reset with each new workflow. Defaults and Repo Context Paths ship pinned, which reproduces the earlier behavior exactly; unpinned Defaults start each new workflow from the app defaults. The confirm dialog names what the pins keep; to reset a pinned section, unpin it and start a new workflow. Save or export your current workflow first if you want to keep it.
- **Collapsible sidebar with a curated first boot**: every sidebar section header is a click-to-fold toggle (Expand All / Collapse All at the top), and your choices persist across visits. The chevron beside the title, or the `[` key, folds the whole sidebar to a thin rail so the canvas and the prompt take the width; click the rail, press `[` again, or follow an Explain link to bring it back, and the rail state persists too. On a true first visit only Requirements and Presets start open - the two sections the Quick Start actually needs - and everything else waits politely behind a chevron. Programmatic reveals (like selecting a node) always re-open their section first.
- **Empty-canvas quick start**: a blank canvas shows the two-step path inline (paste requirements or a Jira URL, pick a preset) with links that open and scroll to the right sections. It disappears the moment nodes exist.
- **Auto-naming**: The workflow name is optional (the placeholder says so). Leave it blank and the slug derives from the first few meaningful words of your requirements - so two unnamed workflows no longer collide on `untitled.md`, and the memory and record paths update live as you type. An explicit name always wins; `untitled` only appears when you give it neither a name nor requirements, at which point it has earned it.
- **Generate feedback**: After auto-generating a workflow, a toast tells you how many agents were created so you know it worked.
- **Right-click context menu**: Right-click any node for quick access to Duplicate, Disconnect All, and Delete. On agent and task nodes it also offers **Add skeptic review** and **Add verification** (the one-click [review loops](#review-loops-skeptic--verifier-one-click)); on a parallel fork it offers Add Branch.
- **Empty prompt detection**: When you copy a prompt, the app warns if any agents have empty prompts (they won't know what to do).
- **Undo/Redo**: Toolbar buttons or `Ctrl+Z` / `Cmd+Z` to undo, `Ctrl+Shift+Z` / `Cmd+Shift+Z` to redo. Covers adding, deleting, connecting, disconnecting, and dragging nodes. 50-step history.
- **Workflow validation**: A health indicator in the toolbar shows a green check or amber warning count. Click it to see issues like disconnected nodes, empty prompts, or incomplete decision gates. Catches problems before you copy the prompt.
- **Workflow advisor**: The same review modal also lists non-blocking suggestions (a lightbulb group below the issues): a build step reaching the output with no review on the way (with a one-click Attach Skeptic fix), a fan-out whose branches are never synthesized, a solo agent shipping a PR, a read-and-analyze role holding write tools on its default template, an under-budgeted build step - and, once run reports have been ingested, telemetry-informed advice (gates that loop a lot, steps that hit their turn cap or failed). Suggestions never count toward the health badge and never block anything.
- **Token estimate**: The approximate token count of the generated prompt appears next to the Copy button so you can gauge cost and context usage.
- **Clone workflow**: Click **Clone** in the Workflow Management section to duplicate the current workflow under a new name. Useful for creating variants without losing the original.
- **Prompt Library search**: Type in the search box to filter prompts by title or description across all categories.
- **Keyboard shortcuts**: `1` `2` `3` for Select/Connect/Delete modes, `?` for help, `Delete` to remove selected, `Alt+Drag` to pan, `Ctrl+Z` to undo.
- **Zoom to fit**: Click **Fit** in the toolbar to auto-zoom so all nodes are visible.
- **Preset-specific placeholders**: When you pick a preset, the Requirements textarea updates with a template tailored to that workflow type (steps to reproduce for bugs, acceptance criteria for features, etc.).
- **Jira URL detection**: Paste a Jira URL instead of requirements and the app detects it, then asks you to pick a workflow type (Feature, Bug Fix, UI Design, Full Stack, Test Automation) since there aren't enough keywords to auto-generate.
- **Quick patterns**: The palette includes Fork (2/3/4) and Fan-Out shortcuts that scaffold parallel agent groups in one click.
- **Dark all the way down**: the app is dark, and it tells the browser so (`color-scheme: dark`), so the native pieces the page does not paint itself, scrollbars and select popups, come out dark too instead of the browser's light defaults. There is no theme toggle because there is nothing to toggle to.
- **Rendered while idle**: every text field shows its markdown rendered until you click into it or Tab to it, then shows the raw markdown for editing and renders again when you leave (the click-to-edit convention). The field itself never changes: what you type is what the agent reads. The Agent Prompt's **Preview full prompt** block renders the same way.
- **Expand editor**: every text field has a corner button, or `Cmd/Ctrl+E` while you are in it, that opens the field in a large editor with a live word and character count. Changes save as you type. It opens at the top unless you were mid-edit, in which case it opens where you were.
- **Tooltips on nearly everything**: hover any control for what it does and, where there is one, its keyboard shortcut. The help modal is the long form; the tooltips are the short form you actually read.
- **Idle fold**: when a watched run writes nothing for thirty minutes, the monitor folds to a dated card instead of pretending it is still watching something. "Show anyway" unfolds it; the next real write unfolds it for you.
- **Copy nudge**: when a run drifts from the memory protocol (ticks that match no task, a checklist nobody ticks, timestamps from the future), the monitor's health row hands you a paste-ready correction for the running session. You paste, the run recovers, nobody restarts anything.
- **Run picker**: with more than one run in the watched folder, the monitor follows the newest activity by default; pin a run from the Run menu to stay on it while others write.
- **Custom workflows**: Not limited to presets. Add any combination of nodes from the palette and wire them up however you want. The prompt generators handle the scaffolding.

## Save & Load

Workflows persist automatically. Your canvas is auto-saved on every change and restored on page refresh.

### Named Workflows
Click **Save** in the sidebar to save the current workflow by name. Saved workflows appear in a list. Click to load, click × to delete. Same-name saves overwrite the previous version. A save keeps everything the generated prompt depends on: the canvas, the requirements and plan, the repositories, the memory and record switches, and the sidebar context the workflow was built with (App & UI Context, verification paths and notes, rules and product doc paths, the clarify and approve switches), so loading it brings all of that back. A saved value that has something wins on load; an empty one never wipes what you have, so a workflow saved with no paths or notes leaves yours in place. Workflows saved before this carried the canvas, requirements, plan, repositories, and the memory and record switches; they load exactly as before. Importing someone else's file adopts their context (paths, notes, the App Under Test path and branch, UI notes) only where yours are empty, and never changes your access grant or switches.

### Export / Import
Click **Export .json** to download the workflow as a portable file. Click **Import** to load a `.json` file from a colleague or another browser - or an OpenSpec `schema.yaml` exported from here, for round-trip editing. All data stays local (localStorage). Nothing is sent to a server.

### Preferences
Your default model, memory toggle, output format tab, app source path/branch, and repositories are remembered automatically. No explicit save needed. Just change a setting and it persists across sessions.

## Agent API facade (window.awd)

An agent that reaches the designer's page builds and reads workflows through one documented surface: the global `window.awd`. Its `version` is the string `"1"`. Removing or renaming a method, or changing a return shape, moves the version. Every method is synchronous and wraps the app's own entry points, so the canvas, the sidebar, the generated prompt, and the autosave behave exactly as they do for a click.

| Method | Input | Returns |
|---|---|---|
| `listPresets()` | none | `[{ id, name, description }]` in sidebar order |
| `getWorkflow()` | none | the workflow JSON as `serializeWorkflow` builds it (what `setWorkflow` restores; the Export file wraps the same object in a format envelope) |
| `listNodes()` | none | `[{ id, type, label, x, y, config }]` |
| `listConnections()` | none | `[{ id, from, to, label, fromPort }]` |
| `generate(format)` | `prompt`, `subagent`, `teams`, `sdk`, or `claude` | the text Copy ships for that format (`""` with no nodes); the format tab and the state do not change |
| `explain(format)` | a format id | `[{ part, status, reason, snippet }]` |
| `validate()` | none | the Review warnings as `[{ type, msg }]` |
| `describe()` | none | the tool catalog: `[{ name, description, inputSchema }]` |
| `newWorkflow()` | none | the workflow summary (no confirm dialog) |
| `loadPreset(id)` | a preset id | the workflow summary (no confirm dialog) |
| `setWorkflow(json)` | an object as `getWorkflow()` returns it | the workflow summary |
| `addNode({ type, label, x, y, config })` | `type` from the node types; omitted x and y place it right of the rightmost node | the node summary with its new id |
| `updateNode(id, { label, config })` | a node id and a patch | the node summary |
| `deleteNode(id)` | a node id | the workflow summary |
| `connect(from, to, label)` | two node ids | the connection summary (an existing edge comes back unchanged) |
| `disconnect(from, to)` | two node ids | the workflow summary |
| `addEval(inputId)` | optional: the Input to anchor on, needed only when more than one Input has edges | the Eval Author node summary |
| `removeEval()` | none | the workflow summary |
| `attachVerifier(nodeId)` | a step id | `{ verifier, gate, routeBack }` node summaries |
| `attachSkeptic(nodeId)` | a step id | `{ skeptic, gate }` node summaries |
| `detachLoop(nodeId)` | a step id | the workflow summary |
| `setRequirements(text)` | text | the workflow summary |
| `setContext(text)` | text | the workflow summary |
| `setName(text)` | text | the workflow summary |
| `setOptions({ ... })` | any of exportFormat, memoryEnabled, durableRecord, consumeRecords, approvePlan, clarifyFirst, defaultModel, effort, verifyPaths, verifyNotes, telemetrySink (`otlp`, `mcp`, `both`), telemetryTool | the workflow summary |
| `undo()` | none | the workflow summary |
| `redo()` | none | the workflow summary |
| `batch(ops)` | `[{ tool, input }]`, where `tool` is a method name other than `batch`, `undo`, `redo`, `pushAgents`, `pushPrompts`, or `importTeamSettings` | one result per entry |
| `catalog()` | none | the vocabularies: node types with config defaults, agent types with default tools, models, tools, effort and depth levels, formats, writing styles, input sources, parallel strategies, delivery formats, branching, eval options, the option and source keys, presets |
| `autoWorkflow(text)` | optional requirement text; without it the Requirements box is used | the workflow summary (the Auto Workflow button: builds a canvas by intent, replacing the current one) |
| `setSources({ ... })` | any of repositories `[{ path, branch }]`, rulesPaths, productDocPaths, appSourcePath, appSourceBranch, appSourceAccess, uiContextNotes | the workflow summary |
| `listAgents()` | none | the Agent Library as `[{ id, name, source, pack, version, updated, config }]` |
| `listPrompts()` | none | the user-authored Prompt Library as `[{ id, title, desc, prompt, source }]` |
| `pushAgents({ pack, agents })` | an org pack name and `[{ name, config, version }]` | `{ pack, added, updated, skipped, ids }`, plus `coerced` for config keys the library filled or dropped |
| `pushPrompts(prompts)` | `[{ title, desc, prompt }]` | `{ added, skipped }` (an existing title is skipped, never overwritten) |
| `getTeamSettings()` | none | the team settings object the Export menu writes |
| `importTeamSettings(settings)` | a team settings object | `{ adopted, workflows, agents, prompts, summary }` |

The workflow summary is `{ name, slug, preset, nodes, connections, warnings }`: node and connection counts, and the Review warnings as `{ type, msg }`. Read methods return plain JSON copies, so changing a returned object never changes the canvas.

Every mutating call is one undo step. The toolbar Undo and Redo, Ctrl+Z, Ctrl+Shift+Z, and `awd.undo()`/`awd.redo()` all restore a facade step fully: the canvas and the sidebar fields the call changed (name, Requirements, Workflow Context, options). A call that changes nothing, such as `connect` on an edge that already exists, takes no undo step. A `batch` runs its entries in order as a single undo step; when an entry throws, the batch stops, nothing from it stays applied, and the error names the failing index and tool.

**Additions since the first release (the version stays `"1"`: nothing was removed or reshaped, and `describe()` lists what is there).** `catalog()` gives an agent every vocabulary it needs to build a workflow without reading the source. `autoWorkflow` and `setSources` reach the Auto Workflow button and the repository, context-path and App Under Test sections through the same handlers the sidebar uses. The two libraries are readable, and pushes follow the app's own namespace rules: `pushAgents` lands in the named org pack (a higher version updates, an equal or lower one is skipped), never in a user's own entries; `pushPrompts` never overwrites an existing title; `importTeamSettings` adopts only settings still at their defaults and adds only what is not here yet, exactly as the Import menu does, minus the confirm dialog. A storage failure part-way through an import leaves the library entries written before it and rolls the adopted settings back. Library pushes are persisted storage, not canvas state, so they are not undo steps and cannot run inside a `batch` (a batch rollback could not take them back); the settings an import adopts are one undo step. Path lists follow one rule everywhere: entries are trimmed, and a duplicate is an error. A reply carries `coerced: [{ key, requested, actual }]` when the app applied a value differently from the request (a trimmed or deduplicated path list, a migrated node config); the key is absent when nothing was changed, so earlier callers see the same shape.

Errors are `Error` instances whose message starts with `awd:` and names the method and the bad value (for example `awd: loadPreset: unknown preset id "nope" (one of feature, ...)`), so an agent can repair its call. A call that throws changes nothing.

WebMCP: at boot, when the browser offers WebMCP (`document.modelContext`, or `navigator.modelContext` as a fallback) with `registerTool`, every `describe()` entry is registered as a tool whose `execute(input)` runs the method and returns `{ content: [{ type: "text", text }] }` with the JSON result as text (`isError: true` and the message when the method throws). A context that offers only `provideContext` gets the same tools through it. Without either, nothing is registered. This reaches an agent inside a browser that offers WebMCP. An agent outside the browser reaches the facade through browser automation (for example a script that evaluates `window.awd.addNode(...)` in the page), or writes the workflow JSON that Import accepts. There is no server process.

## Testing

Open `tests.html` in any browser. That's it. Zero dependencies, zero build step. Tests load `index.html` in a hidden iframe and exercise everything: utilities, state management, persistence, memory protocol, all 5 prompt output generators, workflow generation, preset loading, format recommendations, input validation, the prompt library, and more. Green/red results render instantly.

**CLI runner**: `./run-tests.sh` runs headlessly via Chrome + Python 3. No npm, no Jest, no Webpack, no `node_modules` the size of a small moon. Use `--verbose` for failure details. Exit code 0 = all pass.

## Getting Started

Open `index.html` in any modern browser. Or deploy to GitHub Pages. There is no step three.

CLI test runner (`run-tests.sh`) needs Chrome/Chromium + Python 3. That's the entire dependency list.

## How the Prompts Work

Each output format generates workflow-aware prompts that include:

- **Role context** - what the agent is responsible for
- **Tool awareness** - which tools are available
- **Memory read** (when enabled) - check breadcrumbs, recover from compaction
- **Task methodology** - numbered steps with clear deliverables
- **Input dependencies** - output from upstream agents to review
- **Success gates** - downstream decision criteria baked into the agent prompt
- **Output format** - structured response guidance for the next step
- **Memory write** (when enabled) - persist progress, hand off via shared.md, write breadcrumb
- **Full requirements** - the complete story/ticket, never truncated

Agents know their place in the pipeline and produce output the next agent can act on immediately. No manual glue code, no copy-pasting between steps.

## License

MIT
