# Test report · labs and demos

*Trainer use only. Tested on 14 December 2026 in a Microsoft 365 tenant with Power Apps and Power Automate in Spanish (account and environment of the training provider), using copies of the workbooks in `DATA/` in OneDrive for Business.*

## Summary

| Lab | Status | Notes |
|---|---|---|
| L1.1 First app generated from Excel | Tested | The generator now builds **one** screen (`MainScreen1`, `RecordsGallery1`, `Form1`). Lab rewritten for it. `Value(x, "en-US")` needed for amounts. |
| L1.2 Canvas app from scratch | Mostly tested | Containers, drop-down, date pickers, `DateDiff`, validation with `Color`/`DisplayMode`, navigation and cross-screen references work. Not tested: toggle, *Add picture*, info pop-up. |
| L2.1 Automated flow: receipts inbox | Not run end to end | Create page captured. The OneDrive trigger, file metadata expressions, Move or rename and Teams actions were not executed. In a Spanish UI, check the internal name of *Get file metadata* in the expressions. |
| L2.2 Instant flow: inputs, Switch, mobile | Not tested (new, 16 Dec) | Written for the new Session 2. Check before Friday: drop-down text input, the internal names of the inputs in `triggerBody()`, the boolean `true` in the condition, and running it from the mobile app. |
| L2.3 Scheduled flow | Core tested | List rows with OData filter (14 rows), Filter array in advanced mode, `float()` composes, Append to array with `@{...}` text, Create HTML table and subject expression all ran without errors. Not tested: the condition with *Increment variable* and *Send an email (V2)*. |
| L3.1 Vacation requests on Excel | Mostly tested | Gallery filtered by `User().Email`, unlocked date cards, `Text(..., "yyyy-mm-dd")` on update, `OnSuccess` + `Patch` with `RequestId`/`Pending`. A new row was written to the workbook. Not tested: delete, cancel with `Patch` from the gallery. |
| L3.2 Expense tracker | Core tested | `With` + `Search` + `As` + `LookUp` on a second table, policy label, `ClearCollect` + `ForAll(... As sel, Patch(...))`, `Sum` on a collection. Not tested: responsive resize at 700 px, toggle and check box controls, `App.OnStart`. |
| L4.1 Document approval | Not tested | Approvals need the environment to have the Approvals solution provisioned. Run it once before class. |
| L4.2 Call a flow from Power Apps | Not tested | Check the name Power Apps gives the flow when you add it (`'Submitvacationrequest-JL'` in the lab is the expected pattern, without spaces). |
| L5.1 Flow returns a PDF | Not tested | Check *Convert file* (OneDrive) to PDF and the *Respond to a Power App or flow* outputs before class. |
| L5.2 Publish, share, governance | Not tested | Mostly UI tour. |

## Findings applied to the labs

1. **Decimal text and the browser language.** In a Spanish browser `Value("302.94")` returns `30294`. Every `Value()` on text amounts now has the language: `Value(x, "en-US")`.
2. **Formula separators.** A Spanish studio uses `;` and `;;`. The screenshots show that; the text keeps the English separators.
3. **Excel Online (Business).** In Studio, add data by searching *Excel Online (Business)*, not *OneDrive for Business*. If the connection is shown as invalid, add a new one from the `...` menu.
4. **Empty edit form.** On an Excel source a new form may have no fields: *Edit fields > Add field*.
5. **Unlocked cards.** After deleting the text input of a card, set the `ErrorMessage` label's **Y** to the new control: `dtpStart.Y + dtpStart.Height`.
6. **Play, not F5.** F5 reloads the browser tab. Use the Play button.
7. **Power Automate, new designer.** Rename an action by clicking its title, typing and pressing **Tab**. In the *fx* editor a long expression can show a false error; retype the last `)`.
8. **Excel dates in flows.** Set *DateTime Format = ISO 8601* in *List rows present in a table*.

## Before each session

Run the labs of that session once in the course environment with a participant account. Before Friday 18 December, run L2.1 and L2.2 end to end (they are the untested labs of Session 2). Sessions 4 and 5 (approvals, Power Apps calling flows, PDF) are still to be tested.

**Course order (changed on 16 December).** Session 2 (Fri 18 Dec) is now Power Automate cloud flows (L2.1–L2.3); the remaining Power Apps content (data, Power Fx, responsive design) is Session 3 (Mon 1 Feb, L3.1–L3.2). Sessions 4 and 5 are unchanged.
