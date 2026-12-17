# Logos AI

A conversational AI workspace and multi-route automation assistant built with a clean web chat interface (`index.html`) connected to an **n8n** backend workflow orchestrated with **Groq** and **SerpApi**.

Logos AI supports conversational Q&A, live web-assisted responses, client-side PDF/text/image attachment preparation (`PDF.js` + `Ctrl+V` paste support), quick-action prompt chips, and clean rendering of Markdown and structured tables across desktop and mobile screens.

---

## Key Features

* **Conversational & Search-Enabled Assistant:** Handles general Q&A and web-backed queries through an n8n webhook agent pipeline powered by Groq and SerpApi.
* **Client-Side File & Image Handling:**
  * Extracts text locally from PDF files using `PDF.js` and reads text/document files (`.txt`, `.md`, `.csv`, `.json`, `.log`) before sending payloads.
  * Supports image file selection and clipboard paste (`Ctrl+V`) with instant thumbnail previews and base64 payload fields.
* **Clean Markdown & Mobile-Safe Formatting:**
  * Uses `Marked.js` to render headings, bold/italic text, code blocks, lists, and tables.
  * Sanitizes stray raw HTML tags (such as `<ul>`, `<li>`, and `<br>`) and wraps tables in a horizontally scrollable container (`.table-wrap`) so responses stay readable on mobile browsers.
* **Workspace UX:** Includes a lightweight session sign-in modal, session ID tracking, a **New chat** reset, sidebar capability shortcuts, and a **Recent** prompt history list.

---

## Architecture Overview

```text
[User Browser / Mobile (Vercel)]
        │
        ├── Client-side PDF extraction (PDF.js) & image/file preview
        ├── Marked.js + HTML sanitizer for clean Markdown & table rendering
        │
        ▼  POST (JSON payload: chatInput, userPrompt, fileName, imageBase64, sessionId...)
[Webhook Endpoint (ngrok tunnel -> n8n)]
        │
        ▼
[n8n Workflow (AI Agent / Routing + Groq + SerpApi)]
        │
        ▼  JSON / Text response (reply / output / text / message, optional route & image)
[Logos AI Chat UI]
