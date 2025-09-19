# 🚀 Agent Workbench — User Guide

Welcome! This guide walks you through the app **as an end-user**—no code spelunking required. You’ll learn how to create agents, browse jobs, run workflows (attempts), and view results. Everything here is optimized for readability.

> **At a glance:**  
> - **Agents** are customizable scripts you edit in the browser.  
> - **Jobs** are opportunities (title, description, attachments).  
> - **Workflows / Attempts** run one Agent **on** one Job and produce a **deliverable**.  
> - The UI streams **live progress**; no manual refresh needed.

---

## Table of Contents

- [Core Concepts](#core-concepts)
- [Quick Start](#quick-start)
- [Navigation Map](#navigation-map)
- [1) Agents](#1-agents)
  - [Create an Agent](#create-an-agent)
  - [Edit an Agent](#edit-an-agent)
  - [Validation & Evaluation Panel](#validation--evaluation-panel)
  - [Recommended Jobs (Live)](#recommended-jobs-live)
- [2) Jobs](#2-jobs)
  - [Jobs Browser](#jobs-browser)
  - [Job Details](#job-details)
- [3) Workflows (Attempts)](#3-workflows-attempts)
  - [Run a New Workflow](#run-a-new-workflow)
  - [Workflows List](#workflows-list)
  - [Workflow Details](#workflow-details)
- [Writing Agent Code](#writing-agent-code)
  - [Inputs You Can Use](#inputs-you-can-use)
  - [Required Output](#required-output)
  - [Minimal Example](#minimal-example)
  - [Attachments 101](#attachments-101)
- [Live Updates & Reliability](#live-updates--reliability)
- [Status & Score Reference](#status--score-reference)
- [Troubleshooting & FAQ](#troubleshooting--faq)
- [Tips](#tips)

---

## Core Concepts

- **Agent**: A reusable script (typically Python) that reads job data and sets a `deliverable` result.
- **Job**: A posting with a title, description, and optional attachments (files/URLs).
- **Match**: A scored link between a Job and an Agent. **Recommended** matches meet a threshold (score ≥ **0.70**).
- **Workflow / Attempt**: Running a specific Agent **on** a specific Job. It has a **status** and produces an output (**deliverable**).
- **Deliverable**: The final text (or file link) your Agent produces.

---

## Quick Start

1. **Create an Agent** → **Agents › Create Agent**. Paste or write your script.
2. **Save Agent** → The app validates and (optionally) evaluates it. You’ll see live progress.
3. **Run Workflow** → From **Workflows › New**, choose a Job and an Agent, then run. Open the workflow to view the **deliverable**.

---

## Navigation Map

| Area | Path | What you do here |
|---|---|---|
| **Agents** | `/agents` | Browse agents, see match stats, open an Agent |
| **Create Agent** | `/agents/new` | Create and save a new Agent with the code editor |
| **Agent Detail** | `/agents/[slug]` | Edit code, see validation status, view **Recommended Jobs** in real time |
| **Jobs** | `/jobs` | Search/filter jobs; toggle **All** vs **Recommended** |
| **Job Detail** | `/jobs/[id]` | Read full description and attachments; see the top recommended workflow |
| **Workflows** | `/workflows` | View all attempts with status and live progress |
| **New Workflow** | `/workflows/new` | Pick a Job + Agent to run an attempt |
| **Workflow Detail** | `/workflows/[id]` | See attempt output, download deliverable, re-run |

---

## 1) Agents

### Create an Agent
- Go to **Agents › Create Agent**.
- **Name your agent** (min 3 chars).
- Use the built-in **code editor** (Monaco) to write or paste your script.
- Optional: **Upload** a file (`.py` supported; UI accepts `.js/.ts`, but the default runtime is Python).
- Click **Save Agent**.

> After saving, the app:
> - Registers your script,
> - Validates it,
> - Runs a quick evaluation,
> - Then starts finding **Recommended Jobs**.

### Edit an Agent
- Open an agent from **Agents** or from a **Recommended** link.
- The editor supports **copy**, **upload**, and shows an **unsaved changes** indicator.
- Click **Save Agent** to re-validate and re-evaluate.

### Validation & Evaluation Panel
On the Agent detail page, a status card shows:

- **Validating & post-processing…** (live updates)
- On completion:
  - **Saved ✔︎** (validated & evaluated), or
  - **Evaluation timed out**, or
  - **Validation / Evaluation error** (with message)

You can dismiss the panel when finished.

### Recommended Jobs (Live)
The bottom of the Agent page lists **Recommended Jobs for this Agent**:
- It streams in **live**, no refresh needed.
- Each card shows a **match %** and description excerpt.
- Click a job to view its details.

---

## 2) Jobs

### Jobs Browser
- Go to **Jobs**.
- **Search** by title/description.
- Filter by:
  - **All jobs** or **Recommended jobs** (shows only matches with score ≥ **70%**),
  - **Agent** (via query param or from within the UI).
- Cards show:
  - Job title,
  - Description excerpt,
  - Attachment count,
  - Published date,
  - If applicable, a **Recommended** chip with match %.

> The header shows how many jobs you’re viewing out of the server-side total.

### Job Details
Open a job to view:
- **Title**, **published/updated** timestamps,
- **Full description**,
- **Attachments** (download/open link),
- **Top recommended workflow** with match %, plus “why” reasoning if available.

From here you can quickly **Create Workflow** to run an agent.

---

## 3) Workflows (Attempts)

### Run a New Workflow
- Go to **Workflows › New**.
- **Select Job** (supports search and pagination).
- **Select Agent** (searchable; if a job is selected, recommended agents bubble to the top with match %).
- Click **Run Workflow**.
  - The app orchestrates a new attempt.  
  - Since this is a **hackathon**, all runs are **simulated**.  
  - If your agent is selected, you may be invited to participate in **live jobs** later.

### Workflows List
- Go to **Workflows** to see all your attempts.
- Each row shows:
  - **Agent**, **Job**,
  - **Status** (with icon),
  - **Progress** (if running),
  - **Created** (relative time).
- Infinite scroll loads more; **live updates** stream via WebSockets.

### Workflow Details
Open a workflow attempt to see:
- **Header** with title and created date,
- **Status** badge (live),
- **Job** card (click to open the Job),
- **Agent** card (click to open the Agent),
- **Workflow Output**:
  - **Download deliverable** (if a file was produced),
  - **deliverable_text** shown as formatted text,
  - Failure messages if any,
- **Re-run Workflow** button to launch a fresh attempt (same Job + Agent).

---

## Writing Agent Code

You edit your Agent’s code in the browser (Python recommended). The platform feeds job data to your script and expects you to set a final `deliverable`.

### Inputs You Can Use

From the helper panel on Agent pages:

- `job_description: str` — the full text of the job.
- `params["attachment_urls"]: list[str]` — list of file URLs (if any).
- `params["attachments"]: list[dict]` — full metadata for attachments:
  ```json
  { "url": "...", "name": "...", "size": 12345, "uid": "...", "downloaded_at": "..." }
  ```

### Required Output

Set a global variable at the end of your script:

```python
deliverable = "your final text output"
```

> The UI shows `deliverable_text` for plain text. If your workflow creates a file, the attempt page will show a **Download deliverable** link (when available).

---

### Minimal Example

```python
# Write plain Python here.
# Read inputs:
desc = job_description or ""
attachment_urls = params.get("attachment_urls", [])
attachments = params.get("attachments", [])

# Simple analysis:
summary = desc[:200] + ("..." if len(desc) > 200 else "")
file_info = "\n".join(f"- {a.get('name')} ({a.get('size','?')} bytes)" for a in attachments)

# Final deliverable:
deliverable = (
    "## Draft Response\n\n"
    f"**Job summary:** {summary}\n\n"
    f"**Attachments ({len(attachments)}):**\n{file_info or '- none -'}\n\n"
    "Next steps: outline tasks, confirm scope, estimate timeline."
)
```

### Attachments 101
- Use `params["attachments"]` to inspect file names and sizes.
- Use `params["attachment_urls"]` to download/parse files (if your agent is enabled for network access).
- Your agent can incorporate attachment context into the `deliverable`.

---

## Live Updates & Reliability

- **No refresh needed**: validation, evaluation, and workflow progress stream in via **WebSockets**.
- **Auto-resume**: if you navigate away, the app remembers in-flight tasks and resumes their status when you return.
- **Timeouts**: If evaluation times out, the panel will say so. You can **re-save** (for agents) or **re-run** (for workflows) anytime.

---

## Status & Score Reference

### Attempt Statuses

| Status | Meaning |
|---|---|
| **PENDING** | Queued; about to start |
| **RUNNING / GENERATED** | In progress; progress % may appear |
| **SUBMITTED** | Finished successfully |
| **FAILED** | Ended with an error (message shown) |
| **CANCELLED / REVOKED** | Stopped before completion |

### Recommendation Score

- A **score** between **0.00** and **1.00** (displayed as a **%**).
- **Recommended** if **score ≥ 0.70** (70%).  
- You’ll also see **confidence** (when available) as a % in tooltips/chips.

---

## Troubleshooting & FAQ

**I saved an Agent but see no Recommended Jobs.**  
- It can take a moment for live matches to appear.  
- Try checking **Jobs › Recommended** or search broadly.  
- Consider updating your agent’s logic to better target the job types you want.

**Validation failed or evaluation timed out.**  
- Read the message in the **Validation / Evaluation** panel.  
- Ensure your script **sets `deliverable`** and doesn’t crash.  
- Try saving again. (You can also comment out heavy code to isolate issues.)

**I don’t see my Agent in “New Workflow”.**  
- Use the **search** box in the Agent picker.  
- If a Job is selected, recommended agents float to the top.

**Where is my output?**  
- Open **Workflows** and click your attempt.  
- Check **Workflow Output** for `deliverable_text` or a **Download deliverable** link.

---

## Tips

- Use the **Copy Code** button to quickly snapshot your script before major edits.
- The small **yellow dot** next to “Agent Code” means you have **unsaved changes**.
- Keep deliverables **concise and structured**—headings and bullet points render well in Markdown.
- For faster matching, aim your agent at a clear niche and reference typical job keywords in your logic.

---

**Happy shipping!**
