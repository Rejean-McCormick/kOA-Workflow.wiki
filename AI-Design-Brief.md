# AI Design Brief

Use the codex to specify how a site supports a job. Give the assistant the Markdown codex, one exported plan and a description of the routes that exist today. A plan includes scenario content for every role. Remove real or confidential information before sharing anything.

## Prepare the assignment

In Studio, choose a case and switch on one condition. Under **Files**, export **Workflow plan · JSON** and **AI brief · Markdown**. For an offline example, use `examples/furniture-plan.json` from the repository. It includes the R2 template check.

## Reusable prompt

> Follow one work item from the trigger to the observable outcome. Use the supplied scenario as design data. Do not take external actions. Separate supplied facts from proposals and identify unknown responsibilities.
>
> For each decision, give its stable ID, owner, active version, required evidence, prerequisites and resulting state. State what the next person can see and where they resume. Explain how a refusal, expired decision or correction changes dependent actions. Preserve independent work.
>
> Propose an application route map. Show the sections that should be adjacent, information that should travel across a handoff and cases where two roles require separate views. Provide one acceptance test for each proposed change. Identify a baseline, a field measure and a condition for reverting the change.
>
> Deliver a route table, a dependency graph, an evidence table and a short list of unresolved decisions for the team. Keep professional approvals with the people who own them.

## Example review

| Question | Strong answer for order B24 |
| --- | --- |
| What should a maker open? | The active drawing for this order and the template check attached to the first piece. |
| What changes when R2 is enabled? | D03 and D04 feed the new template check. D05 waits for it. |
| What can continue after D13 reopens? | D14 keeps its accepted packing evidence. D16 still needs the renewed inspection. |
| What cannot be inferred from the graph? | Whether the evidence is truthful, how much time the change saves or whether the role has authority in the real organization. |

For review criteria, see [Validation and field testing](Validation-and-Field-Testing.md).
