# Table 15.2 Garage Door Controller Events and States

| Input Events | Output Events (Actions) | States |
|---|---|---|
| e1: Control signal | a1: Start drive motor down | s1: Door up |
| e2: End of down track hit | a2: Start drive motor up | s2: Door down |
| e3: End of up track hit | a3: Stop drive motor | s3: Door stopped going down |
| e4: Laser beam crossed | a4: Reverse motor down to up | s4: Door stopped going up |
| | | s5: Door closing |
| | | s6: Door opening |

![](bbox=[0.12, 0.405, 0.88, 0.735])

# Figure 15.4 Garage Controller FSM in TestOptimal IDE.

produces the necessary coverage reports. Table 15.4 is the test coverage report for the test case in Table 15.3.
It is possible to run the model with different sequencers to produce test cases that achieve different test coverage. The Optimal sequencer produces the sequence (shortest test steps) with minimum number of test steps while