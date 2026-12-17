# AI-Powered Customer Support Assistant

## Overview
An AI-powered customer support automation system built with n8n, Ollama and Google Sheets. It helps businesses answer customer enquiries using their business knowledge base while escalating enquiries that require human assistance.

## Technologies
- n8n – Workflow automation
- Ollama – Local AI inference
- Qwen 2.5 3B – Language model
- Google Sheets – Conversation logging and memory
- Gmail – Human escalation notifications
- JavaScript – Data processing and validation
- PowerShell – Webhook testing

## Features
- AI-generated customer support responses.
- Business knowledge base integration.
- Structured JSON output and parsing.
- Customer information validation.
- Human escalation for refunds and unknown information.
- Gmail notifications for escalated enquiries.
- Google Sheets conversation logging.
- Conversation history and isolation using conversation IDs.
- Webhook-based customer communication.

## Workflow
1. Customer submits an enquiry through a webhook.
2. Customer information is extracted and validated.
3. Business knowledge and conversation history are retrieved.
4. Ollama generates a structured response.
5. JavaScript parses and validates the AI output.
6. The system logs the conversation.
7. An IF node determines whether human assistance is required.
8. Normal enquiries receive AI responses.
9. Escalated enquiries trigger Gmail notifications and customer acknowledgements.
10. Conversation messages are saved for future context.

## Example Scenarios

| Customer | Enquiry | Expected behaviour |
|---|---|---|
| Alex | E-commerce website pricing | AI answers |
| Alex | Website delivery time | AI answers using conversation context |
| Sarah | Student discount | Human escalation |
| Michael | Refund request | Human escalation |
| Daniel | Invalid email | Request rejected |
| Grace | Missing conversation ID | Request rejected |

## Project Structure

```text
ai-powered-customer-support-assistant/
├── README.md
├── workflow.json
├── sample-output.json
└── screenshots/
```

## Limitations
- Uses a locally hosted language model.
- Conversation memory currently uses Google Sheets.
- Requires configured Gmail and Google Sheets integrations.
- Additional security, monitoring and deployment work is needed before production use.

## Author
AI Automation Engineering Portfolio
