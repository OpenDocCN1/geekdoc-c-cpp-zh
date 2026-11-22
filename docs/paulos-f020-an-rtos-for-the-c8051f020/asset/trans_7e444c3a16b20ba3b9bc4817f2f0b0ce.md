

编程时，我们可能会产生一种错觉，认为 SFR 是内部内存。这是因为它们可以直接寻址。例如，如果我们想将值 1 写入内部 RAM 位置 50H，将执行以下指令：

```
MOV 50h, #01h
```

同样，如果我们想将字母 'A' 写入其 UART0，我们将把此值写入 SBUF0 SFR，其 SFR 地址为 99H。因此，要将值 'A'（其 ASCII 码为 65 十进制）写入串行端口，将执行以下指令：

```
MOV 99h, #41h or MOV SBUF0, #41h or MOV SBUF0, ‘A’
```

使用这种内存访问方法（称为直接寻址模式）时，任何地址为 00H 到 7FH 的指令都指内部 RAM 内存地址，而任何地址为 80H 到 FFH 的指令都指 SFR 控制寄存器。引用 KEIL uV4 IDE 在线用户手册：

...... Cx51 编译器通过 **sfr**、**sfr16** 和 **sbit** 数据类型提供对 SFR 的访问。SFR 的声明方式与其他 C 变量相同。唯一的区别是指定的类型为 sfr 而非 char 或 int。例如：

```
sfr P0 = 0x80; /* Port-0, address 80h */
sfr P1 = 0x90; /* Port-1, address 90h */
sfr P2 = 0xA0; /* Port-2, address 0A0h */
sfr P3 = 0xB0; /* Port-3, address 0B0h */
```

...... 引用结束。

**P0、P1、P2 和 P3** 是 SFR 名称声明。sfr 变量的名称定义方式与其他 C 变量声明相同。任何符号名称都可用于 sfr 声明。

等号 (=) 后面的地址说明必须是数值常量。不允许带有运算符的表达式。经典 8051 器件支持 SFR 地址范围 0x80-0xFF。

Cx51 编译器是一种‘大端’编译器，因为它将变量的高字节存储在占用最低内存地址的位置。但是，由于 8051 有一些 SFR（例如 TL2 和 TH2）存储在‘小端’格式中，Keil 编译器提供了 **sfr16** 数据类型，以‘小端’风格将两个连续的 8 位 SFR 访问为单个 16 位 SFR。

仅当低字节紧随高字节之后（小端）且低字节可以最后写入而不影响器件功能时，才能使用 sfr16 访问 16 位 SFR。某些器件在设置特定外设时可能要求先写入低字节。低字节用作 sfr16 声明中的地址。例如：

```
sfr16 T2REG = 0xCC; /* comprising the 2 SFRs TL2 at 0CCH, TH2 at 0CDH */
sfr16 RCAP2 = 0xCA; /* RCAP2L at 0CAH, RCAP2H at 0CBh */
```

程序的其他部分，我们可以编写并执行：

```
T2REG = 0x1234; /* resulting in TH2=0x12, TL2=0x34 with TL2 written last */
RCAP2 = 0x5678; /* resulting in RCAP2H=0x56, RCAP2L=0x78 with RCAP2L written last */
```

sbit 类型定义特殊功能寄存器 (SFR) 或位可寻址区域中任何变量内的一个位。它以以下一种方式使用，以 SFR 为例：

```
sbit name = sfr-name ^ bit-position;
sbit name = sfr-address ^ bit-position;
sbit name = sbit-address;
```

![](img/916e12cdc2251a7cd262f5f07fa7bd16_24_0.png)

其中：
- name 是 SFR 位的名称
- sfr-name 是先前定义的 SFR 的名称
- bit-position 是 SFR 中位的位置
- sfr-address 是 SFR 的地址
- sbit-address 是 SFR 位的地址。

### 1.7.1 SFR 地址

C8051F020 是一种灵活的微控制器，拥有大量具有不同操作模式的外设。为了充分利用这种多功能微控制器内置外设的不同模式或使用方式，我们的程序可以通过操作某些特定 SFR 的值来检查和/或更改其操作模式。它们的访问方式就像普通内部 RAM 一样。唯一的区别是，8051 的内部 RAM 位于地址 00H 到 7FH，而 SFR 寄存器存在于地址范围 80H 到 FFH。每个 SFR 都有一个地址（80H 到 FFH）和一个名称。

表 1-3 以表格形式展示了 8051 的 SFR、其名称及其十六进制地址。虽然地址范围从 80H 到 FFH，从而提供 128 个可能地址，但有 6 个位置未使用。此外，从这些空地址读取数据通常会返回一些无意义的随机数据，而向这些地址写入数据则完全没有效果。事实上，这些空闲位置的实际内存单元可能在芯片上并不物理存在。这些空闲位置保留给该系列微控制器未来增强和升级的版本，某些版本（例如 C8051F040）需要的 SFR 多于 128 字节所能容纳的数量。因此，这些版本使用多个 128 字节的 SFR 页，从而需要切换 SFR 页以设置正确的 SFR

| F8 | SFR0CN | PCA0H | PCA0CPH0 | PCA0CPH1 | PCA0CPH2 | PCA0CPH3 | PCA0CPH4 | WDT0CN |
|---|---|---|---|---|---|---|---|---|
| F0 | B | SCON0 | SBUF0 | SADDR0 | TL4 | TH4 | EIP1 | EIP2 |
| E8 | ADC0CN | PCA0L | PCA0CPL0 | PCA0CPL1 | PCA0CPL2 | PCA0CPL3 | PCA0CPL4 | RSTSRC |
| E0 | ACC | XBR0 | XBR1 | XBR2 | PCA4P0 | PCA4P1 | EIE1 | EIE2 |
| D8 | PCA0CN | PCA0MD | PCA0CPM0 | PCA0CPM1 | PCA0CPM2 | PCA0CPM3 | PCA0CPM4 | |
| D0 | PSW | REF0CN | DAC0L | DAC0H | DAC0CN | DAC1L | DAC1H | DAC1CN |
| C8 | T2CON | T4CON | RCAP2L | RCAP2H | TL2 | TH2 | | SMB0CR |
| C0 | SMB0CN | SMB0STA | SMB0DAT | SMB0ADR | ADC0GTL | ADC0GTH | ADC0LTL | ADC0LTH |
| B8 | IP | SADEN0 | AMX0CF | AMX0SL | ADC0CF | P1MDIN | ADC0L | ADC0H |
| B0 | P3 | OSCXCN | OSCICN | | | P04OUT | FLSCL | FLACL |
| A8 | IE | SADDR1 | ADC1CN | ADC1CF | AMX1SL | P3IF | SADEN1 | EMI0CN |
| A0 | P2 | EMI0TC | | EMI0CF | P0MDOUT | P1MDOUT | P2MDOUT | P3MDOUT |
| 98 | SCON0 | SBUF0 | SPI0CFG | SPI0DAT | ADC1 | SPI0CKR | CPT0CN | CPT1CN |
| 90 | P1 | TMR3CN | TMR3RLL | TMR3RLH | TMR3L | TMR3H | P7 | |
| 88 | TCON | TMOD | TL0 | TL1 | TH0 | TH1 | CKCON | PSCTL |
| 80 | P0 | SP | DPL | DPH | P4 | P5 | P6 | PCON |
| | 0(8) | 1(9) | 2(A) | 3(B) | 4(C) | 5(D) | 6(E) | 7(F) |

表 1-3 C8051F020 特殊功能寄存器 (SFR) - 仅限直接寻址

因此，我们应当遵循这样一条规则：任何用户开发的软件都不应向这些未实现的位置写入任何内容，因为它们可能在未来产品中用于启用新功能。SFR 范围（80H 到 FFH）中的所有未实现地址都被视为无效，向这些不存在的寄存器位置写入或读取可能会产生未定义的值或行为。

### 1.7.2 SFR 类型

在本节中，我们将仅提及一些与基本 8051 SFR 有显著差异的特殊 SFR。标准 8051 SFR 仍然可用，并且即使在此器件上也以完全相同的方式工作，关于这些‘旧’ SFR 的详细信息可以在早期的书籍（Debono, 2013a）中找到。

一般来说，如表 1-3 本身所述，一些 SFR 用于控制 8051 某些方面的操作或配置。例如，TCON 和 TMOD 控制定时器，而 SCON0 控制串行端口 (UART0) 操作。

其他 SFR 可以被视为辅助 SFR，因为它们不直接配置 8051，但显然 8051 没有它们无法运行。例如，一旦使用 SCON0 配置了串行端口 UART0，程序就可以使用 SBUF0 寄存器向串行端口读取或写入数据字符或字节。

![](img/916e12cdc2251a7cd262f5f07fa7bd16_26_0.png)

表 1-3 中地址带有星号 (*) 的 SFR 是特殊 SFR，也可以通过位操作（即使用 SETB 和 CLR 指令）访问。其他 SFR 不能使用位操作访问，而必须使用字节操作处理。如我们所见，所有地址能被 8 整除（地址以 0H 或 8H 结尾）的 SFR 都可以使用位操作访问，这意味着它们是位可寻址的。

## 1.8 SFR 描述

如前所述，在 1.7.2 节中，基本 8051 SFR 已在之前的书籍（Debono, 2013a）中全部详细描述，因此此处不再赘述。相反，我们将主要在此处讨论一些特定于 C8051F020 的重要新 SFR。有关所有 SFR（例如涉及 ADC、DAC 等）的完整描述，最好查阅手册/数据手册（Silicon Labs, 2003b）。

### 1.8.1 系统时钟 (OSCXCN, OSCICN) 寄存器

SFR OSCXCN 和 OSCICN 用于选择和配置系统时钟。图 1-3 中列出的 SYSCLK 初始化例程将系统时钟设置为使用 22.1184MHz 晶体作为其时钟源。

```
void SYSCLK_Init (void)
{
    unsigned int i;       // delay counter
    OSCXCN = 0x67;        // start external oscillator with 22.1184MHz crystal
    for (i=0; i < 256; i++);   // wait for oscillator to start
    while ((OSCXCN & 0x80));   // Wait for crystal osc. to settle, not need if in simulator mode
    OSCICN = 0x88;        // select external oscillator as SYSCLK
                          // source and enable missing clock detector
}
```

图 1-3 SYSCLK 初始化例程

请注意

```
while ((OSCXCN & 0x80));
```

是一条延迟指令，等待晶体振荡器稳定。如果在 KEIL IDE 的仿真模式下运行，则不需要等待晶体振荡器稳定，并且在某些情况下，如果仿真未完美模拟振荡器功能，仿真可能会在此行挂起。可以在仿真模式下运行时，通过在 C51 Target 选项卡中定义 SIMULATOR 来有条件地编译，然后使用：

