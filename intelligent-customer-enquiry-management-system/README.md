# Intelligent Customer Enquiry Management System

## Project Overview

An AI-powered customer enquiry management system built with n8n, Ollama, Google Sheets and Gmail.

The system automatically receives customer enquiries, validates submitted information, classifies messages using a locally hosted AI model, stores the results and sends email notifications based on enquiry priority.

## Business Problem

Businesses often receive multiple customer enquiries through different channels.

Manually reviewing, categorising, prioritising and recording these enquiries can consume time and cause important messages to be overlooked.

## Solution

This project automates the customer enquiry management process using workflow automation and AI.

The system:

- Receives customer enquiries through a webhook.
- Validates required customer information.
- Uses AI to identify enquiry category, intent, priority and sentiment.
- Parses AI responses into structured JSON.
- Combines AI results with original customer information.
- Stores enquiries in Google Sheets.
- Sends standard, urgent or incomplete-enquiry notifications through Gmail.

## Tools and Technologies

- n8n — Workflow automation.
- Ollama — Local AI model runtime.
- Qwen 2.5 3B — AI classification model.
- Google Sheets — Customer enquiry storage.
- Gmail — Automated notifications.
- JavaScript — JSON parsing and data validation.
- PowerShell — Webhook testing and batch submission.

## Workflow Architecture

```text
Customer Enquiry
       |
       v
     Webhook
       |
       v
Extract Customer Details
       |
       v
Validate Information
       |
   +---+---+
   |       |
Invalid   Valid
   |       |
   v       v
Prepare   AI Classification
Review        |
   |          v
   |       Parse JSON
   |          |
   |          v
   |       Merge Data
   |          |
   +----+-----+
        |
        v
   Google Sheets
        |
        v
   Gmail Notifications
```

The notification system distinguishes between standard enquiries, high-priority enquiries and incomplete submissions.

## AI Classification

The local AI model classifies enquiries using five fields:

- Category: Sales, Support, Billing or Others.
- Intent: The customer's main objective.
- Priority: High, Medium or Low.
- Sentiment: Positive, Neutral or Negative.
- Recommended Action: Suggested next action for the business.

## Testing

The system was tested with multiple customer enquiry scenarios:

| Customer | Enquiry Type | Expected Processing |
|---|---|---|
| David | Sales | Standard notification |
| Sarah | Support | Standard notification |
| Michael | Billing | Urgent notification |
| Grace | Others | Standard notification |
| Daniel | Needs Review | Review notification |

Batch submission was also tested using PowerShell to submit multiple webhook requests.

## Limitations

- AI classification can occasionally produce incorrect results.
- Priority decisions depend on AI output and require human oversight.
- The current implementation uses locally hosted Ollama.
- Error monitoring and automated recovery are not yet implemented.
- The project uses test customer information rather than live business data.

## Future Improvements

- Dedicated error-monitoring and recovery workflows.
- Database integration.
- Human approval for sensitive or high-priority decisions.
- More robust AI output validation.
- Customer follow-up automation.
- Production deployment and security improvements.

## What I Learned

Through this project, I practised:

- Designing multi-branch automation workflows.
- Integrating local AI models with n8n.
- Working with webhooks and REST-style requests.
- Parsing and validating JSON.
- Merging AI-generated data with original customer information.
- Integrating Google Sheets and Gmail.
- Implementing priority-based notification logic.
- Testing workflows with multiple webhook submissions.

## Project Status

Core workflow implemented and tested.

**Category:** AI Automation and Engineering  
**Project Type:** End-to-End Business Process Automation


## Screenshots & Walkthrough

### 1. Workflow Overview
![Workflow Overview](./screenshots/workflow-overview.png)

### 2. AI Classification (`Basic LLM Chain`)
![AI Classification Output](./screenshots/ai-classification.png)

### 3. Google Sheets Output
![Google Sheets Saved Records](./screenshots/google-sheets-output.png)

### 4. Gmail Notifications
![Gmail Standard and Urgent Notifications](./screenshots/gmail-notifications.png)

### 5. Batch Processing
![PowerShell Batch Processing Results](./screenshots/batch-processing.png)
