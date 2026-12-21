Run commands from the main repository root with Node.js 24. The core tools use built-in modules. Successful commands print their results to standard output. Redirect to a new filename to keep the result.

## Rehearse a role

`roles` lists the 100 role workflows with English and French labels. Look for `"starter": true` to find the twelve exercises in **12 to try first**. Use a full ID such as `W031` for a role workflow. The separate `list` command covers the 14 workshops and five starter recipes.

```sh
node tools/cli.js roles
node tools/cli.js rules W031
node tools/cli.js plan W031 R1 > W031-plan.json
node tools/cli.js session W031 R1 > W031-session.json
node tools/cli.js replay W031-session.json
```

The cabinet minister’s plan has seven steps with `R1`. After approval at `D05`, the web editor must withdraw the misleading homepage tile before publication at `D06`. Omit `R1` for the six-step baseline. A fresh session starts with only `D01` ready. Open the session through **Files → Open a saved session** to record decisions in Studio.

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

The matrix has 448 data rows for the 14 workshops plus its header. Use `roles` for the separate role catalogue. The Mosaic link index covers 13 native workshops. The build regenerates the self-contained HTML file. The check runs the tests and verifies JavaScript syntax.

See [[Engine and files|Engine-and-Files]] for data contracts and [[Mosaic integration|Mosaic-Integration]] for link examples.
