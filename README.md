# AI Email Classification & Response Assistant

An intelligent email triage system that classifies incoming messages by type and urgency, then generates context-aware draft responses. Built to handle the full complexity of real email threads — including ambiguous follow-ups where meaning depends on prior context.

## Problem

A client's inbox was receiving high volumes of mixed incoming emails: new requests, follow-ups, complaints, confirmations, and general inquiries all arriving in the same queue. Manual triage was taking significant time each day, and response quality was inconsistent depending on who was handling the queue.

## Solution

An automated pipeline that reads each incoming email, analyzes the full thread context, classifies the message, and generates a draft response ready for human review and sending.

```
Incoming Email
    │
    ▼
[1] Thread Context Assembly
    │  Pulls prior messages in thread for context
    ▼
[2] Classification
    │  Type: New Request / Follow-Up / Complaint /
    │        Confirmation / General Inquiry
    │  Urgency: High / Medium / Low
    ▼
[3] Draft Response Generation
    │  Context-aware, tone-matched to thread history
    ▼
[4] Slack Delivery
       Draft + classification posted for human review
```

## Tech Stack

| Layer | Tool |
|---|---|
| Workflow orchestration | n8n |
| AI classification & generation | OpenAI API (GPT-4) |
| Notifications & delivery | Slack API |
| Email integration | IMAP / API |

## Key Design Decision: Thread Context

The most common failure mode in email AI systems is treating each message as independent. A one-sentence follow-up email ("Sounds good, when can we start?") has completely different meaning depending on what came before it.

This system assembles the full thread context before classification and response generation. The prompt is structured to reason about the conversation history first, then classify and respond based on that full picture — not just the latest message.

## Results

- Significantly reduced manual email triage time
- Classification accuracy validated against real historical threads before deployment
- Draft response quality reviewed and iterated on with client before go-live
- Handles ambiguous follow-ups correctly by reasoning over thread context

## Prompt Engineering Notes

The classification prompt uses a structured output format (JSON) to ensure consistent, parseable results:

```json
{
  "type": "follow_up",
  "urgency": "high",
  "summary": "Client confirming previous quote and asking for start date",
  "suggested_action": "Confirm availability and propose timeline"
}
```

Response generation is a separate prompt call that receives the classification output as context, ensuring the draft response is aligned with the identified intent.
