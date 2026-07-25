# 🍽️ Al-Diwan — Multi-Channel AI Customer Service Agent

An n8n workflow that gives a restaurant a single AI assistant — **"Anis"** — capable of answering customer questions on **WhatsApp, Instagram DM, and Facebook Messenger**, grounded strictly in the restaurant's own menu and policy documents (no hallucinated prices or dishes).

One webhook. Three channels. One RAG-grounded agent. Voice notes included.

---

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Workflow Walkthrough](#workflow-walkthrough)
- [Setup & Installation](#setup--installation)
- [Environment Variables](#environment-variables)
- [Credentials to Configure](#credentials-to-configure-in-n8n)
- [Repository Structure](#repository-structure)
- [Limitations & Possible Improvements](#limitations--possible-improvements)
- [License](#license)
- [Author](#author)

---

## Overview

Restaurants field the same questions over and over across three different inboxes: *What's on the menu? How much is it? Can I book a table? Do you deliver? What are your hours?* This workflow consolidates all three channels behind one AI agent that:

- Answers **only** from a curated knowledge base (a PDF menu/policy document), so it never invents a price or a dish
- Automatically detects and replies in the customer's language (Arabic, English, or French)
- Transcribes voice notes and treats them exactly like typed messages
- Falls back gracefully (instead of breaking) on message types it doesn't handle, like images or stickers
- Remembers the last few turns of a conversation, per customer

## Architecture

```mermaid
flowchart LR
    subgraph S0["0️⃣ Knowledge Base Ingestion (manual)"]
        MT["Manual Trigger"] --> GD["Google Drive: Download PDF"]
        GD --> CH["Chunk PDF into Segments"]
        CH --> EI["Embed (Gemini)"]
        EI --> QI[("Qdrant: Insert")]
    end

    subgraph S1["1️⃣ Webhook Entry & Verification"]
        WH["Meta Webhook<br/>(all 3 channels)"] --> VCHK{"hub.challenge<br/>present?"}
        VCHK -- "yes" --> RESP["Respond: Confirm Subscription"]
        VCHK -- "no" --> RT{"Platform Router<br/>(body.object)"}
    end

    RT -- "page / instagram" --> S2
    RT -- "whatsapp_business_account" --> S3

    subgraph S2["2️⃣ Instagram / Messenger Lane"]
        ECHO["Drop Echo & Empty Events"] --> VIG{"Voice Note?"}
        VIG -- "yes" --> TIG["Transcribe<br/>(Groq Whisper)"]
        VIG -- "no" --> XIG{"Text Message?"}
        TIG --> NIG["Normalize Message"]
        XIG -- "yes" --> NIG
        XIG -- "no" --> FIG["Fallback Reply"]
    end

    subgraph S3["3️⃣ WhatsApp Lane"]
        VAL["Validate Sender & Message"] --> VWA{"Voice Note?"}
        VWA -- "yes" --> TWA["Transcribe<br/>(Groq Whisper)"]
        VWA -- "no" --> XWA{"Text Message?"}
        TWA --> NWA["Normalize Message"]
        XWA -- "yes" --> NWA
        XWA -- "no" --> FWA["Fallback Reply"]
    end

    NIG --> S4
    NWA --> S4

    subgraph S4["4️⃣ AI Agent Core — Anis"]
        AG["LangChain Agent"]
        LLM["Gemini Chat Model"] --- AG
        MEM[("Memory:<br/>last 10 turns / sender")] --- AG
        RET[("Qdrant<br/>Retrieval Tool")] --- AG
    end

    S4 --> S5

    subgraph S5["5️⃣ Reply Dispatch"]
        WP{"Which Platform?"}
        WP -- "Messenger" --> SFB["Send via Messenger<br/>Graph API"]
        WP -- "Instagram" --> SIG["Send via Instagram<br/>Graph API"]
        WP -- "WhatsApp" --> SWA["Send via WhatsApp<br/>Cloud API"]
    end
```

The knowledge-base ingestion pipeline (section 0) is intentionally decoupled from the live chat flow — it's triggered manually whenever the menu or policies change, so updating the restaurant's info never requires touching the customer-facing path.

## Features

| Feature | Description |
|---|---|
| 🔀 Unified inbox | One Meta webhook handles WhatsApp, Instagram, and Messenger events |
| 🎙️ Voice note support | Voice messages are transcribed (Groq Whisper) and processed like typed text |
| 🛡️ Graceful fallback | Unsupported message types (images, stickers, GIFs) get a polite, platform-specific reply instead of silently failing |
| 📚 RAG-grounded answers | Responses are extracted strictly from an indexed PDF — no hallucinated menu items or prices |
| 🌍 Auto language detection | Replies in Arabic, English, or French, matching the customer |
| 🧠 Per-customer memory | Short-term conversation memory keyed by sender ID (last 10 turns) |
| 🔁 On-demand re-indexing | Knowledge base can be rebuilt any time via a manual trigger, without touching the live workflow |

## Tech Stack

| Layer | Technology |
|---|---|
| Orchestration | [n8n](https://n8n.io) (self-hosted) |
| LLM | Google Gemini (chat model) |
| Embeddings | Google Gemini |
| Vector store | [Qdrant](https://qdrant.tech) |
| Speech-to-text | Groq (Whisper large-v3) |
| Channels | Meta Graph API — WhatsApp Cloud API, Instagram, Messenger |
| Knowledge source | PDF (menu/policies) stored in Google Drive |

## Workflow Walkthrough

**0. Knowledge Base Ingestion** *(manual trigger)* — Downloads the menu/policy PDF from Google Drive, chunks it, embeds it with Gemini, and (re)populates the Qdrant collection. Fully decoupled from the live chat path.

**1. Webhook Entry & Verification** — A single Meta webhook receives events for all three channels. Meta's one-time verification handshake (`hub.challenge`) is detected and answered separately from real messages. Real events are routed by `body.object` (`page` / `instagram` / `whatsapp_business_account`) to the matching lane.

**2. Instagram / Messenger Lane** — Drops duplicate "echo" events (Meta re-sends the bot's own messages). Voice notes are fetched and transcribed; text is normalized; anything else (image, sticker, GIF…) gets a polite fallback reply via the correct API for Instagram vs. Messenger.

**3. WhatsApp Lane** — Same pattern, adapted to the WhatsApp Cloud API payload shape: validates the event contains a sender and a message, then handles voice notes, text, or unsupported types accordingly.

**4. AI Agent Core ("Anis")** — A RAG agent grounded strictly in the restaurant's own documents. Uses a Google Gemini chat model, keeps the last 10 turns of memory per customer (keyed by sender ID), and calls a Qdrant retrieval tool. Refuses to guess — if the answer isn't in the docs, it says so, in the customer's language.

**5. Reply Dispatch** — Routes the agent's answer back out through the correct Graph API endpoint for whichever platform the message came in on.

## Setup & Installation

1. **Prerequisites**
   - A running n8n instance with the LangChain (`@n8n/n8n-nodes-langchain`) nodes available
   - A Meta Developer app configured for WhatsApp Cloud API, Instagram, and/or Messenger
   - A Qdrant instance (cloud or self-hosted)
   - A Google Cloud project with the Gemini API enabled (for the chat model and embeddings)
   - A Groq API key (for Whisper transcription)
   - Your menu/policy document as a PDF in Google Drive

2. **Import the workflow** — In n8n: *Workflows → Import from File* and select `workflow.json`.

3. **Configure credentials** — see [Credentials to Configure](#credentials-to-configure-in-n8n) below. n8n will show each node needing credentials with a placeholder; connect your own accounts.

4. **Set environment variables** — create a `.env` file (or set these directly in your n8n instance's environment) with the variables listed below. See [Environment Variables](#environment-variables).

5. **Point the workflow at your knowledge base** — open the *Download Knowledge Base PDF (Google Drive)* node and select your own PDF file.

6. **Configure the Meta webhook** — after import, open the *Meta Webhook* node to get its production URL, and register that URL (plus your `meta_webhook_verify_token`) in your Meta App dashboard for each channel you're enabling.

7. **Run the ingestion pipeline once** — execute the *Manual Trigger: Rebuild Knowledge Base* branch to populate Qdrant.

8. **Activate the workflow.**

## Environment Variables

| Variable | Used for |
|---|---|
| `fb_access_token` | Messenger Graph API authentication |
| `permanent_whatsapp_access_token` | WhatsApp Cloud API authentication |
| `whatsapp_phone_number_id` | Your WhatsApp Business phone number ID |
| `meta_webhook_verify_token` | Verifies the Meta webhook subscription handshake |
| `groq_api` | Groq Whisper transcription API key |

These are the exact variable names referenced in `workflow.json` (via `$env['...']` expressions) — search the file for `$env` if you want to confirm.

## Credentials to Configure in n8n

| Node(s) | Credential type | Purpose |
|---|---|---|
| Send/Fallback Reply — Instagram | Instagram API + HTTP Bearer Auth | Sending Instagram DM replies |
| Download Knowledge Base PDF | Google Drive OAuth2 | Reading the source PDF |
| Embed & Store in Qdrant / Retrieval Tool | Qdrant API | Vector storage & retrieval |
| Embeddings — Google Gemini (x2) / LLM Chat Model | Google Gemini (PaLM) API | Embeddings + query understanding |

All credential IDs in `workflow.json` are placeholders (`REPLACE_WITH_YOUR_CREDENTIAL_ID`) — n8n will prompt you to connect your own accounts on import.

## Repository Structure

```
.
├── workflow.json      # The n8n workflow (import this)
└── README.md           # This file
```

## Limitations & Possible Improvements

- Single knowledge-base document (no multi-file or multi-language source ingestion yet)
- No human-handoff/escalation path when the agent can't help
- No conversation analytics or logging dashboard
- Memory is short-term only (last 10 turns) and in-memory — no persistent CRM/customer history
- No automated retry/alerting wired up in this public copy (the original includes a private error-handling workflow, removed here since it's specific to the author's n8n instance)

## License

MIT — feel free to adapt this for your own use case.

## Author

**MOSTEFA SBA Mohammed Amine** — Optimized DZ
