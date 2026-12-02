# Sub-Agents is the default prompt format

Context: direct session, director-requested. Branch: main. Status: current. Repo: agentic-workflow-designer.

```awd:record
{"slug": "default-format-sub-agents", "status": "current", "date": "2026-12-02", "files": ["index.html", "tests.html", "TECHNICAL.md"], "verify": ["./run-tests.sh"], "superseded_by": null}
```

## Current behavior

A first visit opens on the Sub-Agents tab: each step runs as its own sub-agent with a fresh context. Before this change a first visit opened on Workflow (one session plays every role). The tab a person picks is still saved in their preferences and still wins on the next visit, so a browser that already used the designer keeps the tab it last showed until the person clicks another one. The tab tooltips and the help text agree with the default: Sub-Agents says it is the default, and Workflow says it is the simplest and best for a short workflow.

## How it works

```mermaid
flowchart LR
  B[App starts] --> P{Saved preferences?}
  P -->|No| S[Sub-Agents tab]
  P -->|Yes| L[The saved tab]
```

The default is one value in the initial `state` (`exportFormat: 'subagent'`) and the `active` class on the Sub-Agents tab in the markup. `restorePrefs` applies a saved `exportFormat` on top, as before. No generator changed: every format produces the same text as before.

## Why and scope

The director asked for Sub-Agents as the default. Scope: the initial value, the active tab in the markup, two tab tooltips, one help paragraph, TECHNICAL.md, tests. Non-goals: no change to any generated prompt; no migration of saved preferences (a saved Workflow choice cannot be told apart from an untouched default, so overriding it would also override deliberate choices).

## Verify

- `./run-tests.sh`: 2223 -> 2225 (the shipped markup and initial state start on Sub-Agents with exactly one active tab; a saved choice still wins; the two tooltips agree with the default).
- Fresh load in headless Chrome with no saved preferences: `state.exportFormat` is `subagent`, the Sub-Agents tab is the one active tab, and the prompt on screen is the Sub-Agents prompt.
- All golden-hash guards pass unchanged, so no generated prompt moved.

## History

- 2026-12-02: created (by direct session).
