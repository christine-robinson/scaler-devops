# Q12. Daily Backup Script

- **Type:** Lab (code)
- **Status:** Unsolved
- **Link:** [Scaler](https://www.scaler.com/academy/mentee-dashboard/class/577355/assignment/problems/255013)

## Task

Write `solution.sh` that makes a dated backup of `/home/user/documents`:

1. Build a folder name from today's date in `YYYY-MM-DD` format (e.g. `2025-01-10`).
2. Create `/home/user/backup/YYYY-MM-DD`.
3. Copy all files from `/home/user/documents` into it.

## Expected outcome

The new date-stamped folder under `/home/user/backup` contains every file from `/home/user/documents`.

## Concepts

`date` formatting, command substitution, `mkdir -p`, `cp`.
