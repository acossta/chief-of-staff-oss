<p align="center">
  <img src="assets/logo.svg" width="120" height="120" alt="Chief of Staff Logo">
</p>

<h1 align="center">Chief of Staff</h1>

<p align="center">
  <strong>Your AI-powered executive assistant for Claude Code</strong>
</p>

<p align="center">
  <a href="https://github.com/acossta/chief-of-staff-oss/stargazers"><img src="https://img.shields.io/github/stars/acossta/chief-of-staff-oss?style=flat-square&color=D97757" alt="GitHub Stars"></a>
  <a href="https://github.com/acossta/chief-of-staff-oss/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue?style=flat-square" alt="License"></a>
  <a href="https://claude.ai/code"><img src="https://img.shields.io/badge/Claude_Code-compatible-D97757?style=flat-square" alt="Claude Code Compatible"></a>
</p>

<p align="center">
  <a href="#-features">Features</a> •
  <a href="#-skills">Skills</a> •
  <a href="#-integrations">Integrations</a> •
  <a href="#-quick-start">Quick Start</a> •
  <a href="#-usage">Usage</a> •
  <a href="#-creating-skills">Creating Skills</a>
</p>

---

## ✨ Features

- **Executive Coaching** — Get founder coaching based on methodologies from world-class coaches
- **Daily Standups & EOD Updates** — Generate morning and evening summaries aggregating work across all your tools
- **Weekly Recaps** — Elon-style week-in-review with wins, concerns, and metrics tracking in DuckDB
- **Email Triage** — Process inbox into action items and quick responses
- **Focus Sessions** — Start focused work blocks with calendar time blocking
- **Week Planning** — Set up new weekly goals pages with carryover from previous week
- **Deep Integrations** — Connect to Notion, Gmail, Calendar, Slack, GitHub, and more
- **Custom Skills** — Build your own Claude Code skills with the skill creator

---

## 🎯 Skills

### Founder Coach

Executive coaching for startup founders based on methodologies from world-class coaches:

| Coach | Specialty |
|-------|-----------|
| **Bill Campbell** | Team building, operational decisions, giving feedback |
| **Jerry Colonna** | Self-doubt, burnout, emotional challenges |
| **Marshall Goldsmith** | Leadership development, behavioral change |
| **Ben Horowitz** | Hard things, wartime CEO decisions |
| **Fred Kofman** | Conscious business, authentic communication |
| **Matt Mochary** | CEO coaching, meeting efficiency |

```
/founder-coach
```

The coach asks powerful questions rather than giving advice, helping you find your own wisdom through guided reflection.

---

### 📋 Standup Update

Generate daily standup updates by aggregating your work across multiple sources:

- **Notion** — Completed tasks, weekly goals progress
- **Gmail** — Emails you sent
- **Slack** — Messages and conversations
- **Calendar** — Meetings attended

```
/standup-update
```

Outputs a clean markdown summary organized by accomplishments, meetings, communications, and today's priorities.

---

### 🛠️ Skill Creator

Meta-skill for creating new Claude Code skills. Guides you through:

1. Understanding the problem
2. Planning the skill structure
3. Writing SKILL.md with proper frontmatter
4. Adding scripts, references, and assets
5. Testing and iteration

```
/skill-creator
```

---

### 🌙 End of Day Update

Generate evening summaries of today's work across all sources:

```
/end-of-day-update
```

Includes reflection prompts, blockers, and tomorrow's priorities.

---

### 📊 Weekly Recap

Generate a week-in-review summary in Elon's direct style:

```
/weekly-recap
```

Aggregates all daily updates, asks for wins and concerns, saves to Notion weekly goals page, and tracks metrics in DuckDB.

---

### 📅 Prepare New Week

Set up a new weekly goals page:

```
/prepare-new-week
```

Creates next week's Notion page, carries over incomplete items from current week.

---

### 📧 Process Email

Triage your inbox efficiently:

```
/process-email
```

Categorizes emails into action items (creates todos) and quick responses.

---

### 🎯 Work On

Start a focused work session:

```
/work-on
```

Select a todo, optionally block calendar time, and mark it in progress.

---

## 🔗 Integrations

Chief of Staff uses **direct Python CLI scripts** for core integrations (faster, no MCP server dependencies):

| Integration | CLI Script | Capabilities |
|-------------|------------|--------------|
| <img src="https://www.notion.so/images/favicon.ico" width="16" height="16"> **Notion** | `notion.py` | Read/write pages, databases, search workspace |
| <img src="https://ssl.gstatic.com/ui/v1/icons/mail/rfr/gmail.ico" width="16" height="16"> **Gmail** | `gmail.py` | Read emails, send messages, create drafts, manage labels |
| <img src="https://calendar.google.com/googlecalendar/images/favicons_2020q4/calendar_31.ico" width="16" height="16"> **Google Calendar** | `gcal.py` | View events, create meetings, check availability |
| <img src="https://ssl.gstatic.com/docs/doclist/images/drive_2022q3_32dp.png" width="16" height="16"> **Google Docs** | `gdocs.py` | Read/write documents, list recent files |
| <img src="https://a.slack-edge.com/80588/marketing/img/meta/favicon-32.png" width="16" height="16"> **Slack** | `slack.py` | Read/send messages, search channels |
| <img src="https://github.githubassets.com/favicons/favicon.svg" width="16" height="16"> **GitHub** | `gh` CLI | Commits, PRs, issues (via `gh search`) |

MCP servers are available as fallback for additional features.

---

## 🚀 Quick Start

### Prerequisites

- [Claude Code](https://claude.ai/code) installed
- Python 3.10+
- [GitHub CLI](https://cli.github.com/) (`gh`) for GitHub integration

### 1. Clone the repository

```bash
git clone https://github.com/acossta/chief-of-staff-oss.git
cd chief-of-staff-oss
```

### 2. Install dependencies

```bash
# Python packages
pip install requests duckdb

# Web scraping tool (optional)
pipx install scrape-cli

# GitHub CLI (if not installed)
brew install gh  # macOS
gh auth login
```

### 3. Set up environment

```bash
# Copy example files
cp .env.local.example .env.local
cp scripts/notion-collections.example.json scripts/notion-collections.json
```

Edit `.env.local` with your API keys:

| Key | Required | Description |
|-----|----------|-------------|
| `NOTION_API_KEY` | Yes | [Create integration](https://www.notion.so/my-integrations) |
| `GMAIL_CLIENT_ID` | Yes | [Google Cloud Console](https://console.cloud.google.com/apis/credentials) |
| `GMAIL_CLIENT_SECRET` | Yes | Same as above |
| `SLACK_USER_TOKEN` | Optional | See CLAUDE.md for setup |

Edit `scripts/notion-collections.json` with your database IDs.

### 4. Authenticate Google services

```bash
python scripts/gmail.py auth
# Follow the prompts, then add GMAIL_REFRESH_TOKEN to .env.local
```

### 5. Initialize metrics database

```bash
python scripts/chief-of-staff-metrics.py init
```

### 6. Copy skills to Claude Code

```bash
cp -r .claude/skills ~/.claude/
```

### 7. Configure MCP servers (optional)

Copy `.mcp.json` to your project or merge with existing config:

```bash
cp .mcp.json ~/your-project/
```

MCP servers provide fallback functionality. Follow prompts when first using each integration.

---

## 📖 Usage

### Founder Coaching Session

When you're stuck on a decision, facing a tough conversation, or dealing with self-doubt:

```
/founder-coach
```

The coach will ask:
- "What's on your mind?"
- "What's the real challenge here for you?"
- "And what else?"

### Generate Standup Update

Each morning, generate a summary of yesterday's work:

```
/standup-update
```

The skill fetches data from all connected sources, asks clarifying questions, and outputs a markdown file to `updates/YYYY-MM-DD-morning-update.md`.

### Create a New Skill

Build your own custom skill:

```
/skill-creator
```

---

## 🏗️ Creating Skills

Skills follow a simple structure:

```
.claude/skills/my-skill/
├── SKILL.md           # Required: Skill definition with frontmatter
├── scripts/           # Optional: Helper scripts
├── references/        # Optional: Reference documents
└── assets/            # Optional: Images, data files
```

### SKILL.md Format

```markdown
---
name: my-skill
description: What the skill does
---

# My Skill

Instructions for Claude on how to execute this skill...
```

### Design Principles

| Principle | Description |
|-----------|-------------|
| **Single Responsibility** | One skill, one job |
| **Progressive Disclosure** | Simple surface, depth available |
| **Composability** | Skills can invoke other skills |
| **Fail Gracefully** | Handle missing data, timeouts |

---

## 📁 Project Structure

```
chief-of-staff/
├── .claude/
│   └── skills/
│       ├── founder-coach/              # Executive coaching
│       ├── end-of-day-update/  # Evening summary
│       ├── prepare-new-week/   # Weekly page setup
│       ├── process-email/      # Email triage
│       ├── skill-creator/      # Skill creation guide
│       ├── standup-update/     # Morning standup
│       ├── weekly-recap/       # Weekly summary
│       └── work-on/            # Focus sessions
├── scripts/
│   ├── chief-of-staff-metrics.py  # Weekly metrics CLI (DuckDB)
│   ├── notion.py                  # Notion CLI
│   ├── slack.py                   # Slack CLI
│   └── notion-collections.json    # Database IDs (create from example)
├── data/
│   └── chief-of-staff-metrics.db  # Weekly metrics database
├── .mcp.json                   # MCP server configurations
├── .env.local                  # API keys (create from example)
└── README.md
```

---

## 🤝 Contributing

Contributions welcome! To add a new skill:

1. Fork the repository
2. Create your skill in `.claude/skills/your-skill/`
3. Add a `SKILL.md` with proper frontmatter
4. Submit a pull request

---

## 📄 License

MIT

---

