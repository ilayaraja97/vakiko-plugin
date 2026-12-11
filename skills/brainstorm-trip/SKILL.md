---
name: brainstorm-trip
description: Run a structured travel discovery session and save trip preferences in Vakiko. Use when the traveller does not yet have a destination, dates, or plan, or wants to set or update trip preferences.
---

# Brainstorm & Set Trip Preferences

Use Vakiko's intake tools to narrow down a trip and persist only what the traveller actually stated.

## Workflow

1. **Destination unknown — brainstorm first**
   - Call `brainstorm_trip` with any context already known (`vibe`, `month_or_season`, `duration_days`, `party`, `budget`, `origin`, `constraints`).
   - Ask **2–3 focused questions per turn** from the returned `questions` list rather than dumping all questions at once.
   - Help the traveller converge on a destination, approximate dates or duration, pace (`slow`, `balanced`, `full`), and budget tier (`low`, `mid`, `high`).

2. **Destination known — create or update the trip**
   - Call `set_preferences` once a destination is known.
   - **Send only what the traveller stated.** Never invent defaults for `pace`, `budget`, `travellers`, or dates; Vakiko tracks unstated fields in `preferences.missing`.
   - When creating a new trip (no `trip_id`), `set_preferences` returns `trip.trip_id`, `trip_key`, and the trip's `link`.
   - When updating an existing trip that already has a plan, pass `trip_id`, `trip_key`, and `based_on_version` (from `trip.version`). Note that changing `start_date` or `end_date` on an existing plan moves or trims the plan while keeping earlier versions.

3. **Follow `next_action` and protect `trip_key`**
   - Keep `trip_id` and `trip_key` in conversation context for subsequent tool calls.
   - Never print raw `trip_key` values to the user; share the trip's `link` instead (which keeps the key in the URL fragment).
   - Follow `next_action` returned in the tool envelope to move into destination research or itinerary drafting.
