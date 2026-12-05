# Groww SBI Mutual Fund Feedback Pulse

An AI workflow prototype for analysing mutual-fund customer feedback and preparing a source-grounded explanation of Total Expense Ratio (TER), with a human approval step before external actions.

## Project overview

This project contains two n8n workflows:

1. **Groww SBI Mutual Fund Feedback Pulse** — screens and clusters customer reviews, identifies recurring themes, extracts representative customer quotes, and generates a weekly product pulse.
2. **Groww SBI Approved Feedback Action** — prepares an approved customer-facing TER explanation and carries out the configured Google Docs and Gmail draft actions after approval.

The workflow is designed to create a Gmail **draft**, not to send an email automatically.

## Current prototype results

The weekly pulse generated from the analysed sample reports:

- **27 selected reviews**
- **189 words** in the weekly pulse (within the 250-word limit)
- Top themes:
  1. SIP setup, execution and payment reliability — 9 reviews
  2. Redemption, folio and customer servicing — 6 reviews
  3. NAV, portfolio and investment-data visibility — 5 reviews

Four selected reviews raise fee or expense-ratio transparency concerns. These are customer-reported concerns and are not verified fee errors or proof that a particular charge was incorrectly applied.

## Architecture

```text
Customer review sample
        |
        v
Groww SBI Mutual Fund Feedback Pulse
        |
        +--> Review analysis and theme clustering
        |
        +--> Weekly product pulse (<= 250 words)
        |
        v
Human review / approval
        |
        v
Groww SBI Approved Feedback Action
        |
        +--> Append approved explanation to Google Docs
        |
        +--> Create Gmail draft (no automatic sending)
```

## Repository contents

The following project materials are intended to be included:

- `workflows/` — sanitised n8n workflow JSON exports
- `data/` — anonymised sample of screened reviews used for the demonstration
- `outputs/` — weekly product pulse and customer-facing TER explanation
- `sources/` — source register and selected official reference links
- `evidence/` — screenshots of successful workflow execution, Google Docs result and Gmail draft
- `demo/` — short demonstration video or a link to it

Only publish workflow exports after removing credentials, tokens, private webhook URLs, host-specific secrets and personal data. Do not include private customer details or account information.

## Data and interpretation notes

The analysed review sample is a selected subset, not necessarily representative of all Groww or SBI Mutual Fund customers. Counts describe the supplied sample only. Customer allegations are reported as allegations, not treated as independently verified facts.

The TER explanation should be checked against the official scheme documents and current disclosures before being used with customers. This prototype is an educational/product-feedback demonstration, not investment advice.

## Running the prototype

1. Import the sanitised workflow JSON files into an n8n instance.
2. Configure your own credentials and connections in n8n; credentials are deliberately not stored in this repository.
3. Provide the review input data in the format expected by the workflow.
4. Run the analysis workflow and review the generated pulse.
5. Use the approval step before triggering the document update and Gmail draft workflow.
6. Verify the Google Docs update and inspect the Gmail draft. The workflow should not send the email automatically.

Exact node configuration and required input fields will be documented alongside the workflow exports.

## Evidence and demo

Screenshots and a short demo recording will be added after final verification. The public repository is the shareable project package; it does not provide a live hosted n8n editor.

## Sources

A source register with the exact official SBI Mutual Fund and other reference URLs used for the TER explanation will be added under `sources/`. Do not rely on this README alone for current TER values; use the applicable scheme disclosure.

## Status

- [x] Weekly product pulse generated successfully
- [x] Pulse is within the 250-word limit
- [x] Customer-facing TER explanation prepared
- [x] Gmail draft action executed (draft only)
- [ ] Verify that Google Docs content was appended, not overwritten
- [ ] Add sanitised workflow JSON exports
- [ ] Add anonymised review sample CSV
- [ ] Add 4–6 source references and source register
- [ ] Add screenshots and short demo link
- [ ] Final public-repository privacy and secret scan
