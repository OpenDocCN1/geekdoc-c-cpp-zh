+   2.2.3 State Diagrams versus Flowcharts . . . . . . . . . . . . . . . . . . 61
+   2.2.4 Extended State Machines . . . . . . . . . . . . . . . . . . . . . . 63
+   2.2.5 Guard Conditions . . . . . . . . . . . . . . . . . . . . . . . . . 64
+   2.2.6 Events . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 66
+   2.2.7 Actions and Transitions . . . . . . . . . . . . . . . . . . . . . . 67
+   2.2.8 Run-to-Completion Execution Model . . . . . . . . . . . . . . . . . 67

+   2.3 UML Extensions to the Traditional FSM Formalism . . . . . . . . . . . . . 68
+   2.3.1 Reuse of Behavior in Reactive Systems . . . . . . . . . . . . . . . . 69
+   2.3.2 Hierarchically Nested States . . . . . . . . . . . . . . . . . . . . 71
+   2.3.3 Behavioral Inheritance . . . . . . . . . . . . . . . . . . . . . . 71
+   2.3.4 Liskov Substitution Principle for States . . . . . . . . . . . . . . 73
+   2.3.5 Orthogonal Regions . . . . . . . . . . . . . . . . . . . . . . . . 74
+   2.3.6 Entry and Exit Actions . . . . . . . . . . . . . . . . . . . . . . 75
+   2.3.7 Internal Transitions . . . . . . . . . . . . . . . . . . . . . . . 77
+   2.3.8 Transition Execution Sequence . . . . . . . . . . . . . . . . . . . 78
+   2.3.9 Local versus External Transitions . . . . . . . . . . . . . . . . . 81
+   2.3.10 Event Types in the UML . . . . . . . . . . . . . . . . . . . . . . 82
+   2.3.11 Event Deferral . . . . . . . . . . . . . . . . . . . . . . . . . 83
+   2.3.12 Pseudostates . . . . . . . . . . . . . . . . . . . . . . . . . . 83
+   2.3.13 UML Statecharts and Automatic Code Synthesis . . . . . . . . . . . . 85
+   2.3.14 The Limitations of the UML State Diagrams . . . . . . . . . . . . . 86
+   2.3.15 UML State Machine Semantics: An Exhaustive Example . . . . . . . . 87

+   2.4 Designing a UML State Machine . . . . . . . . . . . . . . . . . . . . . . 91
+   2.4.1 Problem Specification . . . . . . . . . . . . . . . . . . . . . . . 91
+   2.4.2 High-Level Design . . . . . . . . . . . . . . . . . . . . . . . . 92
+   2.4.3 Scavenging for Reuse . . . . . . . . . . . . . . . . . . . . . . . 93
+   2.4.4 Elaborating Composite States . . . . . . . . . . . . . . . . . . . 94
+   2.4.5 Refining the Behavior . . . . . . . . . . . . . . . . . . . . . . 95
+   2.4.6 Final Touches . . . . . . . . . . . . . . . . . . . . . . . . . . 96

+   2.5 Summary . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 96

+   Chapter 3: Standard State Machine Implementations . . . . . . . . . . . . . . 101
+   3.1 The Time-Bomb Example . . . . . . . . . . . . . . . . . . . . . . . . 102
+   3.1.1 Executing the Example Code . . . . . . . . . . . . . . . . . . . . 104
+   3.2 A Generic State Machine Interface . . . . . . . . . . . . . . . . . . 105
+   3.2.1 Representing Events . . . . . . . . . . . . . . . . . . . . . . . 106
+   3.3 Nested Switch Statement . . . . . . . . . . . . . . . . . . . . . . 108
+   3.3.1 Example Implementation . . . . . . . . . . . . . . . . . . . . . 108
+   3.3.2 Consequences . . . . . . . . . . . . . . . . . . . . . . . . . . 112
+   3.3.3 Variations of the Technique . . . . . . . . . . . . . . . . . . . 113
+   3.4 State Table . . . . . . . . . . . . . . . . . . . . . . . . . . . . 113
+   3.4.1 Generic State-Table Event Processor . . . . . . . . . . . . . . . 114
+   3.4.2 Application-Specific Code . . . . . . . . . . . . . . . . . . . . 118