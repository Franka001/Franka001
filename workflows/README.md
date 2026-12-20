# Workflow Implementation Notes
### Zaryn Data & AI Automation Solutions

This folder is reserved for version-controlled workflow definitions and implementation notes.

## Proposed initial workflow

**Project:** Invoice and purchase-order processing.

**Candidate platform:** n8n Community Edition for local prototyping. Power Automate may be selected instead where a customer's Microsoft 365 environment, licensing, governance, and connectors make it the better fit.

## Planned workflow stages

1. Receive a document from an approved test source.
2. Validate file type and size; reject unsupported files.
3. Generate an idempotency key and check for duplicates.
4. Call the AI extraction service using a documented schema.
5. Validate extracted fields with deterministic Python or SQL rules.
6. Route uncertain or invalid records to human review.
7. Write approved records to a test database.
8. Log the workflow run and processing result.
9. Expose synthetic status data for reporting.

## Export and secret-handling rules

- Export workflow JSON only after the workflow is built and tested.
- Remove credential values and environment-specific secrets from exports.
- Use placeholders and document required environment variables.
- Never commit API keys, OAuth tokens, passwords, customer documents, or production connection strings.
- Record tested platform versions and dependencies.

## Current status

No executable workflow is included yet. The architecture and validation requirements are documented in [the AI automation showcase](../ai-automation/README.md).