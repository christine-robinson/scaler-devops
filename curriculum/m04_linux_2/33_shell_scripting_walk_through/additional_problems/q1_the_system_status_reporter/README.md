# Q1. The "System Status" Reporter

- **Type:** Lab (code), Easy
- **Status:** Unsolved
- **Link:** [Scaler](https://www.scaler.com/academy/mentee-dashboard/class/577355/homework/problems/277430)

## Scenario

Build a small monitoring agent, `agent_monitor.sh`, that reports on different system components depending on what it's asked. It should route the input to the right check: CPU (integer comparison) or logs (file existence).

## Task

Create `/home/user/agent_monitor.sh`.

1. **Configuration** (top of script): `CURRENT_LOAD=85`
2. **Input handling:** take one argument (`$1`) as the check type:

| `$1` | Logic | Output |
|------|-------|--------|
| `cpu` | load > 80 | `Result: CPU Critical` |
| | load > 60 (and ≤ 80) | `Result: CPU Elevated` |
| | otherwise | `Result: CPU Normal` |
| `log` | `/var/log/syslog` exists | `Result: Log Active` |
| | doesn't exist | `Result: Log Missing` |
| anything else | | `Error: Invalid selection` |

## Expected behaviour

- `./agent_monitor.sh cpu` → `Result: CPU Critical`
- `./agent_monitor.sh log` → reports whether syslog is present
- `./agent_monitor.sh memory` → `Error: Invalid selection`

## Concepts

Positional arguments, `case` dispatch, integer comparison (`-gt`), file tests.
