

![](img/29c1e26d256d271a32813b5132218e81_208_0.png)

## 4.3.4 ARM® Cortex®-M4 指令集分类

如前所述，ARM® Cortex®-M4 汇编语言指令可根据其功能分为 14 组。我们将在以下各节中逐一对所有这些指令进行快速回顾。

### 4.3.4.1 数据移动指令

数据移动操作是任何微控制器编程中最常用的操作之一。在 Cortex-M4 指令集中，数据移动指令包括：

- 1. 将数据从一个寄存器移动到另一个寄存器。
- 2. 在通用寄存器和特殊寄存器之间移动数据。
- 3. 将立即数移动到寄存器中。
- 4. 将数据从寄存器移动到内存空间。
- 5. 将数据从内存空间移动到寄存器。

前三个（1~3）数据移动指令的语法如下：

- • MOV Rd, Operand2
- • MOVS Rd, Operand2
- • MOVT Rd, Operand2
- • MOV Rd, #imm16
- • MOVW Rd, #imm16
- • MRS Rd, Rs
- • MSR Rs, Rt
- • MVN Rd, Operand2
- • MVNS Rd, Operand2

基本上，这些指令的语法为 MOV 目标，源。这些指令的功能是将数据值从源移动到目标寄存器。第二个操作数 Operand2 是一个灵活的操作数，可以是立即数，也可以是带有移位操作的源寄存器。#imm16 是一个半字或 16 位数据。寄存器 Rd 和 Rt 分别表示目标寄存器和源寄存器。Rs 表示一个特殊寄存器。

后缀 S 和 W 用于指示这些指令在执行后会影响标志位。后缀 T 表示将一个 16 位数据项发送到目标寄存器的高 16 位。表 4.4 列出了这些数据移动指令及其功能。

最后两个（4~5）数据移动指令的语法是我们在前面各节中讨论的前 6 种寻址模式指令的语法。表 4.5 列出了这些数据移动指令及其功能。

图 4.6 展示了使用这些数据移动指令的示例。感叹号 ! 表示相关指令的执行会影响标志位 NZVC。如果所有标志位均为 0，则表示相关指令的执行对任何标志位均无影响。

表 4.4. 不带内存访问的数据移动指令。

| 指令 | 功能 | 标志位 |
| :--- | :--- | :--- |
| MOV Rd, Rt | Rd <- Rt | - |
| MOVS Rd, Rt | Rd <- Rt & 更新 APSR 标志位 | N, Z, C |
| MOV Rd, #Offset | Rd <- #Offset | - |
| MOVS Rd, #Offset | Rd <- #Offset & 更新 APSR 标志位 | N, Z, C |
| MOVW Rd, #Imm16 | Rd <- #Imm16 & 更新 APSR 标志位 | N, Z, C |
| MOVT Rd, #Imm16 | Rd 的高 16 位 <- #Imm16 | - |
| MRS Rd, Rs | Rd <- 特殊寄存器 Rs | - |
| MSR Rs, Rt | 特殊寄存器 Rs <- Rt | N, Z, C |
| MVN Rd, Rt | Rd <- Rt 的负值 | N, Z, C |

| 指令 | 功能 | 标志位 |
| :--- | :--- | :--- |
| LDR Rd, [Rn, #Offset] | Rd ← [Rn + #Offset] | --- |
| LDRB Rd, [Rn, #Offset] | Rd ← 将 [Rn + #Offset] 扩展为 32 位 | --- |
| LDRH Rd, [Rn, #Offset] | Rd ← 将 [Rn + #Offset] 扩展为 32 位 | --- |
| LDREX Rd, [Rn, #Offset] | Rd ← [Rn + #Offset] | --- |
| STR Rt, [Rn, #Offset] | [Rn + #Offset] ← Rt | --- |
| STRD Rt, R2, [Rn, #Offset] | [Rn + #Offset] ← Rt, [Rn + #Offset + 4] ← Rt2 | --- |
| LDM Rn! [Reglist] | Reglist ← [Rn + 4 x (n-1)] | --- |
| LDMDB Rn! [Reglist] | Reglist ← [Rn - 4 x n] | --- |
| STM Rn! [Reglist] | [Rn + 4 x (n-1)] ← Reglist | --- |
| STMDB Rn! [Reglist] | [Rn - 4 x n] ← Reglist | --- |

### 4.3.4.2 算术指令

Cortex-M4 处理器提供多种不同的算术运算指令，包括加法、减法、乘法和除法。加法指令组包含带进位的加法，减法指令包括带借位的减法。

ARM® Cortex™-M4 算术指令包括以下常用操作：

- * 加法 (ADD, ADC)
- * 减法 (SUB, SBC)

```
1 MovingDataExample.s
2 ; DEMO PROGRAM TO USE DATA MOVING INSTRUCTIONS
3
4 No Memory Access Modes
5 START: MOV R3, R0 ;R3 = R0 NZVC = 000-
6 MOVS R4, R0 ;R4 = R0 & update APSR NZVC = 000-
7 MOV R0, #0x25 ;R0 = #0x25 NZVC = 000-
8 MRS R6, PRIMASK ;R6 = PRIMASK NZVC = ----
9
10 Immediate Offset Addressing Mode
11 PLOOP: LDR R5, [R0, #0x20] ;R5 = [R0 + 0x20] NZVC = 000-
12 STR R5, [R0, #0x0C] ;[R0 + 0x0C] = R0 NZVC = 000-
13
14 Register Offset Addressing Mode
15 SLOOP: LDR R3, [R0, R2] ;R3 = [R0 + R2] NZVC = 000-
16 STR R5, [R0, R7] ;[R0 + R7] = R5 NZVC = 000-
17 LDREX R0, [R2, #0x10] ;R0 = [R2 + #0x10] NZVC = 000-
18
19 Load & Store Multiple Register Addressing Mode
20 LOOP: LDM R1!, (R3-R5) ;[R3,R4,R5] = [R1+4x(n-1)] NZVC = 000-
21 STM R0, (R1, R6) ;[R0+4x(n-1)] = R1 & R6 NZVC = 000-
22 STMDB R0!, (R5, R8) ;[R0-4x(n)] = R5 & R8 NZVC = 000-
23 LDMIA R1!, (R2, R4, LSL #2) ;[R2, R4 LSL #2] = [R1+4x(n)] NZVC = 000-
24 STMIA R1!, (R2, LSL #1) ;[R1 + R2 x 2] NZVC = 000-
25 LDMDB R7, (R1-R2, R5) ;(R1, R2, R5) ← [R7 - 4 x n] NZVC = 000-
```

图 4.6. 数据移动指令的一些示例代码。

表 4.6. 最常用算术指令的语法。

| 指令 | 功能 | 标志位 |
| :--- | :--- | :--- |
| ADD(S) {Rd}, Rn, Operand2; | Rd <- Rn + Operand2 (如果省略 Rd，则 Rn <- Rn + Operand2) | N, Z, V, C |
| ADD{S} {Rd}, Rn, Imm12; | Rd <- Rn + Imm12 (如果省略 Rd，则 Rn <- Rn + Imm12) | N, Z, V, C |
| ADC(S) {Rd}, Rn, Operand2; | Rd <- Rn + Operand2 + Carry (如果省略 Rd，则 result <- Rn) | N, Z, V, C |
| SUB(S) {Rd}, Rn, Operand2; | Rd <- Rn - Operand2 (如果省略 Rd，则 Rn <- Rn - Operand2) | N, Z, V, C |
| SUB{S} {Rd}, Rn, Imm12; | Rd <- Rn - Imm12 (如果省略 Rd，则 Rn <- Rn - Imm12) | N, Z, V, C |
| SBC(S) {Rd}, Rn, Operand2; | Rd <- Rn - Operand2 - Carry (如果省略 Rd，则 Rn <- Rn - Operand2 - Carry) | N, Z, V, C |
| RSB(S) {Rd}, Rn, Operand2; | Rd <- Operand2 - Rn (如果省略 Rd，则 Rn <- Operand2 - Rn) | N, Z, V, C |
| RSB{S} {Rd}, Rn, Rn; | Rd <- Rn - Rn (如果省略 Rd，则 Rn <- Rn - Rn) | N, Z, V, C |
| MUL(S) {Rd}, Rn, Rm; | Rd <- Rn x Rm (如果省略 Rd，则 Rn <- Rn x Rm) | N, Z, V, C |
| MLA | Rd <- Rn x Rm + Ra | - |
| MLS | Rd <- Ra - Rn x Rm | - |
| SDIV {Rd}, Rn, Rm; | Rd <- Rn / Rm (如果省略 Rd，则 Rn <- Rn/Rm) 有符号除法 | - |
| UDIV {Rd}, Rn, Rm; | Rd <- Rn / Rm (如果省略 Rd，则 Rn <- Rn/Rm) 无符号除法 | - |

- 反向减法 (RSB)
- 乘法 (MUL)
- 除法 (SDIV, UDIV)
- 乘累加 (MLA)
- 乘累减 (MLS)

最常用算术指令的语法和功能如表 4.6 所示。

使用表 4.6 时应注意以下几点：

- S 是一个可选后缀，如果指定了 S，则在该指令执行完成时会更新相关标志位上的条件码。
- Rd 是一个可选的目标寄存器，如果省略该寄存器，则 Rn 将用作目标寄存器。[] 表示其中的变量是可选的。
- Rm 是可用于存储操作数据的任何其他寄存器。
- Imm12 是一个 12 位偏移常量，范围为 0 ~ 4095。
- Operand2 是一个灵活的操作数，可以是寄存器或偏移量。
- 这些算术指令的大部分运行结果会影响标志寄存器中的条件码，例如负 (Negative)、零 (Zero)、溢出 (overflow) 和进位 (Carry) (NZVC) 位。

Cortex-M4 汇编指令集中还提供一些其他加法和减法指令，包括有符号加法、无符号加法、8 位或 16 位加法、有符号减法、无符号减法、8 位和 16 位减法。表 4.7 显示了这些附加算术指令。

图 4.7 展示了使用一些常用算术指令执行加法、减法、乘法和除法操作的示例。

首先定义此示例程序中使用的所有数据项，并保留相关内存空间。然后根据基于将所有数据项分配到不同的寄存器中。

