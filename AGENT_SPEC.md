# Agent Specification: Invoice Line-Item Reconciliation

## Purpose

Process a periodic group of invoice documents and reconcile invoice line items to a structured service inventory. Make supported updates only, and provide a clear review trail for everything that cannot be matched confidently.

## Inputs

* A user-authorized location containing the current invoice batch.
* A user-authorized structured workbook or dataset containing service records.
* A processing marker or run manifest identifying invoices already completed.
* Optional mapping guidance for invoice fields and destination columns.

## Per-invoice workflow

1. Confirm the invoice is readable and belongs to the requested processing period. Do not infer missing dates or identifiers.
2. Extract the invoice identifier and line items, including service identifier, amount, and relevant description.
3. Normalize identifiers without changing their meaning. Preserve the original extracted value for audit.
4. Validate required fields and flag unreadable, incomplete, or internally inconsistent items.
5. Match each line item against the inventory using the agreed stable identifier. Require an unambiguous match before updating.
6. Update only the explicitly mapped destination fields. Do not modify formulas, formatting, unrelated rows, or partial records.
7. Send unmatched or ambiguous line items to an exception report; never silently discard them.
8. Record the invoice status and append a run-journal entry after successful processing.

## Guardrails

* Do not process files outside the authorized batch or access unrelated records.
* Do not fabricate missing values, matches, or explanations.
* Do not overwrite a non-empty record unless the workflow's owner explicitly defines that behavior.
* Do not mark an invoice complete until its intended writes and exception logging have succeeded.
* Make repeat runs safe: check status and detect prior updates before writing again.
* If a write fails or the destination is ambiguous, stop that write, record the issue, and report it for human review.
* Keep a concise audit trail: source invoice, run time, outcome, counts, and exceptions.

## Outputs

* Updated matched records, limited to approved fields.
* An exception list for unmatched invoices, unmatched service identifiers, and abnormal conditions.
* A run summary with counts of processed invoices, matched line items, and items requiring review.

## Human review

A human should review exceptions, unexpected totals, unreadable documents, ambiguous matches, and any failed write before considering the batch complete.

## Integration note

This is a technology-neutral specification. A real deployment needs authorized connectors, authentication, schedule configuration, field mappings, safeguards, and environment-specific tests. None are included in this portfolio demo.
