# Q4. Writability Check

- **Type:** MCQ
- **Status:** Solved
- **Link:** [Scaler](https://www.scaler.com/academy/mentee-dashboard/class/577366/homework/problems/277477)

## Question

A critical logging script failed because the `/var/log` partition remounted itself as Read-Only after a disk error. Maya wants to add a definitive check to her "Health Check" script to confirm writable status.

What is the most reliable method to verify writability in a script?

## Options

- [ ] **A.** Check if the directory owner matches the current user.
- [ ] **B.** Parse the output of `mount` to look for the `rw` flag.
- [ ] **C.** Attempt to create a file (`touch`) and check the command's exit code (`$?`).
- [ ] **D.** Assume it is writable if the directory exists.
