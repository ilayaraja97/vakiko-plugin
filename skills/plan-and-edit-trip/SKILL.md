---
name: plan-and-edit-trip
description: Research destinations, import or draft travel itineraries, apply targeted edits, and manage trip versions in Vakiko. Use when creating a day-by-day plan, modifying stops/stays/transfers/dates, or inspecting saved versions.
---

# Plan, Research & Edit Trip

Use Vakiko's knowledge base and planning tools to build and iterate on a structured, versioned itinerary.

## Workflow

1. **Research before drafting**
   - Call `search_trip_knowledge_base` with `destination`, optional `sections`, and up to 10 `facts` queries (visas, seasons, closures, holidays, events, transfer times).
   - Check `destination_status` and `not_covered`. If `fallback_hint` is present (missing guide or `stale`/`not_checked` facts), fall back to web search and cite sources.

2. **Create or import a plan**
   - If you already have `trip_id` and `trip_key` from `set_preferences`, pass them to `import_itinerary` along with `plan_text` (and `start_date` if known).
   - If the traveller pasted an existing itinerary without a saved trip, call `import_itinerary` without `trip_id` to create a trip and receive `trip_key`.
   - Vakiko automatically runs logistics checks on import and returns `trip.version`, `next_action`, and `couldnt_check`.

3. **Edit or rewrite safely**
   - Prefer `edit_itinerary` for targeted updates (`start_date`, `stays`, `transfers`, `days`, `stops` via `edits` up to 25 patches) so unaffected parts of the plan stay intact.
   - Use `write_new_version` only when replacing the whole plan.
   - Always pass `based_on_version` (current `trip.version`) and a concise `change_summary` (1–120 chars).
   - Use `get_trip` (optionally filtered by `version` or 1-indexed `days`) to inspect the current plan or version history, and `restore_version` to roll back to an earlier version.

## Provenance & Pricing Rules

- Respect `provenance_rules` in every response:
  - Facts are `sourced`, `unverified`, `stale`, or `not_checked`.
  - Prices are `live`, `estimate`, or `none`. **Never estimate a hotel or flight price.**
- Never expose raw `trip_key` in user-facing text; share the trip's `link` when linking to the trip.
