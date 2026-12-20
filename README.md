<div align="center">

# whatsapp-ai-ops-skills

**The Open-Source, Vendor-Agnostic Agent Skills Pack for Production WhatsApp AI Operations (Anti-Ban, Stateful Buffering, Guardrails, No-Show Recovery & LGPD/GDPR)**

[![Agent Skills Standard](https://img.shields.io/badge/Standard-agentskills.io-25D366?style=flat-square)](https://agentskills.io)
[![Compatible](https://img.shields.io/badge/Works%20with-Claude%20Code%20%7C%20Antigravity%20%7C%20Cursor%20%7C%20Gemini%20CLI%20%7C%20Codex-1e293b?style=flat-square)](#-installation)
[![Vendor Agnostic](https://img.shields.io/badge/Gateways-Official%20WABA%20%7C%20Z--API%20%7C%20Evolution%20API-0ea5e9?style=flat-square)](#-included-skills-6)
[![License: MIT](https://img.shields.io/badge/License-MIT-34d399?style=flat-square)](LICENSE)
[![Language](https://img.shields.io/badge/Docs-EN%20%7C%20PT--BR-a78bfa?style=flat-square)](README.pt-BR.md)

**[English](README.md) | [Português (Brasil)](README.pt-BR.md)**

</div>

<p align="center">
  <img src="assets/before-after.png" alt="Before and after WhatsApp AI operations with buffering, state machine and guardrails" width="900" />
</p>

---

## Why This Repository Exists

In Brazil, LATAM, India, Europe, and across global SMBs, **WhatsApp is the operating system of the business**.

Yet most WhatsApp repositories on GitHub are either **vendor-locked API wrappers** or **naive demo bots** that break the moment they hit real customers:
1. **Number bans** from un-warmed SIMs or aggressive blasts on unofficial gateways.
2. **Broken context & 5x Make.com bills** when real users send 5 fragmented texts and 1 audio in a row.
3. **AI hallucinations** inventing prices, discounts, PIX/payment rules, or delivery promises.
4. **No-show revenue leaks** in clinics, real estate agencies, and service businesses.
5. **LGPD / GDPR blind spots** leaking CPF, medical exams, or payment receipts into unmasked LLM prompts.

**`whatsapp-ai-ops-skills`** solves all five. It is a **vendor-agnostic** collection of **6 production-ready `SKILL.md` playbooks + 4 copy-paste templates** that works with Official WABA, Z-API, Evolution API, Make.com, Zapier, and any AI agent.

---

## Reference Production Architecture

```mermaid
flowchart LR
    A[User Sends 4 Texts + 1 Audio] --> B[Webhook + Audio Transcription]
    B --> C[10-12s Message Buffer / Debounce]
    C --> D[State Machine Lookup: ai_paused / opted_out?]
    D -- Active --> E[LLM with Strict JSON Guardrails + Verified Catalog]
    E --> F{Confidence >= 0.8 & Valid JSON?}
    F -- Yes --> G[Send 1 Clean WhatsApp Reply]
    F -- No --> H[Set ai_paused = true & Alert Human]
```

---

## Included Skills (6)

| Skill | Folder | Problem Solved | Best For |
|---|---|---|---|
| **WhatsApp Anti-Ban Guard** | [`skills/whatsapp-antiban-guard`](skills/whatsapp-antiban-guard/SKILL.md) | Audits WABA vs. Z-API/Evolution API setups, builds 14-day number warmup plans, pacing, and opt-out rules to prevent Meta bans. | Agencies, SMBs, Ops Leads |
| **WhatsApp Stateful Flow** | [`skills/whatsapp-stateful-flow`](skills/whatsapp-stateful-flow/SKILL.md) | Architects 10-12s message buffering (debounce), audio transcription, explicit state machines, and human kill-switch handoffs. | Make.com/Zapier Builders, AI Ops |
| **WhatsApp AI Guardrails** | [`skills/whatsapp-ai-guardrails`](skills/whatsapp-ai-guardrails/SKILL.md) | Stops LLMs from inventing prices, discounts, or payment rules using deterministic lookups, strict JSON routing, and red-team tests. | E-commerce, Sales, Customer Support |
| **WhatsApp No-Show Reducer** | [`skills/whatsapp-noshow-reducer`](skills/whatsapp-noshow-reducer/SKILL.md) | Builds D-2 / D-1 / T-2h 1-tap confirmation, rescheduling, prep instructions, and instant waitlist recovery flows. | Clinics, Real Estate, Services |
| **WhatsApp LGPD Compliance** | [`skills/whatsapp-lgpd-compliance`](skills/whatsapp-lgpd-compliance/SKILL.md) | Audits PII exposure (CPF, health records, PIX receipts), opt-out handling, zero-training API tiers, RBAC, and retention TTLs. | Clinics, Finance, Agencies, SMBs |
| **WhatsApp Stack Calculator** | [`skills/whatsapp-stack-calculator`](skills/whatsapp-stack-calculator/SKILL.md) | Compares Official WABA vs. Z-API vs. Evolution API and estimates monthly Make.com ops + LLM token costs with optimization levers. | Founders, Consultants, RevOps |

---

## Copy-Paste Production Templates (`templates/`)

Ready to drop straight into your project:
- [`templates/state-machine-schema.json`](templates/state-machine-schema.json) - Persistent state & debounce schema (Make Data Store / Supabase / Sheets)
- [`templates/anti-ban-checklist.md`](templates/anti-ban-checklist.md) - 9-point pre-launch anti-ban checklist
- [`templates/guardrail-system-prompt.md`](templates/guardrail-system-prompt.md) - Strict JSON anti-hallucination system prompt for Gemini/Claude/OpenAI
- [`templates/clinic-noshow-flow.mermaid`](templates/clinic-noshow-flow.mermaid) - Complete D-2/D-1/T-2h confirmation + waitlist recovery diagram

---

## Installation

### Option 1: Universal CLI (`npx skills`)
Works with Claude Code, Antigravity, Cursor, Codex, and Gemini CLI:

```bash
npx skills add ericknas85/whatsapp-ai-ops-skills
```

### Option 2: Manual / Local Install
```bash
git clone https://github.com/ericknas85/whatsapp-ai-ops-skills.git
cp -r whatsapp-ai-ops-skills/skills/* ~/.claude/skills/
```
- **Google Antigravity:** `~/.gemini/config/skills/`
- **Cursor:** `.cursor/skills/`
- **Gemini CLI:** `~/.gemini/skills/`

---

## Author

Built by **Erick Nascimento** - Applied AI, Process Automation & Digital Operations Specialist (11+ years connecting business processes, Make.com, WhatsApp stateful automations, Shopify, monday.com, AppSheet, and Generative AI in production).

- Also check out: [`ops-agent-skills`](https://github.com/ericknas85/ops-agent-skills) (Business Operations, Process Mapping, Make.com, SOPs, ROI & Human Copy)
- Portfolio: [ericknascimento.com](https://ericknascimento.com)
- LinkedIn: [linkedin.com/in/enascimento85](https://www.linkedin.com/in/enascimento85/)
- GitHub: [@ericknas85](https://github.com/ericknas85)

If this pack saves your WhatsApp number or cuts your automation bill, give the repo a star!
