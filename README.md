# 📅 Google Calendar → Notion Sync (Make.com Automation)
 
A Make.com (formerly Integromat) automation scenario that automatically syncs your Google Calendar events into a Notion database — keeping your schedule and workspace perfectly in one place.
 
---
 
## 🔄 How It Works
 
The workflow runs in **4 sequential steps**:
 
1. **Fetch Today's Events** — Pulls up to 50 events from a specified Google Calendar for the current day, ordered by last-updated time.
 
2. **Check Notion for Existing Entry** — For each event, queries the Notion database using the unique Google Calendar **Event ID** as a key.
 
3. **Create or Update** — Applies a smart upsert logic:
   - If the event **does not exist** in Notion → creates a new database entry.
   - If the event **already exists** → updates the existing page with the latest details.
 
4. **Rate-Limit Delay** — A 3-second pause between writes to stay within Notion's API rate limits.
 
---
 
## 📌 Supported Event Types
 
- Default calendar events
- Events imported from Gmail
- Focus Time blocks
- Out of Office entries
- Working Location entries
 
---
 
## ⚙️ Setup Requirements
 
- A **Make.com** account (free tier works)
- A connected **Google Calendar** account
- A connected **Notion** account with an existing Calendar database
- Your Notion database must include the properties listed above
 
### To Import
 
1. Download the `Google_Calendar___Notion_Sync.json` file.
2. In Make.com, go to **Scenarios → Import Blueprint**.
3. Upload the JSON file.
4. Reconnect your Google and Notion credentials.
5. Set your target **Calendar ID** and **Notion Database ID**.
6. Schedule the scenario to run at your preferred interval (e.g., every hour or every morning).
 
---
 
## 💡 Why This Workflow Is Useful
 
- **Single source of truth** — Your Notion workspace stays up to date with your live schedule, so you never have to copy events manually.
- **Upsert logic** — No duplicate entries. Whether an event is new or just updated, the workflow handles it correctly.
- **Full context in Notion** — Attendees, descriptions, links, and status are all accessible without leaving Notion, making it ideal for meeting prep and async teams.
- **Supports all event types** — Syncs focus time, OOO, and working location blocks — not just meetings — giving a complete picture of your day.
- **Works passively** — Once configured, it runs in the background on a schedule. No manual effort required.
 
---
 
## 🧩 Built With
 
- [Make.com](https://www.make.com) — Automation platform
- [Google Calendar API](https://developers.google.com/calendar)
- [Notion API](https://developers.notion.com)
