# Q5. UUID vs Device Name

- **Type:** MCQ
- **Status:** Solved
- **Link:** [Scaler](https://www.scaler.com/academy/mentee-dashboard/class/577366/homework/problems/289827)

## Question

Maya writes a mount command using `/dev/sdb1`. Her colleague warns her to use UUID instead. A week later, a second hard drive is added to the server and the system reboots. The backup drive that was `/dev/sdb1` is now `/dev/sdc1`. What would have happened if she had used UUID in `/etc/fstab` instead?

## Options

- [ ] **A.** The UUID would also change because it is derived from the device name.
- [ ] **B.** The system would fail to boot because UUID-based mounts require internet validation.
- [ ] **C.** The correct drive would still mount because UUID is tied to the partition content, not its device name.
- [ ] **D.** Both UUID and device name would fail equally since the drive moved physically.
