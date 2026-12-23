<!-- koa-wiki-source-review-20261223:begin -->
> **Source review — 23 December 2026.** The 21 December owner reconciliation and the current manifest identify 1.2.1; the existing wiki already references this version in its footer.
>
> **Version/scope: ** 1.2.1 (consolidated local snapshot). See [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23) for sources, limitations and dated evidence.
<!-- koa-wiki-source-review-20261223:end -->

**Where should the next person land when a piece of work changes hands?**

kOA-Workflow brings together the *Workflow Codex* field guide and the offline Workflow Studio simulator. Follow one work item through a set of applications. Decide who can move it, what travels with it and how someone resumes after an interruption.

## Start with a role

Open the saved `kOA-Workflow-Studio.html` file. **100 roles** offers 100 short workflows across ten sectors. Choose **12 to try first** or search for a role in English or French. **Index français** switches the directory to French. The detailed simulations run in English.

Try **W031 · Cabinet minister**. A homepage claims a Saturday service is available everywhere, but only two regions qualify. Choose **Brief → Rehearse the interruption** to see what the web editor must check before publishing. [[Getting started|Getting-Started]] walks through the decisions.

For a printable companion, open `kOA-Workflow-100.pdf` at the project root. See `docs/roles.md` for the selection criteria and `docs/koali-roles.md` for the links to the Koali workshops.

## Try a longer workshop

Choose **100 roles → 14 workshops → 14 · Table 17 waits its turn**, then **Try the shipping delay**. The truck has arrived for 24 tables. One needs reinspection. Trace the three conditions for releasing the shipment and then reopen the repair.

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

The packing list and dock reservation remain usable while the repair is under review. Follow [[Getting started|Getting-Started]] to try it.

## Choose a path

- [[Getting started|Getting-Started]] — Try a two-minute exercise
- [[Case library|Case-Library]] — Find an example from another sector
- [[Simulation and recovery|Simulation-and-Recovery]] — Test holds, corrections and version changes
- [[Building a workflow|Building-a-Workflow]] — Compose a new graph
- [[Designing workstations|Designing-Workstations]] — Rearrange the sections of an application
- [[Pattern library|Pattern-Library]] — Choose a reusable transition
- [[AI design brief|AI-Design-Brief]] — Give an AI a design assignment
- [[Engine and files|Engine-and-Files]] — Inspect the dependency model
- [[Command line|Command-Line]] — Generate, inspect or replay a JSON file
- [[Mosaic integration|Mosaic-Integration]] — Connect to existing workshop IDs
- [[Validation and field testing|Validation-and-Field-Testing]] — Review a proposed workflow with its users

## Scope

Each role workflow has one optional interruption. The 14 longer workshops have 448 combinations of conditions across their stories. The simulator records a facilitator’s choices and illustrates dependencies. Use fictional data. The outcomes, confirmations and access boundaries require human review before implementation in a live service.
