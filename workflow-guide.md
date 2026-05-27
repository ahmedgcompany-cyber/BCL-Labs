# BCL Labs — How to Use Antigravity + Claude Code
## Your Complete Operating Guide

---

## What is CLAUDE.md and Why Does It Exist?

Yes — the file is literally called **`CLAUDE.md`** (all caps, .md extension).

Claude Code reads this file automatically at the start of every session. Think of it as 
a permanent briefing document — it tells Claude who you are, what you're building, 
what tech stack to use, and how you want things done. Without it, Claude starts fresh 
every session and you'd have to re-explain everything each time.

**Rule:** Every workspace you open in Antigravity should have a CLAUDE.md at its root.
- Your main BCL Labs folder → business-level CLAUDE.md (the one I created for you)
- Each client project folder → a shorter project-specific CLAUDE.md (just the project details)

---

## All at Once vs. Step by Step — The Answer

**Feed CLAUDE.md all at once** (it's automatic — Claude reads it on its own).

**Feed project tasks step by step** — here's the exact rhythm:

### The Right Rhythm for a Project Session

```
Step 1: Open Antigravity, open your project folder
        ↓ (Claude auto-reads CLAUDE.md)

Step 2: Paste your First Prompt (from first-prompt.md)
        ↓ (Claude reads the brief, asks questions, gives a plan)

Step 3: Approve the plan OR refine it
        ↓

Step 4: Let Claude build the FIRST piece (e.g., project structure + one component)
        ↓

Step 5: Review what it built → give feedback or say "looks good, continue"
        ↓

Step 6: Repeat steps 4–5 until complete
        ↓

Step 7: Commit to Git → test → deploy
```

### Why step by step?

Giving Claude everything at once leads to:
- Hallucinated features you didn't ask for
- Hard-to-debug code because it wrote too much at once
- Context drift (Antigravity's known issue — agents lose track mid-task)

Breaking into steps gives you:
- Checkpoints where you can redirect
- Cleaner, more focused code
- Less wasted time fixing wrong assumptions

---

## The 3 Types of Prompts You'll Use Daily

### Type 1 — Start a New Project
Use the First Prompt template (see first-prompt.md). Full context, full brief.

### Type 2 — Continue an Existing Project
```
Continue working on [project-name].
Re-read CLAUDE.md and the project README.md first.
Last time we completed: [what was done]
Next task: [what to build now]
```

### Type 3 — Single Task / Fix
```
In the file [filename], [describe what to do].
Example: "In src/api/bookings.py, add input validation to the create_booking 
function — email must be valid format, date must be in the future."
```

---

## Using Antigravity's Agent Manager (Parallel Work)

Antigravity lets you run multiple agents at the same time. Here's how to use it:

### When to use parallel agents:
- Frontend and backend work that don't depend on each other yet
- Writing emails/proposals while another agent codes
- Running tests while another agent builds the next feature

### How to set it up:
1. Open Agent Manager (the dashboard on the left in Antigravity)
2. Click "New Agent" → give it a name (e.g., "Frontend Agent")
3. Paste a focused prompt for that agent only
4. Spawn a second agent for the other workstream
5. When both finish, review both → merge manually or ask a third agent to combine

### Example parallel setup for a web app:
```
Agent 1 prompt: "Build the React frontend for the booking form. 
Use Tailwind. Create src/components/BookingForm.jsx with fields for 
name, phone, date, time, party size. No backend calls yet — just the UI."

Agent 2 prompt: "Build the FastAPI backend for bookings. 
Create src/api/main.py with a POST /bookings endpoint that accepts 
name, phone, date, time, party_size and saves to SQLite. No frontend yet."
```

---

## Your Weekly Automation Workflow

Once your business is running, here's what a typical week looks like with Claude:

### Monday — Outreach Day
1. Open Antigravity, open bcl-labs folder
2. Ask Claude: "Search for 5 new prospects in [target industry]. 
   Research each one, write a personalized cold email using our template, 
   and save them to clients/prospects.md"
3. Review the drafts → send via Gmail

### Tuesday–Thursday — Build Days
1. Work on active client projects (step-by-step sessions as above)
2. Commit to Git daily

### Friday — Business Admin
1. Ask Claude: "Check clients/active.md — which projects are due this week? 
   Draft a status update email for each client."
2. Ask Claude: "Write one LinkedIn post about a recent project or tip. 
   Keep it professional but human. Save to marketing/social-posts/"
3. Update portfolio.md with any completed work

---

## The Files You'll Build Up Over Time

```
bcl-labs/                          ← Your main Antigravity workspace
│
├── CLAUDE.md                      ← Business context (already created ✓)
│
├── templates/
│   ├── first-prompt.md            ← Already created ✓
│   ├── proposal-template.md       ← Build next
│   ├── outreach-email.md          ← Already in CLAUDE.md
│   └── delivery-email.md          ← Build when first project closes
│
├── clients/
│   ├── prospects.md               ← Start filling this as you do outreach
│   ├── active.md                  ← Move prospects here when they pay
│   └── portfolio.md               ← Your track record
│
├── projects/
│   ├── client-marcos-pizza/       ← Each project in its own folder
│   ├── client-fatima-legal/
│   └── internal-prospect-finder/
│
└── marketing/
    ├── services.md                ← Your full service menu
    └── social-posts/              ← LinkedIn / X content
```

---

## Common Questions

**Q: Do I need to know how to code to use this?**
No. You describe what you want in plain English. Claude writes the code. 
You review, approve, and test. For deployment, Antigravity has one-click 
Google Cloud deployment.

**Q: What if Claude makes a mistake?**
Just tell it: "That's not right — [explain the problem]. Please fix it."
Claude Code will re-read the file and fix the specific issue without rewriting everything.

**Q: How do I deploy a finished project?**
For web apps: Use Antigravity's built-in "Deploy to Cloud Run" button, 
or type `vercel --prod` in the terminal for frontend-only projects.
For desktop apps: Claude will build an installer for you.

**Q: Can Claude Code access the internet to find clients?**
Yes — ask it to use web search to research companies, find emails, 
check LinkedIn profiles, etc. It can also draft and (with Gmail connected) 
send emails on your behalf.

**Q: What's the difference between Antigravity and Claude Code?**
Antigravity is the IDE (the app you open to code in) — made by Google.
Claude Code is the AI engine running inside it (specifically, Claude Sonnet 4.5 
or whichever model you select). They work together.

---

## Your First Week Action Plan

| Day | Action |
|-----|--------|
| Day 1 | Set up Antigravity, create bcl-labs workspace, add CLAUDE.md |
| Day 2 | Ask Claude to build your portfolio website (your first project) |
| Day 3 | Deploy portfolio to GitHub Pages or Vercel — get a live URL |
| Day 4 | Ask Claude to research 10 prospects + write outreach emails |
| Day 5 | Send outreach, start building a demo project to show prospects |
| Day 6–7 | Refine, follow up, keep building |

---

*Save this file as `workflow-guide.md` in your bcl-labs workspace.*
*Re-read it whenever you're unsure how to approach a session.*
