# Workflow Architecture

This project consists of three independent automation scenarios built using Make.com.

All three scenarios use Google Sheets as the lead database, Groq AI for email generation, Gmail for drafts and notifications, and a shared Make Data Store for duplicate prevention.

## 1. New Lead Welcome Assistant

**Trigger:** A new lead is added to Google Sheets.

Workflow:
1. Detect a newly added lead.
2. Check the Data Store for duplicate processing.
3. Generate a personalized welcome email using Groq AI.
4. Save the generated content.
5. Create a Gmail draft for owner review.
6. Notify the business owner.

## 2. On-Demand Follow-up Assistant

**Trigger:** An existing customer has a follow-up request marked as `Requested`.

Workflow:
1. Search for eligible existing customers.
2. Check the Data Store for duplicate processing.
3. Generate a personalized follow-up email.
4. Save the generated content in Google Sheets.
5. Update the request status to `Completed`.
6. Store the processing record.

## 3. Due Follow-up Reminder Assistant

**Trigger:** A lead has a pending follow-up due today.

Workflow:
1. Search for follow-ups due today.
2. Check the Data Store for duplicate processing.
3. Generate a personalized follow-up email.
4. Save the generated content.
5. Create a Gmail draft for owner review.
6. Notify the business owner.
7. Update the lead record and save the processing record.

## Duplicate Prevention

The three scenarios use separate key prefixes in the shared Data Store:

- `S1_` — New Lead Welcome Assistant
- `S2_` — On-Demand Follow-up Assistant
- `S3_` — Due Follow-up Reminder Assistant

This allows each scenario to track its own processing without accidentally blocking the others.

## Important Design Decisions

- Customer emails are saved as drafts for human review.
- Owner notifications can be sent through Gmail.
- New-to-Existing lead status changes are handled manually.
- Automation schedules remain disabled in this learning prototype.

## Project Scope

This architecture represents a learning prototype tested with dummy data. It is not currently deployed for real business operations.
