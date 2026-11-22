

- SXTB16 指令从 Rn 提取 bits[7:0] 并符号扩展至 16 位 (Rd[15:0])，并从 Rn 提取 bits [23:16] 并符号扩展至 16 位 (Rd[31:16])。
- UXTB16 指令从 Rn 提取 bits[7:0] 并零扩展至 16 位 (Rd[15:0])，并从 Rn 提取 bits [23:16] 并零扩展至 16 位 (Rd[31:16])。
- REV 指令反转寄存器 Rn 中存储的字的字节顺序。例如，如果 Rn = 0x11223344（为一个字），执行指令 REV Rd, Rn 后，Rd = 0x44332211。仅反转每个字节 11、22、33、44 的顺序，变为：44、33、22、11。
- REV16 指令仅独立反转寄存器 Rn 中每个半字的字节顺序。例如，如果 Rn = 0x12345678，执行指令 REV16 Rd, Rn 后，Rd = 0x34127856。它仅反转每个半字中的两个字节。
- REVSH 指令反转低半字的字节顺序，并将其符号扩展至 32 位。例如，如果 Rn = 0x23456789，执行指令 REVSH Rd, Rn 后，Rd = 0xFFFF8967。首先将 Rn 中的低半字 6789 的字节顺序反转为：8967。然后，由于 Rn 中低半字的 MSB 值（bit[15]）为 1（8 -> 1000），将 16 个 '1' 填入高 16 位，从而将其符号扩展至 32 位字。
- RBIT 指令反转 32 位字中的位顺序。例如，如果 Rn = 0x00000001，执行指令 RBIT Rd, Rn 后，Rd = 0x80000000。

图 4.11 展示了使用这些转换指令执行相关操作的功能描述。

图 4.12 展示了关于这些反转指令的功能描述。图 4.13 展示了使用移位和旋转指令执行相关操作的示例。

## 4.3.4.6 位字段处理指令

Cortex-M4 处理器提供五种不同的位字段操作指令。这些指令用于帮助用户操作和控制寄存器中的单个位或一组位。位字段操作是 Cortex-M4 微控制器中的一项全新技术。ARM® Cortex®-M4 处理器包含以下五种常用的位字段指令：

![](img/29c1e26d256d271a32813b5132218e81_218_0.png)

![](img/29c1e26d256d271a32813b5132218e81_219_0.png)

图 4.12. 关于反转指令的功能描述。

- 位字段清除 (BFC)
- 位字段插入 (BFI)
- 前导零计数 (CLZ)

```
CONVERT_REVERSE.s
; DEMO PROGRAM TO USE CONVERT & REVERSE INSTRUCTIONS TO PERFORM SOME OPERATIONS

Perform Data Assignment Operations
MOVS    R0, #0x12345678      ;R0 = 0x12345678, Set R0 initial value = 0x12345678
MOV     R1, #0x11223344      ;R1 = 0x11223344, Set R1 initial value = 0x11223344

Perform Data Conversion & Reverse Operations
SXTB    R2, R0               ;R2 = Sign extends R0[7:0] to 32-bit
SXTB16  R3, R0               ;R3 = Sign extends R0[15:0] to 32-bit
SXTH    R4, R0               ;R4 = Sign extends R0[15:0] to 32-bit
UXTH    R4, R1, ROR #2       ;Rotate R1 right 2 bits, R4 = Zero extends R1[15:0] to 32-bit
REV     R5, R0               ;R5 = Reverse bytes order in Word for R0
REV16   R6, R0               ;R6 = Reverse bytes order in the lower half-word in R1
REVSH   R7, R0               ;R7 = Reverse byte order in Word for R0 with sign extension
RBIT    R0, R1               ;R0 = Reverse bit order in Word for R1
```

图 4.13. 使用一些反转指令的示例。

| Instruction | Function | Flags |
| :--- | :--- | :--- |
| BFC Rd, #lsb, #width; | 从 Rd 的低位位置 lsb（第 1 位）开始清除 width 位，直到 (lsb + width - 1) 位。Rd 中的其他位保持不变。 | -- |
| BFI Rd, Rn, #lsb, #width; | 用从 Rn 的 bit[0] 开始的 width 位替换 Rd 从低位位置 lsb（第 1 位）开始的 width 位。Rd 中的其他位保持不变。 | -- |
| CLZ Rd, Rn; | 计算 Rn 中前导零的数量并将结果返回到 Rd。如果 Rn 中所有位均为 0，则返回 32。如果 Rn 中 bit [31] 为 1，则返回 0。 | -- |
| SBFX Rd, Rn, #lsb, #width; | Rd ← 从 Rn 提取一个位字段并将其符号扩展至 32 位。 | -- |
| UBFX Rd, Rn, #lsb, #width; | Rd ← 从 Rn 提取一个位字段并将其零扩展至 32 位。 | -- |

- 有符号位字段提取 (SBFX)
- 无符号位字段提取 (UBFX)

这些移位和旋转指令的语法和功能如表 4.11 所示。使用表 4.11 时应注意以下几点：

- Rd 是目标寄存器。
- Rn 是操作数寄存器。
- lsb 是位字段最低有效位的首位或起始位位置。例如，如果 lsb 为 5，width 为 3，则表示 Rd 中的起始位应为 bit [5]，结束位应为 bit [7]（lsb + width - 1 = 5 + 3 - 1 = 7）。该字段中的所有位（bit [5]~bit [7]）均属于所选或目标位字段。lsb 必须在 0 到 31 的范围内，width 必须在 1~32 的范围内。
- BFC 指令用于清除寄存器 Rd 中的一个位字段。所选位字段的范围从 lsb 位开始，到 lsb + width - 1 位结束。有关此指令的更多详细信息，请参阅图 4.14。
- BFI 指令用于用 Rn 中从 bit [0] 开始的一个位字段的内容替换 Rd 中的一个位字段。位字段的范围从 lsb 到 lsb + width - 1。
- CLZ 指令用于计算操作数寄存器 Rn 中值为 1 的第一个位之前的前导零数，并将结果返回目标寄存器 Rd。
- SBFX 指令用于从寄存器 Rn 提取一个位字段，将其符号扩展至 32 位，并将结果写入目标寄存器 Rd。
- UBFX 指令用于从寄存器 Rn 提取一个位字段，将其零扩展至 32 位，并将结果写入目标寄存器 Rd。

1. BFC R4, #8, #12 ; 将 R4 的 bit 8 到 bit 19（12 位）清零。
2. BFI R9, R2, #5, #14 ; 用 R2 的 bit 0 到 bit 13 替换 R9 的 bit 5 到 bit 18（14 位）。

### **BFC R4, #8, #12**

Bit Range = lsb - (lsb + width - 1) = 8 - (8 + 12 - 1) = 8 - 19
Initially R4 = 0x12EFFB78
Finally R4 = 0x12E00078

### **BFI R9, R2, #5, #14**

Bit Range = lsb - (lsb + width - 1) = 5 - (5 + 14 - 1) = 5 - 18
Initially R9 = 0x12EFFB78
Initially R2 = 0xFFA65577
Finally R9 = 0x12EAEEF8

### **SBFX R0, R1, #20, #4**

Bit Range = lsb - (lsb + width - 1) = 20 - (20 + 4 - 1) = 20 - 23
Initially R1 = 0xFFA65577
Sign extends to 32-bit
Finally R0 = 0xFFFFFFFF

### **UBFX R8, R11, #9, #10**

Bit Range = lsb - (lsb + width - 1) = 9 - (9 + 10 - 1) = 9 - 18
Initially R11 = 0xFFA65577
Zero extends to 32-bit
Finally R8 = 0x0000032A

图 4.14. 四个位字段指令的示意图。

3. SBFX R0, R1, #20, #4 ; 从 R1 提取 bit 20 到 bit 23（4 位）并符号扩展至 32 位，然后将结果写入 R0。
4. UBFX R8, R11, #9, #10 ; 从 R11 提取 bit 9 到 bit 18（10 位）并零扩展至 32 位，然后将结果写入 R8。

从上述示例可以发现，位字段的范围始终从 bit lsb 开始，到 bit lsb + width - 1 结束。之所以减 1，是因为最低有效位从 0 开始，而不是 1。图 4.14 展示了这四条指令的执行过程。

## 4.3.4.7 比较和测试指令

Cortex-M4 处理器提供一些比较和位测试指令。这些指令用于帮助用户在寄存器之间以及寄存器与立即数之间进行比较。比较结果用于更新标志位中的条件码，但结果不会保留。位测试指令用于执行逐位检查。

ARM® Cortex®-M4 处理器包含以下两条比较指令和两条位测试指令：

- 比较 (CMP)
- 比较负数 (CMN)
- 按位与测试 (TST)
- 按位异或测试 (TEQ)

这些比较和位测试指令的语法和功能如表 4.12 所示。使用表 4.12 时应注意以下几点：

- Rn 是操作数寄存器。
- Operand2 是灵活操作数，可以是寄存器或立即常数。
- CMP 指令用 Rn 中的值减去 Operand2 的值。这与 SUBS 指令相同，只是结果被丢弃。
- CMN 指令通过将 Operand2 的值加到 Rn 中的值来将负数与 Rn 进行比较。这与 ADDS 指令相同，只是结果被丢弃。如果此加法结果为负，则标志位 N 设置为 1。
- TST 指令对 Rn 的值和 Operand2 的值执行按位与操作。这与 ANDS 指令相同，只是它丢弃结果。

表 4.12. 比较和位测试指令的语法。

| Instruction | Function | Flags |
|---|---|---|
| CMP Rn, Operand2; | 比较 Rn 中的值与 Operand2。它们根据结果更新条件标志，但不将结果写入 Rn。 | N, Z, C, V |
| CMN Rn, Operand2; | 通过将 Operand2 的值加到 Rn 中的值来比较 Rn 中的值与 Operand2。结果更新标志位但不写入 Rn。 | N, Z, C, V |
| TST Rn, Operand2; | 对 Rn 中的值和 Operand2 的值执行按位与操作。结果不写入 Rn。 | N, Z, C, V |
| TEQ Rn, Operand2; | 对 Rn 中的值和 Operand2 的值执行按位异或操作。结果不写入 Rn。 | N, Z, C, V |

