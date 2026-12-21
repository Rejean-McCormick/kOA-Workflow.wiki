# Simulation and Recovery

What happens to a signed shipment if someone spots a problem in the repair photos? Use the run from [Getting Started](Getting-Started.md) with D16 accepted and D17 still ready.

## Reopen the repair

1. In **Studio**, select **D13**, Maude’s repair record. Expand **Result and visibility** to see what Judith received.
2. Choose **Reopen this decision**. Check **Evidence or holds to reset**. You should see D13, D15 and D16.
3. Enter “The second photo shows the opposite edge of table 17.” Choose **Reopen decision**.
4. Open **History**. The latest entry lists the decisions that lost their current evidence. Earlier notes remain available.

| Decision | Expected state | Reason |
| --- | --- | --- |
| D10 and D14 | Accepted | The dock reservation and the 23 packed tables are independent of the repair photo. |
| D13 | Ready | Maude can submit a corrected comparison. |
| D15 | Waiting | Judith needs Maude’s new evidence before reinspection. |
| D16 | Waiting | Rémi needs Judith’s new release along with D10 and D14. |

The count falls from 16 to 13 accepted. If you already accepted D17 or D18, those decisions also reset because they depend on D16.

## Recover and finish

Choose **Return to Studio**. On D13, select **Record evidence** and describe how both photos show the same edge and reference marks. Sign off again at D15 and D16. At D17, check the 16 main hall tables and the 8 mezzanine tables by number. Complete D18 after confirming all issues are resolved.

## Choose the right action

| Situation | Action |
| --- | --- |
| A ready step lacks evidence | Choose **Put on hold** and record what is missing. Other ready branches can proceed. |
| The missing item arrives | Choose **Record correction**, describe the fix and select **Resume work**. The step still needs evidence for acceptance. |
| An accepted decision needs another review | Choose **Reopen this decision**. Review the reset list before confirming. |
| You want a clean run of the current design | Export the session first. **History → Restart run** clears the run history and keeps the current composition. |

For a group exercise, open **History → Stress tests**. Ask the team what should happen if tables 16 and 17 trade rooms while both counts stay correct. Expand the prompt to compare answers. These prompts leave the run unchanged.

[Building a Workflow](Building-a-Workflow.md) · [Home](Home.md)
