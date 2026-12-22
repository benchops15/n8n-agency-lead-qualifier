# BenchOps 01 — Inbound Lead Capture & AI Qualifier (n8n)

> **Free, importable n8n workflow.** Every inbound form lead is scored **0–100** by AI, logged to your **Notion CRM**, flagged in **Slack** when it's hot (score ≥ 75), and answered with a personalized **Gmail draft** you review before sending.

Built by **BenchOps** — *Plug-and-play operating systems for modern operators.*

[![License: MIT](https://img.shields.io/badge/License-MIT-2563EB.svg)](LICENSE)
[![n8n](https://img.shields.io/badge/n8n-core%20nodes%20only-0F172A.svg)](https://n8n.io)
[![AI](https://img.shields.io/badge/AI-OpenAI%20%7C%20Claude-10B981.svg)](#swap-openai-for-claude)

---

## What it does

A lead fills out your website form (Tally, Typeform, Webflow, Framer, or anything that can POST JSON). In under a minute, without you touching it:

| Step | What happens |
|---|---|
| 1. **Capture** | Webhook `POST /benchops/lead-capture` receives the form submission and replies with the score as JSON. |
| 2. **Normalize** | Accepts `name` or `full_name`, `project_summary` or `message`, and fills safe defaults for missing fields. |
| 3. **Score (0–100)** | OpenAI (`gpt-4o-mini`, strict JSON mode) rates budget, problem clarity, timeline and fit, and returns a tier: **Hot** (75–100), **Warm** (45–74), **Nurture** (0–44). |
| 4. **Log** | Every lead is written to your Notion **Leads Pipeline** database with score, stage and source. |
| 5. **Alert** | Hot leads (score ≥ 75) post to Slack `#sales-leads` with the fit reason and recommended service. |
| 6. **Draft reply** | A personalized reply is saved as a **Gmail Draft** — never auto-sent. You review it and hit send. |

## Workflow diagram

```mermaid
flowchart LR
    A["Webhook<br/>Form lead (POST)"] --> B["Normalize Lead Payload"]
    B --> C["AI Scorer<br/>0–100 · Hot / Warm / Nurture"]
    C --> D["Notion CRM<br/>Log lead"]
    D --> E{"Hot Lead<br/>score ≥ 75?"}
    E -- Yes --> F["Slack<br/>Hot Lead Alert"]
    E -- Yes --> G["Gmail Draft<br/>Personalized reply"]
    E -- No --> G
    F --> H["Respond to Webhook<br/>JSON: score + tier"]
    G --> H
```

## What's in this repo

| File | Purpose |
|---|---|
| [`workflows/01-inbound-lead-capture-ai-qualifier.json`](workflows/01-inbound-lead-capture-ai-qualifier.json) | The n8n workflow (10 nodes incl. setup sticky note, core nodes only) |
| [`sample-webhook-payload.json`](sample-webhook-payload.json) | One realistic test lead, ready to `curl` into the webhook |
| [`LICENSE`](LICENSE) | MIT — free to use and modify |

## 3-minute import

**You need:** n8n (Cloud or self-hosted), an OpenAI API key, and Notion, Slack and Gmail accounts (free plans work).

1. **Import (30 sec).** In n8n: **Workflows → Add workflow → ⋯ → Import from File** → choose `workflows/01-inbound-lead-capture-ai-qualifier.json`. Read the amber **Setup Guide** sticky note on the canvas.
2. **Add credentials (90 sec).**
   - **OpenAI:** *Credentials → Header Auth* with Name `Authorization` and Value `Bearer sk-YOUR-OPENAI-KEY`. Select it on the **AI Qualify & Score Lead** node.
   - **Notion:** add your Notion integration token on **Log Lead in Notion CRM**, and share your Leads database with the integration.
   - **Slack:** connect Slack on **Alert Slack #sales-leads** and invite the bot to `#sales-leads` (or pick another channel).
   - **Gmail:** connect Gmail OAuth2 on **Create Gmail Draft Reply**.
3. **Set your Notion database (15 sec).** On **Log Lead in Notion CRM**, replace `REPLACE_WITH_LEADS_DATABASE_ID` with your database ID (the 32-character string in the database URL). Expected properties: a Title, `Email` (email), `Score` (number), `Stage` (select), `Source` (select).
4. **Test (45 sec).** Click **Listen for test event** / **Test workflow**, copy the **Test URL** from **Receive Lead Webhook**, then run:

```bash
curl -X POST "https://YOUR-N8N-HOST/webhook-test/benchops/lead-capture" \
  -H "Content-Type: application/json" \
  -d @sample-webhook-payload.json
```

You should get a JSON response like `{"status":"ok","lead":"Northstar Logistics","score":91,"tier":"Hot"}`, a new Notion row, a Slack alert, and a Gmail draft. When it works, **activate** the workflow and point your form tool at the **Production URL** (`/webhook/benchops/lead-capture`).

## Sample payload

```json
{
  "name": "Maya Lin",
  "email": "maya@northstarlogistics.io",
  "company": "Northstar Logistics",
  "website": "https://northstarlogistics.io",
  "budget": "$8,000/mo",
  "timeline": "Next 30 days",
  "project_summary": "We want to automate outbound lead enrichment in HubSpot and rebuild our paid search landing pages ahead of our Q2 launch.",
  "source": "Website Form"
}
```

## Customize

- **Change the ICP:** edit the system prompt inside **AI Qualify & Score Lead** (budget thresholds, ideal industries, reply tone).
- **Change the hot-lead threshold:** edit the `75` in **Is Hot Lead (>= 75)?**.
- **Swap OpenAI for Claude:** on **AI Qualify & Score Lead**, change the URL to `https://api.anthropic.com/v1/messages`, use Header Auth Name `x-api-key` with your Anthropic key, add header `anthropic-version: 2023-06-01`, adapt the request body to the Messages API format, and update **Parse AI Qualification** to read `content[0].text` instead of `choices[0].message.content`.
- **Skip a tool:** delete the Slack or Notion node and reconnect the arrows. The rest keeps working.

## Want all 10 agency workflows + 5-table Notion CRM?

This is Workflow #1 of the **BenchOps Agency AI Automation Operating Kit**. One-time purchase, no subscription.

| Tier | Price | What you get | Link |
|---|---|---|---|
| **Free Lead Qualifier** | $0 | Workflow #1 (this repo) + test payload | [Get it on Payhip](https://payhip.com/b/su2H6) |
| **Starter Pack** | $49 | Workflows #1, #3 (AI Proposal & SOW Generator) and #4 (Client Onboarding) | [Get the Starter Pack](https://payhip.com/b/IxKyz) |
| **Complete 10-Workflow Kit** | $149 | All 10 n8n workflows + AI prompt library + 5-table Notion CRM & Client Portal + agency SOPs + Quick-Start guide | [Get the Complete Kit](https://payhip.com/b/tvSsy) |
| **Commercial Multi-Client License** | $299 | Everything in the Complete Kit + rights to deploy and white-label for unlimited clients | [Get the Commercial License](https://payhip.com/b/1bd4V) |

Browse everything at **[payhip.com/benchops](https://payhip.com/benchops)**.

## Support

Questions or stuck on a credential? Email **benchops15@gmail.com**.

## License

[MIT](LICENSE) © 2026 BenchOps.
