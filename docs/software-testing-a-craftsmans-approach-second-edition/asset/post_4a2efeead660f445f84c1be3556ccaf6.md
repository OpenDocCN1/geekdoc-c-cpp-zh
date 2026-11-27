
```
19. If PINok
20. Then ScreenDriver(2, null) msg 8
21. State = AwaitTrans
22. Else ScreenDriver(4, null) msg 9
23. EndIf
24. State = AwaitCard
25. Case 3: AwaitTrans
26. ManageTransaction msg 10
27. State = CloseSession
28. Case 4: CloseSession
29. If NewTransactionRequest
30. Then State = AwaitTrans
31. Else PrintReceipt msg 11
32. EndIf
33. PostTransactionLocal msg 12
34. CloseSession msg 13
35. ControlCardRoller(eject) msg 14
36. State = AwaitCard
37. End Case (State)
38. End. (Main program SATM)

39. Procedure ValidatePIN(PINok, PAN)
40. GetPINforPAN(PAN, ExpectedPIN) msg 15
41. Try = First
42. Case Try of
43. Case 1: First
44. ScreenDriver(2, null) msg 16
45. GetPIN(EnteredPIN) msg 17
46. If EnteredPIN = ExpectedPIN
47. Then PINok = True
48. Else ScreenDriver(3, null) msg 18
49. Try = Second
50. EndIf
51. Case 2: Second
52. ScreenDriver(2, null) msg 19
53. GetPIN(EnteredPIN) msg 20
54. If EnteredPIN = ExpectedPIN
55. Then PINok = True
56. Else ScreenDriver(3, null) msg 21
57. EndIf
58. Try = Third
59. Case 3: Third
60. ScreenDriver(2, null) msg 22
61. GetPIN(EnteredPIN) msg 23
62. If EnteredPIN = ExpectedPIN
63. Then PINok = True
64. Else ScreenDriver(4, null) msg 24
65. PINok = False
66. EndIf
67. EndCase (Try)
68. End. (Procedure ValidatePIN)

69. Procedure GetPIN(EnteredPIN, CancelHit)
70. Local Data: DigitKeys = {0, 1, 2, 3, 4, 5, 6, 7, 8, 9}
71. CancelHit = False
72. EnteredPIN = null string
73. DigitsRcvd=0
74. Do While NOT(DigitsRcvd=4 OR CancelHit)
75. KeySensor(KeyHit) msg 25
76. If KeyHit IN DigitKeys
77.     Then
78.         EnteredPIN = EnteredPIN + KeyHit
79.         INCREMENT(DigitsRcvd)
80.         If DigitsRcvd = 1
81.             Then ScreenDriver(2, 'X--')    msg 26
82.         EndIf
83.         If DigitsRcvd = 2
84.             Then ScreenDriver(2, 'XX--')    msg 27
85.         EndIf
86.         If DigitsRcvd = 3
87.             Then ScreenDriver(2, 'XXX-')    msg 28
88.         EndIf
89.         If DigitsRcvd = 4
90.             Then ScreenDriver(2, 'XXXX')    msg 29
91.         EndIf
92.     Else
93.         CancelHit = True
94.     EndIf
95. End While
96. End. (Procedure GetPIN)
```

SATM Main contains 16 source nodes. All except node 1 are where a procedure/function call returns control: 1, 6, 7, 9, 11, 12, 15, 19, 21, 23, 27, 30, 32, 34, 35, and 36. SATM Main contains 16 sink nodes. As with the source nodes, most of these are at procedure/function calls: 5, 6, 8, 10, 11, 14, 17, 18, 20, 22, 26, 31, 33, 34, 35, and 38. Notice that when two sequential procedure calls are used, a statement can be both a sink and a source node. Most of the module execution paths in SATM Main are very short; this pattern is due to the high density of messages to other units.

Only one nontrivial module execution path is contained in the first 17 lines of SATM Main: <1, 2, 3, 4>. Procedure calls, such as <5>, <6>, <8>, <10>, <11> and <14> are trivial in the sense that not much happens in SATM Main. Other very short module execution paths are associated with the control structures — for example, <9, 7>, <9, 10>, and <15, 16>.

Here is the MM-Path for a correct PIN entry on the first try. The module execution paths are described by giving the name of the unit followed by the sequence of the statement fragment numbers. Figure 13.11 illustrates the sequential nature of an MM-Path using a UML-style sequence diagram.

```
Main (1, 2, 3, 17, 18)
msg 7 note this skips Case 1 of the main program because that pseudo-code is not given
ValidatePIN (39, 40)
msg 15
GetPINforPAN (no pseudo-code given)
ValidatePIN (41, 42, 43, 44)
msg 16
ScreenDriver (no pseudo-code given)
ValidatePIN (45)
msg 17
GetPIN(69, 70, 71, 72, 73, 74, 75)
msg 25
KeySensor (no pseudo-code given)    'first digit
GetPIN (76, 77, 78, 79, 80, 81)
msg 26
ScreenDriver (no pseudo-code given)
GetPIN (82, 83, 85, 86, 88, 89, 91, 94, 95, 74, 75)
msg 25
KeySensor (no pseudo-code given) 'second digit
GetPIN (76, 77, 78, 79, 80, 82, 83, 84)
msg 27
ScreenDriver (no pseudo-code given)
GetPIN (85, 86, 88, 89, 91, 94, 95, 74, 75)
msg 25
KeySensor (no pseudo-code given) 'third digit
GetPIN (76, 77, 78, 79, 80, 82, 83, 85, 87)
msg 28
ScreenDriver (no pseudo-code given)
GetPIN (88, 89, 91, 94, 95, 74, 75)
msg 25
KeySensor (no pseudo-code given) 'fourth digit
GetPIN (76, 77, 78, 79, 80, 82, 83, 85, 86, 88, 89, 90)
msg 29
ScreenDriver (no pseudo-code given)
GetPIN (91, 94, 95, 74, 96)
ValidatePIN (46, 47, 50, 67, 68)
Main(19)
```

## 13.4.3 MM-Path Complexity

If you compare the MM-Paths in Figures 13.8 and 13.11, it is intuitively clear that the latter is more complex than the former. Their directed graphs are shown together in Figure 13.12. The multiplicity of edges (e.g., between ScreenDriver and GetPIN) preserves the message connections, and the double-headed arrows capture the sending and return of a message (with less clutter). Because these

![](img/7c7320dd48da670d4f4cad64e5051f36_245_0.png)

Figure 13.11 UML sequence diagram of the sample MM-Path.

![](img/7c7320dd48da670d4f4cad64e5051f36_246_0.png)

Figure 13.12 MM-Path directed graphs.

are strongly connected directed graphs, we can “blindly” compute their cyclomatic complexities; recall the formula is:

```
V(G) = e – n + 2p
```

where p is the number of strongly connected regions. For structured procedural code, we will always have p = 1, so the formula reduces to V(G) = e – n + 2. The results, respectively, are V(G) = 3 and V(G) = 20.

This seems reasonable. The second graph is clearly more complex than the first; and if we remove some of the message traffic, say between the GetPIN and KeySensor nodes, both the intuitive and the computed complexity will be reduced. The role of “2p” in the formula is annoying. It acts like an offset because it will always be exactly 2. This suggests simply dropping it. If we were to do this, the simplest MM-Path, in which unit A calls unit B and B returns, would have a complexity of 0. Worse yet, a stand-alone unit would have a negative complexity of -1. Some other possibilities are suggested in the exercises.

## 13.4.4 Pros and Cons

MM-Paths are a hybrid of functional and structural testing. They are functional in the sense that they represent actions with inputs and outputs. As such, all the functional testing techniques are potentially applicable. The structural side comes from how they are identified, particularly the MM-Path graph. The net result is that the cross-check of the functional and structural approaches is consolidated into the constructs for path-based integration testing. We therefore avoid the pitfall of structural testing; and, at the same time, integration testing gains a fairly seamless junction with system testing. Path-based integration testing works equally well for software developed in the traditional waterfall process or with one of the composition-based alternative life cycle models. We will revisit these concepts again in Chapter 18; there we will see that the concepts are equally applicable to object-oriented software testing. The most important advantage of path-based integration

![](img/7c7320dd48da670d4f4cad64e5051f36_247_0.png)

Figure 13.13 Main and first level units.

testing is that it is closely coupled with actual system behavior, instead of the structural motivations of decomposition and call graph-based integration.

The advantages of path-based integration come at a price: more effort is needed to identify the MM-Paths. This effort is probably offset by the elimination of stub and driver development.

## 13.5 Case Study

Our now familiar NextDate is rewritten here as a main program with a functional decomposition into procedures and functions. This “integration version” is a slight extension: there is (limited) added validity checking for months, days, and years. The pseudocode grows from 50 statements to 81. Figures 13.13 and 13.14 show the program graphs of units in the integration version of NextDate. The functional decomposition is shown in Figure 13.15, and the Call Graph is shown in Figure 13.16.

- 1. Main integrationNextDate
  - Type Date
  - Month As Integer
  - Day As Integer
  - Year As Integer
  - EndType
  - Dim today As Date
  - Dim tomorrow As Date
- 2. GetDate(today) 'msg1
- 3. PrintDate(today) 'msg2
- 4. tomorrow = IncrementDate(today) 'msg3
- 5. PrintDate(tomorrow) 'msg4
