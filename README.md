# Logos AI

**AI Automation & Multi-Route Conversational Workspace**  
A single-file web chat frontend (`index.html`) paired with an **n8n** backend orchestration workflow powered by **Groq** and **SerpApi**, engineered for clean Markdown/table rendering, client-side document/image handling, and reliable mobile readability.

> **Recruiter TL;DR:** Built to demonstrate practical AI automation and agent-routing engineering—connecting a responsive browser UI to an n8n webhook pipeline, handling PDF/image attachments client-side, and solving real-world LLM formatting bugs (raw HTML tags and broken mobile tables) without overcomplicating the stack.

---

## What It Solves (Engineering Highlights)

* **Multi-Route Webhook Orchestration:** Sends structured JSON payloads (`chatInput`, `userPrompt`, `fileName`, `imageBase64`, `imageMimeType`, `email`, `name`, `sessionId`) from the browser to an n8n webhook endpoint and normalizes responses across common fields (`reply`, `output`, `text`, `message`).
* **Client-Side Attachment Pipeline:** Extracts text locally from PDFs via `PDF.js` (up to 25 pages / 20,000 characters), reads text/log/CSV/JSON files, and supports image uploads plus clipboard paste (`Ctrl+V`) with thumbnail previews.
* **Markdown & Mobile Table Sanitization:** Combines `Marked.js` with a pre-render sanitizer that strips/normalizes stray raw HTML tags (`<ul>`, `<li>`, `<br>`, `<div>`, `<span>`, `<p>`) and wraps tables in `.table-wrap` for horizontal scrolling on phones.
* **Workspace UX:** Includes a lightweight session modal, per-session IDs, **New chat** reset, sidebar capability prompts, and dynamic **Recent** history.

---

## System Architecture

```text
+-------------------------------------------------------------------+
|                        Browser / Mobile UI                        |
|  - index.html (Vercel)                                            |
|  - PDF.js text extraction & image preview (Ctrl+V / file picker)  |
|  - Sanitizer + Marked.js + responsive .table-wrap rendering       |
+---------------------------------+---------------------------------+
                                  | POST (JSON)
                                  v
+-------------------------------------------------------------------+
|                     HTTPS Tunnel (ngrok)                          |
|  Default: [https://ongoing-dupe-immortal.ngrok-free.dev/webhook/](https://ongoing-dupe-immortal.ngrok-free.dev/webhook/)   |
|           trap-ai-chat  (overridable via localStorage)            |
+---------------------------------+---------------------------------+
                                  |
                                  v
+-------------------------------------------------------------------+
|                      n8n Backend Workflow                         |
|  - Webhook Trigger -> Agent / Routing Logic                       |
|  - Groq (LLM inference) + SerpApi (web search)                  |
|  - JSON / text response (reply, optional route & image fields)    |
+-------------------------------------------------------------------+
