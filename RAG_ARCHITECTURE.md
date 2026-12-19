# LaneSure RAG Architecture

## Recommended architecture

Use a **hybrid, structured, tool-augmented RAG system**:

1. Authenticate or validate the caller's synthetic role.
2. Detect a claim number, policy number, garage number or database aggregation.
3. Route structured requests to parameterized SQLite tools or deterministic claim calculations.
4. Route general policy, circular and manual questions to document retrieval.
5. Retrieve public evidence with hybrid sparse and character-n-gram search.
6. Restrict private media and protected documents to claim-scoped tools.
7. Assemble citations from the exact clause, section, paragraph or database table.
8. Refuse or return `not_found` when authorization or evidence is insufficient.

A pure vector RAG implementation is not sufficient because this data room mixes contracts, claims tables, Excel formulas, scans, images, audio and protected PDFs. A pure keyword system is also insufficient for policy wording variants.

## Ingestion

| Source | Processing |
|---|---|
| Text PDFs | PyMuPDF text extraction by page |
| Scans | OCR cache keyed by source SHA-256; OCR only as fallback |
| Images | Reviewed OCR or local transcription cache |
| Word | Paragraph text, preserving section and tracked-change status outside the public index |
| Excel | Visible, current worksheet rows; formula-driven labour rates are calculated from the workbook inputs, while hidden and superseded sheets are excluded |
| Markdown | Paragraph/section chunks |
| Audio | Reviewed local ASR transcript, not an unverified guess |
| SQLite | Parameterized read-only SQL; no claim facts in the general vector index |
| Protected PDFs | Credential-bound specialized retrieval and explicit role checks |

## Chunking

Each public chunk should carry:

- source filename
- locator
- document type
- authority or status
- effective start date
- effective end date
- region
- wording/policy version
- exact clause or section label

Text is split first at clause or section boundaries, then into approximately 900-character chunks with overlap to preserve cross-sentence meaning. Spreadsheet data is chunked per worksheet and row. Formula text is never indexed as if it were a value; known labour-rate formulas are resolved from their base rates and tier multipliers. Each chunk must retain the source and locator used for citation.

Draft, archived, brochure, FAQ and under-review files must be excluded from official-policy answers or ranked only as non-authoritative context.

## Retrieval

Use Reciprocal Rank Fusion over:

- BM25 keyword ranking for exact identifiers and clause language
- character n-gram TF-IDF ranking for OCR, spelling and wording variants

Apply metadata filters before ranking:

- policy version
- effective date
- region
- authority/status
- source type

The dense-embedding layer may be added after a labelled retrieval baseline demonstrates a statistically meaningful recall improvement. It should be a reranker or third retrieval channel, not the first implementation.

## Cross-document precedence

Use the governing-source order already defined by LaneSure:

1. Applicable issued policy wording
2. Applicable add-on wording
3. Circular or circular amendment
4. Claims manual
5. SOP and desk bulletins
6. Marketing FAQ or brochure only for clarification

Older, draft and archived copies are not automatically authoritative.

## Structured query routing

The database router handles:

- claim status
- payable calculations
- claim counts and regional counts
- policy ownership
- claim items
- garage and staff records
- payment and grievance records

The document router handles:

- clauses
- depreciation rules
- deductibles
- intimation deadlines
- endorsements
- circular applicability
- manual procedures

## Evaluation

Measure recall@1 and recall@5 by source plus clause. Add separate tests for:

- scanned OCR
- worksheet rows
- protected media
- policy version routing
- region/city aggregation
- role authorization
- citation completeness
- refusal behavior
