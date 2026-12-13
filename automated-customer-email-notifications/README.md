# Automated Customer Email Notifications

## Project Overview

An automated customer enquiry notification system built with n8n, Google Sheets and Gmail.

The system receives customer enquiries through a webhook, processes the submitted information, classifies enquiries, stores the records in Google Sheets and sends automated email notifications to the business owner.

## Business Problem

Businesses often receive customer enquiries through websites and online forms.

Manually reviewing every enquiry, recording customer information and notifying the relevant staff can consume time and delay responses.

This project demonstrates how these repetitive activities can be automated.

## Solution

I developed an n8n workflow that:

1. Receives customer enquiries through a webhook.
2. Extracts customer information.
3. Validates required fields.
4. Classifies enquiries based on their category.
5. Stores processed enquiries in Google Sheets.
6. Sends automated Gmail notifications.
7. Handles incomplete enquiries through a separate review path.

## Tools and Technologies

- n8n Community Edition
- Docker Desktop
- Google Sheets API
- Gmail API
- Google OAuth2
- Webhooks
- JSON
- HTML
- PowerShell

## Workflow Process

### Successful Enquiries

Customer submits an enquiry → Webhook receives the data → Information is validated → Enquiry is classified → Google Sheets stores the record → Gmail sends a notification.

### Incomplete Enquiries

Customer submits incomplete information → Validation identifies missing fields → Enquiry is marked as Needs Review → The record is stored for review → Gmail sends an incomplete-enquiry notification to the business owner.

## Email Integration

Gmail was integrated using OAuth2 authentication.

Dynamic n8n expressions were used to insert customer information into HTML email templates.

The email notifications contain:

- Customer name
- Customer email
- Enquiry category
- Customer message
- Lead status

## Sample Test Scenarios

| Customer | Category | Expected Status |
|---|---|---|
| David | Sales | Sales |
| Sarah | Support | Support |
| Michael | Billing | Billing |
| Grace | Marketing | Others |
| Daniel | Sales with missing email | Needs Review |

## Testing

The workflow was tested using individual webhook submissions and batch processing through PowerShell.

Testing focused on:

- Webhook data reception.
- Information extraction and validation.
- Correct enquiry classification.
- Google Sheets record storage.
- Gmail notification delivery.
- Handling incomplete customer information.

## Limitations

- The workflow currently uses predefined enquiry categories.
- Email notifications are directed to a configured business email address.
- AI-powered classification has not yet been implemented.
- The system depends on valid Google API credentials and an active n8n instance.

## Possible Improvements

- Introduce AI-powered enquiry classification.
- Add customer acknowledgement emails.
- Implement automatic follow-up reminders.
- Add error handling and execution monitoring.
- Introduce a database for more advanced customer management.

## What I Learned

This project improved my understanding of:

- Third-party API integration.
- OAuth2 authentication.
- Gmail automation.
- HTML email formatting.
- Dynamic expressions in n8n.
- Batch testing.
- Conditional workflow routing.
- End-to-end business process automation.

## Project Status

Completed — Day 8 of my AI Automation and Engineering learning roadmap.
