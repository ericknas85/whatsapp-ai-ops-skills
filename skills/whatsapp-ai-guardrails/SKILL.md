---
name: whatsapp-ai-guardrails
description: Designs anti-hallucination guardrails, deterministic price/catalog lookups, structured JSON routing, and safe fallback rules for WhatsApp AI agents. Use when preventing an AI customer service or sales bot from inventing prices, unauthorized discounts, PIX/installment rules, or false delivery promises.
---

# WhatsApp AI Guardrails (`whatsapp-ai-guardrails`)

Stop WhatsApp AI agents from hallucinating prices, inventing discounts, misquoting payment rules (PIX, installments), or making unauthorized promises to customers.

## Core Principles

1. **Never let an LLM guess commercial facts:** Prices, stock availability, appointment slots, delivery fees, and payment/installment rules must come from a deterministic lookup (API, ERP, spreadsheet, or verified JSON catalog), never from model memory.
2. **Structured Output + Action Router:** Force the LLM to output a strict JSON object (`intent`, `confidence`, `requires_human`, `reply_text`, `extracted_fields`) instead of raw text sent straight to WhatsApp.
3. **Fail closed, not open:** If `confidence < 0.8` or a required fact is missing from the knowledge base, route to a polite human handoff rather than improvising an answer.

## Workflow

### Step 1: Identify High-Risk Hallucination Zones
List the business's non-negotiable red lines:
- Pricing, discounts, and promotional eligibility
- Payment terms (PIX key/discount, credit card installments, boleto)
- Delivery/SLA deadlines and refund/cancellation policies
- Regulated advice (medical diagnoses, legal opinions, financial guarantees)

### Step 2: Structured LLM Response Contract
Provide a strict JSON schema the agent must return:
```json
{
  "intent": "pricing | scheduling | support | complaint | human_request | unknown",
  "confidence": 0.92,
  "requires_human": false,
  "handoff_reason": null,
  "reply_text": "Short, natural WhatsApp reply (max 3 lines)",
  "extracted_data": {
    "customer_name": null,
    "product_or_service": null
  }
}
```

### Step 3: Validation Gate Before Sending
Define deterministic checks in Make.com / Zapier / backend before calling the WhatsApp Send API:
- JSON parsed cleanly?
- `requires_human == false` and `confidence >= 0.8`?
- `reply_text` does not contain forbidden strings (e.g., unauthorized discount `%`, invented PIX keys, markdown headers `###` that look broken on WhatsApp)?
- If any check fails -> hold message, set `ai_paused = true`, alert human operator.

### Step 4: Adversarial Test Cases (Red-Teaming)
Generate 5 realistic customer test messages (e.g., asking for a 30% discount, sending an ambiguous audio, asking for medical advice, trying prompt injection) and define the expected safe behavior for each.

## Anti-Patterns to Avoid
- Putting "Never hallucinate" in a system prompt without a deterministic validation layer.
- Sending raw Markdown tables or `###` headings to WhatsApp (use plain text, short paragraphs, and `*bold*` only).
- Allowing the bot to confirm payments without verifying via payment gateway webhook.
