---
name: schedule-reminder
description: >
  Use this skill whenever the user wants to create a calendar reminder or event and doesn't
  need to specify a time — it automatically finds a quiet overnight slot (midnight–6am) and
  books it. Trigger when the user says things like "schedule a reminder", "add a reminder to
  my calendar", "remind me about X on [date]", "set a calendar reminder for [day]", or
  "create a reminder". Also use when someone mentions setting an event and leaves the time
  unspecified. The skill handles everything — asking for the title and day, checking
  availability, and creating the event.
---

# Schedule Reminder

Creates a Google Calendar event at an overnight time (midnight–6am) on a day the user specifies. The goal is to pick a quiet, out-of-the-way slot so the reminder doesn't clutter their daytime schedule.

---

## Step 1 — Ask for title and day

Use **AskUserQuestion** with **two separate questions** in the same tool call:
1. "What should the reminder be called?" — collects the title/name
2. "Which day should I schedule it for?" — collects the date (e.g. "tomorrow", "March 10", "next Monday")

Don't ask about time; the skill handles that automatically.

---

## Step 2 — Find a free overnight slot

Once you have the date, check availability using `gcal_find_my_free_time`:

```
calendarIds: ["primary"]
timeMin: <date>T00:00:00
timeMax: <date>T06:00:00
timeZone: (use user's local timezone if known, otherwise omit)
minDuration: 60
```

**Pick the first free 1-hour slot** from the results — that's your start time, with end time = start + 1 hour.

**If no free slots are found** in the midnight–6am window (e.g. the night is fully booked, or `gcal_find_my_free_time` returns nothing), just default to **2:00 AM** on that day. Overlap is fine — this is a background reminder, not a meeting.

---

## Step 3 — Create the event

Use `gcal_create_event`:

```
calendarId: "primary"
event:
  summary: <title from user>
  start: { dateTime: <chosen slot start>, timeZone: <local tz> }
  end:   { dateTime: <chosen slot start + 1 hour>, timeZone: <local tz> }
```

No attendees, no conference link — just a simple reminder block.

---

## Step 4 — Confirm to the user

Tell the user the reminder was created. Include:
- The title
- The date and time it was scheduled for

Keep the confirmation short. For example:
> "Done! 'Review quarterly reports' is set for Monday, March 9 at 2:00 AM."
