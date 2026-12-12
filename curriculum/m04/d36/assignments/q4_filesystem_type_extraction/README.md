# Q4. Filesystem Type Extraction

- **Type:** MCQ
- **Status:** Solved
- **Link:** [Scaler](https://www.scaler.com/academy/mentee-dashboard/class/577366/assignment/problems/277475)

## Question

Maya needs to format a new partition, but she wants to double-check that she isn't overwriting an existing xfs filesystem. She needs a command chain that extracts just the filesystem type string (e.g., `xfs` or `ext4`) for `/dev/sdb1` so she can use it in an `if` statement.

Which command pipeline achieves this?

## Options

- [ ] **A.** `ls -l /dev/sdb1`
- [ ] **B.** `df -T /dev/sdb1 | tail -1 | awk '{print $2}'`
- [ ] **C.** `mount | grep sdb1`
- [ ] **D.** `cat /etc/fstab | grep sdb1`
