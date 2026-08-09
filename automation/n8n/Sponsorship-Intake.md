# n8n Project 2: Sponsorship Intake Workflow

## Overview

This workflow handles inbound sponsorship inquiries submitted via a form. It routes each submission down one of two paths based on budget, auto-responds by email accordingly, and logs every inquiry to a Google Sheet for tracking. The same pattern — form in, branch on a rule, respond, log — generalizes to lead gen, support triage, and onboarding flows.

**What it does:** Form submission → branch on budget threshold → auto-reply by email → append row to a tracking sheet.

**Node types used:** Form Trigger, Switch (logic), Gmail (x2), Google Sheets (x2), Set (for data cleanup)

---

## Prerequisites

- A Google account (Gmail + Sheets)
- Google Cloud console access for OAuth client ID/secret
- An n8n instance

---

## Setup

### 1. Create the form trigger

Add a **Form Trigger** node and configure the fields to collect:

- Company name — text
- Contact name — text
- Email — text
- Website — text
- Budget — **number** (not text — see the note below on why this matters)
- Notes — text area

Use **Execute step** to open the live form and submit a test entry. Once you have sample data, click the **pin** icon on the node's output to freeze that data — this means you won't have to refill the form every time you test downstream nodes.

![Form Trigger fields: company, contact, email, website, budget, notes](screenshots/02-sponsorship-intake/form-trigger-fields.png)

> **Why budget must be a number field:** The Switch node below does a numeric comparison. If budget were a free-text field, a submission like `$500,000` would break the comparison. Enforcing the type at the form level avoids needing a cleanup step later.

### 2. Add the Switch node (routing logic)

Add a **Switch** node under **Flow**. Create two rules:

- Rule 1: `budget` is **less than** `1000000`
- Rule 2: `budget` is **greater than or equal to** `1000000`

This creates two output branches on the canvas. Rename the branches (e.g. "Below threshold" / "Above threshold") for clarity — this matters more as workflows grow, but it's worth doing from the start.

Test the step with your pinned data to confirm it routes down the expected path.

![Switch node with two budget-based output branches](screenshots/02-sponsorship-intake/switch-node-branches.png)

### 3. Add Gmail auto-response nodes (one per branch)

On each branch, add a **Gmail → Send a message** node.

Set up credentials once via Google Cloud console:

1. Search for and enable the Gmail API.
2. Generate a client ID and client secret.
3. Paste both into the n8n credential fields. n8n also provides a documentation link directly in the credential setup screen if you get stuck.

Configure each node:

- To: drag in the `email` field from the form trigger output — it resolves automatically to whichever email was submitted.
- Subject: drag in `company name`, or write a static line.
- Message: write the response text for that budget tier.

Duplicate the node from one branch and drag it to the other to avoid rebuilding the field mappings from scratch — just edit the wording afterward.

Remember to turn off **Append n8n attribution** on both.

![Gmail auto-response node configured per branch](screenshots/02-sponsorship-intake/gmail-branch-config.png)

### 4. Add Google Sheets logging (one per branch)

First, create a Google Sheet with a column for every form field, plus one extra column named `Action` to record what was done with each inquiry (e.g. `declined` / `follow up sent`).

Add a **Google Sheets → Append row** node on each branch:

1. Set up credentials (same client ID/secret as Gmail, since it's the same Google Cloud project).
2. Under **Document**, paste the sheet URL.
3. Under **Sheet**, select the correct tab.
4. Drag each matching field from the form trigger output into its column.
5. For the `Action` column, enter a static value per branch (`declined` on the low-budget path, `follow up sent` on the high-budget path).

Test each branch, then check the sheet to confirm rows are appended correctly.

![Google Sheets Append Row node mapped to form fields](screenshots/02-sponsorship-intake/sheets-append-row.png)

### 5. Full test

Unpin the form data, clear previous execution history, then click **Test workflow** to run the whole thing end-to-end with a fresh submission. Confirm:

- The correct branch fires based on budget.
- The matching email arrives.
- The sheet updates with the correct row and `Action` value.

---

## Troubleshooting Notes

- Early on I left the budget field as free text, which meant a `$` prefix would have broken the Switch node's numeric comparison. Fixed by constraining the form field to `number` at the source rather than adding a **Set** node to strip characters after the fact — cheaper to prevent bad data than clean it up downstream.
- The **pin data** feature on a trigger node is worth using immediately in any workflow with a form or webhook trigger — it removes the need to keep resubmitting test data while iterating on downstream nodes.

---

## Ideas for Extension

- **Lead enrichment:** add an AI agent node before the Switch to research the company/website and generate a qualification summary alongside the raw form data.
- **Merge nodes:** useful whenever multiple data streams (e.g. several scraped sources) need to be combined into one payload before further processing.
- **Set node:** for reshaping or cleaning fields when the source data can't be constrained at collection time (e.g. inputs from external systems you don't control).

## Next Step

See [Project 3: AI Personal Assistant Agent](03-ai-personal-assistant-agent.md) for how this same Gmail/Sheets/Calendar tooling gets wrapped into an agent that reasons about which tool to use.
