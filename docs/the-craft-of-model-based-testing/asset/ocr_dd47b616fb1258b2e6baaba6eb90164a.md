# 16.3.2 Generated Test Cases

Table 16.13 shows the 17 test cases generated for the Garage Door Controller. (The original format of just one test case is shown in Table 16.14.) The expanded test cases in Table 16.13 show the state sequences covered by each test case.

# Table 16.13 Seventeen Test Cases Generated from the Garage Door Controller State Machine Diagram

| Step | Action(s) | Verification Point(s) |
| :--- | :--- | :--- |
| Test case 1: | s1, s5 | |
| 1 | Provide system with input e1: control signal | System performs action a1: start drive motor “down”. |
| Test case 2: | s1, s5, s3 | |
| 1 | Provide system with input e1: control signal | System performs action a1: start drive motor “down”. |
| 2 | Provide system with input e1: control signal | System performs action a3: stop drive motor. |
| Test case 3: | s1, s5, s2 | |
| 1 | Provide system with input e1: control signal | System performs action a: start drive motor “down”. |
| 2 | Provide system with input e2: end of down track hit | System performs action a3: stop drive motor. |
| Test case 4: | s1, s5, s3, s5 | |
| 1 | Provide system with input e1: control signal | System performs action a1: start drive motor “down”. |
| 2 | Provide system with input e1: control signal | System performs action a3: stop drive motor. |
| 3 | Provide system with input e1: control signal | System performs action a1: start drive motor “down”. |
| Test case 5: | s1, s5, s6 | |
| 1 | Provide system with input e1: control signal | System performs action a1: start drive motor “down”. |
| 2 | Provide system with input e4: laser beam crossed | System performs action a4: reverse motor down to up. |