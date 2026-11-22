
### 表 4.9. 移位和旋转指令的语法。

| Instruction | Function | Flags |
| :--- | :--- | :--- |
| ASR(S) Rd, Rn, Rs; | Rd <- Rn >> Rs；Rn 右移 Rs 中存储的位数 | N, Z, C |
| ASR(S) Rd, Rn, #n; | Rd <- Rn >> n；Rn 右移 n 位。n 的范围是 1 ~ 32 | N, Z, C |
| ASR(S) Rd, Rn; | Rd <- Rn >> Rn；Rn 右移 Rn 中存储的位数。 | N, Z, C |
| LSL(S) Rd, Rn, Rs; | Rd <- Rn << Rs；Rn 左移 Rs 中存储的位数 | N, Z, C |
| LSL(S) Rd, Rn, #n; | Rd <- Rn << n；Rn 左移 n 位。n 的范围是 0 ~ 31 | N, Z, C |
| LSL(S) Rd, Rn; | Rd <- Rn << Rn；Rn 左移 Rn 中存储的位数 | N, Z, C |
| LSR(S) Rd, Rn, Rs; | Rd <- Rn >> Rs；Rn 右移 Rs 中存储的位数 | N, Z, C |
| LSR(S) Rd, Rn, #n; | Rd <- Rn >> n；Rn 右移 n 位。n 的范围是 1 ~ 32 | N, Z, C |
| LSR(S) Rd, Rn; | Rd <- Rn >> Rn；Rn 右移 Rn 中存储的位数 | N, Z, C |
| ROR(S) Rd, Rn, Rs; | Rd <- Rn 向右旋转 Rs 位 | N, Z, C |
| ROR(S) Rd, Rn, #n; | Rd <- Rn 向右旋转 n 位。n 的范围是 1 ~ 31 | N, Z, C |
| ROR(S) Rd, Rn; | Rd <- Rn 向右旋转 Rn 位 | N, Z, C |
| RRX(S) Rd, Rn; | [C, Rd] = [Rn, C]；Rn 与进位位一起右移 1 位 | N, Z, C |

这些移位和旋转指令的语法和功能如表 4.9 所示。

使用表 4.9 时应注意以下几点：

- S 是可选后缀，如果指定了 S，则在该指令执行完成时会更新相关标志位上的条件码。
- Rd 是用于存储移位结果的目标寄存器。
- Rn 是包含要移位值的任何其他寄存器。
- Rs 是保存要应用于寄存器 Rn 中值的移位长度的寄存器。仅使用最低有效字节，其值范围可为 0~255。
- n 是表示移位长度的常数，其范围取决于指令。
- 这些算术指令中大多数的运行结果会影响标志寄存器中的条件码，例如负（Negative）、零（Zero）和进位（Carry，NZC）位。
- 在所有这些指令中，移位结果都写入目标寄存器 Rd，但寄存器 Rn 的内容保持不变。
- 要使用这些指令的 16 位版本，所有使用的寄存器必须是低寄存器（R0~R7）。RRX 指令在 16 位版本中不可用。
- 对于算术移位和旋转指令，仅提供向右移位指令。原因如下：(1) 逻辑左移（LSL）指令等同于算术左移（ASL）指令，两者执行相同的功能；(2) 向右旋转（ROR）指令可以作为向左旋转（ROL）指令使用，因为向右旋转等同于向左旋转，该旋转是循环或闭环操作。

图 4.9 展示了使用这些移位和旋转指令执行相关操作的功能描述。图 4.10 展示了使用移位和旋转指令执行相关操作的示例。

## 4.3.4.5 数据转换指令

![](img/29c1e26d256d271a32813b5132218e81_216_0.png)

图 4.9. 移位和旋转指令的功能描述。

Cortex-M4 处理器提供一些数据转换和反转指令，帮助用户在程序开发过程中转换和反转某些数据项，以便于编码过程。通常，这些指令使用户能够将 8 位和 16 位数据项转换为有符号或无符号格式的 32 位数据。某些指令提供预旋转功能，以便在数据转换前对数据项进行旋转。对于数据反转指令，这些指令允许用户获取字节、半字或字的反转版本。

ARM® Cortex®-M4 指令包含以下常用的转换和反转操作：

- 有符号字节扩展为字 (SXTB)
- 有符号半字扩展为字 (SXTH)
- 无符号字节扩展为字 (UXTB)
- 无符号半字扩展为字 (UXTH)

```
1 SHIFT ROTATE.s
2 ; DEMO PROGRAM TO USE SHIFT & ROTATE INSTRUCTIONS TO PERFORM SOME OPERATIONS
3
4 Perform Data Assignment Operations
5 MOVS R0, #0x8 ;R0 = 0x08, Set R0 initial value = 0x8
6 MOVS R1, #0x2 ;R1 = 0x2, Set R1 = number of shift bits
7
8 Perform Data Shift & Rotate Operations
9 ASR R2, R0, R1 ;R2 = R0 >> 2 bits (R2 = 0x2 now)
10 ASR R3, R0, R1 ;R3 = R0 >> 2 bits (R3 = 0x2 now)
11 LSL R4, R0, #0x3 ;R4 = R0 << 3 bits (R4 = 0x40 now)
12 LSL R5, R1 ;R5 = R1 << 1 bits (R5 = 0x4 now)
13 LSRS R5, R0, R1 ;R5 = R0 >> 2 bits (R5 = 0x2 now)
14 ROR R0, R1, R1 ;R0 = R1 rotate right by 2-bit (R0 = 0x00000000 now)
15 RRX R0, R0, R1 ;R0 = R0 rotate right with C by 2-bit (R0 = 0x00000000 now)
16 RRX
```

图 4.10. 使用移位和旋转指令的示例。

### 表 4.10. 数据转换和反转指令的语法。

| Instruction | Function | Flags |
|---|---|---|
| SXTB {Rd}, Rn, {ROR #n}; | Rd = Signed_Extend (Rn[7:0]) 扩展为 32 位。对 Rn 执行 ROR #n。如果省略 Rd，则 Rd = Rn | N, Z, C |
| SXTH {Rd}, Rn, {ROR #n}; | Rd = Signed_Extend (Rn[15:0]) 扩展为 32 位。对 Rn 执行 ROR #n。如果省略 Rd，则 Rd = Rn | N, Z, C |
| SXTB16 {Rd}, Rn, {ROR #n}; | Rd[15:0] = Signed_Extend (Rn[7:0])；对 Rn 执行 ROR #n。如果省略 Rd，则 Rd = Rn；Rd[31:16] = Signed_Extend (Rn[23:16]) | N, Z, C |
| UXTB {Rd}, Rn, {ROR #n}; | Rd = Unsigned_Extend (Rn[7:0]) 扩展为 32 位。对 Rn 执行 ROR #n。如果省略 Rd，则 Rd = Rn | N, Z, C |
| UXTH {Rd}, Rn, {ROR #n}; | Rd = Unsigned_Extend (Rn[15:0]) 扩展为 32 位。对 Rn 执行 ROR #n。如果省略 Rd，则 Rd = Rn | N, Z, C |
| UXTB16 {Rd}, Rn, {ROR #n}; | Rd[15:0] = Unsigned_Extend (Rn[7:0])；对 Rn 执行 ROR #n。如果省略 Rd，则 Rd = Rn；Rd[31:16] = Unsigned_Extend (Rn[23:16]) | N, Z, C |
| REV Rd, Rn; | Rd = REV (Rn)。反转字中的字节顺序 | N, Z, C |
| REV16 Rd, Rn; | Rd = REV16 (Rn)。独立反转每个半字中的字节顺序 | N, Z, C |
| REVSH Rd, Rn; | Rd = REVSH (Rn)。反转低半字中的字节顺序并对结果进行符号扩展 | N, Z, C |
| RBIT Rd, Rn; | Rd = RBIT (Rn)。反转 Rn 中 32 位字的比特顺序 | N, Z, C |

- 反转字中的字节 (REV)
- 反转每个半字中的字节 (REV16)
- 反转低半字中的字节并对结果进行符号扩展 (REVSH)
- 反转 32 位字中的比特顺序 (RBIT)

这些移位和旋转指令的语法和功能如表 4.10 所示。使用表 4.10 时应注意以下几点：

- Rd 是可选的目标寄存器。如果省略，则 Rn 替换 Rd 并用作目标寄存器。
- ROR #n 是可选操作，用于在转换 Rn 之前执行 ROR #n 功能。旋转数 n 的可用值为：8、16 和 24，这意味着您可以在转换前将 Rn 向右旋转 8、16 或 24 位。
- SXTB 指令提取 Rn 的最低 8 位值 Rn [7:0]，并将其符号扩展为 32 位值。所谓符号扩展是指，在将 8 位数据扩展为 32 位数据时，复制 8 位数据的 MSB（即 Rn 上的 bit[7]）的位值，并将此值粘贴到高 24 位。例如，如果 Rn = 0x23456789，执行指令 SXTB Rd, Rn 后，Rd = 0xFFFFFF89，因为 Rn 的 MSB bit[7] 为 1。
- SXTH 指令提取 Rn 的低 16 位值 Rn [15:0]，并将其符号扩展为 32 位值。所谓符号扩展是指，在将 16 位数据扩展为 32 位数据时，复制 16 位数据的 MSB（即 Rn 上的 bit[15]）的位值，并将此值粘贴到高 16 位。仍沿用 SXTB 中的上述示例，执行指令 SXTB Rd, Rn 后，Rd = 0x00006789，因为 Rn 上 16 位数据的 MSB bit[15] 为 0（6 → 0110）。
- UXTB 指令提取 Rn 的最低 8 位值 Rn [7:0]，并将其零扩展为 32 位值。所谓零扩展是指，在将 8 位数据扩展为 32 位数据时，将 24 个 0 填入高 24 位。仍沿用 SXTB 中的上述示例，执行指令 UXTB Rd, Rn 后，Rd = 0x00000089，因为即使 Rn 上最低 8 位的 MSB 为 1，Rd 的高 24 位也填入了 24 个 0。
- UXTH 指令提取 Rn 的低 16 位值 Rn [15:0]，并将其零扩展为 32 位值。所谓零扩展是指，在将 16 位数据零扩展为 32 位数据时，将 16 个 0 填入高 16 位。如果仍沿用 SXTB 中的上述示例，则 Rn = 0x23456789。执行 UXTH Rd, Rn 后，Rd = 0x00006789。
