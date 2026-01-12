---
name: weekly-recap
description: Generate a weekly recap in Elon's direct style by aggregating standup/EOD updates and fresh data from all sources, then appending to the Notion weekly goals page
---

# Weekly Recap Skill

Generate a week-in-review summary in Elon's direct style. Reads existing daily updates, fetches fresh data to catch anything missed, asks for wins and concerns, then appends the recap to the Notion weekly goals page.

## Execution Steps

### Step 1: Calculate Week Range

Get the current week's Monday and today's date:
```bash
# Get this week's Monday
date -v-$(date +%u)d -v+1d +%Y-%m-%d   # Monday of this week

# Today
date +%Y-%m-%d

# Gmail format dates
date -v-$(date +%u)d -v+1d +%Y/%m/%d   # Monday in Gmail format
date +%Y/%m/%d                          # Today in Gmail format
```

### Step 2: Read Existing Daily Updates

Use the Read tool to check for existing standup and end-of-day updates from this week in the `updates/` directory:

```bash
ls updates/*-morning-update.md updates/*-evening-update.md 2>/dev/null
```

Read each file that falls within this week's date range. These contain pre-aggregated work items that don't need to be re-fetched.

### Step 3: Fetch Fresh Data in Parallel

Spawn 5 subagents using the Task tool with `run_in_background: true` to fetch data for the FULL WEEK to catch anything not in daily updates:

#### Notion Subagent
```
Fetch weekly goals status and any work completed this week:

1. Query weekly goals: python scripts/notion.py query weekly-goals
2. Find the current week's page: python scripts/notion.py search "Week of {MONDAY_DATE}"
3. Get full content: python scripts/notion.py get-content <page_id>

Return:
- Page ID of the current week's goals page (needed for saving recap)
- List of all goals with their current status (Complete/In Progress/Not Started)
- Any completed items from this week
```

#### Gmail Subagent
```
Fetch emails sent this week using gogcli:

1. Run: gog --json gmail search 'from:me after:{MONDAY} before:{TOMORROW}'
   (Use Gmail date format YYYY/MM/DD)

2. Count total emails sent
3. Identify key email threads/topics (group by subject similarity)

Return:
- Total count of emails sent
- List of key email topics/threads with recipients
```

#### Slack Subagent
```
Fetch Slack messages sent this week:

1. Run: python scripts/slack.py search "" --from @me --after {MONDAY} --before {TOMORROW} --limit 100
   (Use YYYY-MM-DD format)

2. Group messages by channel
3. Identify key conversations/decisions

Return:
- List of key Slack communications grouped by channel
- Notable decisions or discussions
```

#### Calendar Subagent
```
Fetch all meetings from this week:

1. Run: gog --json calendar events primary --days 7

2. Filter to only meetings that occurred (before now)
3. Count total meetings attended

Return:
- Total count of meetings
- List of meetings with title, attendees, duration
```

#### GitHub Subagent
```
Fetch GitHub activity for the week in BrainGridAI organization:

1. Commits: gh search commits --author=@me --committer-date=">={MONDAY}" --owner=BrainGridAI --limit=100 --json repository,sha,commit

2. PRs created: gh search prs --author=@me --created=">={MONDAY}" --owner=BrainGridAI --limit=50 --json repository,title,state,url

3. PRs merged: gh search prs --author=@me --merged=">={MONDAY}" --owner=BrainGridAI --limit=50 --json repository,title,url

4. Issues: gh search issues --author=@me --created=">={MONDAY}" --owner=BrainGridAI --limit=50 --json repository,title,state,url

Return:
- Count of commits, PRs opened, PRs merged, issues created
- List of PRs with titles and repos
- Key commits grouped by repository
```

### Step 4: Aggregate and Deduplicate

Wait for all subagents using TaskOutput tool. Merge results:

1. Combine items from daily updates + fresh fetches
2. Remove duplicates (same item appearing in multiple sources)
3. Classify each item into categories:

| Category | Includes |
|----------|----------|
| **GTM** | Marketing, ads, sales, partnerships, content, PR |
| **Product** | Engineering, features, bugs, GitHub activity, design |
| **Ops** | Investor relations, finance, legal, HR, admin |

### Step 5: Ask for Wins and Concerns

Use AskUserQuestion tool to gather:

**Question 1 - Wins:**
"What were your biggest wins this week? (List 2-3 accomplishments you're proud of)"

**Question 2 - Concerns:**
"What concerns or blockers do you have? (Issues that need attention or could derail progress)"

### Step 6: Generate Elon-Style Recap

Create a direct, no-fluff recap. Use action verbs, be specific, cut the corporate speak:

```markdown
---

## Week in Review

### What I Got Done

**GTM**
- Shipped X campaign, reached Y people
- Closed deal with [Company]
- Published [content piece]

**Product**
- Merged [feature] - now live
- Fixed [critical bug]
- Reviewed X PRs

**Ops**
- [Direct accomplishment]
- [Direct accomplishment]

### Wins
- [Win 1 - brief context]
- [Win 2 - brief context]

### Concerns
- [Concern 1 - what's at risk]
- [Concern 2 - what needs attention]

### By the Numbers
- X emails sent
- X meetings
- X commits
- X PRs merged

---
```

**Style rules:**
- Start bullets with verbs: Shipped, Fixed, Closed, Launched, Built
- Be specific: "Shipped auth flow" not "Worked on authentication"
- No fluff words: Remove "various", "multiple", "helped with"
- Include metrics when available
- Keep it scannable - someone should get the gist in 30 seconds

### Step 7: Save to Notion

Append the recap to the weekly goals Notion page:

```bash
python scripts/notion.py update-content <weekly_page_id> --append "<recap_content>"
```

Use the page ID retrieved in Step 3 from the Notion subagent.

### Step 8: Mark Week Complete

Update the weekly goals page status to "Complete" in Notion:

```bash
python scripts/notion.py update-page <weekly_page_id> --properties '{"Status": {"status": {"name": "Complete"}}}'
```

### Step 9: Save Metrics to DuckDB

Save the "By the Numbers" metrics to the DuckDB database for historical tracking:

```bash
python scripts/chief-of-staff-metrics.py add-weekly {WEEK_START_DATE} --emails {X} --meetings {Y} --commits {Z} --prs {W}
```

Example:
```bash
python scripts/chief-of-staff-metrics.py add-weekly 2026-01-06 --emails 24 --meetings 8 --commits 100 --prs 13
```

### Step 10: Display Summary

Show the generated recap to the user and confirm:
- Recap was appended to Notion
- Week was marked as Complete
- Metrics were saved to DuckDB

## Important Notes

- If any data source fails, continue with available data and note what was unavailable
- If `gh` CLI fails, note GitHub data was unavailable
- Prioritize quality over quantity - consolidate similar items
- The recap should be readable in under 1 minute
- Elon style = direct, results-focused, no corporate fluff
- Always ask for wins AND concerns - both sections are required
