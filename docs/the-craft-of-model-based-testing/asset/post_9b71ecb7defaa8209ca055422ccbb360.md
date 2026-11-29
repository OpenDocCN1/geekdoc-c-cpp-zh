
## Table 5.4 Marking Sequence for the Petri Net in Figure 5.18

| Marking Sequence | Places: <Inputs e1, e2, e3, e4; Outputs a1, a2, a3, a4, a5, a6; states p1, p2, p3, p4, p5, p6, p7> | Enabled Transitions | Fired Transition |
|---|---|---|---|
| m0 | <Inputs (none); Outputs (none); states p1, p5> | (none) | (none) |
| m1 | <Inputs e1; Outputs (none); states p1, p5> | s1 | s1 |
| m2 | <Inputs (none); Outputs (none); states p2, p5> | s11 | s11 |
| m3 | <Inputs (none); Outputs a2; states p2, p5> | (none) | (none) |
| m4 | <Inputs e3; Outputs a2; states p2, p6> | s12 | s12 |
| m5 | <Inputs (none); Outputs a2, a3; states p2, p6> | (none) | (none) |
| m6 | <Inputs e1; Outputs a5; states p3, p6> | (none) | (none) |
| m7 | <Inputs e1; Outputs a2, a3; states p2, p6> | s2, s11 | s2 |
| m8 | <Inputs (none); Outputs a2, a3, a5; states p3, p6> | (none) | (none) |
| m9 | <Inputs e1; Outputs a2, a3, a5; states p3, p6> | s3 | s3 |
| m10 | <Inputs (none); Outputs a2, a3, a5, a6; states p4, p6> | (none) | (none) |
| m11 | <Inputs e2; Outputs a2, a3, a5, a6; states p4, p6> | s4 | s4 |
| m12 | <Inputs (none); Outputs a2, a3, a5, a6; states p3, p6> | (none) | (none) |
| m13 | <Inputs e3; Outputs a2, a3, a5, a6; states p3, p6> | s8 | s8 |
| m14 | <Inputs (none); Outputs a2, a3, a5, a6; states p3, p7> | (none) | (none) |
| m15 | <Inputs e2; Outputs a2, a3, a5, a6; states p3, p7> | s5 | s5 |
| m16 | <Inputs (none); Outputs a2, a3, a5, a6; states p2, p7> | s13 | s13 |
| m17 | <Inputs (none); Outputs a2, a3, a4, a5, a6; states p2, p7> | s13 | s13 |
| m18 | <Inputs e2; Outputs a2, a3, a4, a5, a6; states p2, p7> | s6, s13 | s6 |
| m19 | <Inputs (none); Outputs a2, a3, a4, a5, a6; states p1, p7> | (none) | (none) |

## 5.4 Deriving Test Cases from a Petri Net

Since finite state machines are a special case of (ordinary) Petri nets, all the observations of Section 4.4 apply here as well. But even ordinary Petri nets offer more support for deriving test cases.

- As with SL/FSMs, paths in a Petri net are candidate test cases.
- The flexibility of markings and input and output arrows gives Petri nets a form of memory, which is impossible in any finite state machine.
- The Petri net primitives express many interesting testing situations (conflict, priority, mutual, and exclusion).
- Marking sequences can represent less obvious situations such as deadlock and livelock.
- Petri nets are easily composed (as in the Windows Wiper example) so Petri nets that represent class level behavior can be composed to support testing at higher levels (e.g., interacting classes).

The biggest limitation of ordinary Petri nets is that they don't explicitly represent events (in fact, this is what led to the definition of Event-Driven Petri Nets). The most a place can represent is that an event has occurred, and this is when the “event place” is marked. A second limitation is that the difference between places that represent events, and those that represent states must be considered to recognize context-sensitive input events. Another problem is that, once an output place is marked, it remains marked, which is both misleading and incorrect. Similarly, if an input event occurs more than once, it must be repeated in the Petri net (e.g., see the treatment of event e1 in Figure 5.18).

## Table 5.5 Use Case Derived from Figure 5.18

| Use Case Name: | Windshield Wiper Controller Execution Table Example |  |
|---|---|---|
| Use Case ID: | WWUC-1 |  |
| Description: | Operator moves through a typical sequence of lever and dial events. (w.p.m. is wiper strokes per minute) |  |
| Preconditions: | 1. Lever position is OFF (p1), Dial position is 1 (p5). |  |
| Event Sequence: | Input Event | System Response |
|  | 1. e1: move lever up one position (p2) | 2. s11: deliver 6 w.p.m. (a2) |
|  | 3. e3: move dial up one position (p6) | 4. s12: deliver 12 w.p.m. (a3) |
|  | 5. e1: move lever up one position (p3) | 6. s3: deliver 30 w.p.m. (a5) |
|  | 7. e1: move lever up one position (p4) | 8. s3: deliver 60 w.p.m. (a6) |
|  | 9. e2: move lever down one position (p3) | 10. s2: deliver 30 w.p.m. (a5) |
|  | 11. e3: move dial up one position (p7) | (no effect on wiper speed) |
|  | 12. e2: move lever down one position (p2) | 13. s13: deliver 20 w.p.m. (a4) |
|  | 14. e2: move lever down one position (p1) | 15. s6: deliver 0 w.p.m. (a1) |
| Postconditions: | 1. Lever position is OFF (p1); Dial position is 3 |  |

As with finite state machines, Petri nets lead directly to test cases. Recall the Use Case and Execution Table (Table 4.4) in Chapter 4. Table 5.5 is the corresponding use case derived from a path in Figure 5.18.

### 5.4.1 The Insurance Premium Problem

Here are the Petri net places and transitions needed to express the Insurance Premium Problem (see Figure 5.19).

| Places |  | Transitions (Actions) |
|---|---|---|
| p1: base rate | p8: 4 <= at fault claims <= 10 | t1: base rate x 1.5 |
| p2: 16 <= age < 25 | p9: age and claims adjusted rate | t2: base rate x 1.0 |
| p3: 25 <= age < 65 | p10: goodStudent = T | t3: base rate x 1.2 |
| p4: age >= 65 | p11: goodStudent = F | t4: add $0 |
| p5: age adjusted rate | p12: nonDrinker = T | t5: add $100 |
| p6: at fault claims = 0 | p13: nonDrinker = F | t6: add $300 |
| p7: 1 <= at fault claims <= 3 | p14: rate accumulation | t7: subtract $50 |
|  |  | t8: subtract $0 |
|  |  | t9: subtract $0 |
|  |  | t10: subtract $75 |

![](img/0096fa764a08ff27c5cf778d518ab893_125_0.png)

Figure 5.19 Insurance Premium Petri net.

Notice that the place pairs p10 and p11, and also p12 and p13, are needed to support the otherwise simple boolean decisions. The fact that the three age ranges, places p2, p3, and p4, are mutually exclusive is expressed by the Petri net conflict with respect to p1 of transitions t1, t2, and t3. A similar comment applies to the claims portion of the calculation. There is a subtlety about place p9 with respect to transitions t7, t8, t9, and t10–p9: it is both an input to and an output of the transitions. This is needed to support marking sequences that add both premium reductions, and the fact that they could be applied in either order. (The order is mandated in the flowchart description.) The Petri net formulation can also support the data flow view of testing. If there is a problem with place p2, for example, it will affect the rest of the calculation. Another example: suppose the final calculation is faulty. Then following the marking sequence that led to the faulty result in reverse order helps determine where the source of the fault is located. This is easy to do manually, but it would take sophisticated MBT tools to do such an analysis automatically.

The two Petri nets in Figure 5.20 show the initial marking sequences for two sample premium calculations—the least and the most expensive. David Harel makes a distinction between transformational and reactive programs [Harel 1988]. The Insurance Premium Problem is an example of a transformational program (all inputs are available before the calculation begins.) The initial marking sequences in Figure 5.20 show this, and also the order of the transitions preserves the correct calculation of order possibilities. The initial marking for the least expensive policy (left Petri net) results in the two possible transition firing sequences: <t2, t4, t7, t9> or <t2, t4, t9, t7> depending on which discount is applied first. The first sequence refers to the case where p3 is true (25 <= age < 65), so transition t2 occurs (base rate x 1.0). Next, the goodStudent deduction (p10) so t7 occurs (subtract $50), followed by the nonDrinker reduction (p12) and transition t9 (subtract $75). The possible reductions are applied to the value that exists at p9; the final total is independent on the order in which reductions may be applied. That is why the seemingly duplicate transitions t8 and t9 (subtract $0) are present in the net (Table 5.6).

![](img/0096fa764a08ff27c5cf778d518ab893_126_0.png)

![](img/0096fa764a08ff27c5cf778d518ab893_126_1.png)

| Execution Step | Marking <p1, p2, p3, p4, p5, p6, p7, p8, p9, p10, p11, p12, p13, p14, p15, p16> | Enabled Transitions | Fired Transition | Calculation Action |
|---|---|---|---|---|
| m0 | p1, p3, p6, p10, p12 | t2 | t2 | base rate x 1.0 |
| m1 | p5, p6, p10, p12 | t4 | t4 | add $0 |
| m2 | p9, p10, p12 | t7, t7 | t7 | subtract $50 |
| m3 | p9, p12, p14 | t9 | t9 | subtract $75 |
| m4 | p14 (marked with 2 tokens) | t10 | t10 | accumulated premium |

### 5.4.2 The Garage Door Controller

The input events, output events, and states from the finite state machine version all must be represented as places in an ordinary Petri net. This will clearly impact MBT test case derivation.

| Input Events | Output Events | States |
|---|---|---|
| p1: Control signal | p5: Start drive motor down | p11: Door up |
| p2: End of down track hit | p6: Start drive motor up | p12: Door down |
| p3: End of up track hit | p7: Stop drive motor | p13: Door stopped going down |
| p4: Laser beam crossed | p8: Reverse motor down to up | p14: Door stopped going up |
|  |  | p15: Door closing |
|  |  | p16: Door opening |
