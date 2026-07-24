# Support AI Agent

DeepSeek-powered WhatsApp customer support agent with conversation memory and escalation handling. Receives messages via webhook, processes them through an AI agent with memory, and replies through WhatsApp Bridge.

## What This Does

This is a proper AI support agent — not a decision tree with "press 1 for sales." It remembers conversation context, understands nuance, and knows when to escalate to a human.

1. Customer sends a WhatsApp message
2. Message is authenticated and parsed
3. DeepSeek AI agent processes it with conversation history
4. Response is sent back via WhatsApp Bridge
5. Full audit trail logged for quality

## Tech Stack

- **n8n** — workflow orchestration
- **DeepSeek** — AI agent with memory and tool calling
- **WhatsApp Bridge** — message delivery

## Setup

1. Clone this repo
2. Import the workflow JSON into n8n
3. Configure DeepSeek API credentials
4. Set up WhatsApp Bridge webhook
5. Configure authentication (webhook uses auth header)
6. Activate the workflow

## Webhook Endpoints

- `POST /receive-whatsapp-cs` — main entry point (requires auth header)

## Configuration

The AI agent can be customized by modifying the system prompt in the workflow. Key behaviors:
- Responds in the customer's language
- Escalates complaints to human agents
- Maintains conversation context across messages
- Logs all interactions for quality assurance

## License

MIT
