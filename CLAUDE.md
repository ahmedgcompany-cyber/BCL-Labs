# CLAUDE.md — BCL Labs (Build. Create. Launch.)
> This file is the persistent memory for Claude Code. Read it fully at the start of every session.
> Last updated: April 2026

---

## 1. Who I Am & What This Business Does

**Business Name:** BCL Labs
**Tagline:** "From Idea to App — Delivered."
**Owner:** Ahmed (affiliate.absie@gmail.com)
**Model:** Freelance agency / solo operator delivering AI-powered apps, automation tools, and custom software to clients worldwide.

BCL Labs attracts clients across four segments — small businesses, startups, freelancers/creators, and enterprises — and delivers:
- Custom web applications (landing pages, SaaS tools, dashboards, portals)
- Desktop applications (Windows-first, cross-platform where needed)
- Automation scripts & workflows (bots, scrapers, scheduled tasks, API integrations)
- AI-powered tools (chatbots, document processors, smart assistants using Claude, GPT, or Gemini)

The full cycle: **prospect → outreach → proposal → build → deliver → follow-up.**
Claude helps automate every stage.

---

## 2. Core Tech Stack

### Frontend
- **React** (preferred for web apps) or plain **HTML/CSS/JS** for simpler sites
- **Tailwind CSS** for styling
- **Vite** as the build tool

### Backend
- **Python** (FastAPI or Flask) — preferred for AI/automation work
- **Node.js** (Express) — for real-time or JS-heavy projects

### Desktop Apps
- **Electron** (for cross-platform desktop apps built on web tech)
- **Python + Tkinter or PyQt** (for lightweight Windows tools)

### AI Integration
- **Anthropic Claude API** (primary — claude-sonnet-4-5 or claude-opus-4-6)
- OpenAI GPT as fallback if client requires it
- LangChain or direct API calls (avoid unnecessary abstraction layers)

### Automation & Scripting
- **Python** for all automation (Playwright for browser automation, Requests/httpx for APIs)
- **n8n** for no-code/low-code workflow orchestration where appropriate
- **GitHub Actions** for CI/CD and scheduled tasks

### Databases
- **SQLite** for simple/local projects
- **PostgreSQL** for production web apps
- **Supabase** as a managed Postgres + auth solution

### Hosting & Deployment
- **Google Cloud (via Antigravity)** — primary deployment target
- **Vercel / Netlify** for static sites and frontend apps
- **GitHub Pages** for portfolios and landing pages
- **Railway or Render** for backend APIs

### Version Control
- **Git + GitHub** — every project lives in its own repo

---

## 3. Coding Standards

- **Always write clean, readable code** — add comments for non-obvious logic
- **Never over-engineer** — build the simplest thing that fully works; no premature abstraction
- **File naming:** kebab-case for files/folders (`my-component.jsx`), PascalCase for React components (`MyComponent.jsx`)
- **Env variables:** never hardcode secrets; always use `.env` files and add `.env` to `.gitignore`
- **Error handling:** always handle errors gracefully — show user-friendly messages, log details
- **Mobile-first:** all web UIs must be responsive and work on mobile
- **Accessibility:** use semantic HTML, proper labels, readable contrast
- **One feature per commit** — keep commits small and descriptive

### Python-specific
- Use type hints everywhere
- Use `ruff` for linting
- Async-first for I/O-heavy code (use `asyncio` / `httpx`)

### JavaScript/React-specific
- Use functional components + hooks only (no class components)
- Prefer `const` over `let`; never use `var`
- Use `async/await` over `.then()` chains

---

## 4. Project Structure

Every client project follows this structure:

```
project-name/
├── CLAUDE.md              ← project-specific context (copy from template)
├── README.md              ← what it is, how to run, how to deploy
├── .env.example           ← list of required env vars (no real values)
├── .gitignore
├── src/
│   ├── components/        ← React components (if web app)
│   ├── pages/             ← page-level components
│   ├── api/               ← API calls / backend services
│   ├── utils/             ← helper functions
│   └── main.jsx / app.py  ← entry point
├── public/                ← static assets
├── tests/                 ← test files
└── docs/
    ├── proposal.md        ← original client brief
    └── delivery-notes.md  ← what was built, how to hand off
```

---

## 5. Client Workflow (The BCL Process)

### Stage 1 — Prospect
- Use Claude to research potential clients (search LinkedIn, Upwork, cold email targets)
- Draft personalized outreach email using the Outreach Template (see Section 7)
- Track prospects in `clients/prospects.md`

### Stage 2 — Proposal
- When a prospect responds, gather requirements in a discovery call or message
- Use Claude to generate a project proposal from `templates/proposal-template.md`
- Include: project scope, timeline, deliverables, pricing, payment terms

### Stage 3 — Build
- Create a new GitHub repo: `bcllabs/client-[clientname]-[projecttype]`
- Copy CLAUDE.md template into the project
- Build iteratively — show progress updates to the client at milestones
- Use Antigravity agents for parallel workstreams (frontend + backend simultaneously)

### Stage 4 — Deliver
- Package deliverables: source code, deployed link, documentation
- Send delivery email using the Delivery Template
- Request a testimonial / review

### Stage 5 — Follow-up
- 30 days later: check-in email offering maintenance, upgrades, or new features
- Log all completed projects in `clients/portfolio.md`

---

## 6. Business Files to Maintain

```
bcl-labs/
├── CLAUDE.md                    ← this file (business-level context)
├── clients/
│   ├── prospects.md             ← leads being pursued
│   ├── active.md                ← current paying clients
│   └── portfolio.md             ← completed projects
├── templates/
│   ├── proposal-template.md
│   ├── outreach-email.md
│   ├── follow-up-email.md
│   └── delivery-email.md
├── marketing/
│   ├── services.md              ← full service menu with pricing
│   ├── case-studies/            ← write-ups of completed projects
│   └── social-posts/            ← content for LinkedIn, X, etc.
└── finance/
    └── invoices/
```

---

## 7. Outreach Email Template

Use this as the base. Personalize the [BRACKETS] before sending.

```
Subject: Quick idea for [COMPANY NAME]

Hi [FIRST NAME],

I came across [COMPANY NAME] and noticed [SPECIFIC OBSERVATION — e.g., "your booking process is still manual" / "you don't have a client portal yet"].

I build AI-powered apps and automation tools for businesses like yours. In the past I've helped [RELEVANT EXAMPLE — e.g., "a local gym automate their membership renewals, saving 5 hours a week"].

I have a specific idea for [COMPANY NAME] that I think could [BENEFIT — save time / increase leads / reduce costs]. Would you be open to a 15-minute call this week?

Best,
Ahmed
BCL Labs | bcllabs.com
```

---

## 8. Pricing Guide (Abu Dhabi / UAE Market — Premium Positioning)

*Exchange rate: 1 USD = 3.67 AED (fixed UAE rate)*

| Service | USD | AED |
|---|---|---|
| Landing page / portfolio site | $5,000 – $8,000 | AED 18,350 – 29,350 |
| Full web application (MVP) | $8,000 – $20,000 | AED 29,350 – 73,400 |
| Desktop application | $6,000 – $15,000 | AED 22,000 – 55,000 |
| Automation script / bot | $5,000 – $10,000 | AED 18,350 – 36,700 |
| AI chatbot / assistant | $7,000 – $18,000 | AED 25,700 – 66,000 |
| Monthly maintenance retainer | $1,500 – $3,000/mo | AED 5,500 – 11,000/mo |

---

## 9. Instructions for Claude Code (Behavioral Rules)

- **Always ask clarifying questions** before starting a build if requirements are vague
- **Never delete existing files** without explicit confirmation
- **Always create a README.md** for every project
- **Always use `.env` for secrets** — never hardcode API keys
- **When building a UI**, show a working visual before adding backend logic
- **When writing automation**, test with a small sample before running at scale
- **Default language is English** for all code, comments, and documentation
- **When in doubt, build the simpler version first** and ask if more complexity is needed
- **For every new project**, start by reading this CLAUDE.md plus any project-specific CLAUDE.md

---

## 10. Antigravity-Specific Notes

- This project runs on **Google Antigravity** (agentic IDE, VS Code-based, powered by Gemini 3 + Claude support)
- Use **Claude Sonnet 4.5** as the model inside Antigravity for best results
- Antigravity's Agent Manager can run parallel agents — use this for frontend + backend work simultaneously
- Known issue (April 2026): agents may lose context on very long tasks — break big tasks into milestones of 30–60 min each
- Always commit to Git before starting a new agent task (safety checkpoint)
- Deploy to **Google Cloud** via Antigravity's built-in deployment panel where possible

---

## 11. Quick Command Reference

```bash
# Start a new project
git init && cp ~/bcl-labs/CLAUDE.md ./CLAUDE.md

# Run a Python backend locally
uvicorn src.main:app --reload

# Run a React frontend locally
npm run dev

# Deploy frontend to Vercel
vercel --prod

# Deploy to Google Cloud Run
gcloud run deploy --source .
```

---

*This file should be updated whenever the tech stack, workflow, or business model changes.*
*Place this CLAUDE.md at the ROOT of your bcl-labs workspace folder in Antigravity.*
