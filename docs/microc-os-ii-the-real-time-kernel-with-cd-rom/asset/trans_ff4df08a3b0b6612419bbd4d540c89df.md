

## PC_GetDateTime()

```
void PC_GetDateTime(char *s)
```

PC_GetDateTime() 用于从 PC 的实时时钟芯片获取当前日期和时间，并将此信息以可容纳至少 21 个字符的 ASCII 字符串形式返回。

### Arguments

s 是存放 ASCII 字符串的存储区域的指针。ASCII 字符串的格式为 "YYYY-MM-DD HH:MM:SS"，需要 21 字节的存储空间（请注意，日期和时间之间有两个空格）。

### Returned Values

无

### Notes/Warnings

无

### Example

```
/* void Task (void *pdata)
{
   char s[80];
   .
   .
   for (;;) {
   .
   .
   PC_GetDateTime(&s[0]);
   PC_DispStr(0, 24, s, DISP_FGND_WHITE);
   .
   .
   }
}
```

## PC_GetKey()

```
BOOLEAN PC_GetKey(INT16S *key)
```

PC_GetKey() 用于检查 PC 键盘上是否有按键按下，如果有，则获取按键的值。您通常会不时调用此函数（即轮询键盘）以查看是否有按键按下。请注意，PC 实际上是通过 ISR 获取按键并缓冲按键。PC 最多可缓冲 10 个按键。

### Arguments

key 是存储按键值的位置的指针。如果没有按键按下，该值包含 0x0000。

### Returned Values

如果有按键按下，则返回 TRUE，否则返回 FALSE。

### Notes/Warnings

无

### Example

```
void Task (void *pdata)
{
    INT16S  key;
    BOOLEAN avail;

    .
    .
    .
    for (;;) {
        .
        .
        .
        avail = PC_GetKey(&key);
        if (avail == TRUE) {
            /* Process key pressed */
        }
        .
        .
    }
}
```

## PC_SetTickRate()

```
void PC_SetTickRate(INT16U freq)
```

PC_SetTickRate() 用于将 PC 的时钟频率从标准的 18.20648Hz 更改为更快的频率。200Hz 的时钟频率是 18.20648Hz 的倍数（倍数为 11）。

### Arguments

- freq 是所需的时钟频率。

### Returned Values

无

### Notes/Warnings

- 1. 只能将时钟频率设置为高于 18.20648Hz。
- 2. 频率越高，对 CPU 造成的开销越大。

### Example

```
void Task (void *pdata)
{
    .
    .
    .
    OS_ENTER_CRITICAL();
    PC_VectSet(0x08, OSTickISR);
    PC_SetTickRate(400);      /* Reprogram PC's tick rate to 400 Hz */
    OS_EXIT_CRITICAL();
    .
    .
    .
    for (;;) {
        .
        .
        .
    }
}
```

## PC_VectGet()

```
void *PC_VectGet(INT8U vect)
```

PC_VectGet() 用于获取由中断向量号指定的中断处理程序的地址。80x86 处理器最多支持 256 个中断/异常处理程序。

### Arguments

vect 是中断向量号，介于 0 到 255 之间的数字。

### Returned Values

指定中断向量号的当前中断/异常处理程序的地址。

### Notes/Warnings

- 1. 向量号 0 对应复位处理程序。
- 2. 假设 80x86 代码使用大模型选项编译，因此返回的所有指针均为远指针。
- 3. 假设 80x86 运行在实模式下。

### Example

```
void Task (void *pdata)
{
    void (*p_tick_isr)(void);

    .
    .
    .

    p_tick_isr = PC_VectGet(0x08);   /* Get tick handler address */

    .
    .
    .

    for (;;) {
        .
        .
    }
}
```

## PC_VectSet()

```
void PC_VectSet(INT8U vect, void (*pisr)(void))
```

PC_VectSet() 用于设置中断向量表位置的内容。80x86 处理器最多支持 256 个中断/异常处理程序。

### Arguments

- vect 是中断向量号，介于 0 到 255 之间的数字。
- pisr 是中断/异常处理程序的地址。

### Returned Values

无

### Notes/Warnings

- 1. 设置中断向量时应小心。某些中断向量由操作系统（DOS 和/或 µC/OS-II）使用。
- 2. 假设 80x86 代码使用大模型选项编译，因此返回的所有指针均为远指针。

### Example

```
void InterruptHandler (void)
{
}

void Task (void *pdata)
{
    .
    .
    PC_VectSet(64, InterruptHandler);
    .
    .
    for (;;) {
        .
        .
    }
}
```

## 18.05 Bibliography

Chappell, Geoff
DOS Internals
Reading, Massachusetts
Addison-Wesley, 1994
ISBN 0-201-60835-9

Tischer, Michael
PC Internals, System Programming 5th Edition
Grand Rapids, Michigan
Abacus, 1995
ISBN 1-55755-282-7

Villani, Pat
FreeDOS Kernel
Lawrence, Kansas
CMP Books, 1996
ISBN 0-87930-436-7

## C Coding Conventions

应在项目早期建立规范。这些规范对于在整个项目中保持一致性是必要的。采用规范可以提高生产率并简化项目维护。

用 C 语言（或任何其他语言）编写程序的方式有很多种。只要你努力实现以下目标，你使用的风格就和其他风格一样好：

- 可移植性
- 一致性
- 整洁性
- 易于维护
- 易于理解
- 简单性

无论您使用哪种风格，我都强调它应该在您的所有项目中始终如一地采用。我还建议在大型项目中由所有团队成员采用单一风格。为此，我建议为您的组织正式制定一份 C 编程风格文档。采用通用的编码风格可以减少代码维护的麻烦和成本。采用通用风格有助于避免代码重写。本节描述了我使用的 C 编程风格。此处介绍的编程风格的主要重点是使源代码易于跟随和维护。

我不喜欢将 C 源代码的宽度限制为 80 个字符。我的限制实际上是使用 8 号定宽字体在 8.5 英寸 x 11 英寸的页面上可以打印多少个字符。使用 8 号字体，每行最多可容纳 132 个字符，并且页面左侧有足够的空间打孔以便插入三孔活页夹。每行允许 132 个字符可以避免将源代码与注释交错。

### A.1 Header

C 源文件的标题如下。您的公司名称和地址可以放在前几行，后面跟着描述文件内容的标题。包含版权声明以警告软件的专有性质。

```
/*
*****************************************************************************************
*
*               Company Name
*               Address
*
*
*   (c) Copyright 20xx, Company Name, City, State
*               All Rights Reserved
*
*
*
*   Filename      :
*   Programmer(s) :
*   Description   :
*****************************************************************************************
*/
/*$PAGE*/
```

先给出文件名，后跟程序员的姓名。创建文件的程序员姓名排在第一位。标题中的最后一项是对文件内容的描述。

如果我的代码无法适应打印页面，我喜欢规定列表中分页的位置。事实上，如果注释块和实际代码都无法适应一页，我喜欢找到一个合理的位置，例如在注释块之后。出于历史原因，我插入特殊注释 /*$PAGE*/，后跟换页符字符（0x0C）。我喜欢使用 /*$PAGE*/，因为它告诉读者分页发生在哪里。

### A.2 Include Files

项目所需的头文件紧随修订历史部分之后。您可以只列出模块所需的头文件，或者像我在名为 INCLUDES.H 的文件中所做的那样，将头文件合并到一个头文件中。我喜欢使用 INCLUDES.H 头文件，因为它可以避免您记住哪个头文件对应哪个源文件，尤其是在添加新模块时。唯一的不便是编译每个文件所需的时间更长。

```
/*
*****************************************************************************************
*                               INCLUDE FILES
*****************************************************************************************
*/
```

