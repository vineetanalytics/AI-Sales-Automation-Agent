# AI Sales Automation Agent (n8n)

An AI-powered Sales Automation workflow built using **n8n** that automates B2B lead research, AI sales analysis, personalized email generation, CRM management, and human approval before creating Gmail drafts.

This project demonstrates how AI agents can automate repetitive sales processes while keeping humans in control.

---

## 🚀 Features

- Lead intake through n8n Form
- Lead validation and data normalization
- Duplicate lead detection
- Company website analysis
- Company research using Tavily API
- AI-powered company research summary
- Sales opportunity analysis using Gemini AI
- Personalized B2B outreach email generation
- AI output validation
- Google Sheets CRM management
- Telegram-based approval workflow
- Gmail draft creation
- Follow-up date generation

---

# 🔄 Workflow Overview

```
Lead Form
    |
    v
Normalize Lead Input
    |
    v
Validate Lead Data
    |
    v
Check Duplicate Lead
    |
    v
Company Website Fetch
    |
    v
Company Research (Tavily)
    |
    v
Gemini AI Research Analysis
    |
    v
Sales Opportunity Analysis
    |
    v
Personalized Email Generation
    |
    v
Validate AI Output
    |
    v
Save Lead to Google Sheets CRM
    |
    v
Telegram Approval
    |
    v
Create Gmail Draft
```

---

# 🧠 AI Capabilities

## Company Research

The AI analyzes:

- Company overview
- Industry
- Products and services
- Possible business challenges
- AI automation opportunities

---

## Sales Opportunity Analysis

The AI identifies:

- Top automation opportunities
- Business impact
- Priority level
- ROI reasoning
- Recommended sales approach

---

## Email Generation

Creates personalized B2B outreach emails with:

- Subject line
- Email body
- Call-to-action
- Professional sales tone

Emails require approval before moving forward.

---

# 🛠️ Tech Stack

| Technology       | Purpose                         |
| ---------------- | ------------------------------- |
| n8n              | Workflow automation             |
| Google Gemini AI | Research and content generation |
| Tavily API       | Company information search      |
| Google Sheets    | CRM database                    |
| Telegram Bot     | Human approval workflow         |
| Gmail API        | Email draft creation            |
| JavaScript       | Data processing                 |

---

# 📊 CRM Data Stored

The workflow stores:

- Lead ID
- Company Name
- Website
- Domain
- Industry
- Company Summary
- Source URLs
- Pain Points
- Recommended Solutions
- Email Subject
- Email Body
- Approval Status
- Outreach Status
- Follow-up Date

---

# 🔐 Human Approval Workflow

Before creating the Gmail draft:

1. AI generates outreach email
2. Lead information is stored in CRM
3. Telegram sends approval request
4. User approves or rejects
5. Approved emails become Gmail drafts

This prevents unwanted automated outreach.

---

# 📸 Screenshots

## Workflow Overview

![Workflow](screenshots/workflow-overview.png)

## Lead Form

![Lead Form](screenshots/lead-form.png)

## CRM Sheet

![CRM](screenshots/crm-sheet.png)

## Telegram Approval

![Telegram](screenshots/telegram-approval.png)

## Gmail Draft

![Gmail](screenshots/gmail-draft.png)

## AI Research Output

![Output](screenshots/sample-output.png)

---

# 📂 Project Structure

```
AI-Sales-Automation-Agent-n8n
│
├── README.md
│
├── workflow
│   └── AI_Sales_Automation_Agent.json
│
└── screenshots
    ├── workflow-overview.png
    ├── lead-form.png
    ├── crm-sheet.png
    ├── telegram-approval.png
    ├── gmail-draft.png
    └── sample-output.png
```

---

# 🔮 Future Improvements

- HubSpot CRM integration
- Salesforce integration
- LinkedIn lead enrichment
- Automated follow-up sequences
- AI lead scoring system
- Multi-language sales emails

---

# 👨‍💻 Author

**Vineet Shukla**

Aspiring Data Analyst | AI Automation Builder

GitHub:  
https://github.com/vineetanalytics

LinkedIn:  
https://linkedin.com/in/vineetshukla1206
