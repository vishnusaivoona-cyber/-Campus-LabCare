# Campus LabCare – Automated Laboratory Maintenance System

Campus LabCare is an automation-based laboratory maintenance and issue tracking system built using **n8n**. It simplifies the process of reporting laboratory equipment issues, tracking their status, and reminding lab assistants about unresolved requests.

## Problem Statement

In educational institutions, laboratory maintenance issues can be difficult to track when reports and updates are handled manually. Campus LabCare aims to make this process more organized through automated workflows and email notifications.

## Features

- **Issue Reporting:** Students submit maintenance issues through an online form.
- **Automatic Issue ID:** Each report receives a unique Issue ID.
- **Centralized Storage:** Reports are stored in Google Sheets.
- **Email Notifications:** Lab assistants receive notifications when new issues are reported.
- **Status Tracking:** Lab assistants can update issue statuses and add resolution notes.
- **Student Notifications:** Students receive email updates when their reported issue changes status.
- **Daily Reminders:** Unresolved issues are collected and sent to lab assistants through scheduled email reminders.

## Workflow Architecture

### 1. Issue Reporting
Form Trigger → Edit Fields → Google Sheets (Append Row) → Gmail

### 2. Status Tracking
Form Trigger → Google Sheets (Get Rows) → Google Sheets (Update Row) → Gmail

### 3. Daily Reminders
Schedule Trigger → Google Sheets (Get Rows) → Filter → Aggregate → Gmail

## Technologies Used

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| Docker | Local deployment |
| Google Sheets | Issue data storage |
| Gmail | Email notifications |
| JSON | Workflow export and configuration |

## Project Structure

```text
Campus-LabCare/
│
├── issue-reporting.json
├── status-tracking.json
├── daily-reminders.json
└── README.md
```

## Setup Instructions

1. Install and run n8n.
2. Import the required JSON workflow files into n8n.
3. Configure your own Google Sheets and Gmail credentials.
4. Connect the workflows to your Google Sheets document.
5. Set the appropriate email recipients.
6. Test each workflow before activating it.

**Note:** The workflow files in this repository are sanitized templates. You must configure your own credentials, spreadsheet details, and email addresses before using them.

## Learning Outcomes

Through this project, I gained practical experience with:

- Workflow automation using n8n.
- Triggers, nodes, and workflow connections.
- JSON data handling and expressions.

  ## Workflow Screenshots

### 1. Issue Reporting
Students submit maintenance issues, which are stored in Google Sheets and sent to the lab assistant through Gmail.

![Issue Reporting](screenshots/issue-reporting.webp)

### 2. Status Tracking
Lab assistants update issue statuses, and students receive email notifications.

![Status Tracking](screenshots/status-tracking.png)

### 3. Daily Reminders
A scheduled workflow checks unresolved issues and sends daily reminders to lab assistants.

![Daily Reminders](screenshots/daily-reminders.png)
