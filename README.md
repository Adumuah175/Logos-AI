# Logos AI

**AI Automation & Multi-Route Conversational Workspace**  
A single-file web chat frontend (`index.html`) paired with an **n8n** backend orchestration workflow powered by **Groq** and **SerpApi**, built for clean Markdown/table rendering, client-side PDF/text/image handling, and reliable mobile readability.

---

## Overview

Logos AI is a portfolio-ready AI automation and agent-routing workspace. It connects a responsive browser UI to an n8n webhook pipeline, extracts PDF text and previews images on the client, and sanitizes LLM output so tables, lists, and headings render cleanly on both desktop and mobile devices.

### Key Capabilities
* **Multi-Route Webhook Pipeline:** Sends `chatInput`, `userPrompt`, `fileName`, `imageBase64`, `imageMimeType`, `email`, `name`, and `sessionId` to an n8n webhook and normalizes responses across `reply`, `output`, `text`, and `message`.
* **Client-Side Attachments:** Uses `PDF.js` to extract PDF text locally, reads text/log/CSV/JSON files, and supports image uploads plus clipboard paste (`Ctrl+V`).
* **Clean Formatting & Mobile Tables:** Combines `Marked.js` with a pre-render sanitizer that removes stray HTML tags (`<ul>`, `<li>`, `<br>`, `<div>`, `<span>`, `<p>`) and wraps tables in `.table-wrap` for horizontal scrolling.
* **Session & Navigation UX:** Includes a sign-in modal, session ID tracking, **New chat** reset, capability shortcuts, and **Recent** history.

---

## Architecture

```text
[Browser / Mobile UI (Vercel)]
        │  POST (JSON)
        ▼
[HTTPS Tunnel (ngrok)]
        │
        ▼
[n8n Workflow: Webhook -> Routing/Agent -> Groq + SerpApi -> Response]
