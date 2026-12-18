# Logos AI

**AI Automation & Multi-Route Conversational Workspace**  
A single-file web chat interface (`index.html`) connected to an **n8n** backend orchestration workflow powered by **Groq** and **SerpApi**, built for clean Markdown/table rendering, client-side PDF/text/image handling, and reliable mobile readability[cite: 7, 8, 9].

**Live App:** https://logos-ai-big-trap.vercel.app[cite: 7, 8, 9]

---

## Executive Summary

Logos AI is an end-to-end AI automation and agent-routing workspace engineered for practical systems reliability:

* **Structured Webhook Orchestration:** Sends `chatInput`, `userPrompt`, `fileName`, `imageBase64`, `imageMimeType`, `email`, `name`, and `sessionId` to an n8n webhook and normalizes responses across `reply`, `output`, `text`, and `message`.
* **Client-Side Document & Media Pipeline:** Extracts PDF text locally via `PDF.js`, reads text/log/CSV/JSON files, and supports image uploads plus clipboard paste (`Ctrl+V`) with instant previews[cite: 8, 9].
* **Markdown & Mobile Table Sanitization:** Pairs `Marked.js` with a pre-render sanitizer that removes stray HTML tags (`<ul>`, `<li>`, `<br>`, `<div>`, `<span>`, `<p>`) and wraps tables in `.table-wrap` for horizontal scrolling on mobile[cite: 8, 9].
* **Session & Workspace UX:** Includes a sign-in modal, session ID tracking, **New chat** reset, capability shortcuts, and **Recent** history[cite: 8].

---

## Architecture

```text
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
