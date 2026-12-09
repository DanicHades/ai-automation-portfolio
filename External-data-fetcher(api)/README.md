# External API Data Fetcher

## Project Overview
This project demonstrates how to connect [n8n](https://n8n.io/) to an external REST API, retrieve user data, extract key fields, and store the structured record in an n8n Data table.

## Business Problem
Teams and applications regularly need data from external services. Manually fetching, cleaning, and copying information into a structured table is repetitive, slow, and prone to human error.

## Solution
I built an n8n workflow that triggers on demand, sends a `GET` request to a public API, parses the JSON response, extracts target fields, and inserts the clean record into an n8n Data table (`External API`).

## Tools Used
- n8n Community Edition
- Manual Trigger node (`manual start`)
- HTTP Request node (`Get user's details`)
- Edit Fields node (`retrieve information needed`)
- Data table node (`Insert row` into `External API`)
- JSONPlaceholder API

## Workflow Process
1. **Manual Trigger** (`manual start`) starts the workflow on demand.
2. **HTTP Request** (`Get user's details`) sends a `GET` request to JSONPlaceholder.
3. The API returns user data in JSON format.
4. **Edit Fields** (`retrieve information needed`) extracts and shapes the target fields (`customer_name`, `customer_email`, `company_name`, and `website`).
5. **Insert row** writes the shaped item into the `External API` Data table (using matching column names or manual column mapping).

## API Endpoint
`https://jsonplaceholder.typicode.com/users/1`

## Extracted Information
- Customer name (`customer_name`)
- Customer email (`customer_email`)
- Company name (`company_name`)
- Website (`website`)

## Sample Output
See the `sample-output.json` file included in this project (or view the inserted row in the `External API` Data table).

## Limitations
- Relies on manual execution rather than an automated schedule or webhook.
- Pulls sample data from a public mock API rather than a live production system.
- Requires matching columns (or explicit manual mapping) in the target Data table so automatic column mapping doesn't fail on unknown field names.

## Possible Improvements
- Trigger the workflow automatically via a webhook or schedule.
- Sync records to Google Sheets or an external database alongside or instead of an n8n Data table.
- Fetch multiple records or paginate across endpoints.
- Add `Upsert` logic to prevent duplicates on re-runs, plus error handling and alerts.

## What I Learned
- How REST APIs and HTTP `GET` requests work.
- How to inspect and handle JSON responses in n8n.
- How to extract and shape specific fields cleanly.
- How to map fields and insert records into an n8n Data table without schema mismatches.
