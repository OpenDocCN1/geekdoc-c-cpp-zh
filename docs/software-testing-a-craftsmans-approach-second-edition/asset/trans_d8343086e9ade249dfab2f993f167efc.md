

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

SATM Main 包含 16 个源节点。除节点 1 外，其余都是过程/函数调用返回控制的位置：1, 6, 7, 9, 11, 12, 15, 19, 21, 23, 27, 30, 32, 34, 35, 和 36。SATM Main 包含 16 个汇节点。与源节点类似，其中大多数位于过程/函数调用处：5, 6, 8, 10, 11, 14, 17, 18, 20, 22, 26, 31, 33, 34, 35, 和 38。请注意，当使用两个顺序过程调用时，一条语句既可以是汇节点也可以是源节点。SATM Main 中的大多数模块执行路径都非常短；这种模式是由于向其他单元发送的消息密度很高造成的。

SATM Main 前 17 行中只包含一个非平凡的模块执行路径：<1, 2, 3, 4>。过程调用，例如 <5>、<6>、<8>、<10>、<11> 和 <14> 是平凡的，因为在 SATM Main 中几乎没有发生什么。其他非常短的模块执行路径与控制结构相关——例如，<9, 7>、<9, 10> 和 <15, 16>。

以下是第一次尝试正确输入 PIN 的 MM-Path。模块执行路径通过给出单元名称后跟语句片段编号序列来描述。图 13.11 使用 UML 风格的序列图说明了 MM-Path 的顺序性。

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

## 13.4.3 MM-Path 复杂度

如果比较图 13.8 和 13.11 中的 MM-Path，直观上可以看出后者比前者更复杂。它们的有向图在图 13.12 中一起展示。边的重数（例如，ScreenDriver 和 GetPIN 之间）保留了消息连接，双向箭头捕获消息的发送和返回（更不杂乱）。因为这些

![](img/7c7320dd48da670d4f4cad64e5051f36_245_0.png)

图 13.11 示例 MM-Path 的 UML 序列图。

![](img/7c7320dd48da670d4f4cad64e5051f36_246_0.png)

图 13.12 MM-Path 有向图。

![](img/7c7320dd48da670d4f4cad64e5051f36_247_0.png)

是强连通有向图，我们可以“盲目”地计算它们的圈复杂度；回顾公式是：

```
V(G) = e – n + 2p
```

其中 p 是强连通区域的数量。对于结构化过程代码，我们总是有 p = 1，因此公式简化为 V(G) = e – n + 2。结果分别为 V(G) = 3 和 V(G) = 20。

这似乎是合理的。第二个图明显比第一个更复杂；如果我们删除一些消息流量，例如 GetPIN 和 KeySensor 节点之间的流量，直观和计算出的复杂度都会降低。公式中“2p”的作用令人恼火。它像一个偏移量，因为它总是恰好为 2。这暗示直接丢弃它。如果我们这样做，最简单的 MM-Path（单元 A 调用单元 B 且 B 返回）的复杂度将为 0。更糟糕的是，独立单元的复杂度将为 -1。练习中提出了一些其他可能性。

## 13.4.4 优缺点

MM-Path 是功能测试和结构测试的混合体。它们在功能方面体现为具有输入和输出的操作。因此，所有功能测试技术都可能适用。结构方面来自它们的识别方式，特别是 MM-Path 图。净结果是，功能和结构方法的交叉检查被整合到基于路径的集成测试构造中。因此，我们避免了结构测试的陷阱；同时，集成测试与系统测试之间获得了相当无缝的衔接。基于路径的集成测试对传统瀑布流程开发的软件或基于组件的替代生命周期模型开发的软件同样有效。我们将在第 18 章再次回顾这些概念；在那里我们将看到这些概念同样适用于面向对象软件测试。基于路径的集成测试最重要的优势是

图 13.13 主程序和第一层单元。

测试是它与实际系统行为紧密耦合，而不是基于分解和调用图的集成的结构动机。

基于路径的集成的优势是有代价的：识别 MM-Path 需要更多的努力。这种努力可能通过消除桩和驱动程序开发来抵消。

## 13.5 案例研究

我们现在熟悉的 NextDate 此处重写为一个主程序，并进行功能分解为过程和函数。这个“集成版本”是一个轻微扩展：对月、日和年添加了（有限的）有效性检查。伪代码从 50 条语句增长到 81 条。图 13.13 和 13.14 显示了 NextDate 集成版本中单元的程序图。功能分解在图 13.15 中显示，调用图在图 13.16 中显示。

- 1. 主程序 integrationNextDate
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

