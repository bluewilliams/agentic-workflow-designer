# Memory home: where workflow memory lives

Context: direct session, director-requested, so agents stop writing their memory under `~/.claude` (Claude Code asks before every such write, and a headless session refuses it) and a host can keep run memory in its own folder. Branch: main. Status: current. Repo: agentic-workflow-designer.

```awd:record
{"slug": "memory-home", "status": "current", "date": "2026-12-17", "files": ["index.html", "tests.html", "README.md", "TECHNICAL.md"], "verify": ["./run-tests.sh"], "superseded_by": null}
```

## Current behavior

- Workflow memory lives at `{memory home}/workflow-memory/{slug}/`. The memory home defaults to `~/.awd`, the designer's own folder (run reports and the outbox already live there). Before this change the path was fixed at `~/.claude/workflow-memory/{slug}/`.
- Page: a **Memory Home** text field under the memory toggle (placeholder `~/.awd`). The Memory path line under it shows the path the prompts use. A home that cannot be used shows a hint ("Not a home (~/...) or absolute path: the memory stays under ~/.awd.") and the prompts keep the default.
- A usable home is `~`, `~/...`, a POSIX absolute path, or a Windows drive path, with no backtick and no control character. A relative path is not: each agent would resolve it in its own repository and the memory would land in the work. `~user` is not either.
- The home is stored trimmed, without trailing separators (a root such as `/` or `C:\` keeps its own).
- It is a saved preference (`awd_prefs.memoryHome`, restored cleaned): it survives New Workflow and a reload. A team settings export carries it; an import adopts a usable home into a blank one, as for the other team settings.
- Agent API: `memoryHome` is an option. `setOptions` sets it as typing would (one undo step, the cleaned value reported in `coerced`) and refuses an unusable home with `awd: setOptions: memoryHome must be a home path (~ or ~/...), an absolute path (/... or C:\...), or "" for ~/.awd; got <value>`. `getOptions`, `catalog().options`, `describe()` and `exportPlan`/`loadPlan` carry it (as the prompts use it: a typed home that cannot be used reads as `""`, so an exported plan always loads again), and `manage({ options: { memoryHome } })` holds it (set back after a preset, a load, undo and the rest).
- Every prompt line that names the memory folder (the memory protocol, the kickoff seed, the record copy, the eval file, Explain) and the monitor's pick-once folder follow the home, because all of them read `getMemoryPath()`. The record protocol's "memory files are agent scratch state" line names the home's `workflow-memory/` folder.
- Memory off emits no memory text, whatever the home.

## Why and scope

Claude Code treats every write under `~/.claude` as a sensitive write: an interactive session asks for each one, and a headless session refuses it, so a run's memory and its record copy went missing whenever nobody was there to approve. Allow rules do not clear that check. The fix is to write somewhere else by default, and to let a host that keeps its own run state choose the folder.

Non-goals: the folder name below the home stays `workflow-memory` (the monitor's pick-once text and a host's feed use it); no migration of existing memory folders (they are scratch state for one run); the run reports and the outbox stay where they are.

## Approach and decisions

- One option for the home, not for the whole memory path: the folder below it stays `workflow-memory`, so the monitor needs no change and a director who watches the home's `workflow-memory` folder sees every run.
- A preference, not a workflow setting: where memory lives is a fact about the machine (or the team), like the telemetry endpoint, so a saved workflow opened elsewhere uses that machine's home.
- An unusable home falls back to the default instead of being emitted: a relative or broken path in every agent prompt would scatter the memory, and the hint says what is used instead. The agent API refuses it outright, because a caller can repair its call.
- `~/.awd` as the default: the designer already writes there, and Claude Code does not guard it.

## Verify

- Every generated output, before and after, for each of the 24 presets, with memory off, memory on, and memory with the record, in all five formats and Explain (720 outputs): 432 changed, and each is byte-identical to the old text once `~/.awd/workflow-memory/` is put back to `~/.claude/workflow-memory/` and the scratch-state line to `(under ~/.claude/)`. The 288 memory-off outputs did not change. No output names `.claude/workflow-memory`.
- Goldens recaptured only after that comparison: the golden tables changed for the keys with memory on, nothing else. The guards that count sidebar controls (39 -> 40), page inputs (28 -> 29) and preference keys (plus `memoryHome`) now count the one new setting.
- `./run-tests.sh`: 2388 -> 2401 (new suite "Memory home: where workflow memory lives"): the default path, a typed home in all five formats with the record copy and the monitor folder, memory off, trimming and roots and Windows paths, unusable homes with the hint, `setOptions` with `coerced` and `getOptions`, refusals that change nothing, undo, `manage` holding it, the saved preference (and its cleaned restore), team settings, and an export and load with a typed home that cannot be used.
- Content lint clean; no em or en dashes.

## History

- 2026-12-17: an independent review found that a typed home that cannot be used was exported as typed, and `loadPlan` then refused the plan; `getOptions` and `exportPlan` now give the home the prompts use (`memoryHomeSet`), and a restored preference is cleaned.
- 2026-12-17: created (by direct session).
