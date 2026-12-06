# Q10. Function Scope Leakage

- **Type:** MCQ
- **Status:** Solved
- **Link:** [Scaler](https://www.scaler.com/academy/mentee-dashboard/class/577355/assignment/problems/277441)

## Question

Inside the function `greet_server`, Alex sets `SERVER=$1`. After the function runs, `SERVER` is still visible globally, which causes a bug. How should Alex limit the variable to the function?

## Options

- [ ] **A.** `private SERVER=$1`
- [ ] **B.** `readonly SERVER=$1`
- [ ] **C.** `local SERVER=$1`
- [ ] **D.** `scope SERVER=$1`
