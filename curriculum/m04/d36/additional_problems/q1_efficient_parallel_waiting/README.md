# Q1. Efficient Parallel Waiting

- **Type:** MCQ
- **Status:** Attempted
- **Link:** [Scaler](https://www.scaler.com/academy/mentee-dashboard/class/577366/homework/problems/277408)

## Question

You are writing a "Batch Processor" that runs 10 jobs but limits concurrency to 2 jobs at a time. Inside your loop, you need a command that pauses ONLY until the next available slot opens up (i.e., when one background job finishes). Which command is used?

## Options

- [ ] **A.** `wait`
- [ ] **B.** `wait -n`
- [ ] **C.** `sleep 1`
- [ ] **D.** `fg %1`
