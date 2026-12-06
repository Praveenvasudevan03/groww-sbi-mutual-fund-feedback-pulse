# Groww SBI Mutual Fund Feedback Pulse

An AI workflow prototype for analysing mutual-fund customer feedback and preparing a source-grounded explanation of Total Expense Ratio (TER), with human approval before external actions.

## Project overview

This project contains two n8n workflows:

1. **Groww SBI Mutual Fund Feedback Pulse** — reads the sample review CSV, screens and clusters feedback, identifies recurring themes, extracts representative customer quotes, and generates a weekly product pulse.
2. **Groww SBI Approved Feedback Action** — receives the approved payload, prepares the customer-facing TER explanation, appends the approved content to Google Docs, and creates a Gmail draft.

The Gmail action creates a **draft only**. It does not send the email automatically.

## Current prototype results

The current run analysed the supplied sample and generated:

- **27 selected reviews**
- A weekly product pulse within the **250-word limit**
- Top themes:
  1. SIP setup, execution and payment reliability — 9 reviews
  2. Redemption, folio and customer servicing — 6 reviews
  3. NAV, portfolio and investment-data visibility — 5 reviews

Four selected reviews raise fee or expense-ratio transparency concerns. These are customer-reported concerns, not verified fee errors or proof that a particular charge was incorrectly applied.

## Architecture

```text
Manual Trigger (n8n testing)        Parent Webhook (Vercel)
             |                              |
             +--------------+---------------+
                            |
                            v
             Groww SBI Mutual Fund Feedback Pulse
                            |
                Review analysis / clustering
                            |
                  Weekly product pulse
                            |
                    Human approval
                            |
                       MCP Client
                            |
                  MCP Server Trigger
                            |
             Groww SBI Approved Feedback Action
                       /          \
                      v            v
                Google Docs     Gmail draft
                 append         create draft
```

The Manual Trigger is retained for testing in n8n. The parent Webhook is the intended entry point for the Vercel dashboard. Both entry points should lead into the same feedback-processing path. The child workflow's Webhook is a separate trigger and is **not** the Vercel entry point for the complete feedback-pulse process.

## Vercel dashboard integration

The stakeholder dashboard's **Run workflow** panel calls the server-side route:

`POST /api/run-workflow`

That route forwards the request to the **Production URL of the Webhook node in the parent workflow**:

`Groww SBI Mutual Fund Feedback Pulse`

Configure these Vercel environment variables under **Project → Settings → Environment Variables**:

| Variable | Required value |
|---|---|
| `N8N_WEBHOOK_URL` | Parent workflow Webhook **Production URL** (public HTTPS URL ending in the parent webhook path) |
| `N8N_WEBHOOK_SECRET` | The same secret value configured in the parent Webhook's Header Auth credential |

The server route sends the secret using the `x-groww-webhook-secret` header. Configure the n8n parent Webhook's Header Auth to expect that header name and matching secret. Keep the secret server-side: do not add a `VITE_` prefix, put it in browser code, or commit it to Git.

**Do not use these URLs for `N8N_WEBHOOK_URL`:**

- The child workflow's Webhook URL (`Groww SBI Approved Feedback Action`)
- The MCP Server Trigger URL (the `/mcp/...` endpoint)
- A temporary test URL containing `/webhook-test/`

Use a stable public HTTPS address for the n8n instance. A temporary Cloudflare quick tunnel is suitable only for temporary testing, not a final stakeholder demo.

After changing Vercel environment variables, redeploy the project so the deployment picks up the new values. A successful webhook request indicates that n8n received the trigger; it does **not** mean the approval has happened or that a Gmail draft has already been created.

## n8n workflow configuration notes

### Parent workflow — Groww SBI Mutual Fund Feedback Pulse

- Keep the Manual Trigger for manual testing.
- Configure the parent Webhook with HTTP method `POST` and a unique path such as `groww-feedback-pulse`.
- Connect the Webhook output to the same first processing node used by the Manual Trigger (the review file-reading node).
- Continue through the existing analysis, pulse-generation, approval, and MCP Client steps.
- The approval gate must remain in place before invoking the approved action.

### MCP server and child workflow

- The MCP Server Trigger exposes the approved-action tool.
- The parent MCP Client must connect to the MCP Server Trigger's Production URL (`/mcp/...`), not the child workflow Webhook URL.
- The child workflow `Groww SBI Approved Feedback Action` contains the `When Executed by Another Workflow` trigger for the MCP tool invocation.
- The child Webhook is a separate direct-entry path; it is not a replacement for the MCP Server Trigger.

### Google Docs and Gmail

- Google Docs retrieval must return the full document structure required by the formatting code. In the **Get a document** node, turn **Simplify OFF** before a new execution when the downstream code expects `body.content`.
- Old n8n execution records retain the output from their original run; changing a node in the Editor does not rewrite historical execution data. Validate the setting using a fresh execution.
- The child workflow should append the approved report content to Google Docs and create a Gmail draft. It must not send the email automatically.

## Repository contents

The following project materials are intended to be included:

- `workflows/` — sanitised n8n workflow JSON exports
- `data/` — anonymised sample of screened reviews
- `outputs/` — weekly product pulse and customer-facing TER explanation
- `sources/` — source register and official reference links
- `evidence/` — screenshots of successful workflow execution, Google Docs result and Gmail draft
- `demo/` — short demonstration recording or link

Before publishing workflow exports, remove credentials, tokens, private webhook URLs, host-specific secrets, and personal data. Do not commit private customer details or account information.

## Data and interpretation notes

The analysed review sample is a selected subset and may not represent all Groww or SBI Mutual Fund customers. Counts describe only the supplied sample. Customer allegations are reported as allegations, not independently verified facts.

The TER explanation should be checked against official scheme documents and current disclosures before it is used with customers. This prototype is an educational/product-feedback demonstration, not investment advice.

## Run locally

Requires Node.js and npm.

```sh
git clone https://github.com/Praveenvasudevan03/groww-sbi-mutual-fund-feedback-pulse.git
cd groww-sbi-mutual-fund-feedback-pulse
npm install
npm run dev
```

## Evidence, demo and completion checklist

- [x] Weekly product pulse generated within the 250-word limit
- [x] Customer-facing TER explanation prepared
- [x] Gmail draft action executed (draft only)
- [x] Google Docs destination configured; report content is available in the linked document (confirm the latest append in the live document before final submission)
- [x] Sanitised n8n workflow JSON exports included in `workflows/`
- [x] Review CSV sample and screened dataset included in `data/`
- [x] Source list and official-source register included in `sources/`
- [x] Gmail draft created (draft only; not sent)
- [ ] Add execution and destination screenshots to the repository's `evidence/` folder
- [ ] Add a short demo recording only if the deployed prototype link is not accepted as the working prototype
- [ ] Complete a final public-repository privacy and secret scan

## Live links and evidence

- **Vercel stakeholder prototype:** https://sbi-feedback-pulse.vercel.app/
- **Google Docs output:** https://docs.google.com/document/d/1xAjPiOTBnbHs_8j_GAhtpZdmV4hHp0eAxmHDpyQzv9o/edit
- **GitHub repository:** https://github.com/Praveenvasudevan03/groww-sbi-mutual-fund-feedback-pulse

The supplied n8n execution screenshot shows a completed manual run through the MCP Client node. The supplied Gmail PDF shows the generated message in Draft status. The Vercel deployment URL is provided as the stakeholder-facing prototype; verify the Run workflow action against the production parent n8n Webhook before describing that integration as end-to-end tested.

The public repository is the shareable project package; it does not provide a live hosted n8n editor.

## Sources

The source list and official-source register are in `sources/`. The customer-facing TER explanation links to SBI Mutual Fund's TER disclosure and TER framework notice. Check the applicable scheme, plan and date on the current official disclosure; TER values can change.
