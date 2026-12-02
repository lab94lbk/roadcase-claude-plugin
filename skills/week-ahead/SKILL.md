---
name: week-ahead
description: Summarizes the coming week of touring from RoadCase — shows, travel, hotels and other calendar entries day by day, plus to-dos due or overdue. Use when someone asks what's coming up, for a weekly briefing, a tour schedule for the next few days, or what needs doing before upcoming shows.
---

# Week ahead

Give a touring team a day-by-day briefing of the next seven days (or the range the person asks for).

## Steps

1. If the person works with more than one artist and didn't say which, call `list_artists` and ask, or cover all of them grouped by artist.
2. Call `list_events` with `start_date` today and `end_date` six days later (YYYY-MM-DD), and the `artist_id` if one was chosen. If `truncated` is true, narrow the range and call again.
3. Call `list_todos` with `due: "overdue"`, then with `due: "week"`.
4. Write one heading per day that has entries, using each entry's `localDate`. Under it list shows first (title, venue and city), then travel and hotels, then everything else. Mark unconfirmed shows as tentative.
5. After the days, list overdue to-dos, then to-dos due this week, each with its artist and the show it belongs to.
6. Offer to build a day sheet (the show-day-sheet skill) for any show in the week.

## Rules

- Use only RoadCase data. Say so plainly if the week is empty.
- Ask before calling `create_todo` or `complete_todo`.
