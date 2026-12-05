# AI-Powered B2B Outbound & Lead Enrichment Pipeline

An automated GTM and Revenue Operations pipeline built with **n8n**, **Google Sheets (Apps Script)**, **Cloudflare Tunnel**, **Jina Reader**, and **Google Gemini** that eliminates manual pre-call account research and scores B2B prospects against a defined Ideal Customer Profile (ICP).

## Workflow Overview

![n8n Workflow](0f4d9124-ea7e-4f05-a093-753f329eafa2.png)

## Sample Enrichment Output (*FlowLedger* — B2B FinTech API)

Evaluated using a mock B2B FinTech API (*FlowLedger*, focused on SEPA payouts and invoice reconciliation):

| Company | Fit Score | ICP Tier | Outcome |
| :--- | :---: | :---: | :--- |
| **Personio** | 90 | Tier A | Priority outbound ready |
| **Moss** | 92 | Tier A | Priority outbound ready |
| **Hofpfisterei** | 0 | Disqualified | Brick-and-mortar retail bakery (non-ICP) |
| **Stripe** | 30 | Low Fit | Global payment rail provider itself |

![Google Sheets Output](2e0dc87e-ff16-4738-9c2c-ef8a68f8ecbf.png)

## Architecture & Data Flow
1. **Trigger & Batching (`Google Sheets + Apps Script`):** Custom `🚀 Lead AI` menu scans for `Pending` leads and posts row-by-row JSON payloads to the `n8n` webhook to avoid request timeouts.
2. **Web Extraction & Cleaning (`n8n` + `Jina Reader` + `Code`):** Fetches target company pages via `r.jina.ai`, strips HTML/script noise in JavaScript, and falls back gracefully when sites block scraping.
3. **Structured AI Qualification (`Google Gemini`):** Scores ICP fit (`0–100`), summarizes the company, identifies operational bottlenecks around SEPA payouts and reconciliation, and drafts a persona-specific cold email opener in strict JSON.
4. **Tier Routing (`n8n` IF Node):** Splits leads at an `80+` threshold into **Tier A (`>= 80`)** priority outbound vs. **Tier B/C (`< 80`)** nurture/disqualification.
5. **Live Write-Back:** Returns enriched fields to Apps Script and updates status to `Done`.

## Setup
1. Import `workflow.json` into `n8n` and replace `YOUR_GEMINI_API_KEY` in the Gemini HTTP node.
2. Expose your local `n8n` instance (`http://localhost:5678`) via Cloudflare Tunnel (`npx cloudflared tunnel --url http://localhost:5678`) or host `n8n` publicly.
3. Add the Apps Script menu script to your Google Sheet with your `/webhook/enrich-leads` endpoint.
