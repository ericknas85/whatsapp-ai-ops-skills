---
name: whatsapp-antiban-guard
description: Audits WhatsApp automation flows, outbound campaigns, and API architectures (Official WABA vs. Z-API / Evolution API) to prevent number bans, Meta quality drops, and account suspension. Make sure to use this skill whenever a user mentions WhatsApp broadcasts, number warmup, Meta blocks, Z-API, Evolution API, or fears losing their business WhatsApp number.
---

# WhatsApp Anti-Ban Guard (`whatsapp-antiban-guard`)

Protect business WhatsApp numbers from Meta bans, quality rating drops, and sudden operational shutdowns.

## Core Principles

1. **Never put your primary business number at risk on an unverified outbound blast:** Separate inbound customer support numbers from outbound/campaign numbers whenever possible.
2. **Official WABA vs. Unofficial Gateways (Z-API / Evolution API):**
   - Use **Official WhatsApp Business API (WABA)** for high-volume outbound, regulated industries (health, finance), or mission-critical sales numbers.
   - If using unofficial gateways (QR-code based), restrict to **inbound-triggered replies** and warm-relationship follow-ups with strict rate limits.
3. **Opt-in and Opt-out are non-negotiable:** Every outbound sequence must have verifiable opt-in and an instant automated opt-out trigger (`SAIR` / `STOP`).

## Workflow

### Step 1: Architecture Risk Assessment
Evaluate the user's setup across 5 dimensions:
- **Connection Type:** Official WABA vs. Z-API / Evolution API / Baileys.
- **Traffic Direction:** Inbound-only vs. Outbound cold/warm blasts.
- **Number Maturity:** Brand-new SIM (< 14 days) vs. Warmed number (> 60 days with real 2-way history).
- **Pacing & Randomization:** Burst sending vs. human-like staggered intervals.
- **Opt-out Handling:** Automated blocklist vs. manual.

### Step 2: 14-Day Number Warmup Plan (If New Number)
Provide a phased daily cap table:

| Days | Daily Outbound Cap | Required Behavior |
|---|---|---|
| Days 1-3 | 10-15 msgs/day | Manual 2-way chats with known contacts, profile photo + business bio set |
| Days 4-7 | 25-40 msgs/day | Inbound replies + opt-in confirmations, zero links in first message |
| Days 8-14 | 50-80 msgs/day | Gradual ramp, maintain > 40% reply rate, monitor block/report rate |
| Day 15+ | Scale by tier | Move to Official WABA templates if exceeding 150+ outbound/day |

### Step 3: Anti-Ban Audit Report
Output a clear Markdown table:
- `Risk Area` | `Severity (Low/Medium/Critical)` | `What Can Trigger a Ban` | `Immediate Fix`

## Anti-Patterns to Avoid
- Sending identical copy-pasted promotional messages to cold lists on an unofficial gateway.
- Firing messages every 1 second without randomized delays or active hours (respect 08:00-20:00 local time).
- Ignoring the 24-hour customer service window on Official WABA.

## Bundled Templates

Read `../../templates/anti-ban-checklist.md` before finalizing your audit so every pre-launch safeguard is verified.

## Concrete Example

**User Input:** "We bought a new SIM card yesterday and want to connect Evolution API to send 500 promo messages to a cold list."

**Expected Output Summary:**
1. Critical Risk alert: high probability of instant Meta ban (cold list + un-warmed SIM + unofficial gateway).
2. Action plan: stop blast, apply 14-day warmup cap (10-15 msgs/day on Days 1-3), separate campaign number, require opt-in + `SAIR` opt-out, or migrate outbound > 150/day to Official WABA templates.
