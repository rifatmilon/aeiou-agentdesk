<div align="center">

# 🎧 Aeiou AgentDesk

### Agentic AI Voice Receptionist & Full-Cycle Booking Automation

[![n8n](https://img.shields.io/badge/Powered%20By-n8n-FF6D5A?style=for-the-badge&logo=n8n&logoColor=white)](https://n8n.io/)
[![Retell AI](https://img.shields.io/badge/Voice%20AI-Retell-111111?style=for-the-badge)](https://www.retellai.com/)
[![OpenAI](https://img.shields.io/badge/AI%20Engine-OpenAI%20LLM-412991?style=for-the-badge&logo=openai&logoColor=white)](https://openai.com/)
[![Google Workspace](https://img.shields.io/badge/Ecosystem-Google%20Workspace-4285F4?style=for-the-badge&logo=google&logoColor=white)]()
[![License](https://img.shields.io/badge/License-Non--Commercial-orange?style=for-the-badge)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Production%20Ready-22c55e?style=for-the-badge)]()

<br/>

> **Aeiou AgentDesk** is an autonomous, two-stage operational platform engineered specifically for the children's entertainment company, *Animaciones Aeiou*. 
> - **Stage 1 (Voice Reception):** Inbound customer calls trigger a conversational Agentic AI equipped with a custom Knowledge Base. It answers general company queries and seamlessly qualifies leads, extracting the date, time, location, and animation preferences for bookings in real-time.
> - **Stage 2 (Post-Call Operations):** Once the call ends, a local JavaScript engine parses the data, logs it to Google Sheets, creates a Calendar event, and sends confirmation/alert emails to the client and staff. A scheduled cron job automatically handles 48-hour deposit follow-ups.
> 
> *Answering calls. Managing the calendar. Securing the deposit.*

<br/>

</div>

---

## 🎯 Why Aeiou AgentDesk?

| Problem | The AgentDesk Solution |
|---|---|
| **Missed Calls & Queries** | The Agentic AI voice receptionist answers every call instantly, resolving general queries via its Knowledge Base and qualifying leads 24/7. |
| **Manual Data Entry** | Call transcripts are parsed locally and logged automatically into Google Sheets. |
| **Calendar Clashes** | Confirmed bookings are instantly formatted and scheduled in Google Calendar. |
| **Unpaid Deposits** | A 6-hour cron job detects unpaid reservations older than 48h and sends automatic follow-ups. |
| **Disorganized Handoffs** | Workers receive urgent, color-coded email alerts with an AI-generated Spanish summary of the call. |

---

## 📊 Complete Workflow

Below is the workflow architecture showing the path from a Retell AI call completion to Google Calendar scheduling and automated deposit follow-ups:

![Aeiou AgentDesk Workflow](images/n8n-workflow.png)

---

## ⚡ Core Capabilities

### 🗣️ 1. Conversational Voice AI & Knowledge Base
Powered by **Retell AI**, the voice agent is equipped with a custom **Knowledge Base (RAG)** configured with an **85% similarity threshold and 5 retrieval chunks** to ensure highly accurate, context-aware answers to general queries about services, animation packages, and policies. When a client is ready to book, the agent naturally pivots to organize their children's party, extracting highly specific structured data natively during the conversation (including date, time, location, children's ages, animation type, and price quotes).

![Retell AI Configuration](images/retell-agent-config.png)

---

### 🧠 2. Local Data Extraction & Summary Generation
Once the call ends, a webhook triggers the n8n pipeline:
-   **Local Parsing:** A customized JavaScript parser calculates 30% deposit amounts, formats Spanish city names from unstructured addresses, and builds standard ISO dates.
-   **AI Summarization:** An OpenAI LLM generates a concise, 5-point professional Spanish summary of the call *(Petición, Animación, Precio, Resultado, Acciones Pendientes)* for the staff.

---

### 📅 3. Automated Back-Office Operations
The workflow automatically logs every interaction into **Google Sheets**, creating a reliable database of all leads and their status (e.g., `booking_confirmed`).

![Google Sheets Database](images/google-sheets-database.png)

If a booking is successfully confirmed over the phone, the system:
1.  **Creates a Google Calendar Event** titled beautifully (e.g., `MADRID - MAGIC SHOW - MARIA`).
    
    ![Google Calendar Event](images/google-calendar-event.png)

2.  **Alerts the Staff** via an urgency-tagged email (🔴 URGENTE, 🟡 MEDIO, 🟢 NO URGENTE) containing the AI summary and all event details.
    
    ![Staff Alert Email](images/staff-alert-email.png)

3.  **Confirms with the Client** via a branded email summarizing their party details and requesting the 30% deposit to lock in the date.
    
    ![Client Confirmation Email](images/client-confirmation-email.png)

---

### ⏳ 4. Autonomous 48-Hour Deposit Follow-Ups
A secondary workflow runs on a **6-hour schedule**, acting as an automated collections agent:
-   It scans the Google Sheet for confirmed bookings.
-   It filters for clients who haven't paid their deposit and whose calls occurred more than 48 hours ago.
-   It automatically dispatches a polite Spanish reminder email requesting the deposit or DNI confirmation, and marks them as `follow_up_sent` in the database to prevent duplicate emails.

---

## 🛠️ Technical Stack

| Component | Technology | Role |
|:---|:---|:---|
| **Voice Receptionist** | Retell AI | Handles inbound calls, speech-to-text, and real-time conversation |
| **Workflow Engine** | [n8n](https://n8n.io/) | Orchestrates the entire post-call logic and scheduled follow-ups |
| **Data Summarization** | [OpenAI LLM](https://platform.openai.com/docs/models) | Generates clean, 5-point Spanish summaries of the call transcript |
| **Database & Tracking** | Google Sheets API | Central CRM for logging calls, client details, and deposit status |
| **Scheduling** | Google Calendar API | Automatically blocks out dates and times for the animation staff |
| **Communications** | Gmail API (OAuth2) | Sends client confirmations, follow-up reminders, and staff alerts |

---

## 🔒 Safety, Privacy & Sovereignty

-   **Explicit Human Bounds:** The AI voice agent answers queries and organizes bookings, but formal transaction security (deposits) relies on verified bank transfers or DNI emails from the client.
-   **Data Privacy & Control:** Built to run securely, ensuring sensitive client phone numbers, emails, and home addresses remain managed strictly within your company's designated Google Workspace ecosystem.
-   **Email-Based Audit Trail:** Full lead data, AI summaries, and booking outcomes are delivered directly to the staff's inbox, creating a search-ready, compliance-friendly history in the team's email client.

---

## 🚀 Getting Started

### Prerequisites
-   An active n8n instance.
-   A Retell AI account configured with your custom voice agent.
-   An OpenAI API key with access to chat completion models.
-   A Google Workspace account with Sheets, Calendar, and Gmail OAuth2 credentials configured.

### Setup & Installation

**1. Get the repository from the author**
To get access to the official project files and workflow configuration, please contact the author ([Md. Rifat Aknda](https://github.com/rifatmilon)) directly. Once you receive the project directory, navigate into it:
```bash
cd aeiou-agentdesk
```

**2. Import the workflow into n8n**
- Open your n8n dashboard.
- Go to **Workflows** → **Import from File**.
- Choose the `Post-call Automation - Final Workflow.json` file.

**3. Configure Credentials**
Assign the following credentials in your n8n workspace:
- `Gmail OAuth2 API`
- `Google Sheets OAuth2 API`
- `Google Calendar OAuth2 API`
- `OpenAI account`

**4. Configure Webhooks**
- Copy the Webhook URL from the `Retell Webhook` node and paste it into your Retell AI agent dashboard as the "Post-Call Webhook".

**5. Activate Workflow**
Toggle the workflow status to **Active** in n8n and watch your Aeiou AgentDesk handle bookings!

---

## 📄 License

This project is licensed under a **Non-Commercial & Educational License** — see the [LICENSE](LICENSE) file for details.

-   **Allowed:** Free use, modification, distribution, and study for personal, research, academic, and educational purposes.
-   **Prohibited:** Commercial use, distribution, or integration into commercial property products without explicit written permission from the author.

---

## 👤 Author

<div align="center">

**Md. Rifat Aknda**

*AI/ML Engineer · AI/ML & IoT Researcher*

[![GitHub](https://img.shields.io/badge/GitHub-rifatmilon-181717?style=for-the-badge&logo=github)](https://github.com/rifatmilon)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Md.%20Rifat%20Aknda-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/rifatmilon/)
[![Google Scholar](https://img.shields.io/badge/Google%20Scholar-Md.%20Rifat%20Aknda-4285F4?style=for-the-badge&logo=googlescholar)](https://scholar.google.com/citations?user=qPC0U2gAAAAJ)

</div>

---

<div align="center">

*Empowering animators. Automating the desk.*

</div>
