# Berlin Weather Log Automation

An automated n8n workflow that fetches weather data for Berlin via HTTP request, formats/edits fields, and stores entries in a weather log data table.

## How It Works

1. **Schedule Trigger:** Runs on a configured schedule to initiate the workflow.
2. **HTTP Request (`get berlin weather`):** Sends a `GET` request to `https://mockingbird.n8n.io/v1/weather/berlin` to retrieve weather data.
3. **Field Editing & Data Table:** Processes/formats the response fields and logs records into the weather log data table (`Add weather report` / `Get weather log`).

## Notes & Limitations

- Because this workflow runs on a local `localhost` n8n instance (`http://localhost:5678`), scheduled triggers only execute while the host machine and n8n service are awake and running at the scheduled time.
- Currently uses a mock weather endpoint (`mockingbird.n8n.io`) and can be swapped for a live weather API or another city.
