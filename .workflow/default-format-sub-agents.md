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
- 2026-12-05: the format advice banner points to Sub-Agents for almost every workflow (director: push people to Sub-Agents as much as possible; more than 4 agents is not a reason for Agent Teams, whose real benefit is that agents talk to each other). Before, a parallel block with 4 or more agents suggested Agent Teams, which was true for most presets with a parallel block; a 1-2 agent canvas was pointed to Claude.ai; Workflow was never suggested. Now: one or two agents with no parallel block get Workflow (one session can run it with full context); a parallel block with 12 or more agents gets Agent Teams, worded as a judgment (a team helps if the parallel steps must talk to each other); everything else gets Sub-Agents. A smaller canvas with a parallel block keeps Sub-Agents and adds the hint "If the parallel steps must talk to each other, try Agent Teams". A director on the Agent Teams tab with such a canvas reads "Keep Agent Teams only if the parallel steps must talk to each other" with a link back. Agent SDK and Claude.ai are never suggested. The advice stays one line (director: the strip must look good and must not wrap): each text is 110 characters or fewer, the strip cuts off with an ellipsis before it wraps, and the full reason (with the example of researchers who challenge each other's findings, and that a team does not help steps that must stay independent) is the strip's tooltip. The Agent Teams tab tooltip states the same reason, and the Workflow tab tooltip no longer names a product. Of the 24 presets: 1 gets Agent Teams (Changeset Risk Map, 15 agents), 1 gets Workflow (Record Sync, 2 agents), 22 get Sub-Agents, 6 of them with the hint. Verified: suite 2297 -> 2322 (14 tests for the advice, and 15 direct tests for small helpers that no test named before, added for coverage; no application code changed for those); a rendered check of the banner states at 1000 and 640 pixels shows one line each; a test proves the five generated formats are identical before and after the strip is drawn; all golden-hash guards pass unchanged, so no generated prompt moved. (by direct session)
