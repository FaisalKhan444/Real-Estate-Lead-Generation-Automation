# 🏠 Real Estate Lead Automation System — n8n + AI Agents + HubSpot

An intelligent real estate lead qualification and follow-up system built with **n8n**, **Google Gemini AI**, **HubSpot CRM**, and **Gmail**. Automatically captures leads, scores them with AI, routes them by priority, and sends personalized follow-up sequences — all without manual intervention.

---

## 🎯 What It Does

When a lead submits their details (via form, website, or ad), the system:

1. **Captures** the lead via webhook and stores it in HubSpot CRM
2. **Enriches** lead data using an AI agent (buyer type, budget range, timeline)
3. **Scores** the lead from 0–100 and routes by quality
4. **Sends personalized emails** — urgent outreach for hot leads, nurture sequences for warm ones
5. **Schedules a Google Calendar event** for high-priority leads
6. **Follows up automatically** after 24 hours if no response
7. **Emails the agent** with AI-generated market insights and closing strategies

---

## 🔁 Workflow Architecture

```
Webhook (Lead Form)
    │
    ├── Webhook Response (instant 200 OK)
    │
    └── Set Lead Data
            │
            └── HubSpot - Upsert Contact (v1 API)
                    │
                    └── AI Lead Enrichment Agent (Gemini)
                            │
                            └── Parse AI Response
                                    │
                                    └── HubSpot - Update Enriched Data
                                                │
                                    ┌───────────┴───────────┐
                               Score ≥ 70               Score < 70
                                    │                       │
                         AI High Priority          AI Nurture Agent
                         Message Agent                     │
                                    │              Send Nurture Email
                         Send Priority Email               │
                                    │              AI Market Insights
                         Schedule Calendar                  │
                                    │              Agent Insights Email
                         AI Market Insights
                                    │
                         Agent Insights Email
                                    │
                              Wait 24 Hours
                                    │
                         AI Follow-up Agent
                                    │
                         Send Follow-up Email
```

---

## 🤖 AI Agents (5 Total — All Powered by Google Gemini)

| Agent | Role |
|---|---|
| **AI Lead Enrichment** | Classifies buyer type, estimates budget range, buying timeline, and generates lead quality score (0–100) |
| **AI High Priority Message Agent** | Writes personalized urgent outreach for leads scoring 70+ |
| **AI Nurture Message Agent** | Creates value-driven relationship emails for mid-quality leads |
| **AI Follow-up Message Agent** | Sends a gentle re-engagement message after 24 hours of no response |
| **AI Market Insights Agent** | Generates actionable property recommendations and closing strategies for the agent |

---

## 🛠️ Tech Stack

- **n8n** — Workflow automation engine
- **Google Gemini (PaLM API)** — All AI agents
- **HubSpot CRM** — Contact management via HTTP Request nodes (v1 + v3 API)
- **Gmail** — Transactional email sending (OAuth2)
- **Google Calendar** — Auto-scheduling consultations (OAuth2)
- **Webhook** — Lead capture entry point

---

## 📋 Lead Routing Logic

| Score | Label | Action |
|---|---|---|
| 70–100 | 🔴 High Priority | Personalized email → Calendar booking → Market insights to agent |
| 50–69 | 🟡 Medium | Nurture email → Market insights to agent |
| 0–49 | ⚪ Low | 24-hour wait → Follow-up email |

---

## 📦 Input Payload (Webhook)

Send a `POST` request to the webhook URL with this JSON body:

```json
{
  "name": "Ahmed Khan",
  "email": "lead@example.com",
  "phone": "+92-300-1234567",
  "location": "DHA Lahore",
  "property_type": "3 Bedroom House",
  "budget": "2 Crore PKR",
  "timeline": "3 months"
}
```

---

## ⚙️ Setup Instructions

### 1. Import Workflow
- Download the `.json` file
- In n8n, go to **Workflows → Import from File**

### 2. Configure Credentials
Set up the following in n8n credentials:

| Credential | Used By |
|---|---|
| Google Gemini (PaLM) API | All 5 AI agents |
| Gmail OAuth2 | Email sending nodes |
| Google Calendar OAuth2 | Calendar scheduling node |

### 3. Set Your HubSpot API Key
Replace the Bearer token in both HubSpot HTTP Request nodes:
```
Authorization: Bearer YOUR_HUBSPOT_PRIVATE_APP_TOKEN
```
> ⚠️ **Never commit your real API token to GitHub.** Use n8n credentials or environment variables.

### 4. Update Agent Email
In the **Agent Insights Email** node, replace the `sendTo` field with your own email address.

### 5. Replace Placeholders
Search for and replace these in email body nodes:
- `<YOUR_PHONE_NUMBER>`
- `<YOUR_EMAIL>`

### 6. Activate Workflow
Toggle the workflow to **Active** and copy your production webhook URL.

---

## 🔑 Key Technical Notes

- **HubSpot v1 API** used for initial contact creation (`/contacts/v1/contact/createOrUpdate/email/`)
- **HubSpot v3 API** used for enrichment updates (`/crm/v3/objects/contacts/`)
- Native n8n HubSpot node was **intentionally avoided** due to connectivity issues — all HubSpot calls use HTTP Request nodes
- AI responses are parsed via a **Code node** with fallback handling for malformed JSON
- The **Wait node** is set to 24 seconds in test mode — change to `24 hours` for production

---

## 📁 Files

```
├── Real_Estate_Agent_Professional.json   # n8n workflow export
└── README.md
```

---

## 🚀 Use Cases

- Real estate agencies automating lead intake from Facebook/Google Ads
- Individual agents managing high lead volume without a CRM team
- Property portals needing intelligent lead routing