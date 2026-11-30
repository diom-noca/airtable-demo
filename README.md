# Airtable: update a record status and download the record

The [Airtable integration](https://noca.ai/integrations/airtable/) connects Noca to Airtable records. This demo is a public page that resembles the product, using mock data. It does not sign in to a live account.

## What the demo does

The page is laid out like the product and filled with mock records for Harbor Analytics GmbH, Northwind Retail Inc., and Lumen Freight LLC. Changing a status downloads an updated record.

There is no public Noca URL yet. Add it to `demo_url` when the published view link loads without a sign-in.

## Flow

```mermaid
flowchart LR
  list[Airtable record list] --> change[Change a status]
  change --> file[Download updated record]
```

## Quick start

1. Read the prompt below.
2. Paste it into Noca and publish the page.
3. Change one status and download the record.
4. Create a free Noca account if you need one: [sign up](https://app.noca.ai/signup?utm_source=github&utm_medium=referral&utm_campaign=airtable-demo).

## The exact prompt

```text
Create a public page that looks like an Airtable grid named Vendor intake. Show columns Company, Status, and Owner. Prefill Harbor Analytics GmbH, Northwind Retail Inc., and Lumen Freight LLC. Changing a status downloads the row. Do not connect a live Airtable account. No login.
```

## How it works

The prompt asks for the record list, not a live connection. Noca builds the page from the fictional records. This repository stores the prompt and the product links. It does not call the Airtable API. A real Airtable connection can replace the records after the page works. When you publish the view URL, that link becomes the live demo.

## FAQ

### Where is the live demo?

A public view URL is added here after the record page is published in Noca. Until then, the prompt in demo/prompt.md is the demo.

### Does this demo connect to a live Airtable account?

No. It uses three fictional records so the demo does not need a paid Airtable account. Harbor Analytics GmbH, Northwind Retail Inc., and Lumen Freight LLC are not real customers.

### What should happen when a status changes?

The page should download an updated record record. A dialog with only Done is not enough for this demo.

### Can I run Airtable actions from Claude or ChatGPT?

Yes, through the Noca MCP Server once a real Airtable connection exists. This connector does not have its own MCP page. Do not paste a workspace URL or a Airtable token into this repo.

### Why is there no Airtable API script?

A local script would not show the Noca Airtable integration. The published page is the demo. A live account can replace the sample records later.

### How is this different from the Salesforce demo?

The Salesforce demo shows opportunities and stages. This demo shows Airtable records and statuses, using fictional data.

## Related Noca products

- [Airtable Integration](https://noca.ai/integrations/airtable/)
- [Integration Platform](https://noca.ai/integration-automation/)
- [Noca Flows (Prompt to Flow)](https://noca.ai/prompt-to-flow/)
- [Noca MCP Server](https://noca.ai/mcp/)
- Solution: [All solutions](https://noca.ai/solutions/)
- Customer story: [All customer stories](https://noca.ai/customers/)
- Comparison: [Noca vs Zapier](https://noca.ai/compare/noca-vs-zapier/)

## About Noca

Noca is an AI business automation platform that combines apps, forms, document generation, e-signatures, workflows, AI agents and 60+ enterprise integrations (Salesforce, NetSuite, SAP, Priority, HubSpot, monday.com and more). Teams build with natural-language prompts and run their processes from ChatGPT, Claude and Grok through the Noca MCP Server.
