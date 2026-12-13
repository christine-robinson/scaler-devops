# Q3. The "Mount" Verifier

- **Type:** Lab
- **Status:** Unsolved
- **Link:** [Scaler](https://www.scaler.com/academy/mentee-dashboard/class/577366/homework/problems/277459)

## Scenario

Maya's backup script recently failed silently. The backup drive was technically "mounted," but it had flipped to Read-Only mode due to a hardware error, causing the backups to be empty files.

Simply checking if a directory is mounted is not enough. You need to write a Storage Health Check script that verifies two critical conditions:

1. Is the directory actually a mount point?
2. Is the directory writable (can we create files on it)?

## Task

Create a script named `mount_check.sh` in `/home/user/`.

### 1. Configuration

Use `/mnt/data` as the target mount point throughout the script.

### 2. Health Checks

The script must perform these checks in order:

**Step 1: Mount Status Verification**

Verify if the mount point is actively mounted.

- **Failure Action:** If it is NOT a mount point, print `Error: Not mounted` and exit with code 1.

**Step 2: Writability Verification**

Attempt to create a hidden test file (e.g., `.test_write`) inside the mount point.

- **Failure Action:** If the write fails, print `Error: Read-only filesystem`.
- **Success Action:** If the write succeeds, immediately remove the test file and print `Status: Healthy`.

## Expected Outcome

**Scenario A (Healthy):**

```
Status: Healthy
```

**Scenario B (Unmounted):**

```
Error: Not mounted
```
