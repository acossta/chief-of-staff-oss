---
name: standup-update
description: Generate a daily standup update by aggregating work from Notion, Gmail, Slack, and Calendar
---

# Standup Update Skill

Generate a morning standup update by aggregating work from the previous business day(s) across multiple sources. On Mondays, this includes Friday through Sunday.

## Execution Steps

### Step 1: Calculate Lookback Date (Weekend-Aware)

Determine the lookback date based on the current day of week:

```bash
# Get day of week (1=Monday, 7=Sunday)
DAY_OF_WEEK=$(date +%u)

if [ "$DAY_OF_WEEK" -eq 1 ]; then
  # Monday: look back to Friday (3 days ago)
  LOOKBACK_DATE=$(date -v-3d +%Y-%m-%d)
  LOOKBACK_DATE_GMAIL=$(date -v-3d +%Y/%m/%d)
  PERIOD_DESC="Friday through Sunday"
else
  # Other days: just yesterday
  LOOKBACK_DATE=$(date -v-1d +%Y-%m-%d)
  LOOKBACK_DATE_GMAIL=$(date -v-1d +%Y/%m/%d)
  PERIOD_DESC="yesterday"
fi

TODAY=$(date +%Y-%m-%d)
TODAY_GMAIL=$(date +%Y/%m/%d)
```

**Result:**
- On Monday: `LOOKBACK_DATE` = Friday, covers Fri/Sat/Sun
- Other days: `LOOKBACK_DATE` = yesterday

### Step 2: Fetch Data in Parallel

Spawn 5 subagents using the Task tool with `run_in_background: true` to fetch data in parallel:

#### Notion Subagent
```
Fetch completed work since {LOOKBACK_DATE} AND incomplete weekly goals using the Notion CLI:

**Completed work:**
1. Query weekly goals: python scripts/notion.py query weekly-goals
2. For items with status changes, get full content: python scripts/notion.py get-content <page_id>
3. Search for pages modified since lookback date: python scripts/notion.py search "Week of"

**Incomplete weekly goals (for priorities):**
1. From the weekly-goals query results, identify items with status "In Progress" or "Not Started"
2. These represent ongoing priorities that should be worked on today

Return:
- A list of completed items with title, description, and context
- A list of incomplete goals with title and current status
```

#### Gmail Subagent
```
Fetch emails sent since {LOOKBACK_DATE} using gogcli:

1. Run: gog --json gmail search 'from:me after:{LOOKBACK_DATE_GMAIL} before:{TODAY_GMAIL}'
   (Use the calculated LOOKBACK_DATE_GMAIL and TODAY_GMAIL values)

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
Fetch Slack messages sent since {LOOKBACK_DATE} using the Slack CLI:

1. Run: python scripts/slack.py search "" --from @me --after {LOOKBACK_DATE} --before {TODAY} --limit 50
   (Use the calculated LOOKBACK_DATE and TODAY values in YYYY-MM-DD format)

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
Fetch meetings since {LOOKBACK_DATE} AND today using gogcli:

**Past meetings (since lookback date):**
1. Run: gog --json calendar events primary --from {LOOKBACK_DATE}T00:00:00Z --to {TODAY}T00:00:00Z
   (Use the calculated LOOKBACK_DATE and TODAY values)

2. For each event in the JSON output, extract:
   - Meeting title (from summary field)
   - Attendees (from attendees array)
   - Duration (calculate from start and end fields)
   - Description if available

**Today's meetings (for priorities):**
1. Run: gog --json calendar events primary --today

2. For each event, extract:
   - Meeting title
   - Start time
   - Attendees

Return:
- A list of past meetings (since lookback date) with title, attendees, and duration
- A list of today's scheduled meetings with title, time, and attendees
```

#### GitHub Subagent
```
Fetch GitHub activity since {LOOKBACK_DATE} in the BrainGridAI organization:

**Using gh CLI via Bash tool:**
1. Fetch commits:
   `gh search commits --author=@me --committer-date=">={LOOKBACK_DATE}" --owner=BrainGridAI --limit=50 --json repository,sha,commit`

2. Fetch PRs created:
   `gh search prs --author=@me --created=">={LOOKBACK_DATE}" --owner=BrainGridAI --limit=20 --json repository,title,state,url,createdAt`

3. Fetch PRs merged:
   `gh search prs --author=@me --merged=">={LOOKBACK_DATE}" --owner=BrainGridAI --limit=20 --json repository,title,url`

4. Fetch issues created:
   `gh search issues --author=@me --created=">={LOOKBACK_DATE}" --owner=BrainGridAI --limit=20 --json repository,title,state,url`

Parse the JSON output and return:
- List of commits grouped by repository with commit messages
- List of PRs with title, status (opened/merged), and repository
- List of issues created with title and repository
```

### Step 3: Aggregate Results

Wait for all subagents to complete using TaskOutput tool, then collect all results into a unified list of work items.

### Step 4: Ask Clarifying Questions

Use the `AskUserQuestion` tool to disambiguate and clarify work items. Ask about:

1. **Related items**: "Are these items about the same project?"
   - Example: An email to John and a Slack message to John might be about the same topic

2. **Vague items**: "What was the outcome of this meeting?"
   - Example: A meeting titled "Team Sync" needs context about what was discussed

3. **Grouping**: "Should I group these related activities together?"
   - Example: Multiple commits/emails about the same feature

4. **Missing context**: "What was the main accomplishment from this work?"
   - Example: A long Slack thread might need a summary

Keep questions concise and batch related questions together when possible.

### Step 5: Generate Plain Text Summary

Create a markdown summary organized by categories:

```markdown
# Standup Update - {YYYY-MM-DD}
*Covering: {PERIOD_DESC}*

## Key Accomplishments
- [Main things completed since {LOOKBACK_DATE}]

## Meetings
- [Meeting 1]: [Brief outcome/notes]
- [Meeting 2]: [Brief outcome/notes]

## Communications
- Emails: [Summary of important emails sent]
- Slack: [Key conversations/decisions]

## GitHub Activity
- **Commits**: [Summary of commits across repositories]
  - [repo-name]: [Key changes from commit messages]
- **Pull Requests**:
  - [Merged/Opened] [PR Title] in [repo-name]
- **Issues**:
  - [Opened] [Issue Title] in [repo-name]

## Other Work Items
- [Any other relevant work]

## Today's Priorities

### Scheduled Meetings
- [Time] [Meeting title] with [Attendees]

### Goals to Work On
- [Goal 1] (Status: In Progress)
- [Goal 2] (Status: Not Started)
```

### Step 6: Save to File

Write the summary to `updates/{YYYY-MM-DD}-morning-update.md` using the Write tool.

Example filename: `updates/2026-01-08-morning-update.md`

### Step 7: Display Summary

Show the generated summary to the user and confirm the file was saved.

## Important Notes

- If any data source fails or times out, continue with the available data and note what was unavailable
- If `gh` CLI fails or isn't authenticated, note that GitHub data was unavailable and continue with other sources
- Prioritize quality over quantity - focus on meaningful work items, not every small action
- Keep the summary concise and actionable for a team standup context
- The summary should be readable in 1-2 minutes
