# Customer Enquiry Processing System

## Project Overview
An automated customer enquiry processing system built with n8n. It receives customer enquiries through a webhook, extracts submitted information, validates required fields, and routes enquiries according to their categories.

## Business Problem
Businesses receive customer enquiries through different channels. Manually reviewing, sorting, and identifying incomplete enquiries can waste time and lead to missed or poorly handled requests.

## Solution
This workflow automates the initial enquiry-processing process. It checks whether required customer information is available and routes complete enquiries into the appropriate category. Incomplete enquiries are flagged for manual review.

## Tools Used
- n8n Community Edition (self-hosted)
- Webhook
- Edit Fields node
- IF node
- Switch node
- PowerShell
- JSON

## Workflow Process
1. **Webhook:** Receives customer enquiry data through an HTTP POST request.
2. **Data Extraction:** Extracts the customer's name, email, category, and message.
3. **Data Validation:** Checks whether all required fields are present.
4. **Incomplete Enquiries:** Sends enquiries with missing information to a review branch.
5. **Category Routing:** Routes complete enquiries using a Switch node.
6. **Status Assignment:** Assigns the appropriate lead status to each enquiry.

## Routing Categories

| Condition | Assigned Status |
|---|---|
| Category = Sales | Sales |
| Category = Support | Support |
| Category = Billing | Billing |
| Unknown category | Others |
| Missing required information | Needs Review |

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
The workflow was tested with five different submissions:

- Sales enquiry
- Support enquiry
- Billing enquiry
- Unknown category (Marketing)
- Incomplete enquiry (missing email)

All five test cases were used to verify the appropriate routing and status assignment.

## Limitations
- The workflow currently runs locally through a self-hosted n8n instance.
- It does not yet store enquiries in a database or spreadsheet.
- It does not automatically send email notifications.
- The webhook currently has no authentication configured.

## Possible Improvements
- Connect Google Sheets or a database to store enquiries.
- Add email notifications for new enquiries.
- Add stronger email validation and input sanitisation.
- Deploy the workflow securely so external applications can access it.
- Add authentication and error-handling mechanisms.

## What I Learned
- How webhooks receive external data through HTTP POST requests.
- How to extract information from incoming JSON.
- How to validate required fields using IF nodes.
- How to route data using Switch nodes.
- How to handle incomplete information and unknown categories.
- How to test different execution paths in n8n.

## Project Status
Completed — workflow built, tested, and documented.
