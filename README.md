# AI Email and Lead Management Assistant 🤖

An AI-powered email and lead management automation built using **Make.com, Groq AI, Google Sheets, and Gmail**.

This project explores how AI and no-code automation can help organize customer enquiries, generate personalized email content, and manage follow-up workflows.

> **Project type:** Learning project / Automation prototype  
> **Status:** Built and manually tested with dummy data. Not deployed for real business use.

## 🎯 Project Objective

The goal is to build an assistant that reduces repetitive email and lead-management tasks by:

- Generating personalized email content using AI.
- Organizing customer enquiries and lead information.
- Supporting follow-ups for existing customers.
- Identifying follow-ups that are due.
- Keeping customer emails as drafts for owner review.

## 🛠️ Tools and Technologies

| Tool | Purpose |
|---|---|
| Make.com | Workflow automation |
| Groq AI | AI-powered email generation |
| Google Sheets | Lead database and draft storage |
| Gmail | Email drafts and owner notifications |
| Make Data Store | Duplicate-processing prevention |

## ⚙️ Automation Workflows

### 1. New Lead Welcome Assistant

- Detects newly added leads in Google Sheets.
- Uses Groq AI to generate a personalized welcome email.
- Stores the generated content.
- Creates a Gmail draft for owner review.
- Notifies the business owner.

### 2. On-Demand Follow-up Assistant

- Searches for existing customers with a requested follow-up.
- Generates personalized follow-up content using AI.
- Saves the generated content in Google Sheets.
- Updates the follow-up request status.
- Uses duplicate protection to avoid processing the same request again.

### 3. Due Follow-up Reminder Assistant

- Searches for existing leads with pending follow-ups due today.
- Generates personalized follow-up email content.
- Creates a Gmail draft for owner review.
- Sends a notification to the business owner.
- Updates the lead's follow-up status.

## 🔄 Workflow Architecture

```mermaid
flowchart TD
    A[Google Sheets - Lead Data] --> B{Lead Type / Request}
    B --> C[Scenario 1: New Lead]
    B --> D[Scenario 2: On-Demand Follow-up]
    B --> E[Scenario 3: Due Follow-up]

    C --> F[Groq AI]
    D --> F
    E --> F

    F --> G[Personalized Email Content]
    G --> H[Google Sheets / Gmail Draft]
    H --> I[Owner Notification]

    J[Make Data Store] -.-> C
    J -.-> D
    J -.-> E
```

## 🔐 Reliability and Safeguards

- Scenario-specific keys in a shared Make Data Store help prevent duplicate processing.
- Duplicate-processing behavior was manually tested using dummy leads.
- Retry handling was configured for selected Gmail modules in Scenario 3.
- Customer emails are created as drafts rather than automatically sent.
- All automation schedules remain OFF in this learning prototype.

## 📚 What I Learned

Through this project, I explored:

- Building multi-step workflows using Make.com.
- Connecting AI services with automation platforms.
- Using prompts to generate personalized email content.
- Managing lead information with Google Sheets.
- Working with filters, routers, and data stores.
- Preventing duplicate processing.
- Handling basic automation errors and retries.
- Understanding how multiple automation workflows can work together.

## ⚠️ Current Limitations

- The project has been tested with dummy data, not real business customers.
- Lead status changes from New to Existing require manual updating.
- Advanced error handling and production monitoring are not fully implemented.
- AI-generated content requires human review.
- The workflows are not currently scheduled or deployed.

## 🚀 Future Improvements

- Introduce Python for custom automation logic.
- Improve AI prompts and follow-up personalization.
- Add better error handling and logging.
- Explore CRM integration.
- Build a more intelligent lead-management dashboard.

## 👩‍💻 About This Project

This project was developed as a hands-on learning experience to understand AI automation, workflow design, and practical integration between different tools.

The focus was not just on making workflows run, but also on understanding how the individual components work together.


## 📸 Project Screenshots

### Automation Workflows

![Screenshot 1](docs/screenshots/Screenshot%202026-12-09%20231237.png)

![Screenshot 2](docs/screenshots/Screenshot%202026-12-09%20231321.png)

![Screenshot 3](docs/screenshots/Screenshot%202026-12-09%20231401.png)

![Screenshot 4](docs/screenshots/Screenshot%202026-12-09%20231601.png)

![Screenshot 5](docs/screenshots/Screenshot%202026-12-09%20231734.png)

![Screenshot 6](docs/screenshots/Screenshot%202026-12-09%20232105.png)

