# evd-planner UI Mockup Brief (Excel-Mirror Revision)

## Goal
Mirror the current manpower Excel sheet behavior closely so the team can adopt quickly, while preparing for cleaner web workflows.

## What this revision now mirrors from your real sheet
- Pinned **Name** rail on the left
- Daily date columns across the top
- Free-text + stacked job entries in each day cell
- Color-banded rows/sections (yellow/gold/green/red style)
- Lower queue blocks:
  - Jobs kicked off / not in drafting
  - Potential jobs coming up
  - Complete projects / follow-ups
  - Site work to be done

## Constraints applied
- All people anonymized (Tech 01, Tech 02, etc.)
- No real names stored in mockup files
- Job number style emphasized (example `26-01-045`)

## Job number context
- `26-01-045` interpreted as: **2026 / CNRL / 45th project**
- This format is used directly in sample chips and cell text.

## Files
- HTML mockup: `out/evd_planner_mockup.html`
- This brief: `out/evd_planner_mockup.md`

## Notes
- This is intentionally spreadsheet-familiar (not over-designed).
- Next iteration should map each section to DB-backed objects while keeping the same visual mental model.
