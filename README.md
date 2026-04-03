# AI-Powered Lead Qualification & Routing System

An intelligent automation workflow built with n8n that automatically 
captures, scores, and routes business leads using OpenAI GPT-4o — 
processing each lead in under 30 seconds with zero manual intervention.

---

## 🚀 What This Workflow Does

- Captures leads from any source via Webhook
- Enriches lead data automatically
- Uses OpenAI GPT-4o to score leads (0-100) with reasoning
- Routes qualified leads to sales team instantly
- Saves unqualified leads to Airtable nurture queue
- Sends automated Gmail confirmations & Slack alerts

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|------|---------|
| n8n | Workflow automation engine |
| OpenAI GPT-4o | AI lead scoring & analysis |
| Airtable | Lead data storage |
| Gmail | Automated email notifications |
| Slack | Real-time team alerts |
| Webhook | Lead intake trigger |

---

## 📋 Prerequisites

Before running this workflow, you need:

- n8n account (cloud or self-hosted)
- OpenAI API key
- Airtable account + Personal Access Token
- Gmail account (OAuth2)
- Slack workspace + Bot Token

---

### Step 2: Import Workflow in n8n
- Open n8n dashboard
- Click "Import from file"
- Upload the workflow JSON file

### Step 3: Configure Credentials

**OpenAI:**
- Go to platform.openai.com
- Create API key
- Add in n8n credentials

**Airtable:**
- Go to airtable.com/create/tokens
- Create Personal Access Token
- Add scopes: data.records:write, schema.bases:read

**Gmail:**
- Set up OAuth2 in n8n
- Connect your Gmail account

**Slack:**
- Create Slack app at api.slack.com
- Get Bot Token
- Add to n8n credentials

### Step 4: Configure Airtable
Create a table with these columns:
- score (Number)
- category (Single line text)
- reasoning (Long text)
- recommended_action (Long text)
- key_strengths (Long text)
- concerns (Long text)

### Step 5: Activate Workflow
- Click "Activate" in n8n
- Copy production webhook URL
- Test with sample data

---

## 🔄 Workflow Architecture

Lead Form Submission
↓
Webhook (Lead Intake)
↓
Acknowledge Receipt
↓
Enrich Lead Data
↓
AI Lead Qualification (OpenAI)
↓
Route by Quality Score
↓
┌───┴───┐
Qualified  Not Qualified
↓           ↓
Slack Alert  Airtable
Gmail Alert  (Nurture Queue)
Airtable     Gmail
(Hot Leads)  (Follow-up)
---

## 📊 Lead Scoring System

| Score | Category | Action |
|-------|----------|--------|
| 70-100 | Hot | Immediate sales notification |
| 40-69 | Warm | Nurture queue + follow-up email |
| 0-39 | Cold | Nurture queue only |

---

## 🧪 Testing the Workflow

Send a POST request to your webhook URL:
```json
{
  "name": "Ahmed Khan",
  "email": "ahmed@company.com",
  "company": "Tech Corp",
  "budget": "5000",
  "message": "I need automation services"
}
```

---

## 📈 Results & Impact

- ⚡ 30-second lead processing time
- 🕒 95% reduction in manual review time
- 📊 100% leads captured with structured data
- 🔄 Zero manual intervention required

---

## 📁 Repository Structure

---

## 🤝 Connect With Me

- **Upwork:** https://www.upwork.com/freelancers/~01ce45ed34248e50f2
- **Email:** umarabas331@gmail.com
- **LinkedIn:** https://www.linkedin.com/in/muhammad-umar-abbas-254349254/

---

## 📄 License

MIT License — free to use and modify
