# Building a Workflow

Use a reference case to test a small change, or create a custom workflow when you need different owners and dependencies. Save the current session under **Files** before experimenting. The browser keeps one slot per reference case and one shared slot for custom work.

## Add a checkpoint to a reference case

In **Studio**, open **Table 17 waits its turn**. This example starts with all five constraints off and no extra steps.

1. Under **Constraints**, enable **The camera is on loan**. If the edit affects completed work, review the reset list before confirming.
2. Find **R4** before **D13**. Maude must show that a spare camera captures the same edge and reference marks. Rémi can still pack the other tables at D14 once D12 is accepted.
3. Open **Layout**. The design grows from 18 to 19 steps and from 9 to 10 sign-offs. The handoff count stays at 17 because Maude owns both R4 and D13. Select her name to inspect the evidence Judith receives.

**Compare 32 versions** shows all combinations of the five constraints. Selecting a row applies it. To add your own check, use **Insert a pattern**, pick an owner and set **Insert before** to an original decision. The new step inherits the incoming requirements. The original decision waits for it. Manual additions appear under **Extra steps** and remain in every comparison until you remove them.

## Start a custom workflow

Choose **Create**. For a starting point, select **Fulfil a custom order**, enable **Independent second review** and choose **Generate draft**. Open each proposed step to tailor its owner, station, evidence and recovery.

To practise building a join yourself, choose **Create → Start from scratch**. Name the workflow “Weekend reading rooms.” Start when a group requests two rooms. Finish when both bookings cover the same time.

Use **Add step** and **Save step** for each row. Check the prerequisites every time. Each new step after the first has the previous step selected by default.

| Step | Pattern | Owner and station | Prerequisites | Required evidence |
| --- | --- | --- | --- | --- |
| L01 | M01 Capture a request | Amy at intake | None | Request number, date and time |
| L02 | M10 Reserve capacity | Jo at the east desk | L01 | East room reservation number and time |
| L03 | M10 Reserve capacity | Jay at the west desk | L01 only | West room reservation number and time |
| L04 | M30 Merge parallel work | Amy at intake | L02 and L03 | Both booking numbers match the requested time |

For L03, clear L02 and select L01. For L04, select both room bookings and **Require explicit sign-off**. Specify what the group may see and how Amy should handle conflicting times. Choose **Open in Studio**.

**Test the join.** Accept L01, put L02 on hold and complete L03. L04 should wait for L02. Record a correction at L02 and accept its evidence. L04 should now be ready.

Use **Edit workflow** to revise a custom run. Changing its title, starting condition or finish condition resets all current decisions. A step edit preserves evidence on unchanged independent branches.

[Getting Started](Getting-Started.md) · [Simulation and Recovery](Simulation-and-Recovery.md) · [Home](Home.md)
