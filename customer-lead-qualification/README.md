
# Customer Lead Qualification System

## 1. Project Overview
This project automates the classification of customer enquiries based on their stated budget.

It was built using n8n.

## 2. Business Problem
Businesses often receive many customer enquiries. Manually reviewing and sorting these enquiries takes time and can delay responses to potential customers.

## 3. Proposed Solution
An automated workflow checks each customer's budget and assigns a lead status.

- Priority: Budget is ₦50,000 or above.
- Standard: Budget is below ₦50,000.

## 4. Tools Used
- n8n
- Manual Trigger
- Edit Fields (Set)
- IF node

## 5. Workflow Logic
1. Start the workflow.
2. Enter customer information.
3. Check the customer's budget.
4. If budget is at least ₦50,000, classify as Priority.
5. Otherwise, classify as Standard.

## 6. Test Cases

| Customer Budget | Expected Result |
|---|---|
| ₦75,000 | Priority |
| ₦20,000 | Standard |
| ₦50,000 | Priority |
| ₦35,000 | Standard |
| ₦100,000 | Priority |

## 7. Current Limitations
- Customer information is entered manually.
- No Google Sheets integration yet.
- No automatic email notifications yet.
- No AI-powered message analysis yet.

## 8. Future Improvements
- Connect Google Forms.
- Store customer information in Google Sheets.
- Send automatic email notifications.
- Introduce AI-powered lead analysis.

## 9. Learning Outcomes
- Understanding n8n workflows.
- Working with workflow nodes.
- Using conditional logic.
- Testing automation workflows.
