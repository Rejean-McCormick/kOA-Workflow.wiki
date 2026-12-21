# kOA-Workflow

**Where should the next person land when a piece of work changes hands?**

kOA-Workflow brings together the *Workflow Codex* field guide and the offline Workflow Studio simulator. Follow one work item through a set of applications. Decide who can move it, what travels with it and how someone resumes after an interruption.

## First rehearsal

Open the saved `kOA-Workflow-Studio.html` file and choose **Try the shipping delay**. The truck has arrived for 24 tables. One needs reinspection. Trace the three conditions for releasing the shipment and then reopen the repair.

```mermaid
flowchart TD
  A["D12 · Hold table 17"] --> B["D13 · Repair"]
  A --> C["D14 · Pack the other 23"]
  B --> D["D15 · Reinspect"]
  E["D10 · Book the dock"] --> F["D16 · Release shipment"]
  C --> F
  D --> F
  F --> G["D17 · Confirm room assignments"]
```

The packing list and dock reservation remain usable while the repair is under review. Follow [Getting started](Getting-Started.md) to try it.

## Choose a path

- [Getting started](Getting-Started.md) — Try a two-minute exercise
- [Case library](Case-Library.md) — Find an example from another sector
- [Simulation and recovery](Simulation-and-Recovery.md) — Test holds, corrections and version changes
- [Building a workflow](Building-a-Workflow.md) — Compose a new graph
- [Designing workstations](Designing-Workstations.md) — Rearrange the sections of an application
- [Pattern library](Pattern-Library.md) — Choose a reusable transition
- [AI design brief](AI-Design-Brief.md) — Give an AI a design assignment
- [Engine and files](Engine-and-Files.md) — Inspect the dependency model
- [Command line](Command-Line.md) — Generate, inspect or replay a JSON file
- [Mosaic integration](Mosaic-Integration.md) — Connect to existing workshop IDs
- [Validation and field testing](Validation-and-Field-Testing.md) — Review a proposed workflow with its users

## Scope

The library contains 14 stories and 448 combinations of conditions. The simulator records a facilitator’s choices and illustrates dependencies. Use fictional data. The outcomes, confirmations and access boundaries require human review before implementation in a live service.
