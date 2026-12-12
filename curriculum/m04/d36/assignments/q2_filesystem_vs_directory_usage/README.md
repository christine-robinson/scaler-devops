# Q2. Filesystem vs Directory Usage

- **Type:** MCQ
- **Status:** Solved
- **Link:** [Scaler](https://www.scaler.com/academy/mentee-dashboard/class/577366/assignment/problems/277464)

## Question

Maya is investigating a storage alert on the production server. The monitoring dashboard shows that the root disk is 90% full. However, when she runs `du -sh /var/log`, it only shows 2GB of usage. She suspects the issue lies elsewhere on the partition.

Which command should she use to get a high-level overview of the available space on the entire root filesystem, rather than just the size of a specific folder?

## Options

- [ ] **A.** `ls -lh /`
- [ ] **B.** `df -h /`
- [ ] **C.** `du -h --max-depth=1 /`
- [ ] **D.** `mount | grep root`
