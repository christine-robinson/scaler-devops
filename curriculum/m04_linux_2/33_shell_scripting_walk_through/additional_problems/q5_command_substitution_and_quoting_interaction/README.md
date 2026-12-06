# Q5. Command Substitution and Quoting Interaction

- **Type:** MCQ, Medium
- **Status:** Unsolved
- **Link:** [Scaler](https://www.scaler.com/academy/mentee-dashboard/class/577355/homework/problems/289799)

## Question

Alex writes `backup_dir="/backup/$(date +%Y-%m-%d)"`. Which statement describes what happens?

## Options

- [ ] **A.** `date` runs, its output replaces `$(date +%Y-%m-%d)`, and the result is stored in `backup_dir`.
- [ ] **B.** `$()` inside double quotes won't expand; single quotes are needed for command substitution.
- [ ] **C.** Syntax error: `$()` cannot be nested inside double quotes.
- [ ] **D.** The literal string `$(date +%Y-%m-%d)` is stored in `backup_dir`.
