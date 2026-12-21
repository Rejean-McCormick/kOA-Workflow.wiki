# Engine and Files

The engine in `src/engine.js` runs in the browser and Node.js. It consumes the catalog assembled by `src/data.js`. The engine itself has no storage or network layer.

## How readiness is calculated

Each decision has an ID unique inside its workflow. A step is ready when every ID listed in `needs` has accepted evidence. An empty list allows a start. The engine rejects duplicate IDs, cycles and references to missing steps. An imported history is replayed in sequence.

| Current status | Event | Effect |
| --- | --- | --- |
| Waiting | Last prerequisite accepted | The step becomes ready. |
| Ready | `block` | The hold note records what is missing. |
| On hold | `resume` | The correction returns the step to ready. |
| Ready | `accept` | The engine checks actor label, evidence note and explicit confirmation for guarded decisions. |
| Accepted | `reopen` | The step and recorded descendants lose their current status. Independent records survive. |

A new edition changes the design. The engine carries evidence forward only when the step and its prerequisite chain are unchanged. A custom title, trigger or outcome change resets the custom run. All terminal branches must finish. The original story order is a reading aid.

## Files you can exchange

| Format | Contains | Consumer |
| --- | --- | --- |
| `koa.workflow/1.0` | Workflow ID, configuration editions and recorded events | Studio session import or CLI replay |
| `koa.plan/1.0` | Resolved steps, dependencies, stages and used definitions | An AI assistant, developer or graph viewer |
| `koa.mosaic-links/1.0` | Native world, stage and task references with links to local decisions | Workshop navigation |

A session depends on its case and library version. Retain the matching project release alongside a saved run. For reproducibility, export the resolved plan too. The plan omits run notes but includes the full design for all roles.

## Selective invalidation

After accepting the furniture shipment at D16, reopen D13. The system clears D13, D15 and D16. It would also clear D17 and D18 if already accepted. D10 and D14 have no dependency on D13 and retain their evidence.

See [Simulation and recovery](Simulation-and-Recovery.md) for the exercise and [Command line](Command-Line.md) for automated replay.
