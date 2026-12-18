# Demo guides · Business Apps & Automation with Power Platform

*Trainer use only. One guide per demo, in the order of the course. Each demo is about 15 minutes. Session 2 has three labs in class (L2.1, L2.2 and L2.4, with L2.3 as optional) and three demos: L2.2 (instant flow) has no demo of its own, because it comes right after Block B (Condition and Switch) and reuses what D2.1 showed; D2.3 (adaptive cards) comes right after Block C and leads into Block D and the L2.4 approvals lab. "Show" is what you do on screen; "Say" is what you can read aloud, more or less word for word.*

| Demo | Session | Title | Before lab |
|---|---|---|---|
| D1.1 | 1 · 16 Dec | Tour of the maker portals | L1.1 |
| D1.2 | 1 · 16 Dec | Building a screen by hand | L1.2 |
| D2.1 | 2 · 18 Dec | Anatomy of a flow and its run history | L2.1 |
| D2.2 | 2 · 18 Dec | Expressions without fear | L2.3 (optional) |
| D2.3 | 2 · 18 Dec | Adaptive cards: ask in Teams and wait for the answer | L2.4 |
| D3.1 | 3 · 1 Feb | Gallery and form built by hand | L3.1 |
| D3.2 | 3 · 1 Feb | Filters, LookUp and containers | L3.2 |
| D4.1 | 4 · 2 Feb | An approval end to end | L4.1 |
| D4.2 | 4 · 2 Feb | From a button to a flow | L4.2 |
| D5.1 | 5 · 3 Feb | Try, Catch and Respond | L5.1 |
| D5.2 | 5 · 3 Feb | Publish, share and monitor *(extra, not in the deck)* | L5.2 |

**General tips.** Zoom the browser to 125% so the back row can read the formula bar. Keep a second browser profile signed in with a "colleague" account for the sharing demo. Rename every control you create during a demo: you are teaching the habit, not only the feature. When something fails live, do not hide it: open the error, read it aloud and fix it, because that is exactly what they will need to do on their own.

---

## D1.1 · Tour of the maker portals

**Screens for this demo (tested, Spanish UI):**

![make.powerapps.com home](images/D1.1_01_home.jpg)
![Environment picker](images/D1.1_02_environment_picker.jpg)

**Goal.** Before anyone builds anything, they know where things live: environments, apps, flows, data and connections.

**Prepare.** Signed in to `make.powerapps.com` in the course environment, with one app and one flow already created so the lists are not empty. A second tab with `make.powerautomate.com`.

**1 · The environment picker (2 min)**
Show: the environment name in the top right corner, open the picker.
Say: "The first thing I want you to look at is not in the middle of the screen, it is up here in the corner. This is the environment. Think of an environment as a separate container for apps, flows and data. Everything you build lives inside one environment and does not see what is in the others. Your company probably has a default one, where everybody can build, and some others for development and production. During the course we will all work in this one, so please check now that you see the same name I do."

**2 · The left menu (3 min)**
Show: Home, Create, Apps, Tables, Flows, Solutions, and under More, Connections.
Say: "On the left we have the whole platform in one menu. Apps is the list of apps you own or that were shared with you. Tables is Dataverse, the platform database; we will not use it in this course, but it is good to know it is here. Flows takes you to Power Automate. Solutions is how IT packages apps and flows to move them from test to production; we will come back to it on the last day. And Connections is something people forget: every time you connect to Excel, Outlook or Teams, a connection is stored here with your identity. If one day an app stops working because you changed your password, this is where you fix it."

**3 · Ways to start an app (4 min)**
Show: Home page, the options Start with data, Start with a page design / blank, templates, and the Copilot box if it is available.
Say: "There are several ways to start. You can describe the app to Copilot, you can start from data, you can start from a template, or you can start from a blank screen. In the first lab we start from data, because it gives you a working app in a couple of minutes and then we take it apart to understand it. In the second lab we start from blank, because that is how you learn what every piece does."

**4 · Power Automate side (4 min)**
Show: switch to the second tab. My flows, Create (automated, instant, scheduled), Templates, Approvals.
Say: "This is the other half of the course, Power Automate. Same environment picker, same idea. Under Create you can already see the three kinds of flow we will build on Friday: automated, which start when something happens; instant, which start when someone presses a button; and scheduled, which start at a given time. And here, Approvals, which is the inbox for every approval you send or receive. Today we only look; in February we build."

**5 · Close (2 min)**
Say: "So, three things to remember from this tour: check the environment, know that connections carry your identity, and remember that apps and flows live side by side. Now let's open OneDrive and generate our first app."

---

## D1.2 · Building a screen by hand

**Screens for this demo (tested, Spanish UI):**

![Screen built with containers](images/L1.2_03_request_screen_before_summary.jpg)
![Summary screen in preview](images/L1.2_04_summary_preview.jpg)

**Goal.** Show how a screen is built from containers and controls, and the central idea of Power Fx: formulas recalculate by themselves.

**Prepare.** A blank canvas app, phone format, already created and saved, so you do not wait for the studio to load. Close the welcome dialog.

**1 · Studio orientation (2 min)**
Show: tree view, canvas, formula bar with the property drop-down, properties pane.
Say: "This is Power Apps Studio. On the left you have the tree view, which is the list of everything on the screen. In the middle the canvas, which is what the user will see. On the right the properties of whatever is selected. And at the top the most important bar in the whole tool, the formula bar. On the left of the formula bar you choose a property, and on the right you write its value. If you have used Excel, you already know how this works: every property is like a cell, and a cell can contain a value or a formula."

**2 · Header in a horizontal container (3 min)**
Show: insert a Horizontal container, rename it `conHeader`, set Width `Parent.Width`, Height `80`, Fill dark blue. Insert a label inside, white text, "New vacation request", turn on Flexible width. Insert an Information icon inside.
Say: "Instead of dropping a label on the screen and moving it with the mouse, I put it inside a container. A container decides the position of its children for me. Watch what happens when I make the screen wider later: the title grows and the icon stays on the right. And notice I rename the container straight away. In a real app you will have fifty controls, and Label1, Label2, Label3 is how apps become impossible to maintain."

**3 · Form controls in a vertical container (4 min)**
Show: a vertical container below the header with a text input `txtReason`, a drop-down `drpType` with Items `["Vacation", "Personal", "Training"]`, two date pickers `dtpStart` and `dtpEnd`.
Say: "Now a vertical container for the form. Inside, the usual controls: a text input for the reason, a drop-down whose items I type as a small table in square brackets, and two date pickers. Nothing here is connected to data yet; today we design the experience, on Friday we store it."

**4 · A formula that recalculates by itself (3 min)**
Show: insert a label `lblDays` with Text `"Days: " & (DateDiff(dtpStart.SelectedDate, dtpEnd.SelectedDate, TimeUnit.Days) + 1)`. Play the app and change the end date.
Say: "This is the moment I want you to remember from today. I write the text of this label as a formula that uses the two dates. I do not write 'when the date changes, update the label'. I just say what the label is. Now look: I change the end date, and the number of days changes on its own. That is declarative logic, exactly like Excel: when a cell that you depend on changes, you recalculate. Almost everything in Power Apps works this way."

**5 · Validation without code (2 min)**
Show: Color of `lblDays`: `If(dtpEnd.SelectedDate < dtpStart.SelectedDate, Color.Red, Color.Black)`. Add a button with DisplayMode `If(IsBlank(txtReason.Text) || dtpEnd.SelectedDate < dtpStart.SelectedDate, DisplayMode.Disabled, DisplayMode.Edit)`.
Say: "And the same idea gives us validation. The colour of the label is a formula: red if the dates are the wrong way round. The button is enabled or disabled with a formula. I never write an error message, the screen simply does not let the user continue until the data make sense."

**6 · Close (1 min)**
Say: "In the lab you will build this screen, a second screen with a summary, navigation between them and a photo. Name your controls, use containers, and if something does not recalculate, check which property you wrote the formula in."

---

## D2.1 · Anatomy of a flow and its run history

**Screens for this demo (tested, Spanish UI):**

![Power Automate home](images/D2.1_01_pa_home.jpg)
![Three ways to create a flow](images/L2.1_01_create_three_types.jpg)
![Run history: inputs and outputs of a step](images/L2.3_04_run_loop_amount.jpg)

**Goal.** First contact with Power Automate: trigger, actions, dynamic content, a first expression, testing, and reading the run history.

**Prepare.** `make.powerautomate.com` in the course environment. A OneDrive folder `Demo/Receipts` and a PDF on the desktop ready to drag. Teams open in another tab.

**1 · Welcome back and the three ideas (2 min)**
Say: "On Tuesday the app was the protagonist. Today the protagonist is the process. A flow has three ingredients: a trigger, which decides when it runs; actions, which are the steps; and connections, which are the identities the actions use. And here is the detail that causes most surprises in companies: the flow runs with the connections of its owner, not with those of the person who caused it."

**2 · Create from blank (3 min)**
Show: Create, Automated cloud flow, trigger When a file is created (OneDrive for Business), folder `/Demo/Receipts`. Add Get file metadata with the File identifier.
Say: "I create an automated flow and choose the trigger: when a file is created in this folder. Then the first action: get the file's metadata. See this panel? That is dynamic content: everything the previous steps have produced. I click File identifier and I am passing the output of the trigger to the input of the action. That is how a flow is built, step by step, each one using what the previous ones produced."

**3 · A first expression (3 min)**
Show: Initialize variable `extension` with `toLower(last(split(outputs('Get_file_metadata')?['body/Name'], '.')))`.
Say: "Sometimes the value we need is not in the list, and we have to calculate it. That is an expression. I want the extension of the file: I split the name by the dot, take the last piece, and put it in lowercase. A warning: these expressions are not Power Fx, they are a different language with different function names. Concat instead of the ampersand, for example. The good news is that you will use the same ten functions again and again."

**4 · Test it (3 min)**
Show: Save, Test, Manually, drag the PDF into the OneDrive folder, wait.
Say: "Now I test. I click Test, Manually, and the flow waits for the event. I upload a PDF… and we wait. This is a good moment to tell you that many triggers are not instant: they check every so often. Up to a minute is normal. If after five minutes nothing happened, then we look for a problem."

**5 · Run history (3 min)**
Show: open the run, click each step, show inputs and outputs; then go to the flow's details page and show the 28-day history.
Say: "And this is the most useful screen in Power Automate. Every run is recorded with what went into each step and what came out. Click the trigger: here is the file. Click the variable: here is 'pdf'. When a colleague tells you 'the flow didn't work', you do not open the designer, you open the run history, find that run, and look for the first step that is red."

**6 · Close (1 min)**
Say: "In the lab you complete this flow with a condition, a log in Excel and a message in Teams. After the break, in Lab 2.2, you build an instant flow that you can run from your phone."

---

## D2.2 · Expressions without fear

**Screens for this demo (tested, Spanish UI):**

![Filter array, advanced mode](images/L2.3_03_filter_array_find_category.jpg)
![Expressions evaluated in the run](images/L2.3_06_run_html_table.jpg)

**Goal.** Show a scheduled flow with a filtered list, variables, a loop and how to read each iteration.

**Prepare.** `Expenses_demo.xlsx` and `ExpenseCategories_demo.xlsx` in OneDrive. A scheduled flow already created with the Recurrence trigger, so you start with the settings.

**1 · Recurrence done properly (2 min)**
Show: Recurrence, advanced options: time zone Madrid, weekdays Monday to Friday, at hour 8.
Say: "A scheduled flow is just a flow whose trigger is the clock. Two details make the difference between a flow that works and one that annoys everybody: the time zone, because otherwise it runs in UTC, an hour earlier than you think, and the days, because nobody wants the expense digest on Sunday."

**2 · Filter where the data is (3 min)**
Show: List rows present in a table, Filter Query `Status eq 'Submitted'`. Rename the action to `List expenses`.
Say: "I read the table, but I don't want all the rows, only the submitted ones. I could read everything and check each row in a loop, but it is much better to ask Excel for the right rows directly with this filter. Fewer rows, fewer loop iterations, faster flow. And I rename the action. You will see why in a minute: its name becomes part of every expression that uses it."

**3 · Variables before the loop (2 min)**
Show: Initialize variable `rows` (Array), `total` (Float), `alerts` (Integer), all before any loop.
Say: "Variables must be initialised at the top level of the flow, never inside a loop. Inside the loop we only change them, with Increment or Append."

**4 · The loop and one comparison (4 min)**
Show: Apply to each over `List expenses`; inside, Filter array on categories, Compose `Limit` and `Amount`, Condition Amount > Limit with Increment alerts.
Say: "For each expense, I find its category in the second table with Filter array, which is like a filter without a loop, take the limit with first(), and compare. If it is above the limit, I increase the counter of alerts. It is the same idea as a VLOOKUP in Excel, and in February you will write the same thing in Power Apps with LookUp; the language changes, the idea does not."

**5 · Read each iteration (3 min)**
Show: Test, Run flow. Open the run, expand the loop, use the arrows to move between iterations, show Amount, Limit and the Condition result for two or three expenses.
Say: "When a flow has a loop, the run history lets you move iteration by iteration. Here is expense number one: amount 85, limit 60, condition true. Next one: amount 30, condition false. If a line in the e-mail looks wrong, this is how you find out why."

**6 · Close (1 min)**
Say: "In the lab you finish this flow with an HTML table and a single e-mail, and only if there is something pending. No e-mail is better than an empty e-mail."

---

## D2.3 · Adaptive cards: ask in Teams and wait for the answer

**Goal.** Right after Block C. Show what an adaptive card is (a JSON that Teams renders), design it in the official designer, send it from a flow to someone in the audience, wait for their answer and use it. It sets up approvals: an approval is an adaptive card Microsoft has already built for us.

**Setup.** Open `https://adaptivecards.io/designer` with **Select host app = Microsoft Teams - Light**. Have the card JSON (code at the end of this demo) on the clipboard. Ask a volunteer in the audience for their e-mail: they will get the card in Teams. Keep Teams open in another tab.

**1 · What an adaptive card is (3 min).** *Show:* paste the JSON into the **Card Payload Editor**; click each element on the rendered card (`TextBlock`, `FactSet`, `Input.ChoiceSet`, `Input.Text`, `Action.Submit`); switch the host app to Outlook and back; drag in an **Image** or **Input.Date** and show the JSON change, then undo. *Say:* "An adaptive card is not an image or a Forms form: it is a JSON that describes what the card contains, and Teams, Outlook or whichever app decides how to draw it in its own style. Three kinds of pieces: elements that show things, inputs that people fill in, and actions, which are the buttons. Look at the `id` of each input, `answer` and `comment`: that is the name the answer will have in the flow. Nobody writes this JSON by hand: you design it here and copy it."

**2 · Send it from a flow (4 min).** *Show:* **Create > Instant cloud flow**, `D2.3 Missing receipt card`, **Manually trigger a flow**; add **Post adaptive card and wait for a response** (Teams), rename it `Ask about receipt`; Post as **Flow bot**, Post in **Chat with Flow bot**, Recipient the volunteer; paste the JSON in **Message**; **Update message** = `Thanks, Finance has your answer.`, **Should update card** = Yes. *Say:* "Post card just sends it and carries on; Post card and wait for a response stops the flow until somebody presses the button. Updating the message replaces the card with a text, so nobody answers twice. And inside the JSON I can use dynamic content with at-braces, just like in an e-mail."

**3 · Let the audience answer (3 min).** *Show:* save and test; the volunteer opens the Workflows (or Power Automate) chat in Teams; they press **Send** with nothing selected to see the required-field error; then choose **I lost it**, write a comment and send. *Say:* "The card validates the required field by itself, no logic in the flow. And our flow has been waiting all this time."

**4 · Use the answer (3 min).** *Show:* open the run, click `Ask about receipt` and show `data` (`answer`, `comment`) and `responder`; add **Post message in a chat or channel** to yourself with the appendix message; run it again. *Say:* "The answer arrives in data, under the same id we gave each input. From here it is just data: a Switch, an Excel row, a message to someone else. And responder tells me who answered without asking."

**5 · From card to approval (2 min).** *Show:* the card in the designer next to an empty **Start and wait for an approval**. *Say:* "This is great for open questions: surveys, confirmations, asking for missing data. But if I want a yes or no with history, reminders, several approvers and delivery by e-mail and mobile too, I do not need to design the card: that is what the Approvals connector does, and underneath it is an adaptive card Microsoft has already built. That is next, and it is your last lab."

**Code to copy.**

**Ask about receipt · Message (card JSON, also for the designer)**
```json
{
  "type": "AdaptiveCard",
  "$schema": "http://adaptivecards.io/schemas/adaptive-card.json",
  "version": "1.4",
  "body": [
    {
      "type": "TextBlock",
      "text": "Missing receipt",
      "weight": "Bolder",
      "size": "Large",
      "color": "Accent"
    },
    {
      "type": "TextBlock",
      "text": "Finance cannot find the receipt for this expense. Can you help us?",
      "wrap": true
    },
    {
      "type": "FactSet",
      "facts": [
        { "title": "Expense", "value": "EXP-0001" },
        { "title": "Description", "value": "Accommodation - Online" },
        { "title": "Amount", "value": "255,75 €" }
      ]
    },
    {
      "type": "Input.ChoiceSet",
      "id": "answer",
      "label": "What happened?",
      "isRequired": true,
      "errorMessage": "Choose an option",
      "style": "expanded",
      "choices": [
        { "title": "I will upload it today", "value": "Upload today" },
        { "title": "I lost it", "value": "Lost" },
        { "title": "This expense is not mine", "value": "Not mine" }
      ]
    },
    {
      "type": "Input.Text",
      "id": "comment",
      "label": "Comment",
      "placeholder": "Anything Finance should know",
      "isMultiline": true
    }
  ],
  "actions": [
    { "type": "Action.Submit", "title": "Send" }
  ]
}
```

To insert data from an earlier step, replace a value with dynamic content, for example `"value": "@{outputs('Get_expense')?['body/Amount']} €"`.

**Post message in a chat or channel · Message**
```
@{outputs('Ask_about_receipt')?['body/responder/displayName']} answered: @{outputs('Ask_about_receipt')?['body/data/answer']}. Comment: @{outputs('Ask_about_receipt')?['body/data/comment']}
```


---

## D3.1 · Gallery and form built by hand

**Screens for this demo (tested, Spanish UI):**

![Gallery on Excel](images/L3.1_02_gallery.jpg)
![Unlocked date card](images/L3.1_03_date_card_fixed.jpg)

**Goal.** Connect an Excel table and build the list–form pattern by hand, so they understand Items, Selected, Item and SubmitForm.

**Prepare.** `VacationRequests_demo.xlsx` in your OneDrive, closed in Excel. A blank phone app already created. Your own e-mail in two or three rows of the Requester column, so the filtered gallery is not empty.

**1 · Connect the table (2 min)**
Show: Data, Add data, OneDrive for Business, the workbook, tick `Requests`.
Say: "First we connect the data. Remember the rule from Wednesday: the Excel connector only sees tables, not ranges, and the file has to be in OneDrive or SharePoint. Notice also that I closed the workbook before connecting; if it is open in desktop Excel, the app can find it locked when it tries to write."

**2 · The gallery (3 min)**
Show: insert a vertical gallery, Items `Requests`, set Title and Subtitle with `ThisItem`. Then change Items to `SortByColumns(Filter(Requests, Requester = User().Email), "StartDate", SortOrder.Descending)`.
Say: "A gallery shows many records. Its Items property is the table to show, and inside the template ThisItem means the current row. Now I filter it so each person only sees their own requests, and I sort it so the newest comes first. And look at this yellow triangle. Let's read it together: it says this formula cannot be delegated. With Excel, Power Apps downloads the first five hundred rows and filters them on your device. With twenty rows you will never notice. With five thousand rows, the app would show incomplete data and would not tell you."

**3 · Prove the delegation limit (2 min)**
Show: Settings, General, Data row limit, set it to 5, go back to the gallery. Then put it back to 500.
Say: "Let me prove it. I set the limit to five rows. Now the gallery only works on the first five rows of the table, even though the formula has not changed. That is why, for real team apps with lots of data, we move to SharePoint or Dataverse, which filter on the server. I put it back to five hundred."

**4 · The form (4 min)**
Show: new screen, Edit form, DataSource `Requests`, Item `galRequests.Selected`. Unlock the Type card and replace the text input with a drop-down; set the card's Update to `drpType.Selected.Value`.
Say: "A form shows one record. Which one? The one in its Item property, and here I say: the one the user selected in the gallery. That single line is the link between the two screens. Now, Excel gives me every column as text, so the form gives me text boxes. I want a drop-down for the type, so I unlock the card, replace the control, and tell the card what to save with its Update property. A card is a small box with two jobs: show a value with Default, and save a value with Update."

**5 · Saving and the missing defaults (3 min)**
Show: tick icon with `SubmitForm(frmRequest)`, gallery OnSelect `EditForm(frmRequest); Navigate(scrForm)`, a plus icon with `NewForm(frmRequest); Navigate(scrForm)`. Then form OnSuccess with the Patch that sets RequestId and Status. Create a request and open Excel.
Say: "SubmitForm saves whatever the form contains. But Excel has no default values and no automatic numbering, so who sets the ID and the status? The app does. In OnSuccess, right after saving, I patch the record I just saved, which is in Self.LastSubmit, and add the ID and the status 'Pending'. Let me create one and open the workbook… and there it is, with its ID, its status and my e-mail."

**6 · Close (1 min)**
Say: "In the lab you build this same app, with date pickers and a delete button, and you will also change a record without a form, using Patch directly from the gallery."

---

## D3.2 · Filters, LookUp and containers

**Screens for this demo (tested, Spanish UI):**

![With / As / LookUp gallery](images/L3.2_02_gallery_lookup_policy.jpg)
![ForAll + Patch on a collection](images/L3.2_03_approve_selected_totals.jpg)

**Goal.** Show how to combine filters, read from a second table with LookUp, calculate totals, and make the screen responsive.

**Prepare.** A tablet app with Scale to fit off, connected to `Expenses` and `Categories`, with the root, filter and list containers already in place (Parts 2–3 of L3.2) so you start directly with formulas. A drop-down for category, one for status and the gallery already inserted.

**1 · Combined filters (4 min)**
Show: the gallery Items with `With`, the two `Filter` conditions with "All", and `Search`.
Say: "Users rarely filter by one thing. They want this category, this status, and a word in the description. The trick for 'All' is this: the condition is true if the drop-down says All, or if the column matches. The double bar means 'or'. And I use With to give a name, base, to the filtered table, so the rest of the formula is readable. Long formulas are fine if you can read them; write them in lines, like this."

**2 · LookUp against a second table (4 min)**
Show: in the template, a label with `If(Value(ThisItem.Amount, "en-US") > LookUp(Categories, Category = ThisItem.Category, Value(MaxAmount, "en-US")), "Above limit", "Within policy")`, coloured red or green.
Say: "Each category has a maximum amount in another table. LookUp goes to that table and brings back one value, the limit for this expense's category. Filter returns many rows, LookUp returns one. Now every expense tells us whether it is above the policy. And if I want a toggle that shows only the ones above the limit, I need the same LookUp inside the Filter, and there I use As to give a name to the expense. Otherwise, inside the LookUp, 'Category' would be ambiguous: is it the category of the expense or of the category table?"

**3 · Totals (2 min)**
Show: label with `CountRows(galExpenses.AllItems) & " claims · " & Text(Sum(galExpenses.AllItems, Value(Amount, "en-US")), "#,##0.00 €")`. Change a filter.
Say: "Totals are one formula over the gallery's AllItems. Change a filter and the total follows, for the same reason the days followed the dates on Wednesday."

**4 · Responsive in front of them (4 min)**
Show: Width of the filter container `If(App.Width < 700, Parent.Width, 300)`, Wrap on the body container. Play and resize the browser window from wide to narrow.
Say: "And now the part people like most. Scale to fit is off, so the app uses the real size of the window. I tell the filter panel: if the app is narrower than seven hundred pixels, take the whole width; otherwise, three hundred. The body container wraps. Watch: wide, the filters are on the left; I make the window narrow, like a phone, and the filters jump on top of the list. Same app, one formula."

**5 · Close (1 min)**
Say: "In the lab you will also build a review basket with a collection, which is a table that lives in memory while the app is open, and approve several expenses at once with ForAll and Patch."

---

## D4.1 · An approval end to end

**Goal.** The guided practice of the course outline: a file uploaded to SharePoint, approval from the manager, result notified in Teams.

**Prepare.** The course Teams team with folders `Pending demo`, `Approved demo`, `Rejected demo` in the channel Files. The flow already started with the trigger and Get file properties, so you begin with the approval. A PDF ready to upload. Teams open in another tab, signed in with the account you will use as approver.

**1 · Why a library and not e-mail (2 min)**
Say: "Today the typical approval is: I attach a PDF to an e-mail, my manager answers 'OK' three days later, and nobody can find that e-mail six months after. We want the folder to run the process: you drop the file, the manager decides from Teams, the file moves by itself and there is a record of who approved what and when."

**2 · The approval action (4 min)**
Show: Start and wait for an approval, type Approve/Reject – First to respond, Title with the file name, Assigned to your e-mail, Details in Markdown, Item link with Link to item.
Say: "The key action is Start and wait for an approval. I choose the type: first to respond, so one approver is enough. The title includes the file name, the details tell the approver who uploaded it, and the item link puts a button in the approval that opens the document. That is important: the approver should never have to go and look for the file."

**3 · Approve from Teams (3 min)**
Show: Test, Manually, upload the PDF to `Pending demo`. Go to Teams, open the Approvals app or the activity notification, add a comment and approve. Mention that the same approval also arrived by e-mail.
Say: "I upload the file… and in a moment the approval appears in Teams. It also arrived by e-mail with buttons, and in the Power Automate mobile app. The approver chooses where to answer. I write a comment and approve. Note that the flow was waiting all this time; an approval can wait up to thirty days."

**4 · Act on the outcome (4 min)**
Show: Condition on Outcome equals Approve; Move file to `Approved demo`; Post message in Teams with the expression `first(outputs('Start_and_wait_for_an_approval')?['body/responses'])?['comments']`. Show the run with the moved file and the message.
Say: "After the decision, a condition on the outcome. If approved, the file moves to Approved and the author receives a message in Teams with the approver's name and comments. And look at this first() in the expression. An approval can have several approvers, so its responses come as a list. With first() I take the only one, and I avoid that Power Automate adds a loop by itself."

**5 · Close (2 min)**
Say: "In the lab you build the whole thing, including the reject path and a log in Excel. If you do not have permissions in the SharePoint library, the lab tells you how to do it with OneDrive folders; the flow is exactly the same with a different trigger."

---

## D4.2 · From a button to a flow

**Goal.** Show the integration pattern: the app collects, the flow processes, with the Power Apps (V2) trigger and Run().

**Prepare.** The minimal app of L4.2 Part 1 already built (text input, drop-down, two date pickers, manager input, button, gallery), connected to `VacationRequests_demo.xlsx`.

**1 · Why not write directly from the app (2 min)**
Say: "Yesterday the app wrote directly to Excel, and that was fine. But imagine that sending a request must also notify the manager, send a confirmation e-mail, and maybe tomorrow update an HR system. If all that lives in the app, every change means republishing the app. If it lives in a flow, the app just says 'here is the request' and the flow does the rest, with its own run history."

**2 · Create the flow from the studio (4 min)**
Show: the Power Automate pane in Studio, Create new flow, from blank. Trigger When Power Apps calls a flow (V2). Add inputs: Reason, Type, StartDate, EndDate, Days, Manager.
Say: "I create the flow from inside the app, so it is already linked. The trigger is 'When Power Apps calls a flow', version two. Here I declare the parameters the flow expects, each with a name and a type. Six inputs. This is the contract between the app and the flow."

**3 · What the flow does (3 min)**
Show: Compose `RequestId`, Add a row into a table using the inputs, Requester with `triggerOutputs()?['headers/x-ms-user-email']`, Post message to the Manager, Send an email to the requester. Save.
Say: "The flow builds the ID, adds the row, notifies the manager in Teams and confirms to the employee by e-mail. And here a security detail: who is the requester? I do not ask the app. The trigger already tells me who called the flow, in this header. If the app sent the requester as a parameter, a clever user could send someone else's address."

**4 · Call it with Run() (3 min)**
Show: btnSend OnSelect with `'Submitvacationrequest-...'.Run(txtReason.Text, drpType.Selected.Value, Text(dtpStart.SelectedDate, "yyyy-mm-dd"), ...)`; let IntelliSense complete the flow name. Play, send a request.
Say: "In the button I type the name of the flow and dot Run, and IntelliSense shows me the parameters in the same order I declared them. Dates go as text in the same format we use in Excel. I play the app, send a request… and there is the Teams message, the e-mail, and the new row."

**5 · See it from the flow's side (2 min)**
Show: run history of the flow, open the trigger outputs.
Say: "And on the flow's side, the run shows the parameters exactly as the app sent them. One last warning that will save you time: if you change the inputs of the flow, remove it from the app and add it again, or the app will keep calling the old version."

---

## D5.1 · Try, Catch and Respond

**Goal.** A flow that returns a result to the app, with errors handled inside the flow and in the app.

**Prepare.** The certificate flow of L5.1 already built up to Create share link inside the `Try` scope, and the app with the gallery and PDF button. An approved request in the workbook.

**1 · From fire-and-forget to question and answer (2 min)**
Say: "Yesterday the app sent data and did not wait for anything. Today the app asks a question and waits for the answer: give me a PDF certificate for this request. The app cannot create PDFs, but a flow can, and then it returns the link."

**2 · Generate the PDF (3 min)**
Show: inside `Try`: Get a row, Compose with HTML, Create file .html, Convert file to PDF, Create file .pdf, Delete the .html, Create share link.
Say: "Inside this scope called Try I have everything that can fail. I read the request, I build a small HTML page with the data, I save it in OneDrive, I ask OneDrive to convert it to PDF, I save the PDF, I delete the temporary HTML and I create a view link. Nothing exotic: standard OneDrive actions."

**3 · Respond to the app (3 min)**
Show: Respond to a Power App or flow with outputs status, pdfurl, message. In the app, OnSelect with `Set(gblResult, ...Run(ThisItem.RequestId))` and `If(gblResult.status = "ok", Launch(gblResult.pdfurl), Notify(...))`. Run it.
Say: "With this Respond action the flow answers the app. I define three outputs: a status, the link and a message. On the app side, Run now returns a record, I save it in a variable, and if the status is OK I open the link. The app waits up to two minutes for the answer. Let's try… and here is the certificate."

**4 · The Catch scope (4 min)**
Show: add scope `Catch` after `Try`, Configure run after: has failed and has timed out only. Inside: Filter array over `result('Try')`, log row, Respond with status error and a friendly message, Terminate Failed. Then break Get a row on purpose (wrong key column), run from the app, show the friendly message, the log row and the failed run. Fix it.
Say: "Now let's be realistic: something will fail one day. Power Automate has no try-catch keyword, but scopes plus 'run after' do the same. This second scope only runs if the first one failed or timed out. Inside, I find which action failed, log it in Excel for IT, answer the app with a polite message, and terminate the run as failed so it is red in the history. Let me break the flow on purpose… The user sees 'we could not create the certificate', not a technical error, and IT has the exact failed action in the log."

**5 · The second level, IfError (2 min)**
Show: wrap the Run in IfError with a fallback record. Turn the flow off, press the button, show the message. Turn it back on.
Say: "And what if the flow cannot even answer, because it is turned off or the connection is lost? That is the second level, IfError around the Run in the app. You need both levels: Catch for errors inside the flow, IfError for when the flow is not there."

---

## D5.2 · Publish, share and monitor *(extra demo before L5.2)*

*Not in the deck: the agenda goes straight from Block B to the lab. If time allows, do this as a 10-minute live walkthrough at the start of L5.2; otherwise, use the steps while walking around the room.*

**Goal.** Show versions, the double permission (app and data) and Monitor before pairs do it themselves.

**Prepare.** A small app published once, and a second browser profile signed in as a colleague who has no access to your OneDrive file.

**1 · Save is not publish (3 min)**
Show: change the title, Save, Play from the apps list (old version). Publish, Play again. Details, Versions, show Restore.
Say: "Saving keeps your work, publishing decides what users run. I changed the title and saved, but if I open the app as a user, I still see the old one. Now I publish, and now they see it. And here, Versions, every save is kept. Restore does not delete anything, it copies an old version on top as a new one."

**2 · Two permissions (4 min)**
Show: Share the app with the colleague account. Open it in the second profile: data error. Share the Excel file in OneDrive with edit permission. Reload: it works.
Say: "This is the most common support call after go-live. I share the app with my colleague, she opens it, and she gets an error. The app is shared, the data are not. The Excel file has its own permissions, and the app never gives them away. I share the file, and now it works. In production, share both with a security group, never person by person, and never leave the data in someone's personal OneDrive."

**3 · Monitor (3 min)**
Show: Advanced tools, Monitor, use the app, point at a data call, its duration and the number of rows.
Say: "Finally, when a user says the app is slow, open Monitor. Every call to the data appears here, with how long it took and what came back. Most of the time the slowness is one big data call that you can filter or cache."
