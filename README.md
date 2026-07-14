![Telegram Text-to-Image Bot](assets/banner.png)

# Telegram Text-to-Image Bot

A minimal Telegram bot that turns any text message into an AI-generated image and sends it straight back in the chat — built on FLUX.1-schnell, a fast open-weight image model, via Hugging Face's Inference API.

> This repo contains a **sanitized version** of a real bot. A live Hugging Face API token and a personal Telegram chat ID have been removed or replaced with placeholders. See [Setup](#setup) to run your own copy.

## How it works

1. **Telegram Trigger** receives any message sent to the bot.
2. **The message text is sent directly as a prompt** to Hugging Face's Inference API, calling **FLUX.1-schnell** — a distilled, latency-optimized image model well suited to a chat bot, where waiting 30+ seconds for a response breaks the experience.
3. **The response is requested as a raw file** (`responseFormat: file`), so the image comes back as binary data rather than a URL that would need a second fetch step.
4. **The image is sent back to the same chat** via Telegram's `sendPhoto`.

That's the whole pipeline — three nodes, no branching, no state. It's included here specifically as an example of **the smallest possible version of a useful bot**: no error handling, no retry logic, no rate limiting — just proof that the core loop (Telegram in → model → Telegram out) works, meant as a starting point to build real reliability on top of rather than a finished product.

## Architecture

```mermaid
flowchart LR
    TG[Text message<br/>on Telegram] --> TRIG[Telegram Trigger]
    TRIG --> HF[Hugging Face Inference API<br/>FLUX.1-schnell]
    HF --> SEND[Send Photo via Telegram]
    SEND --> TG2[Image reply<br/>in same chat]
```

## Tech stack

| Layer | Tool |
|---|---|
| Orchestration | [n8n](https://n8n.io) (self-hosted workflow automation) |
| Messaging channel | Telegram Bot API |
| Image generation | [FLUX.1-schnell](https://huggingface.co/black-forest-labs/FLUX.1-schnell) via Hugging Face Inference API |

## Setup

This workflow is built for [n8n](https://n8n.io) (Cloud or self-hosted).

1. Import [`workflows/telegram-text-to-image-bot.json`](workflows/telegram-text-to-image-bot.json) into your n8n instance (**Workflows → Import from File**).
2. Create a Telegram bot via [@BotFather](https://t.me/BotFather) and configure Telegram credentials in n8n.
3. Get a Hugging Face API token and set it in the "HTTP Request" node's Authorization header — ideally via an n8n credential rather than a raw header value, so it never ends up in an exported file.
4. Set your own `chatId` in the "Send a photo message" node, or wire it dynamically from the trigger data instead of hardcoding it.
5. Activate the workflow and message the bot with any prompt.

## Screenshot

![Workflow overview in n8n](assets/workflow-overview.png)

## Notes

- This is a sanitized export of a real minimal bot — a good example to point to when explaining how quickly a working AI bot prototype comes together in n8n, versus the fuller production builds in the other repos.
