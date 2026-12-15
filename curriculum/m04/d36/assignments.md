# Day 36: Assignments

## Assignment

### Q1. Persistent Background Jobs (MCQ)

You need to launch a long-running backup script named `backup.sh` in the background. It is critical that this script continues running even if you disconnect your SSH session or close the terminal. Which command achieves this?

- [ ] **A.** `./backup.sh &`
- [x] **B.** `nohup ./backup.sh &`
- [ ] **C.** `jobs ./backup.sh`
- [ ] **D.** `ctrl+z` then `bg`

### Q2. Filesystem vs Directory Usage (MCQ)

Maya is investigating a storage alert on the production server. The monitoring dashboard shows that the root disk is 90% full. However, when she runs `du -sh /var/log`, it only shows 2GB of usage. She suspects the issue lies elsewhere on the partition.

Which command should she use to get a high-level overview of the available space on the entire root filesystem, rather than just the size of a specific folder?

- [ ] **A.** `ls -lh /`
- [x] **B.** `df -h /`
- [ ] **C.** `du -h --max-depth=1 /`
- [ ] **D.** `mount | grep root`

### Q3. Identifying Devices (MCQ)

Maya is writing an automation script to mount a data drive on startup. She knows that device names like `/dev/sdb1` can change if drives are physically rearranged or if the OS enumerates them differently after a reboot.

According to her "Golden Rule," which identifier should she use in `/etc/fstab` to ensure the correct drive is always mounted?

- [ ] **A.** The Partition Label (e.g., `DATA_DRIVE`)
- [ ] **B.** The Device Name (e.g., `/dev/sdb1`)
- [x] **C.** The UUID (e.g., `a1b2-c3d4-e5f6`)
- [ ] **D.** The SCSI ID (e.g., `scsi-0:0:1:0`)

### Q4. Filesystem Type Extraction (MCQ)

Maya needs to format a new partition, but she wants to double-check that she isn't overwriting an existing xfs filesystem. She needs a command chain that extracts just the filesystem type string (e.g., `xfs` or `ext4`) for `/dev/sdb1` so she can use it in an `if` statement.

Which command pipeline achieves this?

- [ ] **A.** `ls -l /dev/sdb1`
- [x] **B.** `df -T /dev/sdb1 | tail -1 | awk '{print $2}'`
- [ ] **C.** `mount | grep sdb1`
- [ ] **D.** `cat /etc/fstab | grep sdb1`

## Additional Problems

### Q1. Efficient Parallel Waiting (MCQ)

You are writing a "Batch Processor" that runs 10 jobs but limits concurrency to 2 jobs at a time. Inside your loop, you need a command that pauses ONLY until the next available slot opens up (i.e., when one background job finishes). Which command is used?

- [ ] **A.** `wait`
- [x] **B.** `wait -n`
- [ ] **C.** `sleep 1`
- [ ] **D.** `fg %1`

### Q2. Barrier Synchronization (MCQ)

At the very end of your "Batch Processor" script, you issue the `wait` command with no arguments. What is the specific effect of this command?

- [ ] **A.** It forces the script to exit immediately.
- [ ] **B.** It pauses until the first background process finishes, then exits.
- [x] **C.** It acts as a barrier, pausing until ALL currently running background processes have finished.
- [ ] **D.** It sends a termination signal to all background processes.

### Q3. The "Mount" Verifier (Lab)

#### Scenario

Maya's backup script recently failed silently. The backup drive was technically "mounted," but it had flipped to Read-Only mode due to a hardware error, causing the backups to be empty files.

Simply checking if a directory is mounted is not enough. You need to write a Storage Health Check script that verifies two critical conditions:

1. Is the directory actually a mount point?
2. Is the directory writable (can we create files on it)?

#### Task

Create a script named `mount_check.sh` in `/home/user/`.

##### 1. Configuration

Use `/mnt/data` as the target mount point throughout the script.

##### 2. Health Checks

The script must perform these checks in order:

###### Step 1: Mount Status Verification

Verify if the mount point is actively mounted.

- **Failure Action:** If it is NOT a mount point, print `Error: Not mounted` and exit with code 1.

###### Step 2: Writability Verification

Attempt to create a hidden test file (e.g., `.test_write`) inside the mount point.

- **Failure Action:** If the write fails, print `Error: Read-only filesystem`.
- **Success Action:** If the write succeeds, immediately remove the test file and print `Status: Healthy`.

#### Expected Outcome

**Scenario A (Healthy):**

```text
Status: Healthy
```

**Scenario B (Unmounted):**

```text
Error: Not mounted
```

#### Solution

```bash
#!/usr/bin/env bash

# Target mount point to check
MOUNT_POINT="/mnt/data"

# Step 1: Is it actually a mount point?
# mountpoint -q is silent and returns non-zero if the path is not mounted
if ! mountpoint -q "$MOUNT_POINT"; then
        echo "Error: Not mounted"
        exit 1
fi

# Step 2: Is it writable?
# Try creating a hidden test file; hide the error output, we only need the exit code
if touch "$MOUNT_POINT/.test_write" 2>/dev/null; then
        # Write worked: clean up the test file right away
        rm -f "$MOUNT_POINT/.test_write"
        echo "Status: Healthy"
else
        # Write failed: the filesystem is likely mounted read-only
        echo "Error: Read-only filesystem"
fi
```

- `mountpoint -q` exits non-zero when the path is not an actual mount point, so a plain empty directory doesn't pass.
- Creating a real file with `touch` is the definitive writability test. Parsing `mount` for `rw` can be wrong after a disk error remounts the drive read-only.
- `rm -f` runs only after a successful write, which matches "immediately remove the test file".

### Q4. Writability Check (MCQ)

A critical logging script failed because the `/var/log` partition remounted itself as Read-Only after a disk error. Maya wants to add a definitive check to her "Health Check" script to confirm writable status.

What is the most reliable method to verify writability in a script?

- [ ] **A.** Check if the directory owner matches the current user.
- [ ] **B.** Parse the output of `mount` to look for the `rw` flag.
- [x] **C.** Attempt to create a file (`touch`) and check the command's exit code (`$?`).
- [ ] **D.** Assume it is writable if the directory exists.

### Q5. UUID vs Device Name (MCQ)

Maya writes a mount command using `/dev/sdb1`. Her colleague warns her to use UUID instead. A week later, a second hard drive is added to the server and the system reboots. The backup drive that was `/dev/sdb1` is now `/dev/sdc1`. What would have happened if she had used UUID in `/etc/fstab` instead?

- [ ] **A.** The UUID would also change because it is derived from the device name.
- [ ] **B.** The system would fail to boot because UUID-based mounts require internet validation.
- [x] **C.** The correct drive would still mount because UUID is tied to the partition content, not its device name.
- [ ] **D.** Both UUID and device name would fail equally since the drive moved physically.
