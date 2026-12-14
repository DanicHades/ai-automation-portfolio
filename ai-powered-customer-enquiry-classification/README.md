# AI-Powered Customer Enquiry Classification

## Project Overview

An AI-powered customer enquiry classification system built using n8n and Ollama.

The system analyses customer messages using a locally hosted Large Language Model (LLM), identifies customer intent, classifies enquiries and generates structured information for further business processing.

## Business Problem

Businesses receive customer enquiries covering different areas, including sales, technical support, billing and general requests.

Traditional automation relies on predefined rules and categories. This can make it difficult to interpret messages that are written differently but communicate similar intentions.

## Solution

I developed an AI-powered workflow that:

1. Receives multiple customer records.
2. Sends customer messages to a locally hosted AI model.
3. Interprets customer intent.
4. Classifies enquiries into business categories.
5. Determines priority and sentiment.
6. Recommends an appropriate business action.
7. Parses AI-generated responses into structured JSON.
8. Merges AI classifications with original customer information.

## Tools and Technologies

- n8n Community Edition
- Docker Desktop
- Ollama
- Qwen 2.5 3B
- Large Language Models (LLMs)
- Prompt Engineering
- JavaScript
- JSON
- Code Node
- Merge Node

## System Architecture

The workflow follows this structure:

Manual Trigger → Customer Data Generation → AI Classification → JSON Parsing → Data Merging.

The Ollama Chat Model is connected to the Basic LLM Chain to provide local AI inference.

## AI Classification Fields

The model generates five classification fields:

| Field | Description |
|---|---|
| Category | Sales, Support, Billing or Others |
| Intent | Main reason for the customer enquiry |
| Priority | High, Medium or Low |
| Sentiment | Positive, Neutral or Negative |
| Recommended Action | Suggested next business action |

## Batch Processing

The workflow was tested using five customer enquiries covering different business scenarios.

The test cases included:

- Website pricing enquiry.
- Account login problem.
- Duplicate payment complaint.
- Marketing partnership enquiry.
- Positive customer feedback.

Batch testing helped evaluate the model's ability to interpret different messages and return consistent classifications.

## JSON Parsing and Data Merging

The AI response was initially returned as JSON stored inside a text field.

A JavaScript Code node was introduced to parse the response into individual structured fields.

A Merge node was then configured to combine the original customer information with the AI-generated classification.

This preserved important customer information, including names, email addresses and messages.

## Sample AI Output

```json
{
  "customer_name": "Michael",
  "email": "michael@gmail.com",
  "message": "I've been charged twice for my subscription.",
  "category": "Billing",
  "intent": "Report duplicate charges",
  "priority": "High",
  "sentiment": "Negative",
  "recommended_action": "Report duplicate charges"
}
```

## Testing

Testing covered:

- Local Ollama model execution.
- AI prompt configuration.
- Individual customer enquiry classification.
- Batch processing of five customer enquiries.
- Classification accuracy.
- Structured JSON generation.
- JSON parsing.
- Merging original and AI-generated data.

## Limitations

- Classification accuracy depends on the quality of the AI model and prompts.
- AI-generated decisions require validation.
- The workflow currently uses a predefined set of customer test records.
- The system does not yet include human approval or advanced error handling.
- Local model performance depends on available computer resources.

## Possible Improvements

- Integrate webhook-based customer submissions.
- Connect AI classifications to Google Sheets.
- Introduce automated email notifications.
- Add human review for high-priority enquiries.
- Implement error handling and monitoring.
- Introduce more advanced AI agents.

## What I Learned

This project improved my understanding of:

- Large Language Models.
- Local AI model deployment using Ollama.
- n8n AI integrations.
- Prompt engineering.
- Batch processing.
- JavaScript in automation.
- JSON parsing.
- Data merging and preservation.
- Structured AI outputs.
- AI-powered business process automation.

## Project Status

Completed — Day 9 of my AI Automation and Engineering learning roadmap.
