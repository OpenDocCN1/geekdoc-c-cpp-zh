# Table 5.5 Use Case Derived from Figure 5.18

| Use Case Name: | Windshield Wiper Controller Execution Table Example |
| Use Case ID: | WWUC-1 |
| Description: | Operator moves through a typical sequence of lever and dial events. (w.p.m. is wiper strokes per minute) |
| Preconditions: | 1. Lever position is OFF (p1), Dial position is 1 (p5). |
| Event Sequence: | Input Event | System Response |
| | 1. e1: move lever up one position (p2) | 2. s11: deliver 6 w.p.m. (a2) |
| | 3. e3: move dial up one position (p6) | 4. s12: deliver 12 w.p.m. (a3) |
| | 5. e1: move lever up one position (p3) | 6. s3: deliver 30 w.p.m. (a5) |
| | 7. e1: move lever up one position (p4) | 8. s3: deliver 60 w.p.m. (a6) |
| | 9. e2: move lever down one position (p3) | 10. s2: deliver 30 w.p.m. (a5) |
| | 11. e3: move dial up one position (p7) | (no effect on wiper speed) |
| | 12. e2: move lever down one position (p2) | 13. s13: deliver 20 w.p.m. (a4) |
| | 14. e2: move lever down one position (p1) | 15. s6: deliver 0 w.p.m. (a1) |
| Postconditions: | 1. Lever position is OFF (p1) Dial position is 3 |

As with finite state machines, Petri nets lead directly to test cases. Recall the Use Case and Execution Table (Table 4.4) in Chapter 4. Table 5.5 is the corresponding use case derived from a path in Figure 5.18.

# 5.4.1 The Insurance Premium Problem

Here are the Petri net places and transitions needed to express the Insurance Premium Problem (see Figure 5.19).