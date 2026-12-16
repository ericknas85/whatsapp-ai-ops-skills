---
name: whatsapp-stateful-flow
description: Architects stateful WhatsApp AI conversations with 10-12s message buffering (debounce), audio transcription, Data Store schemas, and human kill-switch handoffs. Use for multi-turn bots handling fragmented messages.
---

# WhatsApp Stateful Flow (`whatsapp-stateful-flow`)

Design reliable, multi-turn WhatsApp AI conversations that handle how real people actually text (sending 4 short messages and 1 audio in a row) without spaghetti workflows or lost context.

## Core Principles

1. **Always buffer fragmented messages (Debounce):** Real WhatsApp users rarely send one neat paragraph. Buffer incoming messages per `phone_number` for 8 to 15 seconds, concatenate them (including audio transcriptions), and trigger the LLM **once** per user turn.
2. **Explicit State Machine over free-form chat:** Track a deterministic `conversation_state` (`NEW`, `QUALIFYING`, `SCHEDULING`, `AWAITING_CONFIRMATION`, `HUMAN_HANDOFF`, `CLOSED`) so the agent always knows what step it is in.
3. **Clean Human Handoff (Kill-Switch):** When a human agent takes over or a handoff trigger fires, flip `ai_paused = true` immediately so the bot never interrupts a live human conversation.

## Workflow

### Step 1: Define Conversation States
Produce a Mermaid `stateDiagram-v2` showing every state, allowed transitions, and human handoff exits.

### Step 2: State Storage Schema
Define the minimal persistent record (compatible with Make.com Data Store, Supabase, Airtable, or Google Sheets):
- `phone` (Primary Key, E.164 format)
- `state` (enum)
- `ai_paused` (boolean)
- `buffer_text` (string)
- `last_msg_at` (ISO timestamp)
- `context_json` (collected fields: name, intent, preferred_date, etc.)
- `history_summary` (last 6-10 turns or rolling summary to cap token cost)

### Step 3: Debounce & Audio Handling Pattern
Specify the exact flow:
1. Webhook receives text or audio -> if audio, transcribe first (Whisper / Gemini).
2. Append text to `buffer_text` and update `last_msg_at`.
3. Wait 10-12 seconds -> re-read `last_msg_at`. If a newer message arrived, exit silently; otherwise, process the combined `buffer_text`, clear buffer, and reply once.

### Step 4: Human Handoff Rules
Define explicit triggers that set `ai_paused = true` and alert the team:
- User explicitly asks for a human.
- User sentiment is frustrated/angry.
- AI confidence is low or topic is out-of-scope (complaints, refunds, legal/medical edge cases).
- Max 2 failed clarification attempts in the same state.

## Anti-Patterns to Avoid
- Triggering an LLM call on every single "Oi" / "Tudo bem?" / "Queria saber..." message separately (burns 5x Make ops and annoys the customer).
- Passing unlimited raw chat history into every prompt without summarization.
- Forgetting a timeout/resume rule to unpause `ai_paused` after a human closes the ticket.

## Bundled Templates

Reference `../../templates/state-machine-schema.json` when outputting the persistent conversation storage schema.

## Concrete Example

**User Input:** "Our WhatsApp AI bot replies 4 times whenever a Brazilian customer sends 'Oi', 'Tudo bem?', 'Qual o preço?', and an audio in a row."

**Expected Output Summary:**
1. Mermaid state diagram (`NEW -> QUALIFYING -> HUMAN_HANDOFF`).
2. 10-12s debounce buffer pattern using `buffer_text` + `last_msg_at` so all 4 messages + audio transcription trigger 1 single LLM call.
3. `ai_paused = true` kill-switch rule when a human agent intervenes.

## Definition of Done

Mermaid state diagram, persistent state schema (`phone`, `state`, `ai_paused`, `buffer_text`, `last_msg_at`), 10-12s debounce logic, and explicit human kill-switch triggers are all specified.
