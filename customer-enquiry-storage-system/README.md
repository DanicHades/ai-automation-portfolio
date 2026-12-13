# Customer Enquiry Storage System

## Project Overview

The Customer Enquiry Storage System is an automated workflow built with n8n that receives, validates, categorises, and stores customer enquiries in Google Sheets.

The system combines webhook integration, conditional routing, data validation, and Google Sheets API integration to automate the initial customer enquiry management process.

## Business Problem

Businesses often receive multiple customer enquiries that need to be reviewed, categorised, and recorded manually.

This process can be time-consuming, create unnecessary administrative work, and increase the possibility of losing important customer information.

## Solution

I developed an automated workflow that receives customer information through a webhook, validates the submitted details, assigns an appropriate lead status, and stores the processed information in Google Sheets.

Each enquiry is automatically added as a new spreadsheet row.

## Tools and Technologies

- n8n Community Edition (self-hosted)
- Google Sheets
- Google Sheets API
- Google OAuth 2.0
- Webhooks
- PowerShell
- JSON

## Workflow Process

1. **Webhook:** Receives incoming customer enquiries through HTTP POST requests.
2. **Data Extraction:** Extracts the customer's name, email, category, and message.
3. **Data Validation:** Checks whether all required information has been provided.
4. **Conditional Routing:** Directs incomplete enquiries to the review branch.
5. **Category Classification:** Uses a Switch node to categorise complete enquiries.
6. **Status Assignment:** Assigns the appropriate lead status.
7. **Google Sheets Integration:** Sends processed information to Google Sheets.
8. **Data Storage:** Appends each enquiry as a new spreadsheet row.

## Lead Status Categories

| Category | Assigned Lead Status |
|---|---|
| Sales | Sales |
| Support | Support |
| Billing | Billing |
| Unknown category | Others |
| Missing required information | Needs Review |

## Google Sheets Integration

Google Sheets was connected to n8n using OAuth 2.0 authentication.

The Google Sheets node uses the Append Row operation to store each processed enquiry without replacing previously stored records.

### Spreadsheet Columns

- customer_name
- email
- category
- message
- lead_status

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
  "message": "I need a website for my business",
  "lead_status": "Sales"
}
```

## Testing

The workflow was tested using multiple HTTP POST requests sent through PowerShell.

Five test scenarios were used:

1. Sales enquiry.
2. Support enquiry.
3. Billing enquiry.
4. Unknown category (Marketing).
5. Incomplete enquiry (missing email).

Batch testing was also performed to submit multiple enquiries automatically.

Successful executions were verified in n8n, and the resulting records were checked in Google Sheets.

## Limitations

- The workflow currently uses Google Sheets as its storage destination.
- The system does not yet send automatic email notifications.
- The webhook requires a running and accessible n8n instance.
- The workflow does not yet include advanced duplicate detection.
- Additional security measures are required before handling sensitive real-world customer information.

## Possible Improvements

- Introduce automated email notifications.
- Integrate a CRM system.
- Add duplicate enquiry detection.
- Implement stronger input validation.
- Add advanced error handling and execution monitoring.
- Deploy the workflow to a secure production environment.
- Introduce analytics and reporting dashboards.

## What I Learned

Through this project, I developed practical experience with:

- Connecting n8n to external applications.
- Google OAuth 2.0 authentication.
- Google Sheets API integration.
- Mapping JSON data into spreadsheet columns.
- Appending records automatically.
- Batch testing with PowerShell.
- Managing multiple workflow executions.
- Building automated data storage systems.

## Project Status

Completed — workflow built, Google Sheets integration configured, batch testing performed, and records successfully stored.
