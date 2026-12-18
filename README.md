# Logos AI

**AI Automation & Multi-Route Conversational Workspace**  
A single-file web chat interface (`index.html`) deployed on **Vercel** and connected to an **n8n** backend orchestration workflow powered by **Groq** and **SerpApi**, built for clean Markdown/table rendering, client-side PDF/text/image handling, and reliable mobile readability.

---

## Links

* **Live Application (Vercel):** https://logos-ai-big-trap.vercel.app[cite: 3]
* **Source Repository (GitHub):** https://github.com/Adumuah175/Logos-AI[cite: 3]
* **LinkedIn Profile:** `[Paste your LinkedIn profile URL here]`

---

## Executive Summary

Logos AI is an AI automation and agent-routing workspace built to demonstrate practical systems engineering:

* **Structured Webhook Orchestration:** Sends `chatInput`, `userPrompt`, `fileName`, `imageBase64`, `imageMimeType`, `email`, `name`, and `sessionId` to an n8n webhook and normalizes responses across `reply`, `output`, `text`, and `message`[cite: 5].
* **Client-Side Document & Media Pipeline:** Extracts PDF text locally via `PDF.js`, reads text/log/CSV/JSON files, and supports image uploads plus clipboard paste (`Ctrl+V`) with instant previews[cite: 5].
* **Markdown & Mobile Table Sanitization:** Pairs `Marked.js` with a pre-render sanitizer that removes stray HTML tags (`<ul>`, `<li>`, `<br>`, `<div>`, `<span>`, `<p>`) and wraps tables in `.table-wrap` for horizontal scrolling on mobile[cite: 5].
* **Session & Workspace UX:** Includes a sign-in modal, session ID tracking, **New chat** reset, capability shortcuts, and **Recent** history.

---

## Architecture

```text
[Browser / Mobile UI (Vercel)]
  └─ [https://logos-ai-big-trap.vercel.app](https://logos-ai-big-trap.vercel.app)
        │  POST (JSON payload + sessionId)
        ▼
[HTTPS Tunnel (ngrok)]
        │
        ▼
[n8n Orchestration Workflow]
  ├─ Trigger & Routing Logic
  ├─ Groq (LLM inference) + SerpApi (web search)
  └─ Verification / Notification & Webhook Response
