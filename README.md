# A.R.I.S.E — Email Intelligence Agent

> **Autonomous Reasoning Intelligence System for Execution**
> 
> An AI-powered email triage agent built on n8n + Google Gemini. Reads every unread email, classifies it, scores importance, detects risk, and routes it to the right action — automatically. **100% free to run.**

---

## What It Does

Every unread email gets processed through this pipeline:

```
Gmail (unread) → Build Prompt → Gemini 2.5 Flash → Parse JSON → Route → Action
```

### 6 Action Branches

| Branch | Trigger | What Happens |
|--------|---------|--------------|
| **Draft Reply** | `draft_reply` | Sends you a formatted reply draft to review & send manually |
| **Approval Alert** | `ask_user_approval` | Sends full context alert — you decide |
| **Task Created** | `create_task` | Sends task + ISO deadline to your inbox |
| **FYI Notify** | `notify_user` | Lightweight summary, no action needed |
| **Spam** | `mark_as_spam` | Silently logged, never bothers you |
| **Ignore / Other** | everything else | Quietly logged |

### What Gemini Returns (14 fields)

```json
{
  "category": "Job",
  "importance_score": 9,
  "urgency": "High",
  "confidence": 100,
  "risk_level": "Low",
  "summary": "Interview invitation from DataVision Technologies.",
  "reason": "Clear interview invite requiring confirmation reply.",
  "recommended_action": "draft_reply",
  "needs_user_approval": true,
  "task_title": "Confirm interview — Senior Data Analyst",
  "task_deadline": "2026-06-13",
  "reply_draft": "Dear Priya, Thank you for the invitation...",
  "whatsapp_alert": "Interview invite from DataVision — action needed.",
  "memory_note": "Priya Sharma, Talent Acquisition at DataVision Technologies."
}
```

---

## Stack

| Tool | Purpose | Cost |
|------|---------|------|
| [n8n](https://n8n.io) | Workflow automation | Free (self-hosted) |
| Gmail OAuth2 | Email trigger + send alerts | Free |
| Google Gemini 2.5 Flash | AI classification brain | Free (1,500 req/day) |

**Total monthly cost: ₹0**

---

## Setup Guide

### Prerequisites
- Node.js 18+ installed
- Google account (Gmail)
- n8n running locally (`npx n8n`)

### Step 1 — Start n8n
```bash
npx n8n
```
Open `http://localhost:5678`

### Step 2 — Import the Workflow
1. Go to **Workflows → Import**
2. Upload `workflow/arise-email-agent.json`

### Step 3 — Set Up Gmail OAuth2
1. Go to [console.cloud.google.com](https://console.cloud.google.com)
2. Create a new project → Enable **Gmail API**
3. Create OAuth 2.0 credentials (Web Application)
4. Add redirect URI: `http://localhost:5678/rest/oauth2-credential/callback`
5. Add your Gmail as a **Test User** in the OAuth consent screen
6. Paste Client ID + Secret into the Gmail credential in n8n

### Step 4 — Set Up Gemini API
1. Go to [aistudio.google.com/apikey](https://aistudio.google.com/apikey)
2. Create a free API key
3. Paste it into the **Gemini — A.R.I.S.E Brain** node credential

### Step 5 — Add the System Prompt
1. Open the **A.R.I.S.E — Core Agent** node
2. Copy the full prompt from `docs/arise-system-prompt.md`
3. Paste it into the **System Message** field

### Step 6 — Test It
1. Open the **Inject Test Email** node → update the `to` field with your Gmail
2. Click **Execute workflow from Manual Test Trigger**
3. Check your Gmail inbox for an email from **A.R.I.S.E Agent**

### Step 7 — Go Live
Click **Publish** — ARISE will now run every minute on real emails automatically.

---

## Security Features

- **Prompt injection protection** — email body wrapped in `[START_BODY]` / `[END_BODY]` delimiters, treated as data only
- **Risk scoring** — every email gets a risk level: Low / Medium / High / Critical
- **Approval gates** — ARISE never sends, deletes, or acts without your explicit approval
- **Confidence threshold** — low confidence emails always escalate to you

---

## File Structure

```
arise-agent/
├── workflow/
│   └── arise-email-agent.json    # Import this into n8n
├── docs/
│   └── arise-system-prompt.md    # Full system prompt
└── README.md
```

---

## Built With

- **n8n** — open source workflow automation
- **Google Gemini 2.5 Flash** — free tier AI model
- **Gmail API** — free OAuth2 email access

---

## Author

Built by **Abad Mustafa** — Data Analyst from Lucknow, India.

> *"Your inbox is not your job. Let AI handle it."*

---

## License

MIT — free to use, modify, and share.
