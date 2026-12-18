# Logos AI

**AI Automation & Multi-Route Conversational Workspace**  
A single-file web chat interface (`index.html`) connected to an **n8n** backend orchestration workflow powered by **Groq** and **SerpApi**, built for clean Markdown/table rendering, client-side PDF/text/image handling, and reliable mobile readability.

**Live App:** https://logos-ai-big-trap.vercel.app

---

## Executive Summary

Logos AI is an end-to-end AI automation and agent-routing workspace engineered for practical systems reliability:

* **Structured Webhook Orchestration:** Sends `chatInput`, `userPrompt`, `fileName`, `imageBase64`, `imageMimeType`, `email`, `name`, and `sessionId` to an n8n webhook and normalizes responses across `reply`, `output`, `text`, and `message`.
* **Client-Side Document & Media Pipeline:** Extracts PDF text locally via `PDF.js`, reads text/log/CSV/JSON files, and supports image uploads plus clipboard paste (`Ctrl+V`) with instant previews.
* **Markdown & Mobile Table Sanitization:** Pairs `Marked.js` with a pre-render sanitizer that removes stray HTML tags (`<ul>`, `<li>`, `<br>`, `<div>`, `<span>`, `<p>`) and wraps tables in `.table-wrap` for horizontal scrolling on mobile.
* **Session & Workspace UX:** Includes a sign-in modal, session ID tracking, **New chat** reset, capability shortcuts, and **Recent** history.

---

## Architecture

[Browser / Mobile UI (Vercel)]
        │  POST (JSON payload + sessionId)
        ▼
[HTTPS Tunnel (ngrok)]
        │
        ▼
[n8n Orchestration Workflow]
  ├─ Trigger & Routing Logic
  ├─ Groq (LLM inference) + SerpApi (web search)
  └─ Verification / Notification & Webhook Response

---

## Visual Walkthrough

### 1. Webhook & Automation Trigger
![Webhook Trigger](./Trigger.png)

### 2. End-to-End n8n Workflow
![n8n Workflow](./Workflow.png)

### 3. Automated OTP Notification
![OTP Email Notification](./Otp-email.png)

### 4. Expiration & Guardrail Verification
![Expired Verification State](./verify-expired.png)

---

## Tech Stack

| Layer | Technology | Responsibility |
| :--- | :--- | :--- |
| Frontend | HTML5, CSS3, Vanilla JS | Single-file chat UI, session state, responsive tables |
| Parsing & Rendering | `PDF.js`, `Marked.js` | Client-side PDF extraction, GFM Markdown parsing, HTML cleanup |
| Orchestration | `n8n` | Webhook ingestion, routing, notifications, response formatting |
| AI & Search | `Groq`, `SerpApi` | LLM generation and grounded web retrieval |
| Hosting & Tunneling | `Vercel`, `ngrok` | Static frontend hosting and HTTPS webhook exposure |

---

## Deployment & Configuration

1. **Frontend:** Deployed on Vercel from `index.html`.
2. **Backend:** Run the n8n workflow, activate the webhook node, and expose it over HTTPS via `ngrok`.
3. **Endpoint Override:** Defaults to the webhook configured in `index.html`, or can be overridden in browser storage via `localStorage` (`logos_ai_webhook`).
4. **Security Hygiene:** Keep API keys, credentials, bearer tokens, and private secrets out of committed files.
