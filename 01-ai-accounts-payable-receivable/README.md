\# AI-Assisted Accounts Payable \& Receivable (AP/AR) Agent



An automated financial back-office agent built with \*\*self-hosted n8n\*\*, \*\*Google Gemini\*\*, \*\*Google Sheets\*\*, and \*\*Gmail\*\*. It eliminates manual invoice data entry and automates overdue payment follow-ups without relying on paid third-party SaaS subscriptions.



!\[Workflow Diagram](./workflow-diagram.png)



\## Key Features



1\. \*\*Automated Accounts Payable (AP) Extraction:\*\*

&#x20;  - Monitors incoming Gmail messages matching invoice/bill/receipt keywords.

&#x20;  - Uses \*\*Google Gemini\*\* to extract structured vendor details, invoice numbers, dates, and due amounts.

&#x20;  - Parses and logs clean records automatically into the `Payables` tab of Google Sheets.



2\. \*\*Automated Accounts Receivable (AR) Follow-Ups:\*\*

&#x20;  - Runs on a scheduled trigger to check the `Receivables` tab for unpaid and overdue client invoices.

&#x20;  - Uses \*\*Google Gemini\*\* to draft polite, context-aware payment reminder emails.

&#x20;  - Sends reminders via Gmail and updates `Reminder\_Count` and `Last\_Reminded` timestamps in Google Sheets.



\## Tech Stack

\- \*\*Workflow Orchestration:\*\* n8n (Self-Hosted)

\- \*\*AI / LLM:\*\* Google Gemini API

\- \*\*Database:\*\* Google Sheets (`AI\_AP\_AR\_System\_DB`)

\- \*\*Email:\*\* Gmail



\## Setup Instructions

1\. Import `workflow.json` into your n8n instance.

2\. Create a Google Sheet with two tabs: `Payables` and `Receivables`.

3\. Connect your \*\*Gmail\*\*, \*\*Google Sheets\*\*, and \*\*Google Gemini\*\* credentials in the respective n8n nodes.

4\. Update the Document ID in the Google Sheets nodes to match your spreadsheet, then activate the workflow.

