# BCL Labs — First Prompt (Paste This When Starting Any New Project)

Use this prompt at the very beginning of a new project session in Claude Code / Antigravity.
Copy the whole block, fill in the [BRACKETS], and paste it as your first message.

---

## FIRST PROMPT TEMPLATE

```
I am Ahmed, owner of BCL Labs — a freelance agency that builds AI-powered apps, 
automation tools, and custom software for clients.

Please read the CLAUDE.md file in this workspace first, then help me with the 
following project:

CLIENT: [Client name or "Internal project"]
PROJECT TYPE: [Web app / Desktop app / Automation script / AI tool / Landing page]
PROJECT NAME: [Short name, e.g., "booking-portal" or "invoice-bot"]

WHAT THE CLIENT NEEDS:
[Describe in plain language what this should do. Example:
"A small restaurant owner needs a simple web page where customers can book a table 
online. It should show available time slots, let customers enter their name/phone, 
and send a confirmation email. The owner should have a simple admin view to see 
all bookings."]

TECH PREFERENCES:
[Leave blank if happy with defaults from CLAUDE.md, or specify:
e.g., "Use React + FastAPI" / "Python only, no web framework" / "Must work offline"]

DEADLINE: [e.g., "3 days" / "end of week" / "no rush"]

BUDGET TIER: [Small ($300–800) / Medium ($1,500–3,000) / Large ($5,000+)]

START BY:
1. Confirming you've read CLAUDE.md
2. Asking me any clarifying questions before writing code
3. Giving me a brief plan (what you'll build, in what order)
4. Then begin with the project structure and first working component
```

---

## EXAMPLES OF FILLED-IN PROMPTS

### Example A — Landing Page

```
I am Ahmed, owner of BCL Labs.

Please read the CLAUDE.md file in this workspace first, then help me with this project:

CLIENT: Marco's Pizza (local restaurant, Rome, Italy)
PROJECT TYPE: Landing page + online booking
PROJECT NAME: marcos-pizza-site

WHAT THE CLIENT NEEDS:
A clean, modern restaurant website with: a hero section with their logo and tagline, 
a menu section (I'll provide the items), an online table booking form (name, phone, 
date, time, party size), and a Google Maps embed. The owner wants to receive booking 
notifications by email.

TECH PREFERENCES: Plain HTML/CSS/JS — no framework. Host on Netlify.

DEADLINE: 2 days

BUDGET TIER: Small ($300–800)

START BY:
1. Confirm you read CLAUDE.md
2. Ask me any questions
3. Give me the plan
4. Build the HTML structure first
```

---

### Example B — Automation Script

```
I am Ahmed, owner of BCL Labs.

Please read the CLAUDE.md file in this workspace first, then help me with this project:

CLIENT: Internal / BCL Labs (for my own outreach)
PROJECT TYPE: Automation script
PROJECT NAME: linkedin-prospect-finder

WHAT THE CLIENT NEEDS:
A Python script that takes a CSV of company names, searches for their LinkedIn 
company pages, finds the founder or CEO's name and email (where publicly visible), 
and outputs an enriched CSV with: company name, contact name, job title, email, 
LinkedIn URL, and a "personalization note" field I can use in cold emails.

TECH PREFERENCES: Python, use Playwright for browser automation if needed.

DEADLINE: No rush

BUDGET TIER: Internal project

START BY:
1. Confirm you read CLAUDE.md
2. Ask clarifying questions
3. Give me the plan
4. Build the script skeleton first, then add the scraping logic
```

---

### Example C — AI-Powered Tool

```
I am Ahmed, owner of BCL Labs.

Please read the CLAUDE.md file in this workspace first, then help me with this project:

CLIENT: Fatima Legal Services (small law firm)
PROJECT TYPE: AI tool (document analyzer)
PROJECT NAME: fatima-contract-analyzer

WHAT THE CLIENT NEEDS:
A simple web app where the lawyer can upload a PDF contract and ask questions about it 
in plain English (e.g., "What are the payment terms?" / "Are there any penalty clauses?"). 
The app uses Claude API to answer based on the document content. Should have a clean, 
professional UI. Login not required — just a password-protected page.

TECH PREFERENCES: React frontend, Python/FastAPI backend, Claude API (Sonnet).

DEADLINE: 1 week

BUDGET TIER: Medium ($1,500–3,000)

START BY:
1. Confirm you read CLAUDE.md
2. Ask clarifying questions
3. Give me the build plan
4. Start with the PDF upload + Claude API integration
```

---

## TIPS FOR USING THIS IN ANTIGRAVITY

- Always paste the First Prompt **before** doing anything else in a new session
- If you're continuing a project from a previous session, start with:
  `"Continue working on [project-name]. Please re-read CLAUDE.md and the project README.md first, then tell me where we left off."`
- Use Antigravity's Agent Manager to run two agents in parallel:
  **Agent 1** → frontend/UI work
  **Agent 2** → backend/API work
  Then merge when both are done.
- Keep sessions focused — one agent per task (don't ask it to build the whole app in one go)
- Commit to Git after every working milestone

---

*Save this file in your bcl-labs workspace as `templates/first-prompt.md`*
