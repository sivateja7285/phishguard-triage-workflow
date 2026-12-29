# PhishGuard Triage Workflow (phishguard-triage-v1)

An automated phishing triage pipeline built in n8n that ingests sanitized email/URL payloads via webhook, extracts header and URL heuristics, queries URLhaus for threat intelligence, and routes submissions into triage verdicts.

## Planned Pipeline

1. Webhook trigger receives a sanitized email/URL payload
2. Normalize domains & parse SPF/DKIM/DMARC + From/Return-Path alignment
3. Enrich IOCs with rate-limit pacing
4. Route verdict (High, Medium, Low)
5. Post triage card & log summary

## Golden Test Set

* samples/benign.json
* samples/credential-lure.json
* samples/spoofed-header.json

## Architecture

Webhook (POST /phish-triage)
└─▶ Normalize (Code / JS)
└─▶ HTTP Request (URLhaus API)
└─▶ If (OR router)
├─ true  ─▶ Edit Fields  (HIGH - ESCALATE)
└─ false ─▶ Edit Fields1 (LOW / REVIEW)

## Repository Structure

phishguard-triage-workflow/
├── workflows/
│   └── phishguard-triage-v1.json
├── samples/
│   ├── benign.json
│   ├── credential-lure.json
│   └── spoofed-header.json
├── .gitignore
└── README.md

## Setup & Import (n8n)

Start n8n (for example, locally via Docker on http://localhost:5678). Open Workflows → Import from File and select workflows/phishguard-triage-v1.json. Open the HTTP Request node: confirm the URL is [https://urlhaus-api.abuse.ch/v1/url/](https://urlhaus-api.abuse.ch/v1/url/), and replace REPLACE_WITH_URLHAUS_AUTH_KEY in the Auth-Key header with your URLhaus API key (or move it to n8n credentials/environment configuration). Click Save. For continuous ingestion, toggle the workflow Active; for one-off checks, use Listen for test event on the Webhook node.

## Testing with Sample Payloads

Send a POST request with Content-Type: application/json using the files in samples/:

* Test URL (n8n listening): http://localhost:5678/webhook-test/phish-triage
* Production URL (workflow active): http://localhost:5678/webhook/phish-triage

curl -X POST http://localhost:5678/webhook-test/phish-triage 

-H "Content-Type: application/json" 

-d @samples/benign.json

curl -X POST http://localhost:5678/webhook-test/phish-triage 

-H "Content-Type: application/json" 

-d @samples/credential-lure.json

curl -X POST http://localhost:5678/webhook-test/phish-triage 

-H "Content-Type: application/json" 

-d @samples/spoofed-header.json

Expected output fields from both Edit Fields branches:
{
"verdict": "HIGH - ESCALATE",
"subject": "...",
"from": "...",
"url": "..."
}

## Security & Secret Hygiene

Never commit live API keys to workflows/*.json. Keep REPLACE_WITH_URLHAUS_AUTH_KEY as a placeholder in version control. If an API key was ever committed in earlier Git history, rotate/revoke it on abuse.ch and scrub Git history (for example, with git filter-repo) before keeping the repository public. HTTP Request uses onError: "continueRegularOutput" so transient API failures do not drop triage items; for stricter expression safety if response shapes change, reference $('Normalize').item.json.primary_url explicitly in the request body.
