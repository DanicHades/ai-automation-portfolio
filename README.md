# AI Automation Portfolio

Automation and workflow engineering projects built with [n8n](https://n8n.io/) on a local environment (`localhost`).

## Projects

### 1. Customer Lead Qualification System (`./customer-lead-qualification`)
Evaluates incoming customer details and budget to route leads into priority or standard paths alongside data cleaning.
- Workflow JSON, canvas screenshot, and setup guide inside [`customer-lead-qualification`](./customer-lead-qualification)

### 2. Berlin Weather Log (`./weather-automation`)
Scheduled workflow that fetches weather data via HTTP request, formats fields, and records entries in a weather log data table.
- Workflow JSON, canvas screenshot, and setup guide inside [`weather-automation`](./weather-automation)

## Importing Workflows into n8n

1. Open your n8n instance (`http://localhost:5678`).
2. Create a new workflow, open the menu (`...`), and select **Import from File**.
3. Choose the project's `.json` file and configure your own credentials or inputs before running.
