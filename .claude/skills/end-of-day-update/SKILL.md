---
name: end-of-day-update
description: Generate an end-of-day summary by aggregating today's work from Notion, Gmail, Slack, Calendar, and GitHub
---

# End of Day Update Skill

Generate an evening wrap-up by aggregating work from today across multiple sources. Unlike the morning standup (which summarizes yesterday), this skill focuses on TODAY's accomplishments and includes reflection sections.

## Execution Steps

### Step 1: Get Today's Date

Use `date` command to get the current and tomorrow's dates in the needed formats:
```bash
date +%Y-%m-%d          # Today: 2026-01-09
date +%Y/%m/%d          # Gmail format: 2026/01/09
date -v+1d +%Y-%m-%d    # Tomorrow: 2026-01-10
date -v+1d +%Y/%m/%d    # Gmail tomorrow: 2026/01/10
```

### Step 2: Fetch Data in Parallel

Spawn 5 subagents using the Task tool with `run_in_background: true` to fetch data in parallel:

#### Notion Subagent
```
Fetch completed work from TODAY AND current weekly goals status using the Notion CLI:

**Completed work:**
1. Query weekly goals: python scripts/notion.py query weekly-goals
2. For items with status changes, get full content: python scripts/notion.py get-content <page_id>
3. Search for pages modified today: python scripts/notion.py search "Week of"

**Current weekly goals status:**
1. From the weekly-goals query results, identify all items and their current status
2. Note which items are "Complete", "In Progress", or "Not Started"

Return:
- A list of completed items with title, description, and context
- A list of all weekly goals with their current status
```

#### Gmail Subagent
```
Fetch emails sent TODAY using gogcli:

1. Run: gog --json gmail search 'from:me after:{TODAY} before:{TOMORROW}'
   (Replace {TODAY} with today's date in YYYY/MM/DD format, {TOMORROW} with tomorrow's date)

2. Parse the JSON output and for each thread, extract:
   - Subject line
   - Recipient(s)
   - Brief context of what the email was about (from snippet)

3. For important emails needing full content:
   gog --json gmail thread get <thread_id>

Return a list of emails with subject, recipients, and context.
```

#### Slack Subagent
```
Fetch Slack messages sent TODAY using the Slack CLI:

1. Run: python scripts/slack.py search "" --from @me --after {TODAY} --before {TOMORROW} --limit 50
   (Replace {TODAY} with today's date in YYYY-MM-DD format, {TOMORROW} with tomorrow's date)

2. Parse the JSON output and for each message in the "results" array, extract:
   - Channel name (from channel_name or channel field)
   - Brief summary of the message content (from text field)
   - Who was involved in the conversation

3. For important threads with multiple replies, get full context:
   python scripts/slack.py get-thread <channel> <thread_ts>

Return a list of key Slack communications with channel, summary, and participants.
```

#### Calendar Subagent
```
Fetch meetings from TODAY AND tomorrow using gogcli:

**Today's meetings (for recap):**
1. Run: gog --json calendar events primary --today

2. For each event in the JSON output, extract:
   - Meeting title (from summary field)
   - Attendees (from attendees array)
   - Duration (calculate from start and end fields)
   - Description if available

**Tomorrow's meetings (for context):**
1. Run: gog --json calendar events primary --days 2
   (Filter results to only tomorrow's events)

2. For each event, extract:
   - Meeting title
   - Start time
   - Attendees

Return:
- A list of today's meetings with title, attendees, and duration
- A list of tomorrow's scheduled meetings with title, time, and attendees
```

#### GitHub Subagent
```
Fetch GitHub activity from TODAY in the BrainGridAI organization:

**Using gh CLI via Bash tool:**
1. Fetch commits:
   `gh search commits --author=@me --committer-date=">=${TODAY}" --owner=BrainGridAI --limit=50 --json repository,sha,commit`

2. Fetch PRs created:
   `gh search prs --author=@me --created=">=${TODAY}" --owner=BrainGridAI --limit=20 --json repository,title,state,url,createdAt`

3. Fetch PRs merged:
   `gh search prs --author=@me --merged=">=${TODAY}" --owner=BrainGridAI --limit=20 --json repository,title,url`

4. Fetch issues created:
   `gh search issues --author=@me --created=">=${TODAY}" --owner=BrainGridAI --limit=20 --json repository,title,state,url`

Parse the JSON output and return:
- List of commits grouped by repository with commit messages
- List of PRs with title, status (opened/merged), and repository
- List of issues created with title and repository
```

### Step 3: Aggregate and Classify Results

Wait for all subagents to complete using TaskOutput tool, then classify each work item into one of four categories:

| Category | Includes |
|----------|----------|
| **GTM** | Marketing campaigns, ad copy, sales outreach, partnerships, content creation (blog posts, videos, social media), newsletter work, PR |
| **Product** | Engineering work, bug fixes, features, technical optimizations, testing, code reviews, GitHub activity, design reviews |
| **Ops** | Investor relations, finance, legal, HR, admin tasks, team management, hiring, internal processes |
| **Other** | Personal development, reading, learning, items that don't fit other categories |

**Classification guidance by source:**
- **Meetings**: Classify by topic (product sync → Product, sales call → GTM, investor meeting → Ops)
- **Emails**: Classify by recipient/content (partner outreach → GTM, investor → Ops, engineering discussion → Product)
- **Slack**: Classify by channel/content
- **GitHub**: Always → Product
- **Notion work items**: Classify by content

### Step 4: Ask Clarifying Questions

Use the `AskUserQuestion` tool to gather additional context. Ask about:

1. **Blockers & Challenges**: "Did you encounter any blockers or challenges today?"
   - Example: Waiting on dependencies, technical issues, unclear requirements

2. **Key Wins**: "What was your biggest win or accomplishment today?"
   - Example: Shipped a feature, resolved a difficult bug, closed a deal

3. **Reflection**: "Any notes or reflections to capture?"
   - Example: Learnings, things to remember, thoughts on process

4. **Tomorrow's Focus**: "What are your top priorities for tomorrow?" (optional)
   - Example: Specific tasks to tackle first thing

Keep questions concise and batch related questions together when possible.

### Step 5: Generate Markdown Summary

Create a markdown summary organized by business categories. Group ALL work items (from meetings, emails, Slack, GitHub, Notion) into the appropriate category:

```markdown
# End of Day Update - {YYYY-MM-DD}

## Today's Updates

### GTM
- [Marketing, ads, partnerships, content, sales items]

### Product
- [Engineering, features, bugs, GitHub activity, technical work]

### Ops
- [Investor relations, finance, legal, HR, admin items]

### Other
- [Items that don't fit above categories]

## Blockers & Challenges
- [Issues faced today]
- [Things needing attention or follow-up]

## Reflection / Notes
- [Learnings, thoughts, notes to self]
- [Things to remember]

## Tomorrow's Focus

### Scheduled Meetings
- [Time] [Meeting title] with [Attendees]

### Priorities
- [Priority 1]
- [Priority 2]

### Weekly Goals Status
- [Goal 1] (Status: Complete/In Progress/Not Started)
- [Goal 2] (Status: Complete/In Progress/Not Started)
```

### Step 6: Save to File

Write the summary to `updates/{YYYY-MM-DD}-evening-update.md` using the Write tool.

Example filename: `updates/2026-01-08-evening-update.md`

### Step 7: Display Summary

Show the generated summary to the user and confirm the file was saved.

## Important Notes

- If any data source fails or times out, continue with the available data and note what was unavailable
- If `gh` CLI fails or isn't authenticated, note that GitHub data was unavailable and continue with other sources
- Prioritize quality over quantity - focus on meaningful work items, not every small action
- Keep the summary concise and actionable
- The Blockers & Challenges section should capture anything that slowed progress or needs escalation
- The Reflection section is for personal notes and learnings - encourage honest self-assessment
- The summary should be readable in 2-3 minutes
