---
name: whatsapp-lgpd-compliance
description: Audits WhatsApp AI automations, message logs, audio transcriptions, and CRM/LLM integrations against LGPD (Brazil) and GDPR privacy requirements. Make sure to use this skill whenever a WhatsApp workflow collects CPF, medical records, PIX receipts, addresses, or stores chat logs across Make.com, CRMs, and external LLM APIs.
---

# WhatsApp LGPD & Privacy Compliance (`whatsapp-lgpd-compliance`)

Practical pre-production privacy audit for WhatsApp AI workflows handling customer personal data (PII), health info, financial documents, and chat logs under LGPD (Brazil) and GDPR principles.

> **Disclaimer:** This skill provides an operational and technical governance checklist, not formal legal counsel. Consult a DPO or privacy lawyer for regulated healthcare, financial, or HR deployments.

## Core Audit Areas

### 1. Sensitive Data (Dados Sensíveis) in Chat & Media
- Flag workflows receiving CPF, RG, health exams/symptoms, medical prescriptions, or PIX receipts over WhatsApp.
- Require **PII redaction/masking** before sending text to external LLM APIs whenever the model does not need raw identifiers.
- Disable permanent storage of raw media files (PDFs/images/audios) in unsecured public URLs or unencrypted spreadsheets.

### 2. Consent, Notice & Instant Opt-Out
- Include a short, clear privacy notice on first automated interaction when collecting personal data.
- Enforce an automatic, instant opt-out keyword (`SAIR`, `PARAR`, `STOP`) that updates the CRM/Data Store suppression list immediately.

### 3. LLM & Gateway Data Processing
- Confirm commercial API tier with **zero-training-on-API-data** (e.g., Gemini API paid tier, Anthropic API, OpenAI API) rather than consumer chat tools.
- Document every sub-processor in the chain (WhatsApp Gateway -> Orchestrator like Make.com -> LLM Provider -> CRM/ERP).

### 4. Access Control (RBAC) & Retention Policy
- Restrict who can view full WhatsApp transcripts and customer PII inside AppSheet, Power BI, CRM, or Make logs.
- Define a concrete retention TTL (e.g., purge raw Make execution logs after 30 days; anonymize closed chat buffers after 90 days) and a deletion procedure for data-subject requests.

## Output Format
1. **Data Flow & PII Inventory Table** (`Data Type` | `Sensitivity` | `Where It Flows` | `Mask/Protect Action`)
2. **LGPD Risk Matrix** (`Risk` | `Severity` | `Required Fix Before Go-Live`)
3. **Go-Live Privacy Checklist** (binary `[ ]` items)

## Concrete Example

**User Input:** "Patients send their CPF and prescription photos to our WhatsApp bot, which saves them in Google Sheets and sends them to an AI API."

**Expected Output Summary:**
1. PII Inventory flagging CPF and health prescriptions as High Sensitivity.
2. Required fixes: strip/mask CPF before LLM prompt, disable public image URLs, use zero-training commercial API tier, enforce RBAC, and set 30-day log purge TTL.
