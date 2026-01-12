---
name: prepare-new-week
description: Create a new weekly todo page for the next week, carrying over incomplete items from the current week and prioritizing based on monthly goals
user-invocable: true
---

# Prepare New Week Skill

Create a new weekly goals page for the upcoming week by duplicating the template, carrying over incomplete items from the current week, and reviewing prioritization against monthly goals.

## Execution Steps

### Step 1: Calculate Next Week's Date

Get next Monday's date for the new page title:
```bash
date -v+monday +%Y-%m-%d          # e.g., 2026-01-13
date -v+monday "+%b %-d, %Y"      # e.g., Jan 13, 2026
```

### Step 2: Create New Page from Template

Template page ID: `2e444563364e80e6975ee07e09daa067`

```bash
python scripts/notion.py duplicate-page 2e444563364e80e6975ee07e09daa067 weekly-goals \
  --title "Week of {FORMATTED_DATE}" \
  --properties '{"Week Start Date": {"date": {"start": "{YYYY-MM-DD}"}}, "Status": {"select": {"name": "Not Started"}}}'
```

Example:
```bash
python scripts/notion.py duplicate-page 2e444563364e80e6975ee07e09daa067 weekly-goals \
  --title "Week of Jan 13, 2026" \
  --properties '{"Week Start Date": {"date": {"start": "2026-01-13"}}, "Status": {"select": {"name": "Not Started"}}}'
```

Save the new page ID from the response.

### Step 3: Fetch Current Week's Incomplete Items

1. Query weekly goals to find current week:
   ```bash
   python scripts/notion.py query weekly-goals
   ```

2. Get the most recent week's content:
   ```bash
   python scripts/notion.py get-content <current_week_page_id>
   ```

3. Parse the response to extract:
   - Incomplete main section items (to_do with checked=false, before the first divider)
   - Incomplete "To be Prioritized" items (after the "To be Prioritized" heading)
   - Incomplete "Personal" items (after the "Personal" heading)

4. For each item, normalize the text:
   - Remove any 🔄 (in-progress) indicators
   - Trim whitespace

### Step 4: Deduplicate Against Template

The template contains recurring items that reset each week:
- 2 Blog Posts
- 1 Youtube Video
- Reddit post
- Social this week
- Social Next week
- Investor update
- Changelog
- Newsletter

Filter out items from the current week that match template items (case-insensitive comparison).

### Step 5: Fetch Monthly Goals for Context

1. Query monthly goals:
   ```bash
   python scripts/notion.py query monthly-goals
   ```

2. Find the current month's page (e.g., "January 2026 Goals"):
   ```bash
   python scripts/notion.py get-content <monthly_goals_page_id>
   ```

3. Extract heading_2 blocks as the monthly goals.

### Step 6: Review with User

Use `AskUserQuestion` to present:
- List of incomplete items to carry over (grouped by section)
- Monthly goals for prioritization context
- Options for each item: Keep, Drop, or Move to different section

Example questions:
1. "Which items should carry over to next week?" (multiSelect)
   - Show each incomplete item with its section
   - Let user select which to keep

2. "Any additional notes or priorities?" (free text)

### Step 7: Append Carried-Over Items

For confirmed items, build the appropriate blocks:

**Main section items** - append before the first divider:
```bash
python scripts/notion.py update-content <new_page_id> --append '[
  {"type": "to_do", "to_do": {"rich_text": [{"type": "text", "text": {"content": "Item text"}}], "checked": false}}
]'
```

**To be Prioritized items** - append after the "To be Prioritized" heading:
Find the heading block ID and append after it.

**Personal items** - append after the "Personal" heading:
Find the heading block ID and append after it.

Note: For simplicity, you can append all items at the end of the page grouped by section with a comment.

### Step 8: Confirm to User

Display a summary:
```
New weekly page created: Week of Jan 13, 2026

Template items: 8 recurring tasks
Carried over:
- Main: X items
- To be Prioritized: Y items
- Personal: Z items
Dropped: N items

Monthly Goals (for reference):
1. Launch the Credit System
2. Launch the Product Agent
3. Improve Token Efficiency
4. Announce the round

Link: [Notion URL]
```

## Template Items (for deduplication)

These items are in the template and reset each week:
- 2 Blog Posts
- 1 Youtube Video
- Reddit post
- Social this week
- Social Next week
- Investor update
- Changelog
- Newsletter

## Error Handling

### Notion API Fails
- Inform user and provide manual steps
- Suggest creating the page directly in Notion

### No Incomplete Items
- Skip the review step
- Just create the new page from template

### Current Week Not Found
- Query for most recent page in weekly-goals
- Use that as the source for carryover items
