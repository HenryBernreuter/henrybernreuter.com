---
date: 2026-12-14
layout: post
title: "Turn a SharePoint Form into Jira Tickets with Power Automate"
subtitle: "Someone fills out a form, a Jira ticket appears, and the ticket number lands back on the form. Here's the full build, click by click."
description: A detailed step-by-step guide to rebuilding a SharePoint form so every submission automatically creates a Jira ticket, using a Microsoft Lists form, the Power Automate Jira connector, and a write-back of the ticket key.
image: /assets/img/sharepoint-form-to-jira-hero.png
optimized_image: /assets/img/sharepoint-form-to-jira-hero.png
category: tutorial
tags:
  - sharepoint
  - jira
  - power-automate
  - microsoft-365
  - microsoft-lists
  - automation
toc: true
author: henry
---

Maria in accounting has a problem. Her laptop won't connect to the VPN, so she opens the IT request form on SharePoint, types "VPN keeps dropping," picks "High," and hits submit.

Then nothing happens. The form saves a row in a list that someone checks "every morning, mostly." On the IT side, the real work lives in Jira, so somebody has to copy Maria's request over by hand. Sometimes that's on Tuesday, and sometimes the request gets forgotten.

This post rebuilds that form so the copying does itself. Maria submits, and about a minute later ticket **IT-482** exists in Jira with her summary, description, priority, and a link back to the original request. The ticket number is also written back onto her SharePoint row, so anyone looking at the list can see exactly where it went.

We'll use three Microsoft and Atlassian pieces that most companies already have:

- **A SharePoint list** (Microsoft Lists) holds the form and its data.
- **Power Automate** watches the list and runs the steps.
- **The Jira connector** in Power Automate creates the ticket.

No servers, no code to host. You will write one or two small expressions, and I'll give you those.

---

## How It Works: A Mail Slot and a Courier

Here's the picture to keep in your head:

1. **The form is a mail slot.** People drop requests in. Each submission becomes a new row (an "item") in a SharePoint list.
2. **Power Automate is the courier.** It checks the slot about once a minute. When a new item shows up, it picks it up.
3. **The courier delivers to Jira.** It fills out a Jira ticket using the item's fields.
4. **The courier brings back a receipt.** Jira returns the new ticket key (like `IT-482`), and the flow writes it onto the original SharePoint item.
5. **If delivery fails, someone hears about it.** The flow marks the item as failed and emails the owner, so a request never vanishes quietly.

Steps 4 and 5 are the parts most tutorials skip. They're also the parts that make people trust the system.

---

## Step 0: What You Need Before You Start

Check these first. Nearly every stalled build traces back to something on this list.

**1. A Power Automate license that covers Premium connectors.** Microsoft lists the Jira connector as **Premium** in Power Automate. The basic Power Automate rights that come with most Microsoft 365 plans only cover Standard connectors. The person who owns the flow needs a Premium license, such as Power Automate Premium. Ask your Microsoft 365 admin what your organization already has before you buy anything.

**2. A Jira Cloud site and a project to receive tickets.** You need its web address (for example `https://yourcompany.atlassian.net`) and the **project key** (the short prefix on ticket numbers, like `IT` in `IT-482`).

**3. A Jira account that can create issues in that project.** Tickets will be created *as* this account. I recommend a dedicated, licensed user such as `jira-automation@yourcompany.com` rather than your personal login, so the integration doesn't break when you change roles or go on vacation.

**4. Owner or member rights on the SharePoint site** where the form will live.

**5. About an hour.** Most of that is setup and testing. The flow itself is short.

> **Using Jira Data Center (self-hosted) instead of Cloud?** The connector supports it through separate actions marked "(Datacenter)," but your server must be reachable from the internet over HTTPS. Microsoft states that Jira servers behind a firewall aren't supported. This guide assumes Jira Cloud.

---

## Step 1: Build the SharePoint List (Your New Form)

Since we're rebuilding the form, start by designing the list cleanly. Every question on the form is a column in the list.

### 1.1 Create the list

1. Go to your SharePoint site.
2. Select **New → List**.
3. Choose **Blank list**.
4. Name it something people will recognize, like **IT Requests**, and select **Create**.

### 1.2 Add the form columns

The list already has a **Title** column. Rename it to make it friendlier:

1. Select the **Title** column header → **Column settings → Rename**.
2. Rename it to **Request summary**. The internal name stays "Title," which is fine. Power Automate will still show it as Title.

Now add the rest with **+ Add column**. Here's a solid starting set:

| Column name | Type | Settings | Maps to in Jira |
|---|---|---|---|
| Request summary | (the renamed Title) | Required | Summary |
| Details | Multiple lines of text | **Turn off "Use enhanced rich text"** | Description |
| Request type | Choice | e.g. Access, Hardware, Software, Other | Description (or a label) |
| Priority | Choice | Low, Medium, High | Description (see Step 5.4) |
| Requested by | Person | Required | Description |
| Needed by | Date | Optional | Description |

Two columns are for the flow, not the person filling out the form:

| Column name | Type | Purpose |
|---|---|---|
| Jira ticket | Single line of text | The flow writes the ticket key here, like `IT-482` |
| Sync status | Choice: Pending, Created, Failed | Default value **Pending**. Shows whether delivery worked |

> **Why turn off rich text on Details?** Rich text columns hand Power Automate HTML, so your Jira tickets end up full of `<div>` and `<p>` tags. Plain text arrives clean.

### 1.3 Hide the flow-only columns from the form

Nobody filling out the form should see "Jira ticket" or "Sync status."

1. Open the list and select **+ New** to open the form.
2. At the top of the form panel, select **Edit form → Edit columns**.
3. Uncheck **Jira ticket** and **Sync status**, then **Save**.

### 1.4 Give people a friendly form link

You have two good options:

- **The list's own form.** People open the list and select **+ New**. This is simple, but it shows them the list.
- **A Microsoft Lists form.** If you see a **Forms** button in the list toolbar, select it to build a standalone form that saves straight into this list. You get a shareable link, a cleaner look, and submitters don't see each other's requests. This is the better experience for most request forms.

Either way, every submission becomes a new item in the list. That's all the flow cares about.

---

## Step 2: Prepare Jira

### 2.1 Find your project key and issue type

1. In Jira, open the project that should receive tickets.
2. Note the **project key**. It's the prefix on existing tickets, and it also appears under **Project settings → Details**.
3. Decide on the **issue type** for these tickets, such as Task, Service Request, or Bug.

### 2.2 Check for required fields that will trip up the connector

This is the sneakiest problem in the whole build, so it's worth five minutes now.

The connector's create action can only fill in **simple fields**: text, numbers, dates, and date-times. If your project's issue type makes a more complex field **required** (a cascading select or a multi-user picker, for example), every ticket creation will fail with an error like:

`Field 'customfield_10050' of type 'array' is not supported`

To check, create a ticket by hand in that project with the chosen issue type and note every field marked required. If any are complex, ask your Jira admin to make them optional for this issue type, or pick an issue type without them.

### 2.3 Create an API token

The connector signs in with an email address and an **API token**, not a password.

1. Sign in to Atlassian as the account that will create tickets (ideally your dedicated automation user).
2. Go to **https://id.atlassian.com/manage-profile/security/api-tokens**.
3. Select **Create API token**. Use the regular option, not "Create API token with scopes." The Microsoft connector expects a standard token, and scoped tokens work differently.
4. Name it something you'll recognize later, like **Power Automate - IT Requests**.
5. Pick an **expiration date**. Atlassian allows between 1 and 365 days. Choose the full year.
6. Select **Create**, then **Copy to clipboard**.

Paste it somewhere safe right away, like your company's password manager. Atlassian will never show it again.

> **Put the expiration date on your calendar now.** Atlassian no longer offers tokens that never expire. When the token expires, the flow starts failing with 400 errors. Set a reminder two weeks before the date to create a new token and update the connection (Step 9 covers how).

---

## Step 3: Create the Flow and Its Trigger

1. Go to **https://make.powerautomate.com** and sign in with your work account.
2. Check the **environment** picker at the top right. Use the one your organization designates for business flows, which is often the default.
3. Select **+ Create → Automated cloud flow**.
4. Name the flow clearly, for example **IT Requests → Jira**.
5. In the trigger search box, type **SharePoint** and choose **When an item is created**.
6. Select **Create**.

Now configure the trigger:

- **Site Address:** choose your SharePoint site from the dropdown. If it isn't listed, choose **Enter custom value** and paste the site URL (for example `https://yourcompany.sharepoint.com/sites/IT`).
- **List Name:** choose **IT Requests**.

> **Use "When an item is created," not "When an item is created or modified."** Later the flow will update the item to write back the ticket number. With the "or modified" trigger, that update would look like a new change and start the flow again, which can create duplicate tickets in a loop.

The trigger checks for new items about once a minute, so expect a short delay between submit and ticket. That's normal.

---

## Step 4: Connect Power Automate to Jira

1. Under the trigger, select the **+** button and choose **Add an action**.
2. Search for **Jira**.
3. Choose **Create a new issue (V3)**.

Use V3. The connector also lists an older "Create a new issue" and a "(V2)," but Microsoft marks both as deprecated.

Power Automate will ask you to create a connection:

| Field | What to enter |
|---|---|
| Connection name | Something descriptive, like `Jira - automation user` |
| Authentication type | **API Token** |
| Username or Email | The **email address** of the Jira account. For Jira Cloud, this must be an email, not a username |
| API token | The token you copied in Step 2.3 |
| Jira instance | Your site URL, e.g. `https://yourcompany.atlassian.net` (must start with https) |

Select **Create new**.

> **If you enter a username instead of an email,** the connection may appear to save successfully but then fail every time it runs. If it fails, check this first.

---

## Step 5: Map the Form Fields to the Ticket

### 5.1 Build the description first

Jira's description is where most of the form's detail belongs, so assemble it in one place before creating the ticket.

1. Select the **+** between the trigger and the Jira action, and choose **Add an action**.
2. Search for **Compose** (under Data Operation) and add it.
3. Rename the step **Build description** using the **...** menu → **Rename**. Clear step names make troubleshooting much easier later.
4. In **Inputs**, type the template below. Wherever you see a name in brackets, insert that field from the **dynamic content** list instead (select the lightning-bolt icon or type `/`):

```
[Details]

Request type: [Request type Value]
Priority: [Priority Value]
Requested by: [Requested by DisplayName] ([Requested by Email])
Needed by: [Needed by]

Original request: [Link to item]
```

A few notes on picking the right dynamic content:

- **Choice columns** appear with a **Value** suffix, like "Request type Value." Use that one.
- **Person columns** split into several pieces. Use **DisplayName** and **Email**.
- **Link to item** is the direct URL to the SharePoint item. Anyone working the ticket can click straight back to the original request.

### 5.2 Fill in the Jira action

Back in the **Create a new issue (V3)** action:

1. **Jira instance:** pick your site, or enter your site URL.
2. **Project:** pick your project. If it's not in the dropdown, select **Enter custom value** and type the project key (`IT`). On Jira Cloud the picker only shows the first 50 projects, so this is common in large organizations.
3. **Issue Type Id:** pick the issue type you chose in Step 2.1.

Once project and issue type are set, the action loads the fields that issue type accepts. Fill in:

- **Summary:** dynamic content **Title**. Remember that Title is your renamed "Request summary" column.
- **Description:** dynamic content **Outputs** from the **Build description** step.

Leave the other fields empty for your first test. Fewer fields means fewer things to debug.

### 5.3 Optional: make the summary easier to scan

If your Jira board mixes tickets from several sources, a prefix helps. In **Summary**, type `[IT Form] ` before the Title token, so tickets read like **[IT Form] VPN keeps dropping**.

### 5.4 About priority

Jira's priority field doesn't always accept a plain word like "High." Depending on your Jira setup and how the connector loads the field, it may want a priority ID instead. My advice:

1. **First get the flow working** with priority included only in the description (as in 5.1).
2. **Then**, if the V3 action shows a **Priority** field, try mapping **Priority Value** into it and run a test.
3. If the test fails, ask your Jira admin for the priority IDs and add a **Switch** action on **Priority Value** that maps Low, Medium, and High to their IDs.

Don't let priority block your launch. The person triaging can read it from the description on day one.

---

## Step 6: Write the Ticket Number Back to SharePoint

This step makes the list useful to everyone who never opens Jira.

1. After the Jira action, add an action and search for **SharePoint → Update item**.
2. **Site Address:** same site as the trigger.
3. **List Name:** **IT Requests**.
4. **Id:** dynamic content **ID** from the trigger. This is the critical field: it tells the flow *which* item to update.
5. **Title:** dynamic content **Title** from the trigger. Update item requires it, so we pass the original value back unchanged.
6. **Jira ticket:** dynamic content **Key** from the Jira action. That's the `IT-482` value.
7. **Sync status Value:** choose **Created**.

**Optional upgrade: a clickable ticket link.** If you'd rather store a link than plain text, change the **Jira ticket** column to type **Hyperlink** and set it to this expression, swapping in your own site address:

```
concat('https://yourcompany.atlassian.net/browse/', outputs('Create_a_new_issue_(V3)')?['body/key'])
```

If you renamed the Jira step, the name inside `outputs('...')` changes too, with underscores in place of spaces. The easiest way to get it exactly right is to insert the **Key** token into a Compose step first, then hover over it to see the reference Power Automate generated.

---

## Step 7: Make Failures Loud, Not Silent

Without this step, a failed run is just a red mark in a history page nobody checks, and Maria's request disappears. We'll wrap the work in a **Try** block and add a **Catch** block that only runs on failure.

### 7.1 Wrap the main steps in a Scope

1. Add a **Scope** action (under Control) directly below the trigger, and rename it **Try**.
2. Drag **Build description**, **Create a new issue (V3)**, and **Update item** inside it, in that order.

### 7.2 Add the Catch scope

1. Below **Try** (outside it), add another **Scope** and rename it **Catch**.
2. On **Catch**, open **...** → **Settings** (in some versions, **Configure run after**).
3. Under **Run after**, uncheck **is successful** and check **has failed** and **has timed out**.

Now **Catch** only runs when something inside **Try** breaks.

### 7.3 Inside Catch: mark the item and tell someone

Add two actions inside **Catch**:

**SharePoint → Update item**
- Same Site Address, List Name, **Id**, and **Title** as in Step 6.
- **Sync status Value:** **Failed**.

**Office 365 Outlook → Send an email (V2)**
- **To:** the flow owner or the IT team's shared mailbox.
- **Subject:** `Jira ticket not created: ` followed by the **Title** token.
- **Body:** something like:

```
A form submission couldn't be sent to Jira.

Request: [Title]
Submitted by: [Requested by DisplayName]
SharePoint item: [Link to item]

Open the flow's run history to see the error. Once it's fixed,
create the ticket by hand or resubmit the run.
```

Now a failure produces a visible "Failed" status on the list and an email with a direct link to the request. Nothing falls through the cracks.

### 7.4 Save the flow

Select **Save**. Power Automate checks the flow and flags any missing required fields.

---

## Step 8: Test It End to End

1. Open your form and submit a realistic test: summary "TEST - please ignore," some details, a priority, and yourself as the requester.
2. Wait a minute or two. The trigger polls about once a minute.
3. In Power Automate, open the flow and look at **28-day run history**. Select the newest run.
4. Each step shows a green check or a red X. Select any step to see exactly what went in and what came out.
5. Check Jira: the new ticket should be in your project with the summary and description you expect.
6. Check SharePoint: your test item should show the ticket key and **Sync status: Created**.

Now **test the failure path** on purpose. Temporarily change the **Project** in the Jira action to a key that doesn't exist, like `ZZZ`, save, and submit another test. You should get the "Failed" status and the email. Change the project back afterward and save.

Finally, delete or close your test tickets in Jira so they don't clutter the board.

---

## Step 9: Roll Out the Rebuilt Form

Because you're *replacing* a form, the cutover matters as much as the build.

1. **Run both side by side briefly, if you can.** Let a few friendly users submit through the new form for a day or two while the old process continues.
2. **Swap the links.** Update every place the old form was linked: the intranet page, Teams tabs, email signatures, bookmarks in onboarding docs.
3. **Retire the old form clearly.** Remove it, or edit its description to say "This form has moved" with the new link. Don't leave two live forms. People will find the old one.
4. **Add a co-owner to the flow.** On the flow's page, under **Owners**, select **Edit** and add a colleague or a team. Then the flow doesn't become an orphan if you're out, or if you leave.
5. **Tell people what to expect.** Something like: "Submit the form, and you'll see a ticket number appear on your request within a few minutes." Setting that expectation turns a background automation into something people trust.

### Renewing the Jira token later

When your calendar reminder fires:

1. Create a new API token (Step 2.3).
2. In Power Automate, go to **Data → Connections** (or **Connections** in the left menu), find your Jira connection, and update it with the new token. Or create a new connection and switch the flow's Jira action to use it.
3. Submit a test, then revoke the old token in Atlassian.

---

## Troubleshooting

| What you see | What's usually going on | Fix |
|---|---|---|
| Flow worked for months, now fails with **400 Bad Request** | The API token expired | Create a new token and update the connection (Step 9) |
| `Field '...' of type '...' is not supported` | The issue type has a **required** complex field | Make that field optional in Jira, or use a different issue type (Step 2.2) |
| Your project isn't in the Project dropdown | The picker shows only 50 projects on Jira Cloud | Choose **Enter custom value** and type the project key |
| Connection saves, but every run fails to connect | A username was entered instead of an email | Recreate the connection using the account's **email address** |
| Ticket descriptions are full of `<div>` and `<p>` tags | The Details column uses rich text | Turn off **Use enhanced rich text** on the column (Step 1.2) |
| Duplicate tickets for one submission | The trigger is "created or modified," so the write-back retriggers the flow | Switch to **When an item is created** (Step 3) |
| Ticket appears, but SharePoint isn't updated | Wrong **Id** in Update item, or a required list column left empty | Use **ID** from the trigger; check required columns |
| Nothing happens at all | Flow is turned off, or the trigger points at the wrong site or list | Check the flow's status and the trigger settings |
| Errors during a big batch of submissions | The connector allows 100 calls per minute per connection | Unlikely for a form; spread out bulk imports |

---

## Where to Go from Here

Once the basic version is running smoothly, a few upgrades are worth considering:

- **Route by request type.** Add a **Switch** on **Request type Value** to send Access requests to one Jira project and Hardware to another.
- **Set an assignee or labels** in the V3 action so tickets land with the right person or team automatically.
- **Add a comment back.** The connector has an **Add comment** action, handy for appending follow-up info to an existing ticket.
- **Close the loop with the requester.** Send Maria a short confirmation email with her ticket number right after the ticket is created.

One honest limit: the Jira connector has no action for uploading attachments. If your form collects screenshots, the simplest approach is to keep them on the SharePoint item. The **Link to item** in the ticket description takes whoever's working the ticket straight to them.

That's the whole build. Maria submits her form, a ticket appears, the number comes back to her request, and if anything ever goes wrong, a human finds out right away. The form you're rebuilding stops being a holding pen and starts being the front door to your team's real work.
