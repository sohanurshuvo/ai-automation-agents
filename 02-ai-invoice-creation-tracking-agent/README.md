\# AI Invoice Creation \& Tracking Agent



An automated client invoicing and status-tracking workflow built with \*\*self-hosted n8n\*\*, \*\*Google Gemini\*\*, \*\*Google Sheets\*\*, \*\*Google Docs\*\*, \*\*Google Drive\*\*, and \*\*Gmail\*\*. Whenever a new billing entry is logged, the agent dynamically generates a custom PDF invoice, emails it to the client, and updates the tracking sheet in real time.



!\[Workflow Diagram](./workflow-diagram.png)



\## Key Features



1\. \*\*Automated Trigger \& AI Formatting:\*\*

&#x20;  - Watches for new rows added to the client billing spreadsheet (`Google Sheets Trigger`).

&#x20;  - Uses \*\*Google Gemini\*\* and custom \*\*JavaScript\*\* parsing to structure line items, tax/totals, and personalized email copy.



2\. \*\*Dynamic PDF Invoice Generation:\*\*

&#x20;  - Duplicates a master invoice template in \*\*Google Drive\*\*.

&#x20;  - Populates client details, invoice numbers, and itemized totals into the \*\*Google Docs\*\* copy and exports it as a clean PDF.



3\. \*\*Automated Dispatch \& Tracking:\*\*

&#x20;  - Sends the generated PDF invoice directly to the client via \*\*Gmail\*\*.

&#x20;  - Updates the original row in \*\*Google Sheets\*\* to mark the invoice as sent and track payment status.



\## Tech Stack

\- \*\*Workflow Orchestration:\*\* n8n (Self-Hosted)

\- \*\*AI / LLM:\*\* Google Gemini API

\- \*\*Document \& Storage:\*\* Google Docs \& Google Drive

\- \*\*Database \& Tracking:\*\* Google Sheets

\- \*\*Email:\*\* Gmail



\## Setup Instructions

1\. Import `workflow.json` into your n8n instance.

2\. Prepare a Google Sheet for client billing entries and a Google Docs invoice template with placeholder tags.

3\. Connect your \*\*Google Sheets\*\*, \*\*Google Gemini\*\*, \*\*Google Drive\*\*, \*\*Google Docs\*\*, and \*\*Gmail\*\* credentials in n8n.

4\. Map your Spreadsheet ID and Template File ID in the respective nodes, then activate the workflow.

