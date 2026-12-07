# SBI RAG Official Sources — Prepared Research Pack

This folder preserves the source-preparation artifacts used for the SBI Mutual Fund retrieval-augmented generation (RAG) and fee-context work.

## Folder guide

| Folder | Contents | Purpose |
|---|---|---|
| [original_sources/](original_sources/) | Official SBI Mutual Fund PDFs and source spreadsheets | Primary source documents; retain these as the authoritative originals |
| [extracted_pdf_text/](extracted_pdf_text/) | Plain-text extracts from selected official PDFs | Searchable text for retrieval, chunking and context preparation |
| [normalized_data/](normalized_data/) | Cleaned NAV and TER CSVs plus explanatory notes | Structured data for analysis and retrieval |

## Recommended reading order

1. Start with `original_sources/` to identify the original official document and its date.
2. Use the corresponding text file in `extracted_pdf_text/` for searchable context.
3. Use `normalized_data/` for structured NAV/TER analysis.
4. Cross-check any customer-facing statement against the latest official SBI Mutual Fund disclosure before publication.

## Source handling notes

- Original PDFs and spreadsheets are preserved separately from derived text and normalized datasets.
- Extracted text and normalized CSVs are derived working artifacts; they do not replace the original source.
- Check each source's publication/effective date and scheme/plan applicability before relying on a value.
- Do not infer that a customer review establishes a fee error. Treat review statements as reported feedback unless verified by an official disclosure.
- This pack is a project research artifact, not investment advice.

See the repository [README](../../../README.md) for the overall workflow, review analysis, approval gate and deliverables.
