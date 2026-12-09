# Customer Enquiry Webhook Receiver

## Project Overview
This project demonstrates how to receive customer enquiry information automatically through a webhook using [n8n](https://n8n.io/).

## Business Problem
Businesses receive customer enquiries through different channels. Manually collecting and transferring this information into their systems can be time-consuming and inefficient.

## Solution
I built an n8n workflow that receives customer information through a webhook, processes the incoming data and extracts specific customer details automatically.

## Tools Used
- n8n Community Edition
- Webhook node
- Edit Fields node
- PowerShell
- HTTP POST Request
- JSON

## Workflow Process
1. Webhook waits for incoming customer information.
2. An external request sends customer data using HTTP POST.
3. The Webhook node receives the incoming JSON data.
4. Edit Fields extracts and organises the customer information.
5. The workflow produces a clean output containing the selected customer details.

## Webhook Configuration
- HTTP Method: POST
- Path: customer-enquiry
- Authentication: None
- Response: Immediately
- Testing: n8n Test URL

## Sample Input
```json
{
  "customer_name": "David",
  "email": "david@gmail.com",
  "category": "Sales",
  "message": "I need a website for my business"
}
```

## Sample Output
```json
{
  "customer_name": "David",
  "email": "david@gmail.com",
  "category": "Sales",
  "message": "I need a website for my business"
}
```

## Limitations
- Currently uses a manually triggered external test request.
- Uses n8n's local test webhook URL.
- Does not yet connect to a real website, customer database or messaging platform.
- Does not yet include advanced validation or error handling.

## Possible Improvements
- Connect a website contact form.
- Store incoming enquiries in Google Sheets.
- Add customer enquiry classification.
- Send automatic email notifications.
- Implement error handling and data validation.
- Deploy n8n with secure public webhook access.

## What I Learned
- What webhooks are and how they work.
- The difference between API requests and webhook triggers.
- How to configure an HTTP POST webhook.
- How to send external data using PowerShell.
- How to receive JSON data in n8n.
- How to extract nested data using expressions.
- How to process incoming information using Edit Fields.
