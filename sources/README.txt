SBI RAG official source preparation
Original files are preserved in original_sources/. Do not overwrite them.
normalized_data/ contains normalized NAV CSVs, filtered TER CSV for the four named schemes, and TER explanatory notes.
extracted_pdf_text/ contains text extractions for search/indexing; consult original PDF for page layout and authoritative verification.

NAV validation summary (scheme, rows, first_date, last_date, unique_dates):
SBI_Large_Cap, 251, 2025-12-01, 2026-12-01, 251
SBI_Flexicap, 251, 2025-12-01, 2026-12-01, 251
SBI_ELSS_Tax_Saver, 251, 2025-12-01, 2026-12-01, 251
SBI_Midcap, 251, 2025-12-01, 2026-12-01, 251

TER filtered rows: 976
Important: TER CSV retains all matching records and plan-specific TER columns from the source workbook; confirm scheme naming and plan columns before ingestion.
