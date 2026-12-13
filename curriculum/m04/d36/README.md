# Day 36: Shell scripting for DevOps - filesystem management

- **Module:** Linux Shell Scripting and Computer Systems 2
- **Class:** [Scaler dashboard](https://www.scaler.com/academy/mentee-dashboard/class/577366/assignment/problems)

## Assignment (4)

| # | Problem | Type | Status |
| --- | --- | --- | --- |
| 1 | [Persistent Background Jobs](assignments/q1_persistent_background_jobs) | MCQ, Medium | Solved |
| 2 | [Filesystem vs Directory Usage](assignments/q2_filesystem_vs_directory_usage) | MCQ, Medium | Solved |
| 3 | [Identifying Devices](assignments/q3_identifying_devices) | MCQ, Medium | Solved |
| 4 | [Filesystem Type Extraction](assignments/q4_filesystem_type_extraction) | MCQ, Medium | Solved |

## Additional Problems (5)

| # | Problem | Type | Status |
| --- | --- | --- | --- |
| 1 | [Efficient Parallel Waiting](assignments/additional/q1_efficient_parallel_waiting) | MCQ, Medium | Attempted |
| 2 | [Barrier Synchronization](assignments/additional/q2_barrier_synchronization) | MCQ, Medium | Solved |
| 3 | [The "Mount" Verifier](assignments/additional/q3_the_mount_verifier) | Lab, Medium | Unsolved |
| 4 | [Writability Check](assignments/additional/q4_writability_check) | MCQ, Medium | Solved |
| 5 | [UUID vs Device Name](assignments/additional/q5_uuid_vs_device_name) | MCQ, Medium | Solved |

## Revision Notes

### Overview

This class covered filesystem management and how filesystems differ from processes. We used tools like `df`, `du` and `mount` to inspect and manage disk usage. The session also introduced inode management, network file systems (NFS), and storage management practices such as log rotation and secure deletion (shredding).

### Process Management Recap

- **Program vs Process:** A program is a file stored on disk. A process is a running instance of a program.
- **PID and PPID:** Each process has a unique Process ID (PID) and a Parent Process ID (PPID).
- **Process States:**
  - **Running (R):** The process is executing.
  - **Sleeping (S):** The process is waiting for an event.
  - **Stopped (D):** The process was stopped.
    > Note: in `ps`, `D` is actually *uninterruptible sleep* (usually waiting on I/O); a stopped process shows as `T`.
  - **Zombie (Z):** The process has finished but its parent has not cleaned it up yet.
- **Monitoring Tools:** Commands like `ps` and `pgrep` help monitor processes.

### Filesystem Inspection

#### Commands and Tools

- **`df` (Disk Free)**
  - `df -h`: Shows disk usage in a human-readable format.
  - `df -T`: Adds the filesystem type to the output.
- **`du` (Disk Usage)**
  - `du -sh <dir>`: Shows a human-readable summary for a directory.
  - `du -h --max-depth=1 /path`: Shows usage for directories one level deep.
- **`mount`**: Shows all mounted filesystems and their status. Use `mount | column -t` for easier reading.

#### Analogy

- **Filesystem as Language:** Different filesystems (EXT4, NTFS, etc.) are like different languages that operating systems use to talk to the disk hardware.

### Disk Capacity Management

- A disk usually fills up because of excess logs, temporary files nobody cleans up, and application data.
- **Log Rotation:** Manages log files automatically so growing logs don't use up all the disk space.

### Inode Management

- **Inode:** Holds the metadata for a file or directory. Inodes are key to managing disk space.
- `df -i` shows inode usage and how many inodes are still free on the filesystem.

### Network File Systems (NFS)

- `showmount -e` and `mount -t nfs` are used to share files across a network with NFS.
- Soft mounts (`-o soft`) make the client retry when files are temporarily unavailable.

### Important Practices — Avoid Dangerous Operations

- Don't use `umount -f` carelessly. It can forcibly disconnect critical filesystems.
- Be careful with `rm -rf /var/log/*`. It deletes every log file without discrimination.

### Advanced Filesystem Tools

- **`inotify`**: Watches for filesystem events, such as files being created or deleted.
- **`shred`**: Deletes files or partitions securely, so the data is practically impossible to recover.

### Conclusion

Filesystem management is a core part of system administration and DevOps. It keeps applications performing well and stable. Knowing how filesystems work, managing inodes, and using disk space efficiently are vital skills. As reliance on storage grows, mastering these tools stays important for managing processes and keeping data intact in different environments.
