
表 4.7. 其他一些附加算术指令。

| 指令 | 功能 | 标志位 |
| :--- | :--- | :--- |
| SADD8 (Rd, Rn, Rm) | Rd ← Rn + Rm；执行四个 8 位有符号加法 | N, Z, V, C |
| SADD16 (Rd, Rn, Rm) | Rd ← Rn + Rm；执行两个 16 位有符号加法 | N, Z, V, C |
| UADD8 (Rd, Rn, Rm) | Rd ← Rn + Rm；执行四个 8 位无符号加法 | N, Z, V, C |
| UADD16 (Rd, Rn, Rm) | Rd ← Rn + Rm；执行两个 16 位无符号加法 | N, Z, V, C |
| SSUB8 (Rd, Rn, Rm) | Rd ← Rn - Rm；执行四个 8 位有符号整数减法 | N, Z, V, C |
| SSUB16 (Rd, Rn, Rm) | Rd ← Rn - Rm；执行两个 16 位有符号整数减法 | N, Z, V, C |
| USUB8 (Rd, Rn, Rm) | Rd ← Rn - Rm；执行四个 8 位无符号减法 | N, Z, V, C |
| USUB16 (Rd, Rn, Rm) | Rd ← Rn - Rm；执行两个 16 位无符号减法 | N, Z, V, C |

它们被分配到各自的地址。使用相关算术指令执行四种不同的算术运算，例如加法、带进位减法、乘法和除法。运行结果被分配到相关的指定内存空间。

## 4.3.4.3 逻辑指令

ARM® Cortex®-M4 逻辑指令包含以下常用操作：

- AND（按位与操作）
- ORR（按位或操作）

```
ARITHMETIC.s

; DEMO PROGRAM TO USE ARITHMETIC INSTRUCTIONS TO PERFORM SOME OPERATIONS

Define and Reserve Memory Spaces for Source Data
DATA1 DCD 1 ;Reserve 1-word memory space for data source 1
DATA2 DCD 1 ;Reserve 1-word memory space for data source 2
SUM DCD 1 ;Reserve 1-word memory space for sum
DIFF DCD 1 ;Reserve 1-word memory space for difference
PRODUCT DCQ 1 ;Reserve 2-word memory spaces for product
QUOTIENT DCQ 1 ;Reserve 1-word memory spaces for quotient

Perform Data Assignment Operations
LDR R0, =DATA1 ;R0 ← [DATA1], Set R0 = Address of DATA1
LDR R1, =DATA2 ;R1 ← [DATA2], Set R1 = Address of DATA2
LDR R2, =SUM ;R2 ← [SUM], Set R2 = Address of SUM
LDR R3, =DIFF ;R3 ← [DIFF], Set R3 = Address of DIFF
LDR R4, =PRODUCT ;R4 ← [PRODUCT], Set R4 = Address of PRODUCT
LDR R5, =QUOTIENT ;R5 ← [QUOTIENT], Set R5 = Address of QUOTIENT

Perform Data Arithmetic Operations
ADD R0, R0, R1 ;R0 ← R0 + DATA1, Get the SUM
STR R0, [R2] ;SUM ← R0, Save the SUM
SBC R0, R0, R1 ;R0 ← (DATA1 + DATA2) - DATA2, Get the MINUS
STR R0, [R3, #0] ;MINUS ← R0, Save the MINUS
MUL R0, R0, R1 ;R0 ← DATA1 × DATA2, Get the PRODUCT
STR R0, [R4, #0] ;PRODUCT ← R0, Save the PRODUCT
UDIV R0, R0, R1 ;R0 ← [DATA1] / [DATA2], Get the QUOTIENT
STR R0, [R5] ;QUOTIENT ← R0, Save the QUOTIENT
```

图 4.7. 使用一些指令执行算术运算的示例。

表 4.8. 最常用逻辑指令的语法。

| 指令 | 功能 | 标志位 |
|---|---|---|
| AND{S} {Rd}, Rn, Operand2; | Rd <- Rn & Operand2（如果省略 Rd，则 Rn <- Rn & Operand2） | N, Z, C |
| AND{S} {Rd}, Rn, #Immed; | Rd <- Rn & Immed（如果省略 Rd，则 Rn <- Rn & Immed） | N, Z, C |
| ORR{S} {Rd}, Rn, Operand2; | Rd <- Rn \| Operand2（如果省略 Rd，则 Rn <- Rn \| Operand2） | N, Z, C |
| ORR{S} {Rd}, Rn, #Immed; | Rd <- Rn \| Immed（如果省略 Rd，则 Rn <- Rn \| Immed） | N, Z, C |
| ORN{S} {Rd}, Rn, Operand2; | Rd <- Rn \| ~ Operand2（如果省略 Rd，则 Rn <- Rn \| ~ Operand2） | N, Z, C |
| ORN{S} {Rd}, Rn, #Immed; | Rd <- Rn \| ~ Immed（如果省略 Rd，则 Rn <- Rn \| ~ Immed） | N, Z, C |
| EOR{S} {Rd}, Rn, Operand2; | Rd <- Rn ^ Operand2（如果省略 Rd，则 Rn <- Rn ^ Operand2） | N, Z, C |
| EOR{S} {Rd}, Rn, #Immed; | Rd <- Rn ^ Immed（如果省略 Rd，则 Rn <- Rn ^ Immed） | N, Z, C |
| BIC{S} {Rd}, Rn, #Immed; | Rd <- Rn & (~Immed)（如果省略 Rd，则 Rn <- Rn & (~Immed）） | N, Z, C |
| BIC{S} {Rd}, Rn, Rn; | Rd <- Rn & (~Rn)（如果省略 Rd，则 Rn <- Rn & (~Rn）） | N, Z, C |
| BIC{S} {Rd}, Rn, Operand2; | Rd <- Rn & (~Operand2)（如果省略 Rd，则 Rn <- Rn & (~Operand2）） | N, Z, C |

- ORN（按位或非操作）
- EOR（按位异或操作）
- BIC（逻辑与非或位清除操作）

最常用逻辑指令的语法和功能如表 4.8 所示。

使用表 4.8 时应注意以下几点：

- S 是可选后缀，如果指定了 S，则在该指令执行完成时会更新相关标志位上的条件代码。
- Rd 是可选目标寄存器，如果省略该寄存器，则 Rn 将用作目标寄存器。{} 表示其中的变量是可选的。
- Rm 是可用于存储操作数据的任何其他寄存器。
- Immed 是一个 32 位立即常量。
- Operand2 是一个灵活的操作数，可以是寄存器或偏移量。
- 这些算术指令中大多数的运行结果会影响标志寄存器中的条件代码，例如负（Negative）、零（Zero）和进位（Carry，NZC）位。
- AND 指令用于在两个寄存器之间，或在一个寄存器与 Operand2 或立即常量之间执行按位（逐位）与操作。
- ORR 指令用于在两个寄存器之间，或在一个寄存器与 Operand2 或立即常量之间执行按位（逐位）或操作。
- ORN 指令用于在寄存器 Rn 中与 Operand2 值的相应位或立即常量的补码执行按位（逐位）或操作。符号 ~ 表示变量中位的补码或反码。例如，如果 Rn=01110010011010，则 Rn 的补码或反码为：0x0001001110011011。每个位的值都会取其反向值，从 1 变为 0，从 0 变为 1。
- EOR 指令用于在寄存器之间，或在一个寄存器与 Operand2 或立即常量之间执行按位（逐位）异或（⊕）操作。
- BIC 指令用于对 Rn 中的位与 Operand2 值或寄存器中相应位的补码执行按位（逐位）与操作。例如

```
LOGIC.a

; DEMO PROGRAM TO USE LOGIC INSTRUCTIONS TO PERFORM SOME OPERATIONS

Define and Reserve Memory Spaces for Source Data

DATA1    DCD    1    ;Reserve 1-word memory space for data source 1
DATA2    DCD    1    ;Reserve 1-word memory space for data source 2
ANDRESULT DCD    1    ;Reserve 1-word memory space for AND Result
ORESULT  DCD    1    ;Reserve 1-word memory space for ORR Result
NRESULT  DCD    1    ;Reserve 1-word memory space for EOR Result
ERESULT  DCD    1    ;Reserve 1-word memory space for ORN Result
BRESULT  DCD    1    ;Reserve 1-word memory space for BIC Result

Perform Data Assignment Operations

    LDR    R0, =DATA1    ;R0 <- [DATA1] Set R0 = Address of DATA1
    LDR    R1, =DATA2    ;R0 <- [DATA2] Set R1 = Address of DATA2
    LDR    R2, =ANDRESULT    ;R2 <- [ANDRESULT] Set R2 = Address of ANDRESULT
    LDR    R3, =ORESULT    ;R3 <- [ORESULT] Set R3 = Address of ORESULT
    LDR    R4, =NRESULT    ;R4 <- [NRESULT] Set R4 = Address of NRESULT
    LDR    R5, =ERESULT    ;R5 <- [ERESULT] Set R5 = Address of ERESULT
    LDR    R6, =BRESULT    ;R6 <- [BRESULT] Set R6 = Address of BRESULT

Perform Data Logic Operations

    AND    R0, R0, R1    ;R0 <- DATA1 & DATA2, Get the AND Result
    STR    R0, [R2, #0]    ;ANDRESULT <- R0, Save the AND Result
    ORR    R0, R0, R1    ;R0 <- (DATA1 & DATA2) | DATA2, Get the ORR Result
    STR    R0, [R3, #0]    ;ORESULT <- R0, Save the ORR Result
    ORN    R0, R0, R1    ;R0 <- ((DATA1 & DATA2) | DATA2) | ( DATA2), Get the ORN
    STR    R0, [R4, #0]    ;ERESULT <- R0, Save the ORN Result
    EOR    R0, R0, R1    ;R0 <- (R0 @ R1), Get the EOR Result
    STR    R0, [R5, #0]    ;BRESULT <- R0 & ~R1, Get the BIC Result
    BIC    R0, R0, R1    ;R0 <- R0 & ~ (R1), Get the BIC Result
    STR    R0, [R6, #0]    ;BRESULT <- R0, Save the BIC Result
```

如果 Rn =0x1101110001100010，指令 BIC Rn , Rn 将使 Rn =0x00000000，因为 Rn 的补码或 ~Rn =0x0010001100111011，这只是 Rn 中原始值的反码。0 AND 1 必须为 0，这相当于按位清除 Rn。

图 4.8 展示了使用一些常用逻辑指令执行 AND、ORR、EOR、ORN 和 BIC 操作的示例。

接下来，让我们来处理移位和旋转指令。

## 4.3.4.4 移位和旋转指令

Cortex-M4 处理器提供五种不同的移位和旋转操作指令，包括算术右移、逻辑左移、逻辑右移、右旋和带扩展的右旋。

ARM® Cortex®-M4 指令包含以下五个常用操作：

- 算术右移（ASR）
- 逻辑左移（LSL）
- 逻辑右移（LSR）
- 右旋（ROR）
- 带扩展的右旋（RRX）
