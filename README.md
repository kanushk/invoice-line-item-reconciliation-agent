# Invoice Line-Item Reconciliation Agent

A public-safe showcase of an AI agent workflow for reconciling invoice line items against a structured service inventory.

> **Portfolio demo:** This repository describes a generic workflow using fictional sample data. It contains no employer, customer, or production-system information. It is a sanitized showcase specification—not an export of the original agent runtime, runnable integration, or production-ready financial control.

## What it does

The agent is designed to process a periodic batch of invoice documents, extract service-level charges, match those charges to existing inventory records, and surface anything that needs human review.

## Workflow

1. Identify the current invoice batch and the associated inventory workbook.
2. Check processing status to avoid reprocessing completed invoices.
3. Extract invoice identifiers, service identifiers, line-item amounts, and relevant notes.
4. Validate extracted values and match records using a stable service identifier.
5. Update only the intended fields on exact matches; preserve unrelated cells and workbook formatting.
6. Record unmatched invoices, unmatched service IDs, and unusual conditions in reviewable exception logs.
7. Append a concise run journal and report processed, matched, and flagged items.

## Design principles

* **Traceability:** Keep enough invoice and run context to investigate each change.
* **Conservative writes:** Do not guess a match or overwrite unrelated data; route ambiguous cases to review.
* **Idempotency:** Use processing status or another explicit marker to prevent duplicate updates.
* **Exception visibility:** Keep unmatched and abnormal cases visible rather than silently dropping them.
* **Human oversight:** Treat the output as an operational aid; review exceptions and validate writes.

## Repository contents

* `AGENT_SPEC.md` — sanitized goal, inputs, workflow, guardrails, and outputs.
* `sample_invoice_lines.csv` — entirely fictional sample rows, including an unmatched service ID.

## How to evaluate the demo

Use `sample_invoice_lines.csv` to discuss or prototype the extraction, matching, and exception-reporting steps. The sample is illustrative only; it is not connected to a live document store or workbook.

## Limitations

This repository intentionally excludes credentials, internal prompts, private documents, real invoice data, customer identifiers, and vendor-specific integration details. The workflow specification can be adapted to an authorized environment, but connectors, authentication, scheduling, and write operations must be implemented and tested separately.

## Uploading to GitHub

1. Create a new repository on GitHub. Choose a neutral name such as `invoice-line-item-reconciliation-agent`.
2. If you want to show this publicly, set repository visibility to **Public**. Review the files before making that choice.
3. Upload the files in this folder (not the ZIP itself) using **Add file → Upload files**.
4. Commit with a message such as `Add sanitized agent workflow showcase`.
5. Open the published README and confirm the repository contains only these demo files and fictional data.

