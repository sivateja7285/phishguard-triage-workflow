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
