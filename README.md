# Logos AI

**AI Automation & Multi-Route Conversational Workspace**  
A single-file web chat interface (`index.html`) deployed on **Vercel** and connected to an **n8n** backend orchestration workflow powered by **Groq** and **SerpApi**, built for clean Markdown/table rendering, client-side PDF/text/image handling, and reliable mobile readability.

[![Live Deployment](https://img.shields.io/badge/Live%20App-logos--ai--big--trap.vercel.app-a8c7fa?style=flat-square)](https://logos-ai-big-trap.vercel.app)
[![GitHub Repo](https://img.shields.io/badge/GitHub-Adumuah175%2FLogos--AI-1e1f20?style=flat-square)](https://github.com/Adumuah175/Logos-AI)

---

## Links

* **Live Application (Vercel):** https://logos-ai-big-trap.vercel.app
* **Source Repository (GitHub):** https://github.com/Adumuah175/Logos-AI
* **LinkedIn Profile:** `[Add your LinkedIn profile URL here]`

---

## Executive Summary

Logos AI is an end-to-end AI automation and agent-routing workspace built to demonstrate practical systems engineering for AI Automation & Agent Engineer roles:

* **Structured Webhook Orchestration:** Sends `chatInput`, `userPrompt`, `fileName`, `imageBase64`, `imageMimeType`, `email`, `name`, and `sessionId` to an n8n webhook and normalizes responses across `reply`, `output`, `text`, and `message`.
* **Client-Side Document & Media Pipeline:** Extracts text locally from PDFs via `PDF.js`, reads text/log/CSV/JSON files, and supports image selection plus clipboard paste (`Ctrl+V`) with instant previews.
* **Markdown & Mobile Table Sanitization:** Pairs `Marked.js` with a pre-render sanitizer that cleans stray HTML tags (`<ul>`, `<li>`, `<br>`, `<div>`, `<span>`, `<p>`) and wraps tables in `.table-wrap` for horizontal scrolling on mobile screens.
* **Session & Workspace UX:** Includes a sign-in modal, session ID tracking, **New chat** reset, sidebar capability shortcuts, and dynamic **Recent** prompt history.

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
