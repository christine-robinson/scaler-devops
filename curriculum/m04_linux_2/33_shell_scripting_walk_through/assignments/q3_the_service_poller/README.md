# Q3. The "Service" Poller

- **Type:** Lab (code)
- **Status:** Solved
- **Link:** [Scaler](https://www.scaler.com/academy/mentee-dashboard/class/577355/assignment/problems/277432)

## Scenario

A deployment wrapper must wait for a legacy database to finish starting. The DB signals readiness by creating `/tmp/db_ready`. The script should poll for that file, but give up after a fixed number of attempts so it never hangs if the DB crashes.

## Task

Create `/home/user/wait_for_db.sh`.

1. **Configuration** (top of script)

   ```bash
   LOCK_FILE="/tmp/db_ready"
   MAX_RETRIES=3
   COUNT=0
   ```

2. **Polling loop:** use Bash's `until` loop, running until the retry limit is reached. On each pass:
   - If `LOCK_FILE` exists: print `Database connected.` and exit `0`.
   - Otherwise: print `Waiting for database…`
   - Increment `COUNT` by 1.
3. **Timeout:** if the loop ends without finding the file, print `Error: Database timed out.` and exit `1`.

## Expected behaviour

- File exists: prints `Database connected.` and exits successfully.
- File never appears: prints the waiting message 3 times, then the timeout error, and exits with failure.

## Concepts

`until` loops, file tests (`-f`), arithmetic increment, exit codes.
