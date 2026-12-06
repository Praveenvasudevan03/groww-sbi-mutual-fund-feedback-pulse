# Groww – SBI Mutual Fund Feedback Pulse

An AI-assisted customer-feedback analysis and fee-explanation workflow built for the NextLeap Milestone 5 project, **RAGs & Context Engineering**. The prototype analyses public Groww app reviews, identifies recurring mutual-fund experience themes, prepares a concise weekly product pulse, and creates a source-grounded Total Expense Ratio (TER) explainer. External follow-up actions are placed behind a human approval step.

## 1. Project objective

Turn a recent sample of public customer reviews into useful product insights while keeping factual fee explanations grounded in official SBI Mutual Fund material. The workflow is designed to:

1. Screen a public reviews CSV covering a recent 8–12 week period.
2. Group relevant feedback into no more than five themes and identify the three largest themes.
3. Preserve representative customer quotations and flag recurring fee/charge confusion.
4. Generate a weekly product pulse of no more than 250 words, including themes, evidence, an observation and three product actions.
5. Retrieve and use official source material to prepare a neutral TER explanation with no more than six factual bullets and two official SBI Mutual Fund links.
6. Require human approval before the approved action workflow appends a report to Google Docs and creates a Gmail draft. The workflow does not automatically send email.

## 2. Prototype and project links

- **Deployed stakeholder prototype:** https://sbi-feedback-pulse.vercel.app/
- **GitHub repository:** https://github.com/Praveenvasudevan03/groww-sbi-mutual-fund-feedback-pulse
- **Google Docs report destination:** https://docs.google.com/document/d/1xAjPiOTBnbHs_8j_GAhtpZdmV4hHp0eAxmHDpyQzv9o/edit
- **Evidence screenshots:** [evidence/](https://github.com/Praveenvasudevan03/groww-sbi-mutual-fund-feedback-pulse/tree/main/evidence)
- **n8n workflow exports:** [workflows/](https://github.com/Praveenvasudevan03/groww-sbi-mutual-fund-feedback-pulse/tree/main/workflows)

The deployed URL is provided as the working prototype link. The n8n manual execution evidence and destination screenshots are included in this repository. The production Vercel-to-parent-webhook path should be tested in the target deployment environment before claiming that the complete hosted trigger-to-output path has been verified. A separate demo recording is only needed if the deployed prototype URL is not accepted as the working prototype.

## 3. Review sample and analysis results

The supplied review dataset covers **9 September–28 November 2026**. The screening file contains **61 public Groww Google Play review records**; **27 reviews** were selected for the reported theme analysis.

### Three largest themes

| Theme | Reviews | What customers are reporting |
|---|---:|---|
| SIP setup, execution and payment reliability | 9 | Autopay failures, missed or delayed SIP orders, and pause controls |
| Redemption, folio and customer servicing | 6 | Payout delays and folio or nominee-related servicing issues |
| NAV, portfolio and investment-data visibility | 5 | Delayed updates and displayed-value or reconciliation concerns |

Other included themes are fee/TER transparency (4 reviews) and mutual-fund features or information usability (3 reviews).

### Customer quotations

The weekly pulse includes three verbatim examples from the supplied review sample, including requests for SIP payment retry communication and clearer TER/ratio visibility. The quotations are retained as customer statements and are not presented as independently verified facts.

### Recurring fee or charge confusion

Four selected reviews raise questions or concerns about TER, expense-ratio visibility, statutory charges or MF Prime-related charges. The reviews are **Groww-wide platform feedback**; none identifies one of the four SBI schemes. The allegation about MF Prime and a TER increase is unverified and is not treated as proof of an SBI fee error.

The product opportunity is to make TER information easier to find and explain the difference between Base Expense Ratio (BER) and TER, including applicable brokerage, transaction costs and statutory levies.

### Important limitations

- This is a selected sample of public reviews, not a representative survey of all Groww or SBI Mutual Fund customers.
- The review sample does not establish that any SBI scheme applied an incorrect, hidden or changed fee.
- Theme counts describe only the 27 reviews selected for analysis.
- No sentiment percentages, trend claims or scheme-specific conclusions are inferred from this sample.

## 4. Weekly product pulse

**Deliverable:** [Weekly_Product_Pulse_Groww_Mutual_Funds.md](outputs/Weekly_Product_Pulse_Groww_Mutual_Funds.md)

The pulse contains the review window and source scope, the three largest themes with counts, three customer quotations, a key observation, and three product action ideas. It is written to stay within the 250-word requirement.

The recommended product actions are to investigate SIP autopay failures and retry/status messaging, review NAV refresh and portfolio-value reconciliation, and improve TER discoverability with links to current AMC disclosures.

## 5. Customer-facing TER explanation

**Deliverable:** [SBI_Mutual_Fund_Fee_Explainer.md](outputs/SBI_Mutual_Fund_Fee_Explainer.md)

The explainer uses six neutral factual bullets covering:

- What TER means.
- The expense components included in TER.
- The distinction between BER and TER.
- GST and other applicable statutory levies.
- Direct Plan and Regular Plan expense differences.
- Why TER can change and where to check the current scheme- and plan-specific figure.

It includes two official SBI Mutual Fund references and a “Last checked” date from the supplied source pack: **3 December 2026**. The explanation is informational and does not recommend a scheme or plan.

## 6. RAG and source-grounding materials

The source materials are stored in [sources/](sources/):

- `Groww_Mutual_Fund_Feedback_Source_List.md` — the source list for public reviews, SBI Mutual Fund, AMFI and Groww platform context.
- `sbi_rag_official_source_register.csv` — the structured official-source register for retrieval and reference.
- `Groww_MF_Fee_Issue_Validation_Note.md` — separates what reviewers reported from what official SBI sources support and what the reviews do not establish.

The two official sources linked in the customer-facing explainer are:

1. [SBI Mutual Fund — Total Expense Ratio](https://www.sbimf.com/total-expense-ratio)
2. [SBI Mutual Fund — Notice on the TER regulatory framework](https://www.sbimf.com/docs/default-source/sif-forms/notice-cum-addendum-for-change-in-regulatory-framework-for-total-expense-ratio-%28ter%29-charged-to-the-mutual-fund-schemes_cc.pdf)

The broader source register also includes SBI scheme documents, AMFI and Groww references. Current scheme-, plan- and date-specific TER values must be checked against the latest official AMC disclosure.

## 7. Workflow architecture

Three sanitised n8n workflow exports are provided in [workflows/](workflows/):

| Export | Purpose |
|---|---|
| `groww-sbi-mutual-fund-feedback-pulse.json` | Parent workflow for review analysis, pulse generation, approval and MCP invocation |
| `groww-sbi-feedback-mcp-server.json` | MCP server workflow exposing the approved action |
| `groww-sbi-approved-feedback-action.json` | Child workflow for the approved Google Docs append and Gmail draft actions |

### End-to-end logical flow

```text
Public review CSV
      |
      v
Parent n8n workflow
      |
      v
Screen reviews and identify themes
      |
      v
Generate weekly product pulse
      |
      v
Prepare TER issue and source-grounded explanation
      |
      v
Human approval gate
      |
      v
MCP client -> MCP server -> approved child workflow
                         |                 |
                         v                 v
                  Append Google Doc   Create Gmail draft
                                      (not sent)
```

The parent workflow retains a Manual Trigger for n8n testing. Its Webhook is the intended external entry point for the deployed dashboard. The child workflow is a separate approved-action workflow and is invoked by the parent after approval. The public child-workflow export intentionally omits its standalone Webhook trigger. The MCP Server Trigger exposes the approved action to the parent workflow's MCP Client. Its private trigger path is redacted in the public export.

### Human approval and action gating

The approval step occurs in the parent workflow before the MCP action is invoked. The approved payload is passed to the MCP server and child workflow. Only after approval does the child workflow perform the Google Docs append and create the Gmail draft. The Gmail operation is draft creation only; there is no automatic send step.

The intended Google Docs record contains these fields:

- `date`
- `top_themes`
- `weekly_pulse`
- `identified_fee_issue`
- `explanation_bullets`
- `source_links`

The Google Docs destination is configured at the document link above. Confirm the latest append in the live document when validating a fresh run.

## 8. Vercel and n8n configuration

The deployed dashboard calls the server-side route `POST /api/run-workflow`. Configure the following environment variables in the Vercel project settings:

| Environment variable | Value |
|---|---|
| `N8N_WEBHOOK_URL` | Production URL of the **parent workflow Webhook** in `Groww SBI Mutual Fund Feedback Pulse` |
| `N8N_WEBHOOK_SECRET` | The same secret configured in the parent Webhook's Header Auth credential |

The server route sends the secret in the `x-groww-webhook-secret` header. Configure the parent Webhook's Header Auth to use that header name and matching secret. Keep both values server-side and out of source control.

Do not use the child workflow Webhook URL, the MCP Server Trigger URL, or a temporary `/webhook-test/` URL as `N8N_WEBHOOK_URL`. After changing Vercel environment variables, redeploy so the deployment uses the updated configuration.

A successful dashboard request only confirms that the webhook received the trigger. It does not, by itself, prove that human approval was granted or that the Google Docs and Gmail actions completed. Validate those results in the n8n execution and destination evidence.

## 9. Repository structure and deliverables

| Path | Contents and purpose |
|---|---|
| `data/` | Public review CSV sample and 61-record screened dataset |
| `outputs/` | Weekly product pulse and customer-facing TER explainer |
| `sources/` | Source list, structured official-source register and fee-issue validation note |
| `workflows/` | Three sanitised n8n workflow JSON exports |
| `evidence/` | Screenshots of trigger, approval, parent/child workflows, Google Docs output and Gmail draft |
| `assets/` | Supporting project assets |
| `README.md` | Project overview, setup, workflow explanation, deliverables and limitations |

### Evidence screenshot guide

The [evidence folder](evidence/) contains the following screenshots:

- `02-workflow-trigger.png` — workflow trigger.
- `03-approval-consent-form.png` — approval/consent form.
- `04-manual-trigger-approval-form.png` — manual-trigger approval form.
- `05-parent-workflow.png` — parent workflow.
- `06-child-workflow.png` — approved child workflow.
- `07-google-docs-output-evidence.png` — Google Docs destination evidence.
- `08-gmail-draft-evidence.png` — Gmail draft evidence.

The screenshots document the workflow structure and output destinations. The live Google Doc should be opened to confirm the most recent appended record; a screenshot alone cannot establish that a later execution appended successfully.

## 10. How to run and validate

1. Import the three JSON exports from `workflows/` into an n8n workspace.
2. Review each node and reconnect your own credentials for the required services. The exports are sanitised and do not include working credentials. The public child-workflow export omits its standalone Webhook trigger, the parent export redacts its internal MCP endpoint, and the MCP server export redacts its trigger path. These repository changes do not alter or deactivate nodes in the live n8n workspace.
3. Provide the review CSV in the location expected by the parent workflow's file-reading step, or update that node to point to your own input file.
4. Configure the Google Docs destination and Gmail account in the child workflow.
5. Configure the MCP Server Trigger and the parent workflow's MCP Client to use the matching MCP endpoint and tool configuration.
6. Execute the parent workflow using its Manual Trigger for a controlled test.
7. Inspect the generated pulse and fee explanation, then review the human approval request. Do not approve until the payload and proposed actions have been checked.
8. After approval, verify the child workflow execution, the appended record in Google Docs and the created message in Gmail Drafts.
9. For the deployed dashboard, configure the Vercel environment variables described above, redeploy, and test the parent Webhook Production URL.

The exact node labels or credential names can vary with the n8n version and workspace configuration. Use the included workflow exports and evidence screenshots as the reference for the project-specific wiring.

## 11. Privacy, security and responsible use

- Use only public review data or data that has been appropriately anonymised and is permitted for the project.
- Do not commit access tokens, API keys, OAuth credentials, private webhook URLs, webhook secrets, customer account identifiers or private customer information.
- Keep secrets in n8n credentials or server-side Vercel environment variables.
- The workflow requires human approval before the external Google Docs and Gmail actions.
- Gmail creates a draft only. A human must review and send it separately if sending is required.
- Treat review allegations as customer-reported statements unless independently validated by authoritative evidence.
- Do not present general Groww feedback as an SBI scheme-specific issue without evidence identifying the scheme.

Before making the repository public or submitting it, inspect the committed workflow JSON and project files for credentials, personal data and private endpoint values.

## 12. Scope and disclaimer

This is a learning and product-feedback prototype demonstrating review analysis, retrieval-grounded explanation, approval gating and draft/document actions. It is not an official Groww or SBI Mutual Fund product, does not access private customer accounts, and does not provide investment advice. Fee explanations should be checked against the latest official SBI Mutual Fund disclosures before customer use.

## 13. Source links

- [Google Play — Groww app reviews](https://play.google.com/store/apps/details?id=com.nextbillion.groww)
- [SBI Mutual Fund — Total Expense Ratio](https://www.sbimf.com/total-expense-ratio)
- [SBI Mutual Fund — Scheme Information Documents and KIMs](https://www.sbimf.com/offer-document-sid-kim)
- [SBI Mutual Fund](https://www.sbimf.com/)
- [AMFI — Association of Mutual Funds in India](https://www.amfiindia.com/)
- [Groww Mutual Funds](https://groww.in/mutual-funds)

**Source-pack last-checked date:** 3 December 2026.
