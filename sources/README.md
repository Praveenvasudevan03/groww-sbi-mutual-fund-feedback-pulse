# Groww–SBI Mutual Fund Customer Feedback Workflow

## 1. Project Overview

This project analyses public Groww app reviews to identify customer feedback, mutual-fund-related problems, fee transparency concerns and potential improvements to the existing Groww–SBI Mutual Fund RAG chatbot.

The workflow is designed to support the existing chatbot by identifying customer questions and information gaps.

The original RAG chatbot code, deployment and Qdrant collection are kept separate and unchanged.

## 2. Mutual Fund Schemes in Scope

The original RAG chatbot covers these four SBI Mutual Fund schemes:

1. SBI Large Cap Fund
2. SBI Flexicap Fund
3. SBI ELSS Tax Saver Fund
4. SBI Midcap Fund

General Groww reviews must not be treated as complaints about these specific schemes unless the review explicitly identifies the scheme.

## 3. Customer Review Dataset

- Source: Public Groww Google Play reviews
- Review period: 9 September–28 November 2026
- Uploaded review sample: 61 records
- Language: English
- Screening: Manual review supported by keyword-based classification

The dataset contains customer comments about SIP reliability, redemption, NAV and portfolio visibility, fee transparency, feature requests and general app experiences.

Customer reviews are user-reported experiences and are not independently verified.

## 4. Official Information Sources

Official SBI Mutual Fund documents are used for scheme facts and fee explanations.

Sources include:

- SBI Mutual Fund official website
- SBI Mutual Fund Total Expense Ratio disclosure
- SBI Mutual Fund Scheme Information Documents and KIMs
- SBI Mutual Fund October 2026 factsheet
- SBI Mutual Fund historical NAV files
- SBI Mutual Fund current-year TER workbook
- AMFI official website

Customer reviews are used as feedback signals, not as authoritative scheme information.

## 5. Fee Explainer

The fee explainer explains:

- Total Expense Ratio (TER)
- Base Expense Ratio (BER)
- Brokerage and transaction costs
- Statutory levies and GST
- Differences between Regular and Direct Plans
- Why TER can change over time

Official SBI Mutual Fund sources are included in the fee explainer.

## 6. Weekly Product Pulse

The Weekly Product Pulse summarises:

- Main customer feedback themes
- Genuine customer review quotations
- Important observations
- Suggested product improvements

The pulse distinguishes general Groww feedback from verified SBI scheme-specific feedback.

## 7. Workflow Design

The planned workflow is:

1. Collect public customer reviews.
2. Filter mutual-fund-related feedback.
3. Classify reviews into themes.
4. Review and validate the classifications.
5. Prepare the Weekly Product Pulse.
6. Identify recurring customer confusion about fees.
7. Prepare a neutral, fact-based fee explanation using official sources.
8. Request human approval before saving notes or creating an email draft.

## 8. Planned Automation and Approval

The planned automation platform is n8n Community Edition, self-hosted using Docker.

The intended workflow includes:

- Preparing structured product-feedback notes.
- Creating a Gmail draft containing the Weekly Product Pulse and fee explanation.
- Requiring human approval before writing notes or creating the draft.
- Never sending emails automatically.

**Implementation status:** The review analysis and supporting documents have been prepared. The n8n automation and MCP-connected approval-gated actions are still to be implemented and tested.

## 9. Privacy and Safety

- Only public review data is used in this analysis.
- Customer comments are treated as unverified feedback.
- No customer complaint is automatically attributed to an SBI scheme.
- Official sources are used for factual fee and scheme explanations.
- No email is sent without human approval.
- The original RAG chatbot and Qdrant collection remain untouched.

## 10. Project Files

The supporting project folder contains:

- Groww mutual-fund review CSV
- Screened and manually reviewed CSV
- Weekly Product Pulse
- Mutual Fund Fee Explainer
- Source List
- SBI scheme KIM documents
- SBI factsheet
- Historical NAV files
- TER workbook

## 11. Current Limitations

- The review sample is not statistically representative of all Groww customers.
- Reviews do not establish SBI scheme-specific complaints unless the scheme is explicitly identified.
- Review classifications require human validation.
- Automated MCP actions have not yet been implemented.
- The workflow is a supporting feedback system, not a replacement for the existing RAG chatbot.

**Project status:** Research and documentation prepared; automation implementation pending.