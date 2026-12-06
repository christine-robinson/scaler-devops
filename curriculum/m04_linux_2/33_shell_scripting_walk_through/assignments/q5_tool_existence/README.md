# Q5. Tool Existence

- **Type:** Lab (code)
- **Status:** Unsolved
- **Link:** [Scaler](https://www.scaler.com/academy/mentee-dashboard/class/577355/assignment/problems/254433)

## Scenario

Validate a user's requested item against a known list before acting on it. This is the same pattern as checking a config value, package name or environment name.

## Task

Create `/home/user/solution.sh` that:

1. Stores `toolbox` = `"Hammer, Screwdriver, Wrench"`.
2. Prompts: `Which tool do you want from the toolbox?`
3. Checks whether the user's answer is in `toolbox`, then outputs one of:
   - `Great! <tool> is available.`
   - `Sorry, <tool> is not in the toolbox.`
4. Redirects the final output into `/home/user/answer.txt`.

## Concepts

`read`, substring/pattern matching, conditionals, output redirection.
