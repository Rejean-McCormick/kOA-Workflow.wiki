# Mosaic Integration

Studio can open a Mosaic workshop, stage or decision from a URL fragment. The repository includes a link index and an offline simulator. **Connecting a live Mosaic page, exchanging status and assigning real work are still pending.**

## Find the shared stage

Use `examples/mosaic-links.json` to look up a world by `world_key` and a checkpoint by `key`. Each checkpoint lists native task IDs and workshop decisions separately. A decision ID such as `D11` is local to its world.

The index covers 13 worlds, 70 stages, 153 native tasks and 152 original decisions. The furniture pilot has no Mosaic counterpart. The index records the source revision and uses the format `koa.mosaic-links/1.0`.

## Trace a road inspection

In `ksm-roadworks`, stage `T4` is **Inspection before reopening**. Its three native tasks share the stage with three decisions. The last column suggests relationships for review. The index groups the records by stage.

| Native task ID | Task | Suggested decision context |
| --- | --- | --- |
| `ksm-roadworks-t4-task-01` | Review completion evidence | Luc opens the issue at `D10` and checks the replacement evidence at `D11`. |
| `ksm-roadworks-t4-task-02` | Verify section conformity | Luc compares the evidence to plan P2 before clearing the issue at `D11`. |
| `ksm-roadworks-t4-task-03` | Request a reopening decision | Luc requests the decision at `D11`. Joëlle forwards the authorization at `D12`. |

One decision can draw on several tasks. Never pair the two arrays by position. When a task has no reviewed decision link, offer the stage link and let the reader choose.

## Try the links locally

From the repository root, run these commands to build the standalone file, print the link index and inspect the design with the camera-clock check enabled.

```sh
node tools/build.js kOA-Workflow-Studio.html
node tools/cli.js mosaic
node tools/cli.js plan ksm-roadworks R5
```

Resolve each `href` against the folder containing the HTML file. Loading a link selects a decision in the browser’s saved rehearsal, or opens a fresh one if needed.

| Address | Expected result |
| --- | --- |
| `kOA-Workflow-Studio.html#ksm-roadworks/T4` | Opens the first original decision in T4, Luc’s `D10`. |
| `kOA-Workflow-Studio.html#ksm-roadworks/D12` | Opens Joëlle’s `D12`. In a fresh run it waits for `D11`. |

The plan command prints a separate design. To reproduce it in Studio, enable **The camera clock runs fast**. Verify that the sequence becomes `D10` → `R5` → `D11` → `D12`. The native task IDs stay unchanged. The street still awaits Nadia’s on-site confirmation at `D13`.

## Before wiring up a site

- Verify the pinned source revision and task IDs against the Mosaic version you intend to use. Flag missing IDs for review.
- Pass only the world and target in the link. Keep evidence and personal details in the system responsible for them.
- For a future graph view, read `steps` and `edges` from an exported `koa.plan/1.0`. A saved `koa.workflow/1.0` session carries rehearsal history.
- Before any real handoff, define who can assign work, how the recipient acknowledges it and what the audience may see. Opening a link changes no decision status.

[Case library](Case-Library.md) · [Designing workstations](Designing-Workstations.md) · [Home](Home.md)
