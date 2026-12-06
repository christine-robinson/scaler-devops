# Q4. The Batch File Renamer

- **Type:** Lab (code)
- **Status:** Unsolved
- **Link:** [Scaler](https://www.scaler.com/academy/mentee-dashboard/class/577355/assignment/problems/269197)

## Scenario

Before new logs are written, existing log files are archived by renaming them. This is the usual log-rotation pattern: old logs are kept for troubleshooting or compliance without cluttering the directory.

## Task

Create an executable script `/home/user/log_archiver/rename_logs.sh` that:

- Finds every `*.log` file in `/home/user/log_archiver/logs` using shell pattern matching (globbing).
- Renames each one by appending `.old` to the full filename (e.g. `application.log` → `application.log.old`).

## Rules

- Rename (move) each file individually. Don't copy.
- Keep the full original name and just add `.old`.
- The script must print nothing.

## Concepts

Globbing, `for` loops over files, `mv`.
