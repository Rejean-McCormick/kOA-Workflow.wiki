# Command Line

Run commands from the main repository root with Node.js 24. The core tools use built-in modules. Successful commands print their results to standard output. Redirect to a new filename to keep the result.

## Inspect and compose

```sh
node tools/cli.js list
node tools/cli.js rules 14
node tools/cli.js session 14 R2 R4 > order-session.json
node tools/cli.js plan 14 R2 R4 > order-plan.json
```

Use **Files → Open a saved session** in Studio to load `order-session.json`. The plan is the resolved graph for analysis. This combination checks the printer and camera before their respective tasks. It has 20 steps.

## Generate a new design

```sh
node tools/cli.js draft learning private shift review > teaching-session.json
```

The five starter IDs are `delivery`, `publish`, `repair`, `learning` and `appeal`. Add any subset of `private`, `shift` and `review` to include a visibility check, a shift change or an independent review. Edit the proposed responsibilities in Studio.

## Inspect a rehearsal

```sh
node tools/cli.js replay examples/shipping-delay-session.json
```

Expect 14 accepted decisions. D15 is blocked and D16 waits. The ready list is empty because resuming the inspection requires an explicit correction.

## Rebuild the catalogue

```sh
node tools/cli.js matrix > variants.csv
node tools/cli.js mosaic > mosaic-links.json
npm run build
npm run check
```

The matrix has 448 data rows plus its header. The Mosaic link index covers 13 native workshops. The build regenerates the self-contained HTML file. The check runs the tests and verifies JavaScript syntax.

See [Engine and files](Engine-and-Files.md) for data contracts and [Mosaic integration](Mosaic-Integration.md) for link examples.
