# n8n AI Lead Qualifier: Webhook → GPT → Google Sheets

When someone submits a contact form, this workflow:
1. receives the lead through a webhook (any form tool works: Webflow, WordPress, Typeform, plain HTML)
2. asks GPT to **score the lead (0–100)**, label it hot, warm, cold or spam, summarise it, and **draft a reply email**
3. adds a row to a Google Sheet (timestamp, name, email, company, message, category, score, summary, draft_reply)
4. returns `{ok, category, score}` to the form

The business owner sees the best leads first and has a reply ready to send, which saves 5–10 minutes per lead.

## Setup (10 minutes)
1. Run n8n for free: `npx n8n` (needs Node 18+) or `docker run -it --rm -p 5678:5678 n8nio/n8n`. Then open http://localhost:5678.
2. Go to **Workflows → Import from File → `ai_lead_qualifier.json`**.
3. Credentials:
   - **OpenAI - Score Lead** node: create an "OpenAI" credential with your API key.
     The model is set in the JSON body (`gpt-4o-mini`). Change it to OpenAI's current cheapest chat model if needed.
   - **Google Sheets** node: connect your Google account. Create a sheet with a tab named `Leads` and the header row:
     `timestamp | name | email | company | message | category | score | summary | draft_reply`.
     Then replace `PASTE_YOUR_GOOGLE_SHEET_ID` with the ID from the sheet URL.
4. Click **Test workflow**, then send a test lead:
```bash
curl -X POST http://localhost:5678/webhook-test/new-lead \
  -H "Content-Type: application/json" \
  -d '{"name":"Priya Shah","email":"priya@acme.io","company":"Acme Dental (12 clinics)","message":"We need a booking chatbot on our site within 2 weeks, budget around $2k."}'
```
Expected result: a "hot" lead with a score of about 85–95, a new row in the sheet, and the JSON response.

## Possible extensions (good for upsells)
- An IF node on `score >= 70` that sends a Slack or Gmail alert
- A HubSpot or Pipedrive node instead of Sheets
- Auto-sending the draft reply after approval

*I build n8n, Make and Zapier automations. Contact me on Upwork/Fiverr.*
