

0:000> bp 0042d63e

0:000> g
命中断点 1
eax=cccccccc ebx=7ffdf000 ecx=00000000 edx=003330e0 esi=7c9118f1 edi=0012ff6c
eip=0042d63e esp=0012fea0 ebp=0012ff6c iopl=0 nv up ei pl nz na pe nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000 efl=00000206
MemoryPointers!main+0x1e:
0042d63e lea eax,[MemoryPointers!a (004944a8)]

然后我们清空 EAX、EBX 和 ECX 寄存器，以设置易于跟踪的内存布局：

0:000> r eax = 0

0:000> r ebx = 0

0:000> r ecx = 0

0:000> r
eax=00000000 ebx=00000000 ecx=00000000 edx=003330e0 esi=7c9118f1 edi=0012ff6c
eip=0042d63e esp=0012fea0 ebp=0012ff6c iopl=0 nv up ei pl nz na pe nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000 efl=00000206
MemoryPointers!main+0x1e:
0042d63e lea eax,[MemoryPointers!a (004944a8)]

我们检查 a、b、pa 和 pb 变量的值和地址：

0:000> dc MemoryPointers!a l1
004944a8 00000000 ....

0:000> dc MemoryPointers!b l1
004944a4 00000000 ....

0:000> dc MemoryPointers!pa l1
004944a0 00000000 ....

0:000> dc MemoryPointers!pb l1
00493000 004944a4 .DI.

这对应于执行第一条 LEA 指令之前的内存布局，如图 x86.6.6 所示。

![](img/05e7aa1d2978b09bed405ae37ede5062_95_0.png)

图 x86.6.6

我们随后逐步执行代码。寄存器和内存的更改以粗体突出显示。

[来自之前的输出]
eax=004944a8 ebx=00000000 ecx=00000000 edx=003330e0 esi=7c9118f1 edi=0012ff6c
eip=0042d63e esp=0012fea0 ebp=0012ff6c iopl=0         nv up ei pl nz na pe nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000             efl=00000296
MemoryPointers!main+0x1e:
0042d63e lea      eax,[MemoryPointers!a (004944a8)]

0:000> t
eax=004944a8 ebx=00000000 ecx=00000000 edx=003330e0 esi=7c9118f1 edi=0012ff6c
eip=0042d644 esp=0012fea0 ebp=0012ff6c iopl=0 nv up ei pl nz na pe nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000 efl=00000206
MemoryPointers!main+0x24:
0042d644 mov dword ptr [MemoryPointers!pa (004944a0)],eax
ds:0023:004944a0=00000000

0:000> dc MemoryPointers!pa l1
004944a0 004944a8 .DI.

0:000> t
eax=004944a8 ebx=00000000 ecx=00000000 edx=003330e0 esi=7c9118f1 edi=0012ff6c
eip=0042d649 esp=0012fea0 ebp=0012ff6c iopl=0 nv up ei pl nz na pe nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000 efl=00000206
MemoryPointers!main+0x29:
0042d649 mov eax,dword ptr [MemoryPointers!pa (004944a0)]
ds:0023:004944a0={MemoryPointers!a (004944a8)}

0:000> t
eax=004944a8 ebx=00000000 ecx=00000000 edx=003330e0 esi=7c9118f1 edi=0012ff6c
eip=0042d64e esp=0012fea0 ebp=0012ff6c iopl=0 nv up ei pl nz na pe nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000 efl=00000206
MemoryPointers!main+0x2e:
0042d64e mov byte ptr [eax],1

0:000> t
eax=004944a8 ebx=00000000 ecx=00000000 edx=003330e0 esi=7c9118f1 edi=0012ff6c
eip=0042d651 esp=0012fea0 ebp=0012ff6c iopl=0 nv up ei pl nz na pe nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000 efl=00000206
MemoryPointers!main+0x31:
0042d651 mov ebx,dword ptr [MemoryPointers!pb (00493000)]
ds:0023:00493000={MemoryPointers!b (004944a4)}

0:000> dc @eax l1
004944a8 00000001 ....

0:000> dc MemoryPointers!a l1
004944a8 00000001 ....

0:000> t
eax=004944a8 ebx=00000000 ecx=00000000 edx=003330e0 esi=7c9118f1 edi=0012ff6c
eip=0042d657 esp=0012fea0 ebp=0012ff6c iopl=0 nv up ei pl nz na pe nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000 efl=00000206
MemoryPointers!main+0x37:
0042d657 mov byte ptr [ebx],1 ds:0023:004944a4=00

0:000> t
eax=004944a8 ebx=004944a4 ecx=00000000 edx=003330e0 esi=7c9118f1 edi=0012ff6c
eip=0042d65a esp=0012fea0 ebp=0012ff6c iopl=0 nv up ei pl nz na pe nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000 efl=00000206
MemoryPointers!main+0x3a:
0042d65a mov ecx,dword ptr [eax] ds:0023:004944a8=00000001

0:000> dc MemoryPointers!b l1
004944a4 00000001
....

0:000> dc @ebx l1
004944a4 00000001
....

0:000> t
eax=004944a8 ebx=004944a4 ecx=00000001 edx=003330e0 esi=7c9118f1 edi=0012ff6c
eip=0042d65c esp=0012fea0 ebp=0012ff6c iopl=0 nv up ei pl nz na pe nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000 efl=00000206
MemoryPointers!main+0x3c:
0042d65c add ecx,dword ptr [ebx] ds:0023:004944a4=00000001

0:000> t
eax=004944a8 ebx=004944a4 ecx=00000002 edx=003330e0 esi=7c9118f1 edi=0012ff6c
eip=0042d65e esp=0012fea0 ebp=0012ff6c iopl=0 nv up ei pl nz na po nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000 efl=00000202
MemoryPointers!main+0x3e:
0042d65e mov dword ptr [ebx],ecx ds:0023:004944a4=00000001

0:000> t
eax=004944a4 ebx=004944a4 ecx=00000002 edx=003330e0 esi=7c9118f1 edi=0012ff6c
eip=0042d660 esp=0012fea0 ebp=0012ff6c iopl=0 nv up ei pl nz na po nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000 efl=00000202
MemoryPointers!main+0x40:
0042d660 xor eax,eax

0:000> dc MemoryPointers!b l1
004944a4 00000002 ...

0:000> dc @ebx l1
004944a4 00000002

最终内存布局和寄存器如图 x86.6.7 所示。

![](img/05e7aa1d2978b09bed405ae37ede5062_98_0.png)

## 第 x86.7 章：逻辑指令和 EIP

### 指令格式

我们已看到汇编语言指令具有统一格式：

```
Opcode operand
Opcode destination_operand, source_operand
```

操作数可以是寄存器 (reg)、内存引用 (mem) 或某个数字，称为立即数 (imm)。典型的表示法示例：

```
inc mem/reg
dec mem/reg
add mem/reg, reg/imm
add reg, mem/imm
```

以及一些具体的汇编语言示例：

```
inc dword ptr [eax]
dec byte ptr [a]
add byte ptr [eax], 10
add eax, dword ptr [a]
```

### 逻辑移位指令

除了算术指令外，还有所谓的逻辑移位指令，它们只是将位字符串向左或向右移位。

### 向左移位：

```
11111111 -> 11111110 ; shift by 1
11111110 -> 11110000 ; shift by 3
shl mem/reg, imm/reg
shl eax, 1
shl byte ptr [eax], 2
```

### 向右移位：

```
11111111 -> 01111111 ; shift by 1
01111111 -> 00001111 ; shift by 3
shr mem/reg, imm/reg
shr eax, 1
shr byte ptr [eax], 2
```

### 逻辑运算

这里我们回顾您可能早前学过的逻辑运算及相应的真值表。这里将 True 缩写为 T，False 缩写为 F。

### 与（AND）

```
1 and 1 = 1   T and T = T
1 and 0 = 0   T and F = F
0 and 1 = 0   F and T = F
0 and 0 = 0   F and F = F
```

### 或（OR）

```
1 or 1 = 1   T or T = T
1 or 0 = 1   T or F = T
0 or 1 = 1   F or T = T
0 or 0 = 0   F or F = F
```

### 清零内存或寄存器

将零值放入寄存器或内存位置有几种方法：

- 1. 移动一个值：

```
mov dword ptr [a], 0
mov eax, 0
```

- 2. 使用 XOR（异或）逻辑运算：

```
xor eax, eax
```

### 异或（XOR）

```
1 xor 1 = 0   T xor T = F
1 xor 0 = 1   T xor F = T
0 xor 1 = 1   F xor T = T
0 xor 0 = 0   F xor F = F
```

此操作会清除其目标操作数，因为源操作数相同，相同的位会被清除。

### 指令指针

考虑上一章项目中的这两个执行步骤：

```
0:000> t
eax=004944a8 ebx=004944a4 ecx=00000002 edx=003330e0 esi=7c9118f1 edi=0012ff6c
eip=0042d65e esp=0012fea0 ebp=0012ff6c iopl=0 nv up ei pl nz na po nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000 efl=00000202
MemoryPointers!main+0x3e:
0042d65e mov dword ptr [ebx],ecx ds:0023:004944a4=00000001
0:000> t
eax=004944a8 ebx=004944a4 ecx=00000002 edx=003330e0 esi=7c9118f1 edi=0012ff6c
eip=0042d660 esp=0012fea0 ebp=0012ff6c iopl=0 nv up ei pl nz na po nc
cs=001b ss=0023 ds=0023 es=0023 fs=003b gs=0000 efl=00000202
MemoryPointers!main+0x40:
0042d660 xor eax,eax
```

当在地址 0042d65e 处执行 MOV 指令时，另一个 CPU 寄存器 EIP 指向要执行的下一条指令，地址为 0042d660。如图 x86.7.1 所示。

![](img/05e7aa1d2978b09bed405ae37ede5062_103_0.png)

图 x86.7.1

### 注意：代码节

回顾在第 x86.6 章中我们讨论了存放程序数据的 .data 节。程序代码存放在 .text 节中。

!dh WinDbg 命令列出各种程序节及其信息：

```
0:000> !dh MemoryPointers

File Type: EXECUTABLE IMAGE
FILE HEADER VALUES
  14C machine (i386)
    6 number of sections

496F2C7D time date stamp Thu Jan 15 12:30:53 2009

    0 file pointer to symbol table
    0 number of symbols
  E0 size of optional header
  103 characteristics
        Relocations stripped
        Executable
        32 bit word machine

OPTIONAL HEADER VALUES
  10B magic #
    9.0 linker version
  56400 size of code
 16200 size of initialized data
    0 size of uninitialized data
 2BB72 address of entry point
  1000 base of code
---- new ----
00400000 image base
  1000 section alignment
  200 file alignment
    3 subsystem (Windows CUI)
  5.00 operating system version
  0.00 image version
  5.00 subsystem version
 99000 size of image
```

