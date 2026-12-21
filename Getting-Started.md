# Getting Started

A truck is waiting for 24 library tables. Rémi has packed 23. In this first rehearsal, find out what lets him ship the last one.

## Open the studio

Download `kOA-Workflow-Studio.html` and open the saved file in a recent desktop browser with JavaScript enabled. It works offline. If you have only the source files, run `node tools/build.js kOA-Workflow-Studio.html` from the repository root with Node.js 24.

You play all the roles. Use fictional details throughout. The studio records simulated decisions locally and sends nothing to the workshop or library.

## Release the shipment

1. In **Studio**, choose **Switch workflow** and open **14 · Table 17 waits its turn**. Select **Read brief** to see the order, the people involved and the finish condition.
2. If you want to keep a previous furniture run, use **Files → Save session · JSON** first. **Try the shipping delay** replaces that run with a sample.
3. Choose **Try the shipping delay → Inspect D16**. Fourteen decisions are accepted. Under **Requires**, D10 covers the dock reservation and D14 covers the packing list. D15 is on hold.
4. Open **D15** and choose **Record correction**. Enter “The repaired table and finish sample are ready for Judith.” Select **Resume work**. D15 is now **Ready**.
5. Choose **Review & sign off**. Select **Use sample evidence**, check the confirmation for Judith and choose **Record evidence**.
6. D16 is now **Ready**. Review the slip for 24 distinct table numbers and repeat the sign-off as Rémi.

**Check your result.** The counter should read **16 / 18 accepted**. Claire still needs to accept the tables by room at D17. Anaïs closes the order at D18. Leave D17 open to try the recovery exercise.

## Keep a copy

Under **Files**, choose **Save session · JSON** to keep your notes, selections and history. Restore that file with **Open a saved session**. Browser storage can be cleared or unavailable. **Export workflow plan · JSON** gives a reviewer the design and evidence requirements without the run notes.

Continue with [Simulation and Recovery](Simulation-and-Recovery.md) or [Building a Workflow](Building-a-Workflow.md).

[Home](Home.md)
