# Monthly Delivery Overage Review

**Purpose** — Help a freelancer compare delivered work with a monthly client allowance while keeping revisions separate.

~~~text
Manual start → Select client, month, type and allowance
  → Read the delivery log → Validate IDs, dates and references
  → Separate original deliveries from revisions
  → Compare verified new items with the allowance
  → Return supporting rows or flag issues for review
~~~

**Decision** — The reviewer checks the agreement and evidence before deciding whether any extra work is billable.

**Tools** — n8n, JavaScript and the Google Sheets API.
