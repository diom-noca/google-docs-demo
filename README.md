# Google Docs: update a document status and download the record

The [Google Docs integration](https://noca.ai/integrations/google-docs/) connects Noca to Google Docs documents. This demo is a public page with three fictional documents. It does not sign in to a live Google Docs account.

## What the demo does

The list has three fictional documents for Harbor Analytics GmbH, Northwind Retail Inc., and Lumen Freight LLC. Each has a status. Changing a status downloads an updated record.

[Open the live Google Docs demo](https://app.noca.ai/s/020Vq4t).

## Flow

```mermaid
flowchart LR
  list[Google Docs document list] --> change[Change a status]
  change --> file[Download updated record]
```

## Quick start

1. [Open the live demo](https://app.noca.ai/s/020Vq4t).
2. Change a document status and download the updated record.
3. To rebuild the demo, paste the prompt below into Noca.
4. Create a free Noca account if you need one: [sign up](https://app.noca.ai/signup?utm_source=github&utm_medium=referral&utm_campaign=google-docs-demo).

## Build with the real integration

[Copy the connected Google Docs workflow prompt](demo/integration-prompt.md) to create a vendor summary from a form submission. This requires a connected test Google account.

## The exact prompt for the sample app

```text
Create a public page that shows a Google Docs document list. Prefill three fictional documents for Harbor Analytics GmbH, Northwind Retail Inc., and Lumen Freight LLC, each with a status. Changing a status downloads an updated record. Do not connect a live Google Docs account. No login.
```

## How it works

The prompt asks for the document list, not a live connection. Noca builds the page from the fictional records. This repository stores the prompt and the product links. It does not call the Google Docs API. A real Google Docs connection can replace the records after the page works.

## FAQ

### Where is the live demo?

Open the live Google Docs demo at https://app.noca.ai/s/020Vq4t. It shows fictional documents and does not connect to a live Google Docs account.

### Does this demo connect to a live Google Docs account?

No. It uses three fictional documents so the demo does not need a paid Google Docs account. Harbor Analytics GmbH, Northwind Retail Inc., and Lumen Freight LLC are not real customers.

### What should happen when a status changes?

The page should download an updated document record. A dialog with only Done is not enough for this demo.

### Can I run Google Docs actions from Claude or ChatGPT?

Yes, through the Noca MCP Server once a real Google Docs connection exists. This connector does not have its own MCP page. Do not paste a workspace URL or a Google Docs token into this repo.

### Why is there no Google Docs API script?

A local script would not show the Noca Google Docs integration. The published page is the demo. A live account can replace the sample documents later.

### How is this different from the Salesforce demo?

The Salesforce demo shows opportunities and stages. This demo shows Google Docs documents and statuses, using fictional data.

## Related Noca products

- [Google Docs Integration](https://noca.ai/integrations/google-docs/)
- [Integration Platform](https://noca.ai/integration-automation/)
- [Noca Flows (Prompt to Flow)](https://noca.ai/prompt-to-flow/)
- [Noca MCP Server](https://noca.ai/mcp/)
- Solution: [All solutions](https://noca.ai/solutions/)
- Customer story: [All customer stories](https://noca.ai/customers/)
- Comparison: [Noca vs Zapier](https://noca.ai/compare/noca-vs-zapier/)

## About Noca

Noca is an AI business automation platform that combines apps, forms, document generation, e-signatures, workflows, AI agents and 60+ enterprise integrations (Salesforce, NetSuite, SAP, Priority, HubSpot, monday.com and more). Teams build with natural-language prompts and run their processes from ChatGPT, Claude and Grok through the Noca MCP Server.
