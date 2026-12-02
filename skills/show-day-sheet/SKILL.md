---
name: show-day-sheet
description: Builds a one-page day sheet for a show from RoadCase — venue and address, the day's schedule in local time, the hotel that night, the setlist and open to-dos. Use when someone asks for a day sheet, day-of-show summary, itinerary for a show, or "what's happening on <date>" for a show they have in RoadCase.
---

# Show day sheet

Build a day sheet the crew can read on a phone, using only what the RoadCase connector returns.

## Steps

1. Find the show. If the person named a date, city or venue, call `list_events` with `types: ["Show"]` and a date range covering it (use `search` for a venue or city name). If more than one show matches, list them and ask which one.
2. Call `get_event` with the show's `id`.
3. Write the day sheet in this order, leaving out any section RoadCase has no data for:
   - **Header**: artist, show title, local date (`localDate`), and whether the show is confirmed.
   - **Venue**: name, full address, phone and website.
   - **Schedule**: each `schedule` item as `localTime — title`, in order. Times are already in the show's time zone (`timeZone`); say which zone.
   - **Hotel**: name, address, and check-in/check-out converted to the show's time zone. Include the confirmation number only if the person asked for it.
   - **Setlist**: numbered songs with key and tempo when present.
   - **Open to-dos**: each with its due date, flagging any that are overdue.
   - **Notes**: the event notes, trimmed to what matters on the day.
4. End with a link to the show in RoadCase (`url`).

## Rules

- Never invent times, addresses or songs. If something is missing, say "Not in RoadCase yet".
- Don't create or complete to-dos while building a day sheet unless the person asks.
