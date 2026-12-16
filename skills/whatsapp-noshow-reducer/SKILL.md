---
name: whatsapp-noshow-reducer
description: Builds D-2/D-1/T-2h WhatsApp appointment confirmation, exam/visit prep, rescheduling, and waitlist recovery flows. Use to cut no-shows and refill canceled slots in clinics, real estate, and services.
---

# WhatsApp No-Show Reducer (`whatsapp-noshow-reducer`)

Cut missed appointments (no-shows) by 30% to 50% in clinics, real estate agencies, salons, and B2B service operations using structured WhatsApp confirmation and waitlist recovery flows.

## Core Principles

1. **Frictionless 1-tap response:** Ask the customer to reply `1` (Confirm), `2` (Reschedule), or `3` (Cancel). Avoid open-ended confirmation questions that force manual reading.
2. **Right timing beats message spam:** Use a proven 3-touch cadence (`D-2`, `D-1`, `T-2h`) and stop immediately once confirmed or canceled.
3. **Auto-fill canceled slots:** When a customer cancels (`3`), immediately notify the next 3 people on the waitlist so empty slots convert back into revenue.

## Workflow

### Step 1: Cadence & Touchpoint Blueprint

| Touchpoint | Timing | Goal | Trigger Condition |
|---|---|---|---|
| **Touch 1 (Prep + Confirm)** | 48h before (`D-2`) | Send prep instructions (e.g., fasting/address) + ask 1/2/3 | Status = `Scheduled` |
| **Touch 2 (Reminder)** | 24h before (`D-1`) | Re-prompt non-responders before slot lock | Status = `Scheduled` (no reply) |
| **Touch 3 (Logistics)** | 2h before (`T-2h`) | Send Google Maps link / parking / online link | Status = `Confirmed` |
| **Waitlist Recovery** | Instant on cancel | Offer freed slot to top 3 waitlist leads | Status = `Canceled` |

### Step 2: Message Templates (Human & WABA-Safe)
Draft short, polite, WhatsApp-native messages (no robotic jargon, no em-dashes) in the user's language (PT-BR or EN) ready for Official WABA template approval.

### Step 3: Calendar / CRM Sync & Metrics
Define the exact status updates (`Scheduled` -> `Confirmed` / `Reschedule_Requested` / `Canceled` -> `No_Show` / `Completed`) and the 4 KPIs to track in Power BI / dashboard:
- Confirmation rate (%)
- No-show rate before vs. after (%)
- Reschedule recovery rate (%)
- Waitlist slot fill rate (%)

## Anti-Patterns to Avoid
- Sending confirmation requests at 10 PM or 6 AM (respect business hours).
- Leaving a `2 - Reschedule` reply unanswered for hours (immediately offer 2-3 open slots or alert reception).
- Sending prep instructions only 1 hour before an exam that requires 8-hour fasting.

## Bundled Templates

Reference `../../templates/clinic-noshow-flow.mermaid` for the complete D-2 / D-1 / T-2h and waitlist recovery flow.

## Concrete Example

**User Input:** "Our medical clinic in Sao Paulo has a 25% no-show rate on exams and reception spends all morning calling patients."

**Expected Output Summary:**
1. 3-touch cadence (`D-2` prep + 1/2/3 confirm, `D-1` reminder for non-responders, `T-2h` Maps link).
2. Instant waitlist trigger notifying top 3 waiting patients on reply `3` (Cancel).
3. 4 Power BI KPIs: confirmation rate, no-show drop, reschedule recovery, and waitlist fill rate.

## Definition of Done

All 3 cadence touchpoints (`D-2`, `D-1`, `T-2h`) plus instant waitlist recovery are defined with 1-tap `1/2/3` replies, business-hour bounds, and 4 tracked KPIs.
