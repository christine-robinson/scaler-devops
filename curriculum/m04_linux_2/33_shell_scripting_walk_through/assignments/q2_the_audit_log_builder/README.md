# Q2. The "Audit Log" Builder

- **Type:** Lab (code)
- **Status:** Solved
- **Link:** [Scaler](https://www.scaler.com/academy/mentee-dashboard/class/577355/assignment/problems/277429)

## Scenario

A billing audit script must print one strictly formatted "audit line" per operation. Dynamic values (time, user, server) must be expanded, but the `$` currency symbol must stay literal text. An earlier version broke because `$0.05` was expanded as a variable, so the fee showed up as `0.00`.

## Task

Create `/home/user/audit_logger.sh`.

1. **Variables**
   - `SERVER_NAME` = `prod-db-01`
   - `TRANSACTION_FEE` = the literal string `$0.05` (the `$` must be stored as text)
2. **Build `AUDIT_ENTRY`** as a single variable in this format:

   ```txt
   [<Timestamp>] User: <System_User> | Server: <Server_Name> | Fee: <Transaction_Fee>
   ```

   - `<Timestamp>`: from `date` via command substitution
   - `<System_User>`: the `$USER` environment variable
   - `<Server_Name>`: expand `SERVER_NAME`
   - `<Transaction_Fee>`: must keep the literal `$`
3. **Output:** print `AUDIT_ENTRY`.

## Expected output (example)

```txt
[Tue Oct 24 10:00:00 UTC 2023] User: student | Server: prod-db-01 | Fee: $0.05
```

## Concepts

Single vs double quotes, command substitution `$(...)`, environment variables.
