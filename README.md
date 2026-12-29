# PhishGuard Triage Workflow (Low-Code SOC Automation)

Automated phishing triage pipeline built with n8n (self-hosted Community Edition), free threat-intelligence lookups (VirusTotal public tier & URLhaus), and webhook alerting.

## Planned Pipeline
1. Webhook trigger receives a sanitized email/URL payload
2. Normalize domains & parse SPF/DKIM/DMARC + From/Return-Path alignment
3. Enrich IOCs with rate-limit pacing
4. Route verdict (`High`, `Medium`, `Low`)
5. Post triage card & log summary

## Golden Test Set
- `samples/benign.json`
- `samples/credential-lure.json`
- `samples/spoofed-header.json`
# PhishGuard Triage Workflow (`phishguard-triage-v1`)

An automated phishing triage pipeline built in **n8n** that ingests email metadata via webhook, extracts header and URL heuristics, queries **URLhaus** for threat intelligence, and routes submissions into **HIGH - ESCALATE** or **LOW / REVIEW** verdicts.

## Architecture

```text
Webhook (POST /phish-triage)
  └─▶ Normalize (Code / JS)
        └─▶ HTTP Request (URLhaus API)
              └─▶ If (OR router)
                    ├─ true  ─▶ Edit Fields  (HIGH - ESCALATE)
                    └─ false ─▶ Edit Fields1 (LOW / REVIEW)
