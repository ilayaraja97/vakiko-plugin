---
name: review-and-score-trip
description: Validate, score, and resolve findings on a Vakiko trip itinerary. Use when checking an itinerary for logistics issues, reviewing blockers or warnings, getting a quality score out of 100, or accepting findings with a reason.
---

# Review, Score & Resolve Findings

Use Vakiko's deterministic checks and scoring tools to catch real-world logistics issues (opening hours, transfers, dates, constraints) and guide fixes.

## Workflow

1. **Score and summarize quality**
   - Call `score_itinerary` with `trip_id` and `trip_key` (and `include_rubric: true` by default) to get the score out of 100 (`rubric`), top `blockers`, `warnings`, and `suggestions_count`.
   - If `score_itinerary` reports `more_blockers > 0` or `more_warnings > 0`, call `show_findings` to inspect the full list.

2. **Inspect findings and follow `next_action`**
   - Call `get_next_action` when you need the single highest-priority item to fix, verify, decide, or fill in. (Write tools already return `next_action`.)
   - Use `show_findings` with `disposition` (`open`, `accepted`, `all`), `severity`, `step`, and `cursor` pagination to drill into specific issues.

3. **Fix or accept findings**
   - To fix an issue in the itinerary, use `edit_itinerary` (see the `plan-and-edit-trip` skill) and re-check `fixed` and `new` findings in the response.
   - If the traveller intentionally wants to keep the plan despite a finding (or has verified an external fact), call `accept_finding` (single) or `accept_findings` (batch, up to 25 items) with:
     - `version`: the `trip.version` the finding `ref` came from
     - `ref`: the finding's `ref`
     - `reason`: the traveller's reason or verified source
   - If a Vakiko tool returns a wrong, missing, or confusing result, call `send_feedback` with `message`, `kind`, and optional `tool_name`, `trip_id`, and `ref`.
