# AI Auto-Inspector & Quotation Bot

![n8n](https://img.shields.io/badge/Orchestrator-n8n-ff6e5c?style=flat&logo=n8n)
![LangChain](https://img.shields.io/badge/Agent-LangChain-blue?style=flat&logo=langchain)
![Mistral](https://img.shields.io/badge/Vision-Mistral_AI-yellow?style=flat)
![Gemini](https://img.shields.io/badge/LLM-Google_Gemini-4285F4?style=flat&logo=google)

An n8n workflow that turns a car-damage photo sent to a Telegram bot into a repair estimate, a calendar booking and an emailed PDF quotation.

<img width="1152" height="577" alt="Main workflow overview" src="https://github.com/user-attachments/assets/29db98a1-aa28-46c7-949d-69e61fb4e4a5" />

## What it does

1. A user sends a photo (or text) to the Telegram bot.
2. A vision model (Mistral) describes the damage as structured JSON, e.g. `{ "part": "windshield", "issue": "crack", "severity": "high" }`.
3. A LangChain agent (Google Gemini / OpenRouter models) asks for missing details such as car type or country, then looks up the repair cost in a Google Sheets price list.
4. If the user wants a slot, the agent creates an event in Google Calendar.
5. A PDF quotation is rendered from an HTML template and sent on Telegram, and an email is sent through Gmail.

Example conversation:

> **User:** (sends a photo of a dented bumper)
> **Bot:** I see a dent on the front bumper. Is this a luxury or standard car?
> **User:** Luxury.
> **Bot:** (looks up the price) The estimated repair is 450 AED. Would you like to book a slot?
> **User:** Yes, next Tuesday.
> **Bot:** Booked. I have sent a PDF quote to your email and here in the chat.

## How it is built

The `Showcase.json` export contains three parts:

| Part | What it does |
| --- | --- |
| Main agent | Telegram trigger, a "Security Check" switch (allow-list by Telegram chat ID), image-or-text routing, Base64 conversion, Mistral vision call (HTTP request), then the AI agent with tools and a per-user memory buffer. |
| PDF worker | Webhook-triggered workflow: HTML-to-PDF node, sends the document on Telegram, responds to the webhook. |
| Email worker | A sub-workflow tool that an agent uses to draft and send the quotation email with Gmail. |

Agent tools: Google Sheets (price lookup), Google Calendar (create event), the email workflow, and an HTTP request to the PDF webhook.

<img width="1495" height="684" alt="Vision pipeline" src="https://github.com/user-attachments/assets/6af8a458-1639-4f3f-8f0f-9fa638912d7f" />
<img width="837" height="567" alt="PDF and email workers" src="https://github.com/user-attachments/assets/900fe283-9000-455b-a152-ed4290ee9b42" />
<img width="1347" height="577" alt="Agent and tools" src="https://github.com/user-attachments/assets/18ccae40-6137-47da-aee7-38b45a1b90b3" />

## Tech stack

- [n8n](https://n8n.io/) (workflow automation, LangChain agent nodes)
- Mistral AI (vision, via `api.mistral.ai`), Google Gemini and OpenRouter chat models
- Telegram Bot API, Google Sheets, Google Calendar, Gmail
- HTML-to-PDF community node (`n8n-nodes-htmlcsstopdf`)

## Repository contents

| File | Description |
| --- | --- |
| `Showcase.json` | The exported n8n workflow(s) |
| `LICENSE` | MIT License |

## Setup

1. Use an n8n instance (cloud or self-hosted) and install the HTML-to-PDF community node.
2. Import `Showcase.json` (Workflows > Import from file).
3. Create credentials in n8n for Telegram, Google Gemini, OpenRouter, Google Sheets, Google Calendar and Gmail. The Mistral call is an HTTP Request node whose `Authorization: Bearer <key>` header you must fill in with your own key (use an n8n credential rather than pasting it in the node).
4. Create the price sheets. The sheet tool description expects one sheet per country (UAE, Germany, Japan) with columns `part | action | car_type | cost | currency | notes`.
5. Update the Webhook URL used by the PDF HTTP request to point at your own n8n instance, point the email tool at your imported email workflow, and select your own sheet and calendar.
6. Edit the "Security Check" node to your own Telegram chat ID, or remove it to allow anyone to use the bot.
7. Activate the workflows and message your bot.

## Notes

- The export keeps the original author's credential references and IDs; they will not work on another instance and must be re-selected after import.
- The export also contains pinned test data from a Telegram message; delete it if you reuse the file.
- Version 2.0 exists but is not public. Documentation: https://tinyurl.com/TS2071. For access, email talhatalha1971@gmail.com.

## Roadmap (from the author)

- Vector database (e.g. Pinecone) instead of Google Sheets for semantic price lookups
- Voice notes describing the accident
- Multi-image analysis

## License

MIT, see [LICENSE](LICENSE).

## Author

Talha Shaikh
