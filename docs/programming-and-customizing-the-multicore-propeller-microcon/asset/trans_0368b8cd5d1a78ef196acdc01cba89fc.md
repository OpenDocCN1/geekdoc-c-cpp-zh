

- ADDSX 将两个有符号值加上 C
- SUB 减去两个无符号值
- SUBABS 从另一个值中减去一个绝对值
- SUBS 减去两个有符号值
- SUBX 从另一个无符号值中减去无符号值加 C
- SUBSX 从另一个有符号值中减去有符号值加 C
- SUMC 将有符号值与受 C 影响符号的另一个值相加
- SUMNC 将有符号值与受 !C 影响符号的另一个值相加
- SUMZ 将有符号值与受 Z 影响符号的另一个值相加
- SUMNZ 将有符号值与受 !Z 影响符号的另一个值相加
- MUL <保留供将来使用>
- MULS <保留供将来使用>
- AND 按位与两个值
- ANDN 按位与一个值与另一个值的非
- OR 按位或两个值
- XOR 按位异或两个值
- ONES <保留供将来使用>
- ENC <保留供将来使用>
- RCL 将 C 按指定位数左旋入值
- RCR 将 C 按指定位数右旋入值
- REV 反转值的最低有效位并零扩展
- ROL 将值按指定位数左旋
- ROR 将值按指定位数右旋
- SHL 将值按指定位数左移
- SHR 将值按指定位数右移
- SAR 将值按指定位数算术右移
- CMP 比较两个无符号值
- CMPS 比较两个有符号值
- CMPX 比较两个无符号值加 C
- CMPSX 比较两个有符号值加 C

- CMPSUB 比较无符号值，若第二个较小或相等则减去第二个
- TEST 按位与两个值仅影响标志
- TESTN 按位与一个值与另一个值的非仅影响标志
- MOV 将寄存器设置为一个值
- MOVS 将寄存器的源字段设置为一个值
- MOVD 将寄存器的目标字段设置为一个值
- MOVI 将寄存器的指令字段设置为一个值
- MUXC 将值的离散位设置为 C 的状态
- MUXNC 将值的离散位设置为 !C 的状态
- MUXZ 将值的离散位设置为 Z 的状态
- MUXNZ 将值的离散位设置为 !Z 的状态
- HUBOP 执行集线器操作
- NOP 无操作，仅流逝四个周期

## CONSTANTS

注意：请参阅上文 Spin 语言参考部分中的常量。

- TRUE* 逻辑真：-1 ($FFFFFFF)
- FALSE* 逻辑假：0 ($00000000)
- POSx* 最大正整数：2,147,483,647 ($7FFFFFFF)
- NEGx* 最大负整数：-2,147,483,648 ($80000000)
- PI* PI 的浮点值：-3.141593 ($40490FDB)

## REGISTERS

- DIRA* 32 位端口 A 的方向寄存器
- DIRB* 32 位端口 B 的方向寄存器（未来使用）
- INA* 32 位端口 A 的输入寄存器（只读）
- INB* 32 位端口 B 的输入寄存器（只读）（未来使用）
- OUTA* 32 位端口 A 的输出寄存器
- OUTB* 32 位端口 B 的输出寄存器（未来使用）
- CNT* 32 位系统计数器寄存器（只读）
- CTRA* 计数器 A 控制寄存器
- CTRB: 计数器 B 控制寄存器
- FRQA: 计数器 A 频率寄存器
- FRQB: 计数器 B 频率寄存器
- PHSA: 计数器 A 锁相环 (PLL) 寄存器
- PHSB: 计数器 B 锁相环 (PLL) 寄存器
- VCFG: 视频配置寄存器
- VSCL: 视频缩放寄存器
- PAR: Cog 启动参数寄存器（只读）

## UNARY OPERATORS

注意：所示所有运算符均为常量表达式运算符。

- + 正数（+X）加法的一元形式
- - 取负（-X）；减法的一元形式
- ^^ 平方根
- || 绝对值
- |< 将值（0–31）解码为单高位长整型
- >| 将长整型编码为值（0–32）以高位优先
- ! 按位：非
- @ 符号地址

## BINARY OPERATORS

注意：所示所有运算符均为常量表达式运算符。

- + 加
- - 减
- * 相乘并返回低 32 位（有符号）
- ** 相乘并返回高 32 位（有符号）
- / 相除并返回商（有符号）
- // 相除并返回余数（有符号）
- #> 限制最小值（有符号）
- <# 限制最大值（有符号）
- ~> 算术右移
- << 按位：左移
- >> 按位：右移
- <- 按位：左旋
- -> 按位：右旋
- >< 按位：反转
- & 按位：与
- | 按位：或
- ^ 按位：异或
- AND 布尔：与（将非 0 提升为 -1）
- OR 布尔：或（将非 0 提升为 -1）
- == 布尔：是否相等
- <> 布尔：是否不相等
- < 布尔：是否小于（有符号）
- > 布尔：是否大于（有符号）
- <= 布尔：是否等于或小于（有符号）
- >= 布尔：是否等于或大于（有符号）

## SYNTAX SYMBOLS

- % 二进制数指示符，如 %1010
- zZ 四进制数指示符，如 z%2130
- s 汇编在此指示符
- " 字符串指示符，如 "Hello"
- _ 常量值中的分组分隔符，或符号中的下划线
- # 汇编字面量指示符
- : 汇编本地标签指示符
- , 声明数据中的列表分隔符
- ; 代码注释指示符
- .. 文档注释指示符
- { } 行内/多行代码注释指示符
- ({ }) 行内/多行文档注释指示符

## Reserved Word List

这些词始终保留，无论是使用 Spin 还是 Propeller 汇编进行编程。

| _CLKFREQ* | CONSTANT* | IF_NC_AND_NZ* | MIN* | PLL4X* | SUBSX* |
| --- | --- | --- | --- | --- | --- |
| _CLKMODE* | CTRD# | IF_NC_AND_Z* | MINS* | PLL8X* | SUBX* |
| _FREE* | CTRB* | IF_NC_OR_NZ* | MOVA* | PLL16X* | SUMC* |
| _STACK* | DAT* | IF_NC_OR_Z* | MOVD* | POSX* | SUMNC* |
| _XINFREQ* | DIR# | IF_NE* | MOVI* | PRI* | SUMZ* |
| ABORT* | DIRB# | IF_NEVER* | MOVS* | PUB* | SUMZ* |
| ABS* | DJNZ* | IF_NZ* | MUL# | QUIT* | TEST* |
| ABSNEG* | ELSE* | IF_NZ_AND_C* | MULS# | RCFAST* | TESTN* |
| ADD* | ELSEIF* | IF_NZ_AND_NC* | MUXC* | RCL* | TJNZ* |
| ADDABS* | ELSEIFNOT* | IF_NZ_OR_C* | MUXNC* | RCR* | TJZ* |
| ADDS* | ENC* | IF_NZ_OR_NC* | MUXNZ* | RCSLOW* | TO# |
| ADDSXA* | FALSE# | IF_Z# | MUXZ* | RDBYTE* | TRUE# |
| ADDX* | FILE* | IF_Z_AND_C* | NEG* | RDLONG* | TRUNC* |
| AND# | FIT* | IF_Z_AND_NC* | NEGCA* | RDLONG* | UNTIL* |
| ANDN* | FLOAT# | IF_Z_EQ_C* | NEGNC* | REBOOT* | VAR# |
| BYTE# | FROM# | IF_Z_NE_C* | NEGNZ* | REPEAT* | VCFG# |
| BYTEFILL# | FRQD# | IF_Z_OR_C* | NEGX* | RES# | VSCL# |
| BYTEMOVE# | FRQB# | IF_Z_OR_NC* | NEGZ* | RESULT# | WAITCNT# |
| CALL# | HUBOP# | INA# | NEXT# | RET# | WAITPEQ# |
| CASE# | IF# | INB# | NOP# | RETURN# | WAITPNE# |
| CHIPVER# | IFNOT# | JMP# | NOTS# | REV# | WAITVID# |
| CLKFREQ# | IF_A# | JMPRET# | NR# | ROL# | WC# |
| CLKMODE# | IF_AE# | LOCKCLR# | OBJ# | ROR# | WHILE# |
| CLKSET# | IF_ALWAYS# | LOCKNEW# | ONES# | ROUND# | WORD# |
| CMP# | IF_B# | LOCKRET# | OR# | SAR# | WORDFILL# |
| CMPS# | IF_BE# | LOCKSET# | ORG# | SHL# | WORDMOVE# |
| CMPSUB# | IF_C# | LONG# | OTHER# | SHR# | WR# |
| CMPSX# | IF_C_AND_NZ# | LONGFILL# | OUTA# | SPR# | WRBYTE# |
| CMPX# | IF_C_AND_Z# | LONGMOVE# | OUTB# | STEP# | WRLONG# |
| CNT^d | IF_C_EQ_Z^a | LOOKDOWN^a | PAR^d | STRCOMP^a | WRWORD^a |
| COGID^d | IF_C_NE_Z^a | LOOKDOWNZ^a | PHSB^d | STRING^a | XINPUT^a |
| COGINIT^d | IF_C_OR_NZ^a | LOOKUP^a | PHSB^d | STRSIZE^a | XOR^a |
| COGNEW^a | IF_C_OR_Z^a | LOOKUPZ^a | PI^d | SUB^ | XTAL1^a |
| COGSTOP^d | IF_E^ | MRX^ | PLL1X^ | SUBABS^ | XTAL2^a |
| CON^ | IF_NC^ | MRX^ | PLL2X^ | SUBS^ | XTAL3^a |
| | | | | | |

a = 汇编元素；s = Spin 元素；d = 双重（两种语言均可用）；# = 保留供将来使用

## UNIT ABBREVIATIONS

### 计算机内存

| 字节 | 8 位 |
| --- | --- |
| 字 | 2 字节，16 位 |
| 长字 | 2 字，4 字节，32 位 |
| Kb | 千比特，1024 位 |
| KB | 千字节，1024 字节 |
| K 字节 | 千字节，1024 字节 |
| K 字 | 1024 字 |
| K 长字 | 1024 长字 |
| MB | 兆字节，1024 KB |
| GB | 吉字节，1024 MB |

### 速率

| bps | 每秒位数 |
| --- | --- |
| kbps | 每秒千比特（1,000 位） |
| Mbps | 每秒兆比特（1,000,000 位） |
| cps | 每秒周期数 |
| fps | 每秒帧数 |

