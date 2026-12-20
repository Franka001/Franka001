# AI Automation Solutions
### Zaryn Data & AI Automation Solutions

**Purpose:** Demonstrate how AI and workflow automation can reduce repetitive business work while preserving data quality, traceability, and human oversight.

> **Project status:** Portfolio architecture and implementation plan. The diagrams describe a proposed solution; they do not claim a deployed production workflow. Build and test each component before describing it as implemented.

## Business Use Case: Invoice and Purchase Order Processing

A distribution or manufacturing business receives invoices and purchase orders as email attachments or uploaded documents. Staff manually read the documents, enter fields into spreadsheets or business systems, and investigate missing or inconsistent information.

Zaryn's proposed automation reduces manual rekeying by combining workflow orchestration, AI extraction, deterministic validation, a review queue, and structured data storage.

## Proposed Capabilities

1. Capture a document from an approved inbox or upload location.
2. Check file type, size, and basic security conditions.
3. Extract fields such as document number, supplier, date, currency, line items, quantities, and totals using an AI model.
4. Validate required fields, numeric totals, supplier references, and possible duplicates using deterministic rules.
5. Route low-confidence or mismatched records to a human review queue.
6. Store approved structured records in a customer-authorized database or business application.
7. Produce operational status and exception reporting in Power BI.
8. Log processing outcomes and support safe retry without duplicate posting.

## High-Level Architecture

See the [AI document automation architecture source](architecture/ai-document-automation.mmd). GitHub renders Mermaid when diagram source is placed in a fenced `mermaid` block; the source file is also available for reuse.

The Mermaid source is available at [architecture/ai-document-automation.mmd](architecture/ai-document-automation.mmd).

## Workflow and Human Review

See the [processing workflow diagram source](architecture/processing-workflow.mmd).

See [architecture/processing-workflow.mmd](architecture/processing-workflow.mmd).

## Suggested Technology

| Layer | Candidate technology | Responsibility |
|---|---|---|
| Intake | Approved email inbox, upload folder, or customer API | Receive documents |
| Orchestration | n8n or Power Automate | Coordinate workflow steps |
| AI extraction | OpenAI API or approved model service | Extract candidate structured fields |
| Validation | Python and SQL | Apply deterministic business rules |
| Data store | SQL Server or customer-approved database | Store validated records and processing status |
| Reporting | Power BI | Show throughput, exceptions, and processing status |
| Secrets | Customer-approved secrets manager | Protect API keys and credentials |

Choose one workflow platform for the initial pilot rather than deploying both n8n and Power Automate without a clear need.

## Initial Data Fields

| Entity | Example fields |
|---|---|
| Document | document_id, document_type, source_file_name, received_at, processing_status |
| Supplier | supplier_id, supplier_name, supplier_reference |
| Invoice | invoice_number, invoice_date, currency, subtotal, tax, total |
| Invoice line | line_number, description, quantity, unit_price, line_total |
| Review | review_status, reviewer, review_notes, reviewed_at |
| Processing log | workflow_run_id, step_name, outcome, occurred_at, error_code |

Use synthetic values in this portfolio. Do not upload real invoices or personal information.

## Validation and Safety Rules

- Treat AI output as an untrusted candidate, not an authoritative record.
- Validate schema, required fields, data types, currency, arithmetic, and supplier identifiers.
- Check duplicate document identifiers and idempotency keys before creating records.
- Require human review when fields are missing, confidence is low, totals do not reconcile, or supplier identity is uncertain.
- Do not automatically approve payments or make irreversible accounting changes.
- Keep original documents in the customer's approved storage location and apply its access and retention policy.
- Keep secrets out of workflow exports, logs, source code, and Git history.
- Log processing status and error codes while minimizing sensitive content in logs.
- Design retry and recovery behavior so a repeated run does not create duplicate records.

## Portfolio Implementation Roadmap

- [ ] Create synthetic invoice and purchase-order samples.
- [ ] Define the extraction JSON schema and validation rules.
- [ ] Build an n8n workflow in a local development environment.
- [ ] Connect a test AI API account and protect its credentials.
- [ ] Implement Python validation and duplicate detection.
- [ ] Add a SQL schema and test database.
- [ ] Add an exception review step and simulate approval/rejection.
- [ ] Test malformed documents, low-confidence extraction, duplicate uploads, API failure, and retry.
- [ ] Add a Power BI sample report using synthetic processing results.
- [ ] Record a demonstration and document verified results.

## Success Measures to Test

Measure baseline and pilot results using the same document sample:
- Median staff handling time per document.
- Percentage of documents routed to manual review.
- Field-level extraction accuracy against labeled ground truth.
- Duplicate prevention and reconciliation pass rate.
- Processing failures and successful recovery after retry.

Do not publish performance claims until measured and reproducible.

## Related Documents

- [Pricing and delivery guide](docs/pricing-and-delivery.md)
- [Workflow implementation notes](../workflows/README.md)
- [Main Zaryn portfolio](../README.md)

## Contact

[admin@zaryndata.onmicrosoft.com](mailto:admin@zaryndata.onmicrosoft.com)
