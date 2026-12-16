---
name: whatsapp-stack-calculator
description: Compares Official WABA, Z-API, and Evolution API architectures and estimates monthly Make.com ops and LLM token TCO. Use when choosing a WhatsApp stack or diagnosing high automation bills.
---

# WhatsApp Stack & Cost Calculator (`whatsapp-stack-calculator`)

Choose the right WhatsApp automation architecture and prevent surprise monthly bills from Make.com operations, Meta conversation fees, or gateway subscriptions.

## Core Principles

1. **Match the gateway to the business risk:**
   - **Official WABA (Meta Cloud API / BSP):** Best for high volume, outbound campaigns, clinics/finance, and zero ban tolerance.
   - **Z-API (Managed SaaS Gateway):** Best for small/mid-size inbound operations that want stability and local support without managing a Linux VPS.
   - **Evolution API (Self-Hosted):** Lowest license cost per number, but requires DevOps/VPS maintenance and carries unofficial-gateway ban risks.
2. **Count Make.com operations per turn, not per conversation:** A naive 10-module scenario firing on 5 fragmented user messages burns 50 ops for ONE customer question. Buffering cuts ops by 60-75%.

## Required Inputs (Ask if Missing)
- Active conversations per month
- Average messages per conversation (user + bot)
- Outbound campaigns per month (yes/no and volume)
- Number of WhatsApp phone numbers
- Team technical maturity (can they maintain a VPS/Docker, or no-code only?)

## Output Structure

### 1. Stack Comparison Matrix

| Dimension | Official WABA | Z-API (SaaS) | Evolution API (Self-Hosted) |
|---|---|---|---|
| **Ban Risk** | Very Low (official) | Medium (unofficial) | Medium-High (unofficial) |
| **Maintenance** | Zero server ops | Zero server ops | VPS + updates required |
| **Cost Model** | Per template/conversation | Fixed monthly per number | VPS hosting only |
| **Best Fit** | Outbound & regulated | SMB inbound no-code | Tech teams / multi-number |

### 2. Monthly TCO Estimate
Break down estimated monthly cost across:
- **WhatsApp Gateway / Meta Fees**
- **Orchestrator (Make.com ops):** `(Monthly_Turns * Ops_Per_Turn)` with and without message buffering
- **LLM API Tokens (Gemini Flash / Claude Haiku-Sonnet / GPT-4o-mini):** Input + output token estimate with history capping
- **Total Estimated Monthly Cost & Cost per Conversation**

### 3. Top 3 Cost Optimization Levers
- Enable 10-12s message debounce/buffering (cuts Make ops by 60%+).
- Use lightweight fast models (e.g., Gemini Flash / Claude Haiku) for routing/intent classification and reserve larger models only for complex synthesis.
- Cap conversation history to last 6-8 turns + rolling summary.

## Concrete Example

**User Input:** "We handle 2,000 WhatsApp conversations/month (avg 8 messages each) with no IT team. Should we use Evolution API, Z-API, or Official WABA with Make.com?"

**Expected Output Summary:**
1. Recommendation: Z-API (inbound SMB, zero VPS maintenance) or Official WABA if outbound campaigns exist; avoid self-hosted Evolution API without IT support.
2. TCO breakdown showing Make.com ops before vs. after 10-12s buffering (60%+ ops reduction) + Gemini Flash token cost.

## Definition of Done

All 3 gateways (WABA, Z-API, Evolution API) are compared against the user's volume and IT capacity, with monthly TCO broken down by gateway, buffered vs. unbuffered Make ops, and LLM tokens.
