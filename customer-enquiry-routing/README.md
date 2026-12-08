# Customer Enquiry Routing System

## 1. Business Problem
Businesses often receive a steady stream of customer enquiries across different topics. Manually reviewing and sorting these enquiries takes time, slows down response times, and increases the chance of messages being missed or sent to the wrong team.

## 2. Proposed Solution
An automated [n8n](https://n8n.io) workflow that receives customer enquiry details and routes each enquiry into dedicated **Sales**, **Support**, **Billing**, or **Others** paths based on its category, ensuring unexpected enquiries go to a fallback branch instead of disappearing.

## 3. Tools Used
- **n8n**
- **Manual Trigger**
- **Edit Fields**
- **Switch** (Mode: Rules)

## 4. How the Routing Works
1. **Manual Trigger:** Starts the workflow on demand for testing.
2. **Edit Fields:** Holds sample customer enquiry data (`customer_name`, `email`, `category`, `message`).
3. **Switch (Mode: Rules):** Checks `{{ $json.category }}` using string comparison (`is equal to`) across three routing rules:
   - **Sales**
   - **Support**
   - **Billing**
4. **Fallback (`Others`):** Uses **Fallback Output** set to **Extra Output** so any category that does not match **Sales**, **Support**, or **Billing** routes cleanly to the **Others** path.

## 5. Sample Input Fields

| Field | Type | Sample value |
| :--- | :--- | :--- |
| customer_name | String | Sarah |
| email | String | sarah@gmail.com |
| category | String | Sales |
| message | String | I want to buy your service |

## 6. Testing
Test by updating the sample enquiry/category in **Edit Fields** and executing the workflow for each case:

| Customer enquiry | Expected route |
| :--- | :--- |
| I want to buy a service | Sales |
| I have a technical problem | Support |
| I need help with my invoice | Billing |
| I have a general question | Others |

## 7. Current Limitations
- Currently uses manually entered sample data in **Edit Fields** rather than a live intake source (such as a form, email, webhook, or messaging app).
- Does not yet connect downstream actions (such as logging to a spreadsheet or sending notifications to each team).

## 8. Learning Outcomes
- How to distinguish between an **IF** node (typically two outcomes) and a **Switch** node (routing across multiple outcomes).
- How to use **Switch** rules and a **fallback** output so unmatched or unexpected enquiries are captured rather than dropped.
- How filters, exact vs. case-insensitive matching, and multi-branch routing behave when testing workflows.
