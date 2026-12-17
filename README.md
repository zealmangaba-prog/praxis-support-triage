# Praxis Clinical — Automated Support Triage Pipeline

An event-driven AI support triage system built with **Make.com**, **Google Gemini AI**, **Google Sheets**, and **Gmail** to automate onboarding and troubleshooting emails for **Praxis Clinical** (an offline desktop application for South African registered counsellors and psychologists, distributed as `.dmg` and `.exe`).

## Architecture

`Gmail Selective Filter (to:zeal@praxisclinical.co.za)` → `Make Mailhook` → `Loop-Blocker Filter` → `Gemini AI (JSON Classifier)` → `Parse JSON (Regex Sanitization)` → `Google Sheets (Audit Log)` → `Router (3 Branches)`

1. **Branch 1 — macOS Gatekeeper (`os = macOS`, `issue_type = security_warning`, `confidence = high`):** Automatically sends step-by-step `.dmg` "unidentified developer" resolution instructions.
2. **Branch 2 — Windows SmartScreen (`os = Windows`, `issue_type = security_warning`, `confidence = high`):** Automatically sends step-by-step `.exe` SmartScreen bypass instructions.
3. **Branch 3 — Fallback:** Creates a Gmail draft for human review whenever confidence is `low` or the issue involves bugs, download links, or pilot feedback.

## Key Engineering Highlights & Debugging Notes

* **Deterministic JSON Extraction:** Enforced a strict JSON schema in Gemini and paired it with a regex sanitizer in Make's `Parse JSON` module (`{{replace(3.result; "/^[\s\S]*?(\{[\s\S]*\})[\s\S]*$/"; "$1")}}`) so occasional markdown code fences or prose never break downstream parsing.
* **Loop Prevention:** Added a pre-AI filter right after the Mailhook so system notifications (e.g., Google forwarding verification emails) and self-triggered replies drop immediately without consuming LLM credits.
* **OAuth Scope & Filter Hardening:** Re-authorized Gmail/Google Sheets connections with full read/write scopes to eliminate `403` errors, standardized router conditions on case-insensitive text operators, and resolved silent routing drops caused by trailing whitespace in filter strings.
* **Production Trigger Isolation:** Configured a selective Gmail forwarding filter (`to:zeal@praxisclinical.co.za`) with global forwarding disabled so only support traffic hits the webhook.

## Setup

1. Import `blueprint.json` into Make.com.
2. Connect your Google Gemini AI, Google Sheets, and Gmail accounts.
3. Copy the generated Mailhook address and configure a selective `to:` forwarding filter in Gmail (leaving global forwarding disabled).
4. Map your target Google Sheet columns (`OS`, `Issue Type`, `Confidence`, `Summary`).
5. Activate the scenario and test with a sender account different from the receiving support inbox.
