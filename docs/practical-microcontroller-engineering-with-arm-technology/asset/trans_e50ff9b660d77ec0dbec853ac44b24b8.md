

![](img/29c1e26d256d271a32813b5132218e81_404_0.png)

图 6.16. SRAM 的位带映射。

映射。位带基址为 0x22000000，字节偏移为 0xFFFFF，位号为 0。

- 4. 别名字 0x23FFFFFFC 的位[0] 映射到位带字节 0x200FFFFF 的位[7] -> 0x23FFFFFFC = 0x22000000 + (0xFFFFF x 32) + (7 x 4)。在此映射中，位带基址为 0x22000000，字节偏移为 0xFFFFF，位号为 7。

进行此映射计算时需注意以下几点：

  - 执行 bit_number x 4 计算时，乘积应在加到总和之前转换为十六进制数。例如，7 x 4 = 28 的乘积应转换为 0x1C，然后才能加到总和中以得到别名地址。
  - 执行 byte_offset x 32 操作时，首先将 byte_offset 从十六进制数转换为二进制数，然后在此二进制数末尾附加五个 0，这相当于乘以 32。最后将该二进制数转换回十六进制数，并将其加到总和中以得到别名地址。
  - 相关位带别名字上的每个位[0]都有四个字节或 32 位。因此，计算得到的别名字地址是该字的第一个字节的地址。例如，在图 6.16 的第一个映射中，别名字 0x22000000 的位[0] 映射到位带字节 0x20000000 的位[0]。这意味着 0x22000000 是包含在该字中的第一个字节的地址，该字占用四个字节，地址范围从 0x22000000 到 0x22000003。

现在可以使用以下公式轻松确定一些位带别名地址：

```
Bit-band alias = bit-band-base+(byte_offset x 32) + (bit_number x 4)
```

例如，确定位带区域中以下位的位带别名地址：（1）位带区域 0x20000FFD 的位[2]，（2）位带区域 0x20000222 的位[5]，（3）位带区域 0x20007890 的位[3]。

- 1. 位带别名 = 0x20000000 + (0xFFD x 32) + (2 x 4) = 0x2001FFA8。
- 2. 位带别名 = 0x22000000 + (0x2222 x 32) + (5 x 4) = 0x22044454。
- 3. 位带别名 = 0x22000000 + (0x7890 x 32) + (3 x 4) = 0x2201F02C。

基于这些结果，别名字 0x2001FFA8 的位[0] 映射到位带区域 0x20000FFD 的位[2]，别名字 0x22044454 的位[0] 映射到位带区域 0x20002222 的位[5]，别名字 0x2201F02C 的位[0] 映射到位带区域 0x20007890 的位[3]。

## 6.4.4 不同数据大小的位带操作

位带操作不仅限于将位带区域中的每个位映射到位带别名区域中的一个字，还可以将位带区域中的位映射到位带别名区域中的字节和半字。例如，当使用字节或半字访问指令（如 LDRB/STRB 或 LDRH/STRH）来访问位带别名区域时，生成的对位带区域的访问将以字节大小或半字大小进行。

请参阅图 6.16 所示的位映射示例。对于第一个映射，别名字 0x22000000 的位[0] 映射到位带字节 0x20000000 的位[0]。事实上，这可以被视为别名字节 0x22000000 的位[0] 映射到位带区域 0x20000000 的位[0]。你也可以认为，别名半字 0x22000000 ~ 0x22000001 的位[0] 映射到位带区域 0x20000000 的位[0]。

## 6.4.5 C 程序中内置的位带操作

由于位带操作属于 Cortex®-M4 MCU 系统汇编指令中使用的特殊功能，因此任何高级语言（如 C/C++）都无法识别此功能。C/C++ 编译器不知道可以使用两个不同的映射区域（位带区域和位带别名区域）来访问相同的内存空间。此外，编译器无法将位带区域转换为相关的位带别名区域。为了在 C/C++ 中使用位带功能，最简单的方法是分别声明与位带区域和位带别名区域相关的内存地址。

例如，您可以如图 6.17 所示，将 SRAM 位带区域和位带别名区域声明为两个独立的基地址。

第一条声明用于定义从 0x20000000 开始的普通 SRAM 内存地址。数据类型为 volatile 32 位指针。volatile 属性用于通知编译器，该内存地址中的数据值可能会更改，并且每次访问变量时，都会访问内存位置，而不是访问处理器内数据的副本。

第二条到第四条声明定义位带别名地址。前两个赋值用于普通内存操作，但最后两个赋值使用位带别名地址来设置位值。

```
Define SRAM Bit-Band Address
#define MEM_REG0        *((volatile unsigned long *) (0x20000000))  // bit-band region
#define MEM_REG0_BIT0   *((volatile unsigned long *) (0x22000000))  // bit-band alias region
#define MEM_REG0_BIT1   *((volatile unsigned long *) (0x22000004))  // bit-band alias region
#define MEM_REG0_BIT2   *((volatile unsigned long *) (0x22000008))  // bit-band alias region

MEM_REG0 = 0x10;        // access the memory register by normal address
MEM_REG0 = MEM_REG0|0x2;  // set bit without using bit-band feature
MEM_REG0_BIT2 = 0x1;    // set bit using the bit-band feature via bit-band alias address
MEM_REG0_BIT1 = 0x1;    // set bit using the bit-band feature via bit-band alias address
```

### 图 6.17. 在 C 中声明位带和位带别名区域。

您还可以开发一些 C 宏来定义有用的位带相关操作和地址，这使得 C 程序中的位带操作更加容易。例如，图 6.18 中定义的宏用于将位带地址和位号转换为位带别名地址，即第 6.4.1 节所示的转换公式，并访问内存位带区域以设置数据位值。

在图 6.18 中，用于定义 SRAM 位带转换公式的宏是将带有位号的位带区域转换为相关的位带别名地址。SRAM 的位带基地址为 0x22000000。(addr & 0xFFFFF) 用于将输入的位带地址与 0xFFFFF 进行 AND 运算以获取 byte_offset（SRAM 位带区域为 0x20000000~0x2000FFFF）。然后将 byte_offset 左移 5 位（<<5），这相当于将 byte_offset 乘以 32。(bitnum << 2) 是将 bitnum 左移 2 位，这相当于将 bitnum 乘以 4。最后，将所有这些项相加以得到位带别名地址。

最后一条赋值 MEM_ADDR(BIT_BAND(MEM_REG0, 1)) = 0x1; 是将位带别名字 0x22000004 的最低有效位（LSB）设置为 1，这相当于将位带区域 0x20000000 中的位[1] 设置为 1。BIT_BAND(MEM_REG0, 1) 用于获取位带别名地址 0x22000004。MEM_ADDR(addr) 用于定义地址指针。

## 6.5 内存要求和内存属性

TM4C123GH6PM MPU 的内存映射和编程将内存映射分为不同的区域，如图 6.14 和表 6.11 所示。每个区域都有一个

```
Define SRAM Bit-Band Conversion Equation
#define BIT_BAND(addr, bitnum) ((0x22000000 + ((addr) & 0xFFFFF) << 5) + ((bitnum) << 2))

Convert the Address to a Pointer
#define MEM_ADDR(addr)   *((volatile unsigned long *) (addr))

Define SRAM Bit-Band Address
#define MEM_REG0         *((volatile unsigned long *) (0x20000000))    // bit-band region

Data Assignments without and with Bit-Band Operations
MEM_ADDR(MEM_REG0) = 0x18;        // access the memory register by normal address
MEM_ADDR(MEM_REG0) = MEM_ADDR(MEM_REG0) | 0x2;    // set bit without using bit-band feature
MEM_ADDR(BIT_BAND(MEM_REG0, 2)) = 0x1;    // set bit using the bit-band feature via bit-band alias address
MEM_ADDR(BIT_BAND(MEM_REG0, 1)) = 0x1;    // alias address
```

### 图 6.18. 用于转换位带别名和位带操作的 C 宏。

