# Q6. The Dynamic Backup

- **Type:** Lab (code)
- **Status:** Unsolved
- **Link:** [Scaler](https://www.scaler.com/academy/mentee-dashboard/class/577355/assignment/problems/277247)

## Scenario

A config file must be backed up daily before each deployment. Instead of hardcoding names like `backup_monday.conf`, the backup filename should be generated from today's date.

## Task

Create `/home/user/daily_backup.sh` that:

1. **Pre-flight check:** looks for `app.conf` in the current directory. If it's missing, prints `Error: Source file missing` and exits `1`.
2. **Dynamic backup:** copies it to `app.conf.YYYY-MM-DD` (e.g. `app.conf.2025-12-22`).
3. **Verification:** confirms the backup file exists, then prints `Backup created: [Full Filename]`.

## Rules

- Get the date with command substitution `$(...)`.
- Date format must be exactly `YYYY-MM-DD` (see `date --help`).
- Copy, don't move or rename, the original.

## Concepts

Command substitution, variable expansion in filenames, file tests, exit codes.
