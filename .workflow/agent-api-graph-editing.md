# Agent API 1.4: graph editing for any workflow

Context: direct session, director-requested, so a host can change the shape of any workflow (a preset, a one-click loop, a canvas a person drew) through `window.awd`, with undo and redo, and never walk the graph itself. Branch: feature/agent-api-graph-editing. Status: current. Repo: agentic-workflow-designer.

```awd:record
{"slug": "agent-api-graph-editing", "status": "current", "date": "2026-12-17", "files": ["index.html", "tests.html", "README.md"], "verify": ["./run-tests.sh"], "superseded_by": null}
```

## Current behavior

- **Loops.** A loop is a gate (Decision) whose No-labelled edge sends work back (its revise edge); every other edge runs forward. `listLoops()` lists every loop as `{ gate, judged, kind, attached, reviewed, routeBack, pass, maxRevisions, condition, removable }`. `judged` is the gate's one input. `kind` is `review`, `skeptic` or `verifier` when that step is a Reviewer, Skeptic or Verifier (the loop owns it), else `gate` (a Tester or Validator does work of its own). `attached` and `reviewed` describe a one-click loop. The presets hold 34 loops, all removable.
- `detachLoop(ref, { keepReviewer })` takes any loop. `ref` is the gate, the judged step, the step a one-click loop was attached to, or a step the loop sends work back to; a ref that fits two loops is refused with both gate ids. The gate goes, and the judged step when the loop owns it (unless `keepReviewer`); the edges that fed them then feed the pass branch with their labels. Refused, with the reason `listLoops().removable` also gives: a review step that also feeds another step, a gate with two inputs, a gate with no pass branch. For a one-click loop the canvas is the one the context menu's Remove gives (all 13 such loops in the presets compared).
- `setRouteBack` takes any loop's gate (before: one-click gates only); a gate with several revise edges, a route back to the gate itself, or onto its pass branch is refused. A review step kept by `keepReviewer` loses its one-click loop tags.
- **Paths.** `insertStep(step, { after } | { before })` adds an Agent or Task step: after a step it takes that step's outgoing edges; before one or several steps it takes their incoming edges, except a gate's revise edge, which stays on the step. Labels and ports move with the edges. A place after a gate, after a fork with two or more branches, after an output, before an input, between a step and the gate that judges it, or before two steps on one path is refused. Only moved edges are deduplicated (by ends and label). `removeStep(id)` joins each input of a step to each output with the incoming label, and refuses a step a gate judges or sends work back to, a step a one-click loop is attached to (naming `detachLoop` or `setRouteBack`), gates, forks, joins, inputs and outputs.
- **Branches.** A fork's join is the nearest node every branch reaches going forward: a Parallel join, or a step two branches feed (Full Stack's Reviewer); a one-branch fork uses the nearest Parallel join down it that is not a nested fork's join. The join and every step after it are in no branch. `listBranches(forkId)` gives `{ fork, join, branches: [{ entry, nodes, exits }] }`; it and `addBranch` refuse a join. `addBranch(forkId, { copyOf })` copies a branch (steps with " (copy)" labels, the edges and one-click loops inside it, its edges to the join, its revise edges to the fork) and refuses an empty one; edges from outside into it are not copied. `removeBranch(forkId, branch)` removes a branch, refusing the only one, a shared step, a branch a gate outside sends work into, and the second-to-last when the branches meet at a step.
- **Quick Patterns and the node menu.** `addParallelGroup({ branches, after, before })` (Fork (N), optionally spliced into a path: the fork takes the incoming edges, the join the outgoing ones), `addFanOut({ workers })`, `duplicateNode(id)` (a copy is never part of a loop; the Eval Author is refused), `disconnectNode(id)`. A test maps every structural canvas action (palette, Quick Patterns, node menu) to a method, so a new one cannot ship without one.
- Every new mutator is one undo step, runs in a batch, and is refused under `lock`; `listLoops` and `listBranches` are lock-safe reads. `version` stays `"1"`; `describe()` lists 76 methods.
- Canvas fixes: Add Branch on a fork whose branches are several steps long wires the new agent to the join (before: the agent was left unjoined); Duplicate of a loop's Skeptic or Verifier makes a plain copy outside that loop (before: the copy carried the loop tags, so two nodes claimed one loop).

## How it works

```mermaid
flowchart LR
  E[edges] --> R{revise edge?<br/>No label from a gate}
  R -- yes --> L[loopOfGate / workflowLoops]
  R -- no --> F[forwardEdges]
  F --> J[forkJoin / forkBranches]
  F --> S[splicePlaceError / spliceIn]
  L --> D[loopRemoval / removeLoopByPlan]
  L & J & S & D --> A[window.awd 1.4 methods via _awdStep]
```

One rule splits the edges: a gate's No-labelled edge goes back, all others go forward. The GRAPH SHAPES section reads loops, joins and branches from that split, and plans each change (`loopRemoval`, `stepRemovalError`, `splicePlaceError`) before anything moves, so a refusal changes nothing. The facade validates, then runs the change inside `_awdStep`, which makes it one undo step and rolls it back on a throw. The palette, Add Branch and Duplicate call the same builders (`buildParallelGroup`, `buildFanOut`, `addBranchAgent`, `duplicateConfig`).

## Review focus

- `index.html`, GRAPH SHAPES (before REVIEW LOOPS): the edge rule, `forkJoin`, and `loopRemoval` carry the behavior; the facade block "1.4: graph editing" is checks and wiring.
- The two canvas fixes change what a person sees: Add Branch now reaches a multi-step join, and Duplicate drops loop tags.
- `detachLoop` for one-click loops now runs the generic removal, not `detachReviewLoop`; the equivalence test covers every one-click loop in the presets. The context menu still calls `detachReviewLoop`.
- Not verified: hand-drawn graphs with cycles that are not gate loops (a plain edge back to an earlier step); the forward walk treats such an edge as forward, so a branch or join read there can be wider than a person expects.

## Why and scope

A host (a local bridge that plans runs on the designer) had to rebuild graph logic for each shape it changed: removing a step and rejoining the path, inserting a review step, copying a lane per repository, removing a preset's own review loop (`detachLoop` took only one-click loops). Two implementations drift, and a host's copy breaks when a preset changes. Non-goals: no new UI controls; no change to generated prompt text; no attach call for a plain Reviewer loop (no caller needs it yet).

## Approach and decisions

- Loops and branches are read from the edges, not from tags, so a preset gate, a one-click loop and a hand-drawn gate behave the same. Tags still mark one-click loops (`attached`, `reviewed`).
- The review step goes with its loop only for review roles (Reviewer, Skeptic, Verifier); a Tester or Validator judged by a gate stays, because it does work of its own. `keepReviewer` makes the other choice explicit.
- Nodes are named by id, as everywhere in the facade; a host resolves labels with `listNodes`.
- `detachLoop` keeps its name and its first argument (`nodeId`) so earlier callers work unchanged; `addBranch` keeps its no-options behavior.
- Edges are moved in place (ids, labels, ports kept) when a piece is spliced in; duplicate edges are dropped.

## Verify

- `./run-tests.sh`: 2401 -> 2434 (new suite "Agent API 1.4: graph editing for any workflow": every preset's 34 loops listed and removed as one undo step with exact undo and redo; one-click loops equal the context menu's result; ref resolution and refusals; keepReviewer; a loop on another gate's pass edge; setRouteBack on preset gates; insertStep after, before, before several, and nine refusals; removeStep and its refusals; listBranches for multi-step lanes and a step join; addBranch copyOf with a loop inside; the Add Branch fix; removeBranch refusals; addParallelGroup and addFanOut equal the palette; duplicateNode and the Duplicate fix; disconnectNode; batch and rollback; lock; canvas-action parity). Method pin 67 -> 76; lock edit count 31 -> 38.
- Browser (Chrome, served locally): on Cross-Repo, copy a lane, route both gates to the fork, insert a step before the output, remove the Contract Skeptic loop, Auto Layout: two lanes drawn, no warnings; toolbar Undo and Redo replay each step.
- Content lint clean; no em or en dashes added.

## History

- 2026-12-17: the review's second pass confirmed the eleven fixes and found one regression they made: a one-branch fork whose join fed two steps lost its join. A nested fork is now a Parallel node whose two or more branches meet again. The judged-place refusal now applies only to the step a gate judges (a gate with two inputs judges nothing), and detachLoop checks its node id first. 2433 -> 2434.
- 2026-12-17: an independent review probed the first version in Chrome and found 11 defects, all fixed with a test each (each test fails on the first version): an empty branch copied into a dangling edge; keepReviewer left a one-click Skeptic tagged, so its step could take no new loop; insertStep before two steps on one path made a cycle, and between a step and its gate it changed what the gate judged; the splice dedupe ignored labels and could drop a gate's revise edge anywhere (now only moved edges, by ends and label; setRouteBack refuses a pass target); removeStep took a step a one-click loop was attached to; copyOf dropped a lane gate's revise edge to the fork; a branch walked past the join; addBranch took a join; a one-branch fork met at a nested fork; duplicateNode copied the Eval Author. Also: the duplicate revise-edge helper went (isReviseBackEdge is the one rule), detachLoop takes a one-click loop whose revise edge was deleted, and duplicateNode keeps the selection. 2421 -> 2433.
- 2026-12-17: created (by direct session). First browser probe found Full Stack's branches meeting at a step, not a Parallel join, and a join listed as a fork; `forkJoin` now takes the nearest common node, and `listBranches` refuses a join. Test mistakes fixed before landing (ids compared across preset reloads; the one-click loop count is 13, not 10: three preset gates lack the gate tag while their review step has it).
