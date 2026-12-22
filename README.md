# Monthly Delivery Overage Review

A client package includes eight designs per month. The delivery log shows nine new designs and two revisions. This n8n workflow counts one extra design and lists the evidence for review before billing.

## Workflow screenshot

![Monthly Delivery Overage Review Workflow](1.png)

> The screenshot shows the original Arabic workflow. The downloadable workflow uses English node names, spreadsheet headers, statuses and reports.

## Try a sample review

Create a Google Sheets tab named **Delivery Log**. Paste this tab-separated sample into A1. Keep the date display in YYYY-MM-DD format.

~~~text
Client ID	Deliverable Type	Delivery ID	Delivery Date	Entry Type	Original ID	Status	Reference
C1	Design	D1	2026-03-02	New		Delivered	Proof-01
C1	Design	D2	2026-03-05	New		Delivered	Proof-02
C1	Design	R1	2026-03-06	Revision	D1	Delivered	Proof-03
C1	Design	D3	2026-03-09	New		Delivered	Proof-04
~~~

1. Import [workflow.json](workflow.json) into n8n.
2. Connect a Google Sheets OAuth2 credential with read access in **Read Delivery Log**.
3. In **Package Settings**, set clientId to C1, month to 2026-03, deliverableType to Design and includedUnits to the number 2. Enter your spreadsheetId and confirm the sheetName.
4. Run **Start Package Review** manually and inspect **Delivery Overage Report**.

Expect three new deliveries, one revision and one extra item, D3. Change the date of D3 to 2026-03-05 and rerun. The extra count remains one, but D2 and D3 now share the boundary date. The report lists both for manual review and leaves candidateExtras empty.

## Counting rules

- Review one client, calendar month and deliverable type per run. Use the agreed monthly allowance from 0 to 10,000. Unused units do not roll over.
- Keep the eight headers exactly as shown in columns A through H. Use consistent capitalization for IDs, types and statuses.
- Give every entry a distinct delivery ID within the same client and type across all months. Include a verifiable reference for each delivered item.
- Mark original items as **New** and leave Original ID blank. Mark revisions as **Revision** and provide the original delivery ID. The original can come from an earlier month. Keep it in the same log.
- Use **Delivered** for completed work. The workflow skips **Draft**, **Cancelled** and **In progress** rows.
- A missing or invalid date can block a report because the workflow cannot determine the month. Fix incomplete rows before relying on the count.

## Reading the result

| State | Action |
| --- | --- |
| within_package | Verified new deliveries fit the allowance. |
| review_overage | Review extraCount and candidateExtras. If requiresSameDayReview is true, inspect tiedDeliveries. |
| needs_review | Check the row numbers and reasons in problems. The workflow withholds overage recommendations until the data is corrected. |
| ledger_schema_error | Check the header row for missing or duplicate labels. |
| ledger_unavailable | Check Google Sheets access, the spreadsheet ID and the tab name. |

The workflow reads the log without changing it. It does not calculate fees, issue invoices or contact clients.

## Validation

Twenty-two local scenarios passed using simulated Google Sheets responses. Verify the live connection with a test sheet after import.

[Project summary](PROJECT_SUMMARY.md) · [Security policy](SECURITY.md) · [MIT license](LICENSE)
