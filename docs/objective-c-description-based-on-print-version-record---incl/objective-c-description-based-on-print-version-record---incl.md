# Objective-C 基于印刷版本记录的描述 - 包含索引
























## 献辞

致南希，当然！

## 致谢

你手中的这本书是许多人辛勤工作的成果。我特别想感谢 Wendy Sharp 和 Judy Ziajka 为使本书尽善尽美所付出的不懈努力，也感谢 Danny Kalev 对整本手稿进行了仔细的技术审阅。

## 简介

欢迎使用 Objective-C。本书将带您全面了解这门令人兴奋的语言，并为您提供立即开始使用 Objective-C 所需的一切。

使用 Objective-C，您可以编写利用许多面向对象特性的专业程序，从基础到高级类继承和异常（运行时错误）处理。

Objective-C 可在多种不同平台上运行。在大多数情况下，您的代码应在 Objective-C 支持的所有平台上保持不变地运行，但当支持存在差异时，本书会向您指出这些差异。

本书从基础开始，逐步深入高级主题。您将首先了解如何启动 Objective-C 以及如何运行基本程序。之后，您将探索数据处理，同样从基础开始，逐步深入高级主题。

在了解如何编写自己的函数后，您将把函数和数据封装到对象中——这是 Objective-C 编程的核心。当您开始使用面向对象编程时，限制就被打破了——我们会将其推向极致。

那么，计划就是这样：带您全面了解 Objective-C，从入门到最先进的主题。现在就让我们从第 1 章开始吧。

![](img/bdefa128c7e6f7af115365cf954c7d94_8_0.png)

## 入门：Objective-C 基础

本书将带您全面了解 Objective-C，从基础到酷炫的高级内容。

Objective-C 是一种跨平台语言，因此您可以在许多系统上找到它：当然是 Mac，还有 Linux、UNIX、Windows 等，而且其核心编程代码在所有这些平台上都保持不变。

Objective-C 实际上是构建在 C 语言之上的一个层，标准（即 ANSI）C 中有效的一切在 Objective-C 中也有效。Objective-C 还为原始 C 语言添加了大量面向对象特性。

它使用对象的方式正是 Objective-C 如此受欢迎的原因，但究竟什么是对象？当程序开始变得非常庞大且代码结构开始成为障碍时，面向对象编程应运而生。面向对象编程允许程序员将代码的整个部分封装成易于处理的、自包含的对象，从而拆分他们的代码。

例如，假设你有一碗布丁想要保持低温。你可以搭建一套冷却管道、开关和旋钮系统来冷却布丁，但这需要你持续关注：你需要监控温度，当布丁太热时，你需要打开冷却压缩机和泵等等；当布丁足够冷时，你需要关闭这些设备。

这就是过去的编程方式，程序中每个项目的内部细节都暴露给程序的其余部分。

相比之下，面向对象编程允许您将所有这些功能封装到一个对象中：冰箱。冰箱的工作是保持布丁等物品低温，而无需您费心。它负责维护自己的内部状态——即内部保持低温。它配有恒温器、继电器等装置，可以自动处理您以前手动完成的工作。所以，如果您想让布丁保持低温，只需把它放进冰箱。所有细节都隐藏在视野之外，您的厨房在概念上也变得更容易处理了。

面向对象编程也是如此。现在您可以将代码和数据封装到自包含的对象中，由于所有细节都隐藏起来，您与这些对象的交互变得简单得多。

这就是面向对象编程背后的秘密：分而治之。

在本书中，您将了解 Objective-C 中对象的工作原理。它们与其他语言中的对象不同——它们通过消息进行通信，您不会直接调用其中的代码——但它们同样强大，而且通常更强大。

本章将从基础开始：处理基本数据项、打印 Objective-C 程序的结果、运行您的程序等等。

### 创建您的第一个程序

我们将通过创建并运行一个名为 first.m 的程序，直接进入 Objective-C 的世界。

我们将从创建一个函数开始——即您可以按名称调用的一段代码——名为 main()：

```c
int main(void)
{
    .
    .
    .
}
```

函数可以传递数据，如您稍后将看到，但此函数未传递任何数据，这就是为什么我们在括号中使用关键字 void。函数也可以返回值，main() 函数向 Objective-C 返回一个整数值，指示程序是否成功。main() 前面的 int 告诉 Objective-C 预期一个整数返回值。main() 函数的代码放在花括号 { 和 } 内。

接下来，我们将使用名为 printf() 的内置 Objective-C 函数来显示一些文本。我们将希望 printf() 显示的文本放在括号中传递：

```c
int main(void)
{
    printf ("Welcome to Objective-C!");
    .
    .
    .
}
```

- 提示
  - Objective-C 代码文件的扩展名是 .m。

要使用 printf() 函数，我们需要通过函数声明告诉 Objective-C 该函数，如您在讨论如何创建函数时将看到。像 printf() 这样的标准 I/O 函数的声明包含在一个名为 stdio.h 的 Objective-C 文件中，其中 .h 代表“头文件”，我们像这里所示一样在程序中包含 stdio.h，以便 Objective-C 了解 printf() 函数：

```c
#include <stdio.h>
int main(void)
{
    printf ("Welcome to Objective-C!");
    .
    .
    .
}
```

当程序结束时，Objective-C 期望得到关于函数是否成功的指示。我们将向 Objective-C 返回值 0，这意味着没有错误。清单 1.1 显示了完整的程序，您将在以下任务中逐步创建它。

- 提示
- 请注意，就我们的目的而言，#import 和 #include 是相同的。您可以互换使用它们，并且可以按任何顺序使用。

```c
#include <stdio.h>
int main(void)
{
    printf ("Welcome to Objective-C!");
    return 0;
}
```

清单 1.1 您的第一个 Objective-C 程序。

### 在 Mac 上创建您的第一个 Objective-C 程序：

1. 从 http://developer.apple.com/iphone 下载并安装 Xcode 集成开发环境。
2. 运行 Xcode。
3. 选择 文件 > 新建项目。
4. 在新建项目窗口中，选择 应用程序。
5. 单击命令行工具图标以选择它。
6. 从类型下拉菜单中，选择 Foundation。
7. 单击选择按钮。
8. 输入 First 作为应用程序的名称。
9. 选择保存位置并单击保存按钮。
10. 在文本编辑器窗口中，输入清单 1.1 中的代码。
11. 选择 文件 > 保存。

### 在 Linux、UNIX 或 Windows 上创建您的第一个 Objective-C 程序：

1. 打开文本编辑器。
2. 输入清单 1.1 中的代码。
3. 将文件保存为 first.m，保存到您选择的目录中。

### 编译并运行您的第一个程序

要运行 Objective-C 程序，您首先需要编译它，这会使 Objective-C 将您的代码转换为计算机可以理解的机器语言。

当您运行第一个程序时，您应该看到以下结果：

Welcome to Objective-C!

Objective-C 语言内置于 Mac OS X 10.6 中，但不内置于 Linux、UNIX 或 Windows，因此您需要下载它。

如果您使用 Linux 或 UNIX，请访问 http://www.GNUstep.org/resources/sources.html 下载并安装 GNUstep，它会为您提供 Objective-C 编译器。

如果您使用 Windows，请访问 http://www.GNUstep.org/experience/Windows.html 下载 GNUstep 的 Windows 安装程序并运行它以安装 GNUstep。

### 在 Mac 上编译并运行您的第一个 Objective-C 程序：

1. 在 Xcode 中，在项目窗口工具栏上，单击构建并运行按钮。

您应该看到以下消息：

Welcome to Objective-C!

恭喜，您已运行第一个 Objective-C 程序！





### 在 Linux 或 UNIX 上编译并运行您的第一个 Objective-C 程序：

- 1. 打开命令提示符窗口。
- 2. 切换到包含 first.m 的目录。
- 3. 输入以下命令，如果计算机找不到编译器，请在 gcc 前加上 GNUstep gcc 编译器的路径：
  $ gcc -o first first.m
- 4. 运行程序，如下所示：
  $ ./first
  您应该会看到此消息：
  欢迎使用 Objective-C！
  恭喜，您已运行第一个 Objective-C 程序！

> **提示**
> 本书将 $ 用作通用命令提示符。

### 在 Windows 上编译并运行您的第一个 Objective-C 程序：

- 1. 选择“开始” > “程序” > “GNUstep” > “Shell”。
- 2. 在 shell 中，切换到包含 first.m 的目录。例如，如果 first.m 在目录 C:\objectivec 中，则输入以下内容（其中 $ 是通用命令提示符）：
  $ cd c:\objectivec
- 3. 在 shell 中，输入以下命令将 first.m 编译为 first.exe：
  $ gcc -o first first.m
- 4. 执行 first.exe 程序，如下所示：
  $ ./first
  您应该会看到此消息：
  欢迎使用 Objective-C！
  恭喜，您已运行第一个 Objective-C 程序！

## 使用变量

在 Objective-C 程序中，您可以将数据存储在变量中，变量是该数据的占位符。

例如，假设您的银行账户中有 100 万美元，并想跟踪它；您可以将该金额存储在名为 amount 的变量中，如下所示：

```
int amount = 1000000;
```

此代码创建一个存储整数的变量（再次说明，即 `int` 部分），并将 amount 变量的值初始化为 1000000。

要显示 amount 变量中的值，可以使用 `printf()`：

```
printf("The amount in your account is $%i\n", amount);
```

此代码首先打印字符串“The amount in your account is ”。`%i` 代码是一个占位符，将由其后的整数变量（amount 变量）替换。（`\n` 条目是换行代码，使文本跳到新行。）

运行此程序时，您将看到 amount 变量中的值显示如下：

您的账户中的金额为 $1000000

### 如何使用变量：

- 1. 在新程序 account.m 中输入清单 1.2 所示的代码。
- 2. 创建名为 amount 的新变量并将其初始化为 1000000（清单 1.3）。
- 3. 显示 amount 变量中的值（清单 1.4）。
- 4. 生成并运行 account.m 程序。您应该会看到以下结果：您的账户中的金额为 $1000000

```
#include <stdio.h>
int main(void)
{
    .
    .
    .
}
```

清单 1.2 创建 account.m。

```
#include <stdio.h>
int main(void)
{
    int amount = 1000000;
    .
    .
    .
}
```

清单 1.3 编辑 account.m。

```
#include <stdio.h>
int main(void)
{
    int amount = 1000000;
    printf("The amount in your account is $%i\n", amount);
    return 0;
}
```

清单 1.4 使用整数变量。

## 显示变量中的值

使用 Objective-C 内置的 `printf()` 函数显示变量中存储的值的功能非常有用。在上一个任务中，您看到代码 `%i` 是整数变量的占位符：

```
printf ("The amount in your account is $%i\n", amount);
```

表 1.1 显示了一些最常用的 `printf()` 代码。

例如，如果将上一个任务中的 `amount` 变量从整数（`int`）类型更改为浮点值（`float`），则可以使用 `printf()` 和 `%f`（针对 `float`）显示其值：

```
#include <stdio.h>
int main(void)
{
    float amount = 1000000;
    printf ("The amount in your account is $%f\n", amount);
    return 0;
}
```

| 代码 | 显示 |
| :--- | :--- |
| %i | 整数 |
| %c | 字符 |
| %d 或 %i | 有符号十进制整数 |
| %e | 使用 e 字符的科学计数法（尾数/指数） |
| %E | 使用 E 字符的科学计数法（尾数/指数） |
| %f | 浮点小数 |
| %g | %f 或 %e 中较短的一个 |
| %G | %e 或 %E 中较短的一个 |
| %s | 字符串 |
| %u | 无符号十进制整数 |

在本任务中，您将创建一个名为 `temperature.m` 的程序，用于显示时间（整数）和温度（浮点数）。为此，您将在 `printf()` 中使用逗号分隔要显示其值的变量：

```
#include <stdio.h>
int main(void)
{
    int time = 4;
    float temperature = 73.6;
    printf ("At %i o'clock, the temperature is %f degrees.\n", time, temperature);
    return 0;
}
```

但是，由于计算机的精度有限，您实际上会看到以下内容，而不是 73.6 度。

4 点时，温度为 73.599998 度。

您需要将浮点值四舍五入，可以通过使用代码 %4.1f 来实现，而不是仅使用 %f。代码 %4.1f 告诉程序，您希望数字总共四位，小数点后一位。这将给出

4 点时，温度为 73.6 度。

这正是您想要的。

### 如何显示变量值：

- 1. 创建一个名为 temperature.m 的新程序。
- 2. 在 temperature.m 中输入清单 1.5 所示的代码。
- 3. 保存 temperature.m。
- 4. 运行 temperature.m 程序。您应该会看到以下内容：4 点时，温度为 73.6 度。

```
#include <stdio.h>
int main(void)
{
 int time = 4;
 float temperature = 73.6;
 printf ("At %i o'clock, the temperature
 is %4.1f degrees.\n", time,
 temperature);
 return 0;
}
```

清单 1.5 显示 int 和 float 变量。

## 使用数据类型

Objective-C 自带一些内置数据类型，您可以使用它们创建变量。例如，您已经看到 `int` 类型，可以使用它创建整数变量。

`int` 类型在 Objective-C 中被称为原始类型，因为它内置于语言中且是简单类型。表 1.2 显示了 Objective-C 中的原始类型。

在本任务中，我们将创建一个名为 datatype.m 的程序，包含四个变量：一个字符、一个整数、一个长整型和一个浮点数变量：

```
char c = 'a';
int i = 4;
long l = 123454321;
float f = 3.1415926;
```

该代码将显示它们所有的值：

字符是 'a'。
整数是 4。
长整型是 123454321。
浮点数是 3.141593。

| 类型 | 描述 | 大小 |
|---|---|---|
| char | 本地字符集中的一个字符 | 1 字节（8 位） |
| double | 双精度 | 8 字节 |
| float | 浮点数（例如，3.1415926） | 4 字节（32 位） |
| int | 整数（整数；例如，-100、100、34） | 4 字节（32 位） |
| long | 长整型 | 4 字节 |
| long long | 长长整型 | 8 字节 |
| short | 短整型 | 2 字节 |

### 如何显示变量值：

- 1. 创建一个名为 datatype.m 的新程序。
- 2. 在 datatype.m 中输入清单 1.6 所示的代码。
- 3. 保存 datatype.m。
- 4. 运行 datatype.m 程序。您应该会看到以下内容：字符是 'a'。整数是 4。长整型是 123454321。浮点数是 3.141593。

```
#include <stdio.h>
int main(void)
{
    char c = 'a';
    int i = 4;
    long l = 123454321;
    float f = 3.1415926;

    printf("The character is %c.\n", c);
    printf("The integer is %i.\n", i);
    printf("The long is %li.\n", l);
    printf("The float is %10.6f.\n", f);

    return 0;
}
```

清单 1.6 datatype.m 程序。

```
#include <stdio.h>

int main(void)
{
    /* Declare
     * the
     * variables.
     */
    char c = 'a';
    int i = 4;
    long l = 123454321;
    float f = 3.1415926;

    /* Display the results. */

    printf("The character is '%c'.\n", c);
    printf("The integer is %i.\n", i);
    printf("The long is %li.\n", l);
    printf("The float is %10.6f.\n", f);

    return 0;
}
```

清单 1.7 带有注释的 datatype.m 程序。

## 添加注释

Objective-C 允许您在程序中包含给自己或他人的英语注释。此类注释可用于提供文档或指示代码需要如何修改。

Objective-C 忽略 `/*` 和 `*/` 标记之间的任何文本，因此您可以在代码中插入如下注释：

```
/* Here is a comment. */
```

您还可以将此类注释更改为多行注释，如下所示：

- * 这里
- * 是
- * 一个
- * 注释。
- */

Objective-C 还识别 C++ 语言中常用的另一种注释：以 `//` 开头的单行注释。Objective-C 忽略行中 `//` 之后的所有内容，因此这些注释通常用于注释单行代码：

```
int i = 4; //Here is a comment.
```

在本任务中，我们将为上一个任务中的 datatype.m 程序添加注释。

### 如何添加注释：

- 1. 打开 datatype.m 进行编辑。
- 2. 在 datatype.m 中输入清单 1.7 所示的两个注释。





- 3. 在 datatype.m 中，输入清单 1.8 所示的一行注释。
- 4. 保存 datatype.m。
- 5. 运行 datatype.m 程序，确认 Objective-C 忽略注释。

```
#include <stdio.h>
int main(void)
{
    /* Declare
     * the
     * variables.
     */
    char c = 'a';
    int i = 4;
    long l = 123454321; // A long value
    float f = 3.1415926;

    /* Display the results. */
    printf("The character is '%c'.\n", c);
    printf("The integer is %i.\n", i);
    printf("The long is %li.\n", l);
    printf("The float is %10.6f.\n", f);

    return 0;
}
```

### 清单 1.8 带有单行注释的 datatype.m 程序。

## 使用算术运算符

与大多数编程语言一样，Objective-C 自带算术运算符，可让你执行基本数学运算。这些运算符可让你对值进行加法、减法、乘法等运算（表 1.3）。

你可以将这些运算符与变量中的值一起使用，如下所示：

```
sum = operand1 + operand2;
```

我们将创建一个名为 operators.m 的程序来测试这些运算符。

- **提示**
- 如果你不熟悉取模运算符 %，它只是返回除法后的整数余数。例如，由于 10 除以 3 等于 3 余 1，因此 10 % 3 = 1。

### 表 1.3 Objective-C 算术运算符

| 运算符 | 功能 |
|---|---|
| + | 加法 |
| - | 减法 |
| / | 除法 |
| * | 乘法 |
| % | 取模 |

### 使用 Objective-C 算术运算符：

- 1. 创建一个名为 operators.m 的新程序。
- 2. 在 operators.m 中，输入清单 1.9 所示的代码。此代码声明两个操作数：x 和 y。
- 3. 添加代码以使用算术运算符（清单 1.10）。
- 4. 保存 operators.m。
- 5. 运行 operators.m 程序。你应该看到以下内容：

5 + 2 = 7.
5 - 2 = 3.
5 * 2 = 10.
5 / 2 = 2.5.

```
#include <stdio.h>

int main(void)
{
    float x = 5;
    float y = 2;

    printf ("%2.0f + %2.0f = %2.0f.\n",
    x, y, x + y);
    printf ("%2.0f - %2.0f = %2.0f.\n",
    x, y, x - y);
    printf ("%2.0f * %2.0f = %2.0f.\n",
    x, y, x * y);
    printf ("%2.0f / %2.0f = %2.1f.\n",
    x, y, x / y);

    return 0;
}
```

### 清单 1.9 启动 operators.m。

### 清单 1.10 使用算术运算符的 operators.m 程序。

## 使用赋值运算符

你已经看到，可以使用赋值运算符 = 将值赋给变量，如下所示：

```
x = 5;
```

你还可以将运算符与赋值运算符结合使用作为快捷方式。例如，你可以写

```
x = x + 5;
```

使用快捷赋值运算符 +=，如下所示：

```
x += 5;
```

### 使用 Objective-C 赋值运算符：

- 1. 创建一个名为 assignment.m 的新程序。
- 2. 在 assignment.m 中，输入清单 1.11 所示的代码。此代码声明两个变量：x 和 y。

### 表 1.4

| 运算符 | 功能 |
|---|---|
| = | 赋值 |
| += | 加法赋值 |
| -= | 减法赋值 |
| /= | 除法赋值 |
| *= | 乘法赋值 |
| %= | 取模赋值 |

- 3. 添加代码以使用赋值运算符（清单 1.12）。
- 4. 保存 assignment.m。
- 5. 运行 assignment 程序。你应该看到以下内容：

```
x = 0.
x = 5 --> x: 5.
x += 5 --> x: 10.
x -= 5 --> x: 5.
x *= 5 --> x: 25.
x /= 5 --> x: 5.
```

```
#include <stdio.h>

int main(void)
{
    float x = 0;
    float y = 5;

    printf("x = %2.0f.\n", x);

    x = y;
    printf("x = %2.0f --> x: %2.0f.\n", y, x);

    x += y;
    printf("x += %2.0f --> x: %2.0f.\n", y, x);

    x -= y;
    printf("x -= %2.0f --> x: %2.0f.\n", y, x);

    x *= y;
    printf("x *= %2.0f --> x: %2.0f.\n", y, x);

    x /= y;
    printf("x /= %2.0f --> x: %2.0f.\n", y, x);

    return 0;
}
```

### 清单 1.11 启动 assignment.m。

### 清单 1.12 使用赋值运算符的 assignment.m 程序。

## 使用递增和递减运算符

Objective-C 还支持另外两个运算符：++ 递增运算符和 -- 递减运算符。例如，要递增名为 temperature 的变量中的值，你可以写 temperature++，这会将 temperature 中的值加 1。要递减该值，请输入 temperature--，这会将 temperature 中的值减 1。

你可以在变量之前或之后使用 ++ 和 --，位置会产生不同的影响。表达式 ++x 先给 x 加 1，然后再计算代码行的其余部分；而表达式 x++ 先计算代码行，然后在当前代码行执行完毕后，再递增 x 中的值。

例如，假设你有以下代码：

```
float x = 0;
float y = 5;

x = y++;
printf (
    "After x = y++:  %2.0f y: %2.0f.\n",
    x, y);
```

这段代码将打印 x: 5 y:6，因为赋值操作后才执行递增操作。另一方面，假设你执行：

```
x = ++y;
printf (
    "After x = ++y:  %2.0f y: %2.0f.\n",
    x, y);
```

这段代码将打印 x: 7 y: 7，因为先完成递增，然后再执行赋值。

让我们测试递增运算符。

- ✔ 提示
- ■ 递减运算符的工作方式与递增运算符相同。

### 使用 Objective-C 递增运算符：

- 1. 创建一个名为 increment.m 的新程序。
- 2. 在 increment.m 中，输入清单 1.13 所示的代码。此代码声明两个变量：x 和 y。
- 3. 添加代码以使用递增运算符（清单 1.14）。
- 4. 保存 increment.m。
- 5. 运行 increment.m 程序。你应该看到以下内容：
- x: 0; y: 5.
- After x = y++ x: 5 y: 6.
- After x = ++y x: 7 y: 7.

### 清单 1.13 启动 increment.m。

```
#include <stdio.h>
int main(void)
{
    float x = 0;
    float y = 5;
    .
    .
    .
    return 0;
}
```

### 清单 1.14 使用递增运算符的 increment.m 程序。

```
#include <stdio.h>
int main(void)
{
    float x = 0;
    float y = 5;
    printf ("x: %2.0f y: %2.0f.\n", x, y);
    x = y++;
    printf ("\nAfter x = y++ x: %2.0f y: %2.0f.\n", x, y);
    x = ++y;
    printf ("\nAfter x = ++y x: %2.0f y: %2.0f.\n", x, y);
    return 0;
}
```

## 使用强制类型转换运算符更改类型

假设你想在名为 cast.m 的程序中查找两个浮点数的模。你可能会输入以下代码：

```
float x = 5;
float y = 3;
int result = 0;
result = x % y;
```

但是，运行此代码时，Objective-C 编译器会返回一条错误消息：

```
cast.m: In function 'main':
cast.m:12: error: invalid operands to binary %
```

问题在于，取模运算符需要整数操作数。要解决此问题，你可以使用 (int) 强制类型转换运算符，暂时将浮点变量转换为整数变量，如下所示：

```
float x = 5;
float y = 3;
int result = 0;
result = (int) x % (int) y;
```

现在一切正常。

你可以使用强制类型转换运算符在各种类型之间进行转换：(int)、(float)、(long) 等等。

### 使用强制类型转换运算符：

- 1. 创建一个名为 cast.m 的新程序。
- 2. 在 cast.m 中，输入清单 1.15 所示的代码。此代码声明三个变量：x、y 和 result。
- 3. 添加代码以使用取模运算符和 (int) 强制类型转换运算符（清单 1.16）。
- 4. 保存 cast.m。
- 5. 运行 cast.m 程序。你应该看到以下内容：x: 5 y: 3. x 对 y 取模的结果是 2

```
#include <stdio.h>
int main(void)
{
    float x = 5;
    float y = 3;
    int result = 0;
    .
    .
    .
    return 0;
}
```

```
#include <stdio.h>
int main(void)
{
    float x = 5;
    float y = 3;
    int result = 0;
    printf ("x: %2.0f y: %2.0f\n", x, y);
    result = (int) x % (int) y;
    printf ("The result of x mod y is %i\n", result);
    return 0;
}
```





## 控制程序流程

本章旨在帮助你掌控代码，让程序按你意愿运行。你将学习如何使用 if 语句进行选择，使用循环反复执行，以及更多内容。

允许你进行选择的主要程序流程语句是 if 语句。使用 if 语句，你可以测试一个条件，并根据语句是否为真来执行代码。例如，假设你有一个名为 temperature 的变量，其值设为 72：

```c
#include <stdio.h>
int main(void)
{
    int temperature = 72;
    .
    .
}
```

你可以使用 == 相等运算符来测试 temperature 变量的值是否等于 72，如果是，则执行特定代码，如下所示：

```c
#include <stdio.h>
int main(void)
{
    int temperature = 72;
    if (temperature == 72)
    {
        printf("Perfect weather.\n");
    }
    return 0;
}
```

你还可以添加一个 else 语句，当 if 语句中的条件为假时执行代码：

```c
#include <stdio.h>
int main(void)
{
    int temperature = 78;
    if (temperature == 72)
    {
        printf("Perfect weather.\n");
    }
    else
    {
        printf("Weather could be better.\n");
    }
    return 0;
}
```

循环是控制程序流程的另一种工具。循环让你反复执行特定操作，例如对一组数字求和或绘制线条。例如，在最常见的循环类型 for 循环中，你会初始化一个名为 loop_index 的变量（通常将其设为零），指定导致循环结束的条件，以及循环体执行后要执行的操作。在本示例中，当 loop_index 变量包含大于 5 的数字时循环结束；循环体运行后，loop_index 的值会递增：

```c
#include <stdio.h>
int main(void)
{
    int loop_index;
    for (loop_index = 0; loop_index < 5;
         loop_index++)
    {
        printf("You'll see this five times.\n");
    }
    return 0;
}
```

此示例显示文本 “You’ll see this five times.”

本章后续将介绍 for 循环和 Objective-C 中的其他循环。

## 使用 if 语句

if 语句是程序流程控制语句中最基本的一种。该语句允许你测试一个条件，如果条件为真，则执行特定代码。

例如，如果你将一个名为 temperature 的变量设为 72，可以使用 if 语句来测试该变量是否确实包含 72。你将要测试的条件（在此例中为 temperature == 72）使用 == 相等运算符，放在括号内，而要在条件为真时执行的代码放在括号后的花括号中，如下所示：

```c
#include <stdio.h>

int main(void)
{
    int temperature = 72;

    if (temperature == 72)
    {
        printf("Perfect weather.\n");
    }
    return 0;
}
```

在此例中，temperature 确实等于 72，因此花括号中的代码将被执行。这里，该代码会打印消息 “Perfect weather.”

### 使用 Objective-C if 语句：

- 1. 创建一个名为 if.m 的新程序。
- 2. 在 if.m 中，输入清单 2.1 所示的代码。此代码创建 temperature 变量并检查其是否等于 72。
- 3. 添加代码，以在 temperature 等于 72 时显示 “perfect weather” 消息（清单 2.2）。
- 4. 保存 if.m。
- 5. 运行 if.m 程序。你应该看到以下内容：Perfect weather。

```c
#include <stdio.h>

int main(void)
{
    int temperature = 72;

    if (temperature == 72)
    {
        .
        .
        .
    }

    return 0;
}
```
清单 2.1 if.m 入门。

```c
#include <stdio.h>

int main(void)
{
    int temperature = 72;
    if (temperature == 72)
    {
        printf("Perfect weather.\n");
    }

    return 0;
}
```
清单 2.2 if.m 程序。

## 使用 else 语句

if 语句允许你指定在你指定的条件（例如 temperature == 72）为真时运行的代码。else 语句允许你指定在 if 语句的条件为假时运行的替代代码。

例如，如这里所示，你可以修改前一个任务的代码，以在 temperature 不是 72 时显示消息 “Weather could be better.”

```c
#include <stdio.h>

int main(void)
{
    int temperature = 78;

    if (temperature == 72)
    {
        printf("Perfect weather.\n");
    }
    else
    {
        printf("Weather could be better.\n");
    }
    return 0;
}
```

- ✔ 提示
- ■ 如果你使用 else 语句，它必须紧跟在 if 语句之后。

### 使用 Objective-C else 语句：

- 1. 创建一个名为 else.m 的新程序。
- 2. 在 else.m 中，输入清单 2.3 所示的代码。
   此代码创建 temperature 变量并检查其是否等于 72。
- 3. 添加 else 语句，以在 temperature 不等于 72 时显示替代文本（清单 2.4）。
- 4. 保存 else.m。
- 5. 运行 else.m 程序。
   你应该看到以下内容：
   Weather could be better.

```c
#include <stdio.h>
int main(void)
{
 int temperature = 78;

 if (temperature == 72)
 {
 printf("Perfect weather.\n");
 }
 .
 .
 .
 return 0;
}
```
清单 2.3 else.m 入门。

```c
#include <stdio.h>
int main(void)
{
 int temperature = 78;

 if (temperature == 72)
 {
 printf("Perfect weather.\n");
 }
 else
 {
 printf("Weather could be better.\n");
 }
 return 0;
}
```
清单 2.4 else.m 程序。

## 使用 switch 语句

如果你有许多条件需要测试，可能希望使用 switch 语句，而不是多个 if-else 语句。你可以使用 switch 语句测试文本字符串（下一章将介绍）或整数。当在 switch 语句中找到与你测试的变量值匹配的 case 语句时，将执行相应的代码。

以下示例测试各种温度，为每个温度执行代码：

```c
#include <stdio.h>

int main(void)
{
    int temperature = 73;
    switch(temperature)
    {
        case 71:
            printf("Could be a little warmer.\n");
            break;
        case 72:
            printf("Perfect weather.\n");
            break;
        case 73:
            printf("It's a little warm.\n");
            break;
        default:
            printf("Unknown temperature.\n");
    }
    return 0;
}
```

### 使用 Objective-C switch 语句：

- 1. 创建一个名为 switch.m 的新程序。
- 2. 在 switch.m 中，输入清单 2.5 所示的代码。此代码创建 temperature 变量和 switch 语句。
- 3. 添加 case 语句以显示与温度对应的消息（清单 2.6）。
- 4. 保存 switch.m。
- 5. 运行 switch.m 程序。你应该看到以下内容：It's a little warm.

- ✓ 提示
- ■ 如果没有 case 语句与你测试的变量匹配，将执行 default 情况。

```c
#include <stdio.h>
int main(void)
{
   int temperature = 73;
   switch(temperature)
   {
   .
   .
   }
   return 0;
}
```
清单 2.5 switch.m 入门。

```c
#include <stdio.h>
int main(void)
{
   int temperature = 73;
   switch(temperature)
   {
   case 71:
      printf("Could be a little warmer.\n");
      break;
   case 72:
      printf("Perfect weather.\n");
      break;
   case 73:
      printf("It's a little warm.\n");
      break;
   default:
      printf("Unknown temperature.\n");
   }
   return 0;
}
```
清单 2.6 switch.m 程序。

## 使用比较运算符

```c
#include <stdio.h>

int main(void)
{
    int temperature = 71;

    if (temperature < 72)
    {
        .
        .
        .
    }

    return 0;
}
```

迄今为止，我们一直使用 == 相等比较运算符来比较值：

```c
#include <stdio.h>

int main(void)
{
    int temperature = 72;

    if (temperature == 72)
    {
        printf("Perfect weather.\n");
    }

    return 0;
}
```

```c
#include <stdio.h>

int main(void)
{
    int temperature = 71;

    if (temperature < 72)
    {
        printf("Could be a little warmer.\n");
    }

    return 0;
}
```

相等运算符只是 Objective-C 比较运算符中的一种，这些运算符在表 2.1 中列出。

- **使用比较运算符：**
- 1. 创建一个名为 compare.m 的新程序。
- 2. 在 compare.m 中，输入清单 2.7 所示的代码。
   此程序将 temperature 与 72 进行比较，如果 temperature 小于 72，则执行代码。
- 3. 添加 case 语句，以在 temperature 低于 72 时显示消息（清单 2.8）。
- 4. 保存 compare.m。
- 5. 运行 compare.m 程序。
   你应该看到以下内容：
   Could be a little warmer.

| 运算符 | 描述 |
| :--- | :--- |
| == | 相等 |
| != | 不相等 |
| > | 大于 |
| < | 小于 |
| >= | 大于或等于 |
| <= | 小于或等于 |





## 使用逻辑运算符

在上一个任务中，我们检查温度是否小于 72：

```
#include <stdio.h>

int main(void)
{
    int temperature = 71;

    if (temperature < 72)
    {
        printf("Could be a little warmer.\n");
    }

    return 0;
}
```

如果你想检查温度是否在 70 度到 74 度之间，可以使用逻辑运算器。逻辑运算器允许你连接真或假的子句。表 2.2 列出了逻辑运算器。

### 使用逻辑运算符：

- 1. 创建一个名为 logical.m 的新程序。
- 2. 在 logical.m 中，输入清单 2.9 所示的代码。
- 3. 如果温度在测试范围内，显示一条消息（清单 2.10）。
- 4. 保存 logical.m。
- 5. 运行 logical.m 程序。你应该看到以下内容：Nice weather。

```
#include <stdio.h>

int main(void)
{
    int temperature = 71;

    if (temperature < 74
        && temperature > 70 )
    {
        .
        .
        .
    }

    return 0;
}
```

清单 2.9 logical.m 起始代码。

```
#include <stdio.h>

int main(void)
{
    int temperature = 71;

    if (temperature < 74
        && temperature > 70 )
    {
        printf("Nice weather.\n");
    }

    return 0;
}
```

清单 2.10 logical.m 程序。

| 运算符 | 描述 |
| :--- | :--- |
| ! | 非。反转条件的真/假值。 |
| && | 与。两个子句都必须为真，结果表达式才为真。 |
| || | 或。任一子句为真，结果表达式即为真。 |

表 2.2 Objective-C 逻辑运算器

## 使用条件运算符

我们已经了解如何在代码中使用 if 语句进行决策，并执行其他代码以匹配这些决策的结果。

你也可以使用条件运算器进行决策。此运算器允许你计算表达式并根据结果执行代码。条件运算器的格式如下：

```
conditional ? expression1 : expression2;
```

Objective-C 计算条件，如果为真，则执行 expression1；如果为假，则执行 expression2。此表达式返回的值是被执行的表达式。例如，你可能希望将温度限制在 72，如果大于 72，则将其设置为 72。使用条件运算器的方法如下：

```
#include <stdio.h>

int main(void)
{
    int temperature = 78;
    temperature = temperature > 72 ?
        temperature = 72 : temperature;
    printf("The temperature is %i.\n",
        temperature);
    return 0;
}
```

在这里，如果温度大于 72，则第一个表达式 72 从条件运算器返回。如果小于 72，则返回温度本身。

### 使用 Objective-C 条件运算符：

- 1. 创建一个名为 conditional.m 的新程序。
- 2. 在 conditional.m 中，输入清单 2.11 所示的代码。
   此代码创建温度变量和使用条件运算器的语句，以确保温度被限制。
- 3. 添加显示结果的代码（清单 2.12）。
- 4. 保存 conditional.m。
- 5. 运行 conditional.m 程序。
   你应该看到以下内容：
   温度是 72。

```
#include <stdio.h>
int main(void)
{
    int temperature = 78;
    temperature = temperature > 72 ?
    temperature = 72 : temperature;
    .
    .
    .
}
```

清单 2.11 conditional.m 起始代码。

```
#include <stdio.h>
int main(void)
{
    int temperature = 78;
    temperature = temperature > 72 ?
    temperature = 72 : temperature;
    printf("The temperature is %i.\n", temperature);
    return 0;
}
```

清单 2.12 conditional.m 程序。

## 使用 for 循环

循环让计算机擅长做的事情：快速执行许多操作。循环让你反复执行一段代码，通常在每次循环迭代（即每次循环）中对不同的数据进行操作。

for 循环的格式如下：

```
for(initialization; end_condition;
 after_loop_expression)
{
 body
 }
```

在这里，initialization 是循环开始前计算的表达式；你通常在此处将 loop_index 变量（用于跟踪循环执行次数）设置为零。end_condition 规范是一个表达式（例如 loop_index < 5），当它不再为真时结束循环。after_loop_expression 规范在循环体（for 语句后面的花括号中）执行后执行；你通常在此处递增 loop_index 值。

以下是一个使用 for 循环显示消息“你将看到五次”的示例：

```
int main(void)
{
 int loop_index;

 for (loop_index = 0; loop_index < 5;
 loop_index++)
 {
 printf(
 "You’ll see this five times.\n");
 }

 return 0;
}
```

### 使用 Objective-C for 循环：

- 1. 创建一个名为 for.m 的新程序。
- 2. 在 for.m 中，输入清单 2.13 所示的代码。此代码创建一个执行五次的 for 循环。
- 3. 添加每次循环时显示消息的代码（清单 2.14）。
- 4. 保存 for.m。
- 5. 运行 for.m 程序。

你应该看到以下内容：
“你将看到五次。”
“你将看到五次。”
“你将看到五次。”
“你将看到五次。”
“你将看到五次。”

```
int main(void)
{
    int loop_index;

    for (loop_index = 0; loop_index < 5;
         loop_index++)
    {
        .
        .
        .
    }

    return 0;
}
```

清单 2.13 for.m 起始代码。

```
int main(void)
{
    int loop_index;

    for (loop_index = 0; loop_index < 5;
         loop_index++)
    {
        printf(
            "You'll see this five times.\n");
    }

    return 0;
}
```

清单 2.14 for.m 程序。

## 使用 while 循环

Objective-C 提供另一种流行的循环：while 循环。当某个条件为真时，此循环会继续执行其主体。while 循环的格式如下：

```
while(condition)
{
 body
}
```

while 循环检查条件表达式，如果为真，则执行循环体中的代码。当条件被测试并发现为假时，循环停止执行。

以下是一个显示消息“你将看到五次”的 while 循环示例：

```
#include <stdio.h>

int main(void)
{
 int loop_index = 0;

 while (loop_index < 5)
 {
 printf("You'll see this five times.\n");
 loop_index++;
 }

 return 0;
}
```

### 使用 Objective-C while 循环：

- 1. 创建一个名为 while.m 的新程序。
- 2. 在 while.m 中，输入清单 2.15 所示的代码。
   此代码创建一个执行五次的 while 循环。
- 3. 添加每次循环时显示消息并递增 loop_index 的代码，while 循环在每次循环迭代之前检查 loop_index（清单 2.16）。
- 4. 保存 while.m。
- 5. 运行 while.m 程序。

你应该看到以下内容：
“你将看到五次。”
“你将看到五次。”
“你将看到五次。”
“你将看到五次。”
“你将看到五次。”

```
#include <stdio.h>
int main(void)
{
    int loop_index = 0;
    while (loop_index < 5)
    {
    .
    .
    .
    }
    return 0;
}
```

清单 2.15 while.m 起始代码。

```
#include <stdio.h>
int main(void)
{
    int loop_index = 0;
    while (loop_index < 5)
    {
    printf("You'll see this five times.\n");
    loop_index++;
    }
    return 0;
}
```

清单 2.16 while.m 程序。

## 使用 do...while 循环

Objective-C 提供的另一种流行循环是 do...while 循环。与 while 循环类似，当某个条件为真时，此循环会继续执行其主体，但与 while 循环不同，它在循环主体执行后检查条件。do...while 循环的格式如下：

```
do
{
    body
} while(condition);
```

do...while 循环执行其主体，然后检查条件表达式：如果为真，循环再次执行。当条件被测试并发现为假时，循环停止执行。

除了 while 循环，为什么还需要 do...while 循环？当循环条件首次在循环内部设置时，通常会使用 do...while 循环：例如，如果你正在从文件读取并在文件末尾终止循环，你需要至少尝试从文件读取一次，以查看文件是否包含要读取的数据，然后才终止循环。

以下是一个显示消息“你将看到五次”的示例。这次使用了 do...while 循环：

```
#include <stdio.h>

int main(void)
{
    int loop_index = 0;

    do {
        printf(
        "You'll see this five times.\n");
        loop_index++;
    } while (loop_index < 5);

    return 0;
}
```





### 使用 Objective-C do...while 循环:

- 1. 创建一个名为 do.m 的新程序。
- 2. 在 do.m 中，输入清单 2.17 所示的代码。

此代码创建一个执行五次的 do...while 循环。

- 3. 添加代码以在每次循环时显示消息并递增 loop_index，do...while 循环在每次循环迭代后检查该变量（清单 2.18）。
- 4. 保存 do.m。
- 5. 运行 do.m 程序。

你应该看到以下内容:
你会看到这五次。
你会看到这五次。
你会看到这五次。
你会看到这五次。
你会看到这五次。

```
#include <stdio.h>
int main(void)
{
 int loop_index = 0;
 do
 {
 .
 .
 .
 } while (loop_index < 5);
 return 0;
}
```

### 清单 2.17 启动 do.m.

```c
#include <stdio.h>
int main(void)
{
 int loop_index = 0;
 do
 {
 printf(
 "You'll see this five times.\n");
 loop_index++;
 } while (loop_index < 5);
 return 0;
}
```

### 清单 2.18 do.m 程序.

## 使用 break 语句

有时你可能希望跳出循环——即终止它。例如，假设你正在愉快地打印从 1/5 到 1/-5 的倒数:

```c
#include <stdio.h>

int main(void)
{
    float loop_index;

    for (loop_index = 5; loop_index > -5;
         loop_index--)
    {
        printf("1/%2.1f = %10.6f\n",
               loop_index, 1.0/loop_index);
    }

    return 0;
}
```

但是，当你遇到 1/0（除以零）时，Objective-C 会报告错误。为了避免这种情况，你可以使用 break 语句在尝试除以 0 之前中断循环执行:

```c
#include <stdio.h>

int main(void)
{
    float loop_index;

    for (loop_index = 5; loop_index > -5;
         loop_index--)
    {
        if (loop_index == 0.0) {
            break;
        }
        printf("1/%2.1f = %10.6f\n",
               loop_index, 1.0/loop_index);
    }

    return 0;
}
```

break 语句会导致循环结束——在此例中，避免除以零，

### 使用 Objective-C break 语句:

- 1. 创建一个名为 break.m 的新程序。
- 2. 在 break.m 中，输入清单 2.19 所示的代码。
- 此代码打印从 1/-5 到 1/5 的倒数，但对于 1/0 会报告错误。
- 3. 添加代码以在尝试除以零之前中断循环执行（清单 2.20）。
- 4. 保存 break.m。
- 5. 运行 break.m 程序。
- 你应该看到以下内容:
- 1/5.0 = 0.200000
- 1/4.0 = 0.250000
- 1/3.0 = 0.333333
- 1/2.0 = 0.500000
- 1/1.0 = 1.000000

### 清单 2.19 启动 break.m.

```c
#include <stdio.h>
int main(void)
{
    float loop_index;
    for (loop_index = 5; loop_index > -5;
         loop_index--)
    {
        printf("1/%2.1f = %10.6f\n",
               loop_index, 1.0/loop_index);
    }
    return 0;
}
```

### 清单 2.20 break.m 程序.

```c
#include <stdio.h>
int main(void)
{
    float loop_index;
    for (loop_index = 5; loop_index > -5;
         loop_index--)
    {
        if (loop_index == 0.0) {
            break;
        }
        printf("1/%2.1f = %10.6f\n",
               loop_index, 1.0/loop_index);
    }
    return 0;
}
```

## 处理数据

本章全部关于在 Objective-C 中处理数据。你将使用数组、指针、字符串等。

数组是一组称为元素的数据项，你可以使用数组索引来引用它们。例如，如果你将数字存储在名为 array 的数组中，你可以使用像 array[0] 这样的索引号来寻址每个元素，它指第一个元素；array[1] 指第二个元素；以此类推。以下代码创建一个包含五个元素的数组，将值 51 存储在 array[0] 中，然后显示该值:

```c
#include <stdio.h>
int main(){
int array[5];
array[0] = 51;
printf("array[0] is %i.\n", array[0]);
return 0;
}
```

指针是保存数据项内存地址的特殊变量。你可以使用 & 运算符将名为 integer 的变量的地址存储在指针中，如下所示:

```c
pointer = &integer;
```

然后你可以像这样通过 *pointer 引用 integer 的值:

```c
#include <stdio.h>
int main(){
 int integer, *pointer;
 integer = 1;
 pointer = &integer;
 *pointer = 2;
 printf(
 "The value of the integer is: %i",
 *pointer);
 return 0;
}
```

指针在 Objective-C 中非常重要，因为你使用它们来创建对象。例如，Objective-C 中的文本字符串通常是 NSString 对象（“NS”部分代表 NeXTStep，即最初创建这些对象的组织的名称）。要在 Objective-C 中创建文本字符串，你需要创建一个指向 NSString 对象的指针。你可以向该对象发送 cString 消息，使其返回一个 printf() 可以打印的 C 风格字符串:

```c
#include <stdio.h>
#include <Foundation/Foundation.h>
int main(void){
 NSString *helloString =
 @"Hello there.";
 printf("%s", [helloString cString]);
 return 0;
}
```

- ✓ **提示**
- ■ 这里有个重要点：要创建以 NS 开头的任何类的对象，必须包含 Objective-C Foundation 头文件（此处代码中的 #include <Foundation/Foundation.h> 行）。

### 关于创建 NS 类对象

要创建以 NS 开头的任何类的对象，必须包含 Objective-C Foundation 头文件。如果你在 Mac 上使用 Xcode，请在创建项目时确保在新建项目页面上选择了 Foundation 选项。如果你在 Windows、Linux 或 UNIX 上使用 Objective-C，则需要一个名为 GNUmakefile 的 makefile，如下所示，它编译名为 source.m 的程序并创建名为 app 的可执行应用程序（在 Windows 中为 app.exe）:

```
include $(GNUSTEP_MAKEFILES)/common.make
TOOL_NAME = app
app_OBJC_FILES = source.m
include $(GNUSTEP_MAKEFILES)/tool.make
```

在 Linux 和 UNIX（非 Windows）中，你还需要设置 GNUstep 环境变量。在 C shell 中这样做:

```
source <GNUstep roots>/System/Library/Makefiles/GNUstep.sh
```

在 Bourne shell 中这样做:

```
. <GNUstep roots>/System/Library/Makefiles/GNUstep.sh
```

在大多数 UNIX 系统上，<GNUstep root> 是 /usr/lib/GNUstep。要运行 makefile，只需切换到包含 makefile (GNUmakefile) 的目录并键入 make，它会在名为 obj 的子目录中创建可执行应用程序。在此示例中，你可以通过键入 ./obj/app 来运行该应用程序。

## 创建数组

数组是一组元素（可以是任何 Objective-C 类型），你可以使用索引值来访问它们。在以下任务中，你将声明一个包含五个元素的数组，将值 51 分配给第一个元素 array[0]，然后显示该值。

### 创建 Objective-C 数组:

- 1. 创建一个名为 array.m 的新程序。
- 2. 在 array.m 中，输入清单 3.1 所示的代码。此代码创建名为 array 的数组并将 array[0] 设置为 51。
- 3. 添加代码以显示 array[0] 中的值（清单 3.2）。
- 4. 保存 array.m。
- 5. 运行 array.m 程序。你应该看到以下内容: array[0] is 51

```c
#include <stdio.h>
int main()
{
    int array[5];
    array[0] = 51;
    .
    .
    return 0;
}
```

```c
#include <stdio.h>
int main()
{
    int array[5];
    array[0] = 51;
    printf("array[0] is %i.\n",
           array[0]);
    return 0;
}
```

```c
#include <stdio.h>

int main()
{
    int scores[5] = {92 , 73 , 57 , 98 ,
    89 };
    .
    .
    .
    return 0;
}
```

### 清单 3.3 启动 initializearray.m.

## 初始化数组

你可以在声明数组时通过将初始化值括在花括号中来初始化数组中元素的值:

```c
#include <stdio.h>

int main()
{
    int scores[5] = {92 , 73 , 57 , 98 ,
    89 };

    printf(
    "The array is %i elements long.",
    sizeof(scores) / sizeof(int));

    return 0;
}
```

```c
#include <stdio.h>

int main()
{
    int scores[5] = {92 , 73 , 57 , 98 ,
    89 };

    printf(
    "The array is %i elements long.",
    sizeof(scores) / sizeof(int));

    return 0;
}
```

### 清单 3.4 initializearray.m 程序.

### 初始化数组:

- 1. 创建一个名为 initializearray.m 的新程序。
- 2. 在 initializearray.m 中，输入清单 3.3 所示的代码。此代码创建数组并初始化其元素的值。
- 3. 计算数组中的元素数量，使用 sizeof 运算符获取整个数组的大小并除以单个元素的大小（清单 3.4）。
- 4. 保存 initializearray.m。
- 5. 运行 initializearray.m 程序。你应该看到以下内容: The array is 5 elements long.





## 遍历数组

数组和循环是绝配。数组存储一组数据，而循环允许你遍历这些数据集。遍历数组中长数据集是计算机擅长的事情之一。

例如，如果你有一个学生成绩数组并想求平均值，可以使用 for 循环。

```c
int student_index, scores[5] =
{ 92, 73, 57 , 98 , 89 };
float sum = 0;
```

```c
for (student_index = 0, sum = 0;
student_index < 5; student_index++)
{
sum += scores[student_index];
}
```

```c
printf("Average score is %2.1f",
sum / 5);
```

### 遍历数组：

- 1. 创建一个名为 arrayloop.m 的新程序。
- 2. 在 arrayloop.m 中，输入清单 3.5 所示的代码。该代码创建 scores 数组并对其进行初始化。
- 3. 添加代码以求和数组中所有元素并计算平均值（清单 3.6）。
- 4. 保存 arrayloop.m。
- 5. 运行 arrayloop.m 程序。你应该看到以下内容：Average score is 81.8

```c
#include <stdio.h>
int main()
{
 int student_index, scores[5] =
 { 92 , 73 , 57 , 98 , 89 };
 float sum = 0;
 .
 .
 return 0;
}
```

清单 3.5 启动 arrayloop.m。

```c
#include <stdio.h>
int main()
{
 int student_index, scores[5] =
 { 92 , 73 , 57 , 98 , 89 };
 float sum = 0;
 for (student_index = 0, sum = 0;
 student_index < 5; student_index++)
 {
 sum += scores[student_index];
 }
 printf("Average score is %2.1f",
 sum / 5);
 return 0;
}
```

清单 3.6 arrayloop.m 程序。

## 创建二维数组

迄今为止，我们一直在使用一维数组，但也可以创建多维数组。访问一维数组中的元素方式为 array[element_number]，而访问二维数组中的元素方式为 array[row][column]。

例如，如果你有一个包含三次测试学生成绩的数组，并想求每次测试的平均分，可以使用二维数组。使用花括号中的嵌套列表初始化二维数组，并使用嵌套 for 循环遍历列表：

```c
int test_index, student_index,
    scores[3][5] = {
        { 92, 73, 57, 98, 89 },
        { 88, 76, 23 , 95 , 72 },
        { 94 , 82 , 63 , 99 , 94 }
    };
float sum;
for (test_index = 0; test_index < 3;
     test_index++)
{
    for (student_index = 0, sum = 0;
         student_index < 5; student_index++)
    {
        sum +=
        scores[test_index][student_index];
    }
    printf(
        "Average for test %i is %2.1f.\n",
        test_index + 1, sum / 5);
}
```

### 创建二维数组：

- 1. 创建一个名为 array2.m 的新程序。
- 2. 在 array2.m 中，输入清单 3.7 所示的代码。该代码创建一个数组并遍历每一行。
- 3. 添加代码以遍历每一列并显示每次测试的平均值（清单 3.8）。
- 4. 保存 array2.m
- 5. 运行 array2.m 程序。你应该看到以下内容：
    - Average for test 1 is 81.8
    - Average for test 2 is 70.8
    - Average for test 3 is 86.4

```c
#include <stdio.h>
int main()
{
  int test_index, student_index,
      scores[3][5] = {
      { 92, 73, 57, 98, 89 },
      { 88 , 76 , 23 , 95 , 72 },
      { 94 , 82 , 63 , 99 , 94 }
  };
  float sum;
  for (test_index = 0; test_index < 3;
      test_index++)
  {
    .
    .
    .
  }
  return 0;
}
```

清单 3.7 启动 array2.m。

```c
#include <stdio.h>
int main()
{
  int test_index, student_index,
      scores[3][5] = {
      { 92 , 73 , 57 , 98 , 89 },
      { 88 , 76 , 23 , 95 , 72 },
      { 94 , 82 , 63 , 99 , 94 }
  };
  float sum;
  for (test_index = 0; test_index < 3;
      test_index++)
  {
    for (student_index = 0, sum = 0;
        student_index < 5; student_index++)
    {
      sum +=
          scores[test_index][student_index];
    }
    printf("Average for test %i is %2.1f.\n",
        test_index + 1, sum / 5);
  }
  return 0;
}
```

清单 3.8 array2.m 程序。

## 使用指针

指针保存数据项在内存中的地址。通过在指针前加上星号 (*) 来声明指针：

```c
int integer, *pointer;
```

然后可以使用 & 运算符获取内存中变量的地址并将其赋给指针：

```c
integer = 1;
```

```c
pointer = &integer;
```

再次使用星号，可以引用指针指向的数据：

```c
*pointer = 2;
```

### 使用指针：

- 1. 创建一个名为 pointers.m 的新程序。
- 2. 在 pointers.m 中，输入清单 3.9 所示的代码。该代码创建指针并将其赋为名为 integer 的变量的地址。
- 3. 向指针指向的内存位置赋予新值并显示该位置存储的数据（清单 3.10）。
- 4. 保存 pointers.m。
- 5. 运行 pointers.m 程序。你应该看到以下内容：The value of the integer is: 2

```c
#include <stdio.h>
int main()
{
 int integer, *pointer;

 integer = 1;

 pointer = &integer;
 .
 .
 .
 return 0;
}
```

清单 3.9 启动 pointers.m。

```c
#include <stdio.h>
int main()
{
 int integer, *pointer;

 integer = 1;

 pointer = &integer;

 *pointer = 2;

 printf(
 "The value of the integer is: %i",
 "pointer");

 return 0;
}
```

清单 3.10 pointers.m 程序。

## 使用指针运算

如果指向内存中一个接一个排列的项目（例如数组中的项目），可以递增或递减指针以指向下一个或上一个项目。例如，以下示例通过递增指针先打印数组中的第一个数字，然后打印第二个数字：

```c
float values[4] = {0.0, 1.0, 2.0,
3.0};
float *pointer = &values[0];
printf("*pointer = %2.1f\n", *pointer);
printf("*++pointer) = %2.1f",
*(++pointer));
```

### 使用指针运算：

- 1. 创建一个名为 pointermath.m 的新程序。
- 2. 在 pointermath.m 中，输入清单 3.11 所示的代码。该代码只是将指针指向数组中的第一个项目并打印它。
- 3. 添加代码以递增指针并显示数组中的下一个元素（清单 3.12）。
- 4. 保存 pointermath.m。
- 5. 运行 pointermath.m 程序。你应该看到以下内容：
    *pointer = 0.0
    *++pointer) = 1.0

```c
#include <stdio.h>
int main()
{
    float values[4] = {0.0, 1.0, 2.0,
    3.0};
    float *pointer = &values[0];
    printf("*pointer = %2.1f\n", *pointer);
    .
    .
    .
}
```

清单 3.11 启动 pointermath.m。

```c
#include <stdio.h>
int main()
{
    float values[4] = {0.0, 1.0, 2.0,
    3.0};
    float *pointer = &values[0];
    printf("*pointer = %2.1f\n", *pointer);
    printf("*++pointer) = %2.1f",
    *(++pointer));
    return 0;
}
```

清单 3.12 pointermath.m 程序。

```c
#include <stdio.h>
int main()
{
    double values[10];
    double *pointer = values;
    pointer[2] = 3.14159;
    .
    .
    .
}
```

清单 3.13 启动 pointersarray.m。

```c
#include <stdio.h>
int main()
{
    double values[10];
    double *pointer = values;
    pointer[2] = 3.14159;
    printf("values[2] = %10.6f",
           values[2]);
    return 0;
}
```

清单 3.14 pointersarray.m 程序。

## 指针与数组互换

在 Objective-C 中，数组名和指针在很多方面可以互换。例如，可以创建一个数组，将数组名赋给指针，并像使用数组名一样使用指针。

```c
double values[10];
double *pointer = values;
pointer[2] = 3.14159;
```

### 将数组用作指针：

- 1. 创建一个名为 pointerarray.m 的新程序。
- 2. 在 pointersarray.m 中，输入清单 3.13 所示的代码。该代码创建一个数组并将数组名赋给指针。
- 3. 添加代码以显示所赋值元素的值。（清单 3.14）。
- 4. 保存 pointersarray.m。
- 5. 运行 pointersarray.m 程序。你应该看到以下内容：values[2] = 3.141590

## 使用字符串

你可能认为 Objective-C 自带字符串数据类型，类似于内置类型 Float 和 char，但实际上并没有。相反，Objective-C 使用 Foundation 类 NSString。

首先包含 Foundation 类（这意味着在 Windows、Linux 和 UNIX 上必须使用 makefile）；然后可以创建 NSString 类的字符串对象。与所有 Objective-C 对象一样，你会得到对象的指针，并可以像这样初始化字符串：

```c
#include <Foundation/Foundation.h>

NSString *helloString =
@"Hello there. ";
```

引号前的 @ 符号表示你想使用 Objective-C 风格的字符串，而不是默认的 C 风格字符串（Objective-C 字符串内置的功能比 C 字符串强大得多）。

### 使用 Objective-C 字符串：

- 1. 创建一个名为 string.m 的新项目。
- 2. 在 string.m 中，输入清单 3.15 所示的代码以创建和显示字符串。要使用 printf() 打印字符串，需要通过向其发送 cString 消息将字符串转换为 C 风格字符串（以这种方式向 Objective-C 对象发送消息即可与之通信）。

```c
#include <stdio.h>
#include <Foundation/Foundation.h>

int main(void)
{
    NSString *helloString =
        @"Hello there. ";

    printf("%s\n", [helloString cString]);
    return 0;
}
```

清单 3.15 创建 string.m。




include $(GNUSTEP_MAKEFILES)/common.make
TOOL_NAME = string
string_OBJC_FILES = string.m
include $(GNUSTEP_MAKEFILES)/tool.make

### 列表 3.16 GNUmakefile 文件。

- 3. 保存 string.m。
- 4. 如果你使用的是 Linux、UNIX 或 Windows，请创建一个名为 GNUmakefile 的 makefile，如列表 3.16 所示，并按照本章前面“关于创建 NS-类对象”中的说明，使用 makefile 编译 string.m。
- 5. 保存 GNUmakefile。
- 6. 编译并运行 string.m 程序（在 Linux、UNIX 和 Windows 中，你以 ./obj/string 运行该程序）。你应该看到以下内容：Hello there。

## 向字符串对象传递消息

与其他 Objective-C 对象一样，你通过向 NSString 对象传递消息来与其通信。例如，向字符串传递 length 消息会返回其长度，而向它传递 getSubstringFromIndex: 消息则可以获取子字符串。

例如，如果你想将包含整数的字符串转换为实际整数，则使用 intValue 消息，发送方式如下：

```
printf("The number is %i\n", [numberString intValue]);
```

### 调用 Objective-C 字符串方法：

- 1. 创建一个名为 stringtio.m 的新程序。
- 2. 在 stringtio.m 中，输入列表 3.17 所示的代码。该代码创建一个名为 numberString 的字符串，对其进行初始化，然后向它发送 intValue 消息以将其转换为整数并打印该整数。
- 3. 保存 stringtio.m。
- 4. 如果你使用的是 Linux、UNIX 或 Windows，请创建一个名为 GNUmakefile 的 makefile，如列表 3.18 所示，并按照本章前面“关于创建 NS-类对象”中的说明，使用 makefile 编译 stringtio.m。
- 5. 保存 GNUmakefile。
- 6. 编译并运行 stringtio.m 程序（在 Linux、UNIX 和 Windows 中，你以 ./obj/string 运行该程序）。

你应该看到以下内容：
The number is 5

```
#include <stdio.h>
#include <Foundation/Foundation.h>

int main(void)
{
    NSString *numberString = @"5";

    printf("The number is %i\n", [numberString
        intValue]);

    return 0;
}
```

### 列表 3.17 创建 stringtio.m。

```
include $(GNUSTEP_MAKEFILES)/common.make

TOOL_NAME = stringtio
stringtio_OBJC_FILES = stringtio.m

include $(GNUSTEP_MAKEFILES)/tool.make
```

### 列表 3.18 GNUmakefile 文件。

### 提示

- 你可以在 http://developer.apple.com/mac/library/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/Reference/NSString.html 上找到 NSString 对象可以接收的所有消息。
- 像 intValue 这样内置于对象中的函数称为方法。

```
#include <stdio.h>

int main()
{
    enum day
    {
        Sunday,
        Monday,
        Tuesday,
        Wednesday,
        Thursday,
        Friday,
        Saturday
    };

    enum day today = Friday;

    .
    .
    .
}
```

### 列表 3.19 开始 enumeration.m。

## 使用枚举

Objective-C 允许你定义自己的命名类型，称为枚举。例如，你可以告诉 Objective-C，一个名为 day 的枚举包含以一周中的天命名的值，如下所示：

```
enum day
{
    Sunday,
    Monday,
    Tuesday,
    Wednesday,
    Thursday,
    Friday,
    Saturday
};
```

然后你可以将该类型的变量赋值为其中一个允许的命名值：

```
enum day today = Friday;
```

### 创建枚举：

- 1. 创建一个名为 enumeration.m 的新程序。
- 2. 在 enumeration.m 中，输入列表 3.19 所示的代码。

该代码创建枚举，并将变量 today 赋值为一个允许的命名值。

- 3. 添加代码以测试 today 是否为 Friday（列表 3.20）。
- 4. 保存 enumeration.m。
- 5. 运行 enumeration.m 程序。
- 你应该看到以下内容：
- Today is Friday.

```
#include <stdio.h>

int main()
{
    enum day
    {
        Sunday,
        Monday,
        Tuesday,
        Wednesday,
        Thursday,
        Friday,
        Saturday
    };

    enum day today = Friday;

    if(today == Friday){
        printf("Today is Friday. ");
    }

    return 0;
}
```

### 列表 3.20 enumeration.m 程序。

## 创建函数

本章全面介绍函数，函数是你可以调用以使其运行的代码块——除非你调用它们，否则它们不会运行。

迄今为止，我们讨论过的程序中的代码在程序启动时会自动执行。但函数不同；你必须在代码中显式地按名称调用函数，其代码才会运行。这意味着，使用函数，你可以将代码分解为更小的部分并逐个攻克。

在 Objective-C 中，函数是构建自定义对象途径上的一个关键步骤。对象允许你将数据和函数（当内置于对象时称为方法）打包在一起，如你很快将看到的那样。

以下是创建名为 greeter() 的函数的示例：

```
#include <stdio.h>

void greeter(void)
{
    printf("Hello there.");
}
.
.
.
```

请注意函数的结构：在其名称（此处为 greeter）前面，你指定一个返回类型，该类型指示函数可以返回的数据项的类型。由于 greeter() 不返回任何数据，因此返回类型为 void。

然后，在名称后面的括号中是参数列表；这些是你传递给函数以让其执行工作的数据项。由于 greeter() 函数不接受任何参数，它也为参数列表使用 void。然后是函数体——即调用函数时实际运行的代码——用花括号 { 和 } 括起来。在此示例中，greeter() 函数仅显示一条消息：“Hello there。”

整个内容——即给出函数返回类型、名称和参数列表的那一行，以及函数体——称为函数的定义。

你可以按名称调用 greeter() 函数，从 main() 函数中的代码运行它——main() 本身也是一个函数：

```
#include <stdio.h>

void greeter()
{
    printf("Hello there.");
}

int main()
{
    greeter();
    return 0;
}
```

现在，当你的程序运行时，它将通过调用 main() 函数自动启动。main() 函数中的代码包含对 greeter() 函数的调用，该函数随后会显示其消息。很好。

你将在这里了解函数的完整内容：如何向函数传递数据，如何从函数返回数据，如何传递指针以直接访问调用代码中的数据，如何使函数调用自身（一个称为递归的过程），以及如何设置指向函数的指针并使用这些指针调用它们。

```
#include <stdio.h>

void greeter()
{
    printf("Hello there.");
}

.
.
.
```

### 列表 4.1 开始 function.m。

```
#include <stdio.h>

void greeter()
{
    printf("Hello there.");
}

int main()
{
    greeter();
    return 0;
}
```

### 列表 4.2 function.m 程序。

### 定义函数

在本章的第一个任务中，我们将使用章节开头介绍的示例：greeter() 函数。

### 创建函数：

- 1. 创建一个名为 function.m 的新程序。
- 2. 在 function.m 中，输入列表 4.1 所示的代码。该代码创建 greeter() 函数。
- 3. 添加列表 4.2 所示的代码。该代码添加 main() 函数和对 greeter() 函数的调用。
- 4. 保存 function.m。
- 5. 运行 function.m 程序。你应该看到以下内容：Hello there。

### 使用原型声明函数

在前一个示例中，我们在调用之前在代码中定义了函数，因此 Objective-C 在调用前就知道 `greeter()` 函数。但函数定义也可以出现在代码中对该函数的调用之后，如下所示：

```
#include <stdio.h>

int main()
{
    greeter();
    return 0;
}

void greeter()
{
    printf("Hello there. ");
}
```

在这种情况下，你必须使用函数原型告诉 Objective-C 有关 `greeter()` 函数的信息：

```
#include <stdio.h>

void greeter(void);

int main()
{
    greeter();
    return 0;
}

void greeter()
{
    printf("Hello there. ");
}
```


```
#include <stdio.h>

void greeter(void);
.
.
.
void greeter()
{
 printf("Hello there. ");
}

```

清单 4.3 functionprototype.m 的起始代码。

函数原型与声明函数的行（花括号内函数体前面的那一行）非常相似，区别在于你要移除任何函数参数的名称（只保留它们的类型），并在原型末尾加上分号。

函数原型也称为函数声明（与包含函数体的函数定义相对）。

你也可以将函数原型放在头文件中，头文件名以 .h 结尾，然后如这里的清单所示，通过 stdio.h 包含它们。该包含语句会包含 stdio.h 头文件，而该头文件包含了 printf() 等函数的原型。

```
#include <stdio.h>

void greeter(void);

int main()
{
 greeter();

 return 0;
}

void greeter()
{
 printf("Hello there. ");
}

```

清单 4.4 functionprototype.m 程序。

### 创建函数原型：

- 1. 创建一个名为 functionprototype.m 的新程序。
- 2. 在 functionprototype.m 中，输入清单 4.3 所示的代码。这段代码在 main() 函数之后创建 greeter() 函数，并在 main() 函数之前添加一个原型，以便 Objective-C 了解 greeter() 函数。
- 3. 添加 main() 函数以调用 greeter() 函数（清单 4.4）。
- 4. 保存 functionprototype.m。
- 5. 运行 functionprototype.m 程序。你应该看到以下输出：Hello there。

## 向函数传递参数

你可以向函数传递数据，以便它们对这些数据进行操作。例如，你可以创建一个名为 adder() 的函数，用于将两个整数相加并显示结果。

要指示函数接受哪些参数，在定义函数时，需在函数名后的括号中包含参数列表。例如，adder() 函数接受两个参数：要相加的两个整数，我们将其命名为 x 和 y：

```
void adder(int x, int y)
```

现在，在函数体中，你可以将第一个参数称为 x，将第二个参数称为 y。

另一方面，当你创建函数原型时（即在代码中定义函数之前调用它），你要省略参数名称，而只包含类型：

```
void adder(int, int);
```

现在你可以编写 adder() 函数的函数体，将两个整数相加，并通过名称 x 和 y 引用它们：

```
void adder(int x, int y)
{
    printf("%i + %i = %i", x, y, x + y);
}
```

**提示**

你在列表中每个参数名称之前指定其类型（此处为 int）。

### 向函数传递参数：

- 1. 创建一个名为 functionargs.m 的新程序。
- 2. 在 functionargs.m 中，输入清单 4.5 所示的代码。这段代码创建 adder() 函数。
- 3. 输入代码以指定 main() 函数以及调用 adder() 函数来计算 5 加 10（清单 4.6）。
- 4. 保存 functionargs.m。
- 5. 运行 functionargs.m 程序。你应该看到以下输出：5 + 10 = 15

```
#include <stdio.h>

void adder(int x, int y)
{
 printf("%i + %i = %i", x, y, x + y);
}

int main()
{
 int value1 = 5, value2 = 10;

 adder(value1, value2);

 return 0;
}
```

清单 4.6 functionargs.m 程序。

## 从函数返回值

除了向函数传递数据外，你还可以让函数返回数据。它们可以返回单个数据项（例如整数），也可以返回数组或对象。

要指示函数返回一个值，你需要先在函数定义或声明中指定该数据值的类型。例如，你可以修改前一个任务中的 adder() 函数，使其返回一个保存传递给它的两个值之和的整数值，如下所示：

```
int adder(int x, int y)
```

要实际返回传递给 adder() 函数的两个值之和，你需要使用 return 语句：

```
int adder(int x, int y)
{
    return x + y;
}
```

其工作原理如下：要从函数返回一个值，你需要将要返回的值放在 return 关键字后面。

现在，当你调用 adder() 函数并向其传递数据时，调用本身将被函数的返回值替换。因此，要将 5 和 10 相加并显示结果，可以使用以下代码：

```
int value1 = 5, value2 = 10;
printf("%i + %i = %i", value1, value2,
       adder(value1, value2));
```

### 从函数返回值：

- 1. 创建一个名为 functionreturn.m 的新程序。
- 2. 在 functionreturn.m 中，输入清单 4.7 所示的代码。这段代码创建 adder() 函数，并将其设置为返回传递给它的两个整数之和。
- 3. 添加代码以调用 adder() 函数并向其传递两个整数（清单 4.8）。
- 4. 保存 functionreturn.m。
- 5. 运行 functionreturn.m 程序。你应该看到以下输出：5 + 10 = 15

```
#include <stdio.h>

int adder(int x, int y)
{
    return x + y;
}

int main()
{
    int value1 = 5, value2 = 10;

    printf("%i + %i = %i", value1, value2,
           adder(value1, value2));

    return 0;
}
```

清单 4.8 functionreturn.m 程序。

## 使用函数作用域

作用域是指数据项的可见范围。函数定义其自己的作用域。也就是说，当你在函数中定义一个变量时，它将成为该函数的局部变量，并优先于同名变量的其他版本。例如，你可以定义一个名为 number 的整数并将其设置为 1，如下所示：

```
int number = 1;
```

然后你还可以在函数内部定义一个名为 number 的整数：

```
int number = 1;
```

```
void function(void)
{
    int number = 2;
    printf(
    "In the function the number is %i\n",
    number);
}
```

number 的局部版本将在函数中优先使用，因此这里的 printf() 语句将显示 number 的值为 2。如果 number 在函数中未被局部定义，则将使用函数外部的版本，printf() 语句将显示值为 1。

在 Objective-C 中，任何代码块（即用花括号括起来的代码，例如函数体或 if 语句块）都定义其自己的作用域，因此局部变量将始终优先于代码块外部定义的变量。

### 使用函数作用域：

- 1. 创建一个名为 functionscope.m 的新程序。
- 2. 在 functionscope.m 中，输入清单 4.9 所示的代码。这段代码声明一个名为 number 的整数，在 main() 中显示其值，然后调用一个函数。

```
#include <stdio.h>
void function(void);
int number = 1;
int main()
{
    printf("In main the number is %i\n",
    number);
    function();
    return 0;
}
.
.
.
```

清单 4.9 functionscope.m 的起始代码。

```
#include <stdio.h>
void function(void);
int number = 1;
int main()
{
    printf("In main the number is %d\n", number);
    function();
    return 0;
}

void function(void)
{
    int number = 2;
    printf(
    "In the function the number is %d\n",
    number);
    {
    int number = 3;
    printf(
    "In the block the number is %d\n",
    number);
    }
    printf(
    "After the block the number is %d\n",
    number);
}
```

清单 4.10 functionscope.m 程序。

- 3. 添加一个函数，在局部以及代码块中重新定义 number（清单 4.10）。
- 4. 保存 functionscope.m。
- 5. 运行 functionscope.m 程序。你应该看到以下输出：
  In main the number is 1
  In the function the number is 2
  In the block the number is 3
  After the block the number is 2

## 向函数传递指针

当你向函数传递一个指针时，该函数可以使用该指针更改调用代码中的数据。例如，下面的示例将一个指针传递给一个更改变量的函数：

```
int data = 1;

int* datapointer = &data;

printf("Before changer(), data = %i\n", data);

changer(datapointer);

printf("After changer(), data = %i\n", data);
```

```
void changer(int* pointer)
{
    *pointer = 2;
}
```

### 向函数传递指针：

- 1. 创建一个名为 functionpasspointers.m 的新程序
- 2. 在 functionpasspointers.m 中，输入清单 4.11 所示的代码。这段代码将一个指针传递给名为 changer() 的函数。

```
#include <stdio.h>
void changer(int*);

int main()
{
    int data = 1;

    int* datapointer = &data;

    printf("Before changer(), data = %i\n", data);

    changer(datapointer);

    printf("After changer(), data = %i\n", data);

    return 0;
    .
    .
    .
}
```

清单 4.11 functionpasspointers.m 的起始代码。





```c
#include <stdio.h>
void changer(int*);

int main()
{
    int data = 1;

    int* datapointer = &data;

    printf("Before changer(), data = %i\n",
           data);

    changer(datapointer);

    printf("After changer(), data = %i\n",
           data);

    return 0;
}

void changer(int* pointer)
{
    *pointer = 2;
}
```

清单 4.12 functionpasspointers.m 程序。

- 3. 添加 changer() 函数的代码，该函数会更改调用函数中的数据（清单 4.12）。
- 4. 保存 functionpasspointers.m。
- 5. 运行 functionpasspointers.m 程序。您应该会看到以下内容：
- Before changer(), data = 1
- After changer(), data = 2

## 将数组传递给函数

您也可以将数组传递给函数。例如，以下示例将对数组元素求和并返回总和：

```c
int data[] = {1, 2, 3, 4};

int total = adder(data,
sizeof(data)/sizeof(int));

printf("The total is %i\n", total);

long adder(int array[], int number_elements)
{
  long sum = 0;
  int loop_index;

  for (loop_index = 0; loop_index < number_elements; loop_index++)
  sum = sum + array[loop_index];

  return sum;
}
```

### 将数组传递给函数：

- 1. 创建名为 functionpassarrays.m 的新程序。
- 2. 在 functionpassarrays.m 中，输入清单 4.13 所示的代码。该代码创建一个数组，并将其传递给名为 adder() 的函数。

```c
#include <stdio.h>

long adder(int array[], int number_elements);

int main()
{
  int data[] = {1, 2, 3, 4};

  int total = adder(data,
  sizeof(data)/sizeof(int));

  printf("The total is %i\n", total);

  return 0;
}
```
清单 4.13 functionpassarrays.m 起始版本。

```c
#include <stdio.h>

long adder(int array[], int number_elements);
int main()
{
    int data[] = {1, 2, 3, 4};

    int total = adder(data,
    sizeof(data)/sizeof(int));
    printf("The total is %i\n", total);
    return 0;
}

long adder(int array[], int number_elements)
{
    long sum = 0;
    int loop_index;

    for (loop_index = 0; loop_index < number_elements; loop_index++)
    sum = sum + array[loop_index];
    return sum;
}
```

- 3. 添加创建 adder() 函数的代码（清单 4.14）。

- 4. 保存 functionpassarrays.m。

- 5. 运行 functionpassarrays.m 程序。您应该会看到以下内容：The total is 10

清单 4.14 functionpassarrays.m 程序。

## 将常量数据传递给函数

如您所知，如果将指针传递给函数，这些函数可以更改指针所指向的数据。由于数组可以充当指针，如果将数组作为参数传递给函数，该函数可以更改您的原始数组。为避免这种情况，当您将数组的副本传递给函数时，请将其标记为常量，以便无法更改。您可以使用 const 关键字将数据标记为常量。

```c
int data[] = {1, 2, 3, 4};
int total = adder(data,
sizeof(data)/sizeof(int));
printf("The total is %i\n", total);
```

```c
long adder(const int array[], int number_elements)
{
    long sum = 0;
    int loop_index;
    for (loop_index = 0; loop_index < number_elements; loop_index++)
    sum = sum + array[loop_index];
    return sum;
}
```

在本任务中，我们将修改上一个任务的代码以使用常量数组。

### 将常量数组传递给函数：

- 1. 创建名为 functionpassconstarrays.m 的新程序。
- 2. 在 functionpassconstarrays.m 中，输入清单 4.15 所示的代码。该代码创建一个数组，并将其传递给名为 adder() 的函数，该函数的原型表明它接受常量数组。

```c
#include <stdio.h>
long adder(const int array[], int number_elements);
int main()
{
    int data[] = {1, 2, 3, 4};
    int total = adder(data,
    sizeof(data)/sizeof(int));
    printf("The total is %i\n", total);
    return 0;
}
```
清单 4.15 functionpassconstarrays.m 起始版本。

```c
#include <stdio.h>

long adder(const int array[], int number_elements);

int main()
{
   int data[] = {1, 2, 3, 4};

   int total = adder(data,
                     sizeof(data)/sizeof(int));

   printf("The total is %i\n", total);

   return 0;
}

long adder(const int array[], int number_elements)
{
   long sum = 0;
   int loop_index;

   for (loop_index = 0; loop_index < number_elements; loop_index++)
      sum = sum + array[loop_index];

   return sum;
}
```

清单 4.16 functionpassconstarrays.m 程序。

- 3. 添加创建 adder() 函数的代码，在函数参数列表中将传递给该函数的数组标记为常量（清单 4.16）。

- 4. 保存 functionpassconstarrays.m。

- 5. 运行 functionpassconstarrays.m 程序。您应该会看到以下内容：The total is 10

## 使用递归

在 Objective-C 中，函数可以调用自身，这个过程称为递归，并且这个过程通常很有用。例如，假设您正在编写一个计算阶乘的函数：例如，6! = 6 × 5 × 4 × 3 × 2 × 1 = 720。以下是一个通过递归调用自身来计算阶乘的函数：

```c
int factorial(int value)
{
    if (value == 1) {
        return value;
    } else {
        return value * factorial(value - 1);
    }
}
```

让我们使用此函数来计算 6!。

### 使用递归：

- 1. 创建名为 functionrecursion.m 的新程序。
- 2. 在 functionrecursion.m 中，输入清单 4.17 所示的代码。该代码调用 factorial() 函数，并向其传递值 6。
- 3. 添加实现递归 factorial() 函数的代码（清单 4.18）。
- 4. 保存 functionrecursion.m。
- 5. 运行 functionrecursion.m 程序。您应该会看到以下内容：6! = 720

```c
#include <stdio.h>
int main()
{
    printf("6! = %i\n", factorial(6));
    return 0;
}
```
清单 4.17 functionrecursion.m 起始版本。

```c
#include <stdio.h>
int factorial(int value);
int main()
{
    printf("6! = %i\n", factorial(6));
    return 0;
}
int factorial(int value)
{
    if (value == 1) {
        return value;
    } else {
        return value * factorial(value - 1);
    }
}
```
清单 4.18 functionrecursion.m 程序。

```c
#include <stdio.h>

void printem(void);

void caller_function(void (*pointer_to_function)(void));

int main()
{
    caller_function(printem);
    return 0;
}

void printem(void)
{
    printf("Hello there");
}
```

清单 4.19 functionpointers.m 起始版本。

## 使用函数指针

在 Objective-C 中，函数名实际上是指针。您可以将函数名传递给其他函数，在接收函数中，如果将其视为指针，则可以调用传递的函数名。

例如，您可以将函数名传递给名为 caller_function() 的函数，它将调用传递的函数：

```c
void caller_function(void (*pointer_to_function)(void))
{
    (*pointer_to_function)();
}
```

### 调用函数指针：

- 1. 创建名为 functionpointers.m 的新程序。

- 2. 在 functionpointers.m 中，输入清单 4.19 所示的代码。

此代码设置一个名为 printem() 的函数，并将其名称传递给 caller_function()。

- 3. 添加实现 caller_function() 的代码，它将调用您传递给它的函数指针（清单 4.20）。
- 4. 保存 functionpointers.m。
- 5. 运行 functionpointers.m 程序。您应该会看到以下内容：
- Hello there

```c
#include <stdio.h>

void printem(void);

void caller_function(void (*pointer_to_function)(void));

int main()
{
    caller_function(printem);

    return 0;
}

void printem(void)
{
    printf("Hello there");
}

void caller_function(void (*pointer_to_function)(void))
{
    (*pointer_to_function)();
}
```

清单 4.20 functionpointers.m 程序。

## 类和对象

如第 1 章所述，面向对象编程的引入是为了让您处理更大的编程问题，让您将编程组件封装到易于记忆的对象中。

第 1 章中使用的示例是冰箱。您不需要在代码中自行启动泵、调节温度和启动压缩机，而是将所有这些操作封装到一个对象中，该对象包含数据（例如温度）和方法（即函数，例如 startCompressor()），形成一个易于记忆的对象：冰箱。您只需将食物放入冰箱，冰箱就会为您冷却食物；所有实现细节都对您隐藏。

Objective-C 面向对象编程（OOP）让您使用类和对象。类就像饼干模具——它们指定您可以创建的饼干——而这些饼干就是对象。因此，您首先创建一个类，指定对象的数据和方法（即内置函数），然后创建该类的对象。




Objective-C 有自己用于类和对象的语法，如果你之前没有用 Objective-C 编程过，这种语法需要一点时间来学习。本章将剖析下面这个例子。这个例子定义一个类，然后创建该类的一个对象，接着在该对象中存储一个整数，最后打印存储的整数：

```objective-c
#include <stdio.h>
#include <Foundation/Foundation.h>
@interface Container: NSObject
{
    int number;
}
-(void) setNumber: (int) n;
-(int) intValue;
@end
@implementation Container
-(void) setNumber: (int) n
{
    number = n;
}
-(int) intValue
{
    return number;
}
@end
int main(void)
{
    Container *object = [Container new];
    [object setNumber: 5];
    printf("The number is %i\n", [object intValue]);
    return 0;
}
```

这段代码的运行结果如下：

The number is 5

除了使用这种不同的语法之外，你与对象的通信是通过向它们发送消息，而不是直接调用对象方法。例如，要向名为 object 的对象的 setNumber: 方法发送消息，以将其内部存储的数字设置为 5，你可以这样发送消息：[object setNumber: 5]；

Objective-C 类通常基于 Foundation 类 NSObject，因此如果你使用 Linux、UNIX 或 Windows，需要创建一个 GNUmakefile，确保你位于与该文件相同的目录中，并在 GNUStep shell 中输入 make（有关设置环境变量以使用 make 的更多信息，请参见第 3 章的介绍）。如果你在名为 xxxx.m 的文件中输入代码，你的 GNUmakefile 文件应该如下所示：

```
include ${GNUSTEP_MAKEFILES}/common.make
TOOL_NAME = xxxx
xxxx_OBJC_FILES = xxxx.m
include ${GNUSTEP_MAKEFILES}/tool.make
```

然后要运行你的代码，在 GNUStep 命令提示符下输入：
./obj/xxxx

## 创建 Objective-C 类和对象

在此任务中，你将了解如何创建类和对象，以便概览 Objective-C 语法。后续任务将填充细节。

### 创建类和对象：

- 1. 创建一个扩展名为 .m 的新程序文件。
- 2. 要创建类，你需要创建一个 @interface 部分，它列出类中的数据和方法原型，以及一个 @implementation 部分，它提供方法的实现体，语法如清单 5.1 所示。

```objective-c
#include <Foundation/Foundation.h>
@interface class_name: NSObject
{
    data_type variable_name;
    data_type variable_name;
}
-(return_type) object_method_name;
+(return_type) class_method_name;
@end

@implementation class_name
-(return_type) object_method_name
{
    [code]
}
+(return_type) class_method_name
{
    [code]
}
@end
```

清单 5.1 创建类。

```objective-c
#include <Foundation/Foundation.h>
@interface class_name: NSObject
{
    data_type variable_name;
    data_type variable_name;
}
-(return_type) object_method_name;
+(return_type) class_method_name;
@end

@implementation class_name
-(return_type) object_method_name
{
    [code]
}

+(return_type) class_method_name
{
    [code]
}
@end

int main(void)
{
    [class_name class_method_name];
    class_name *object = [class_name new];
    [object object_method_name];
    return 0;
}
```

清单 5.2 使用类方法并创建对象。

- 3. 在 main() 函数中，你通过将方法名作为消息发送给 class_name 来执行类方法：[class_name class_method_name]。你也可以使用 new 消息创建对象（在 Objective-C 中对象作为指针处理），如下所示：class_name *object = [class_name new]。然后你可以通过将方法名作为消息发送给对象来执行对象方法，如下所示：[object object_method_name]。清单 5.2 显示了代码。

- **提示**

类方法（名称前带有 "+" 号定义）可以仅使用类名来运行，而对象方法（名称前带有 "-" 号定义）要求你在运行前先创建一个对象。

### 使用类方法

类方法是你可以仅使用类名来执行的方法——不需要对象。你在类的接口部分和 @implementation 部分中，在方法名称前加上加号 "+" 来定义类方法，如下所示，其中一个类返回一些文本：

```objective-c
#include <stdio.h>
#include <Foundation/Foundation.h>

@interface Container
+ (const char *) classMethod;
@end

@implementation Container
+ (const char *) classMethod
{
    return "Hello there.";
}
@end
```

现在你可以通过将方法名作为消息发送给类来执行类方法，如下所示：

```objective-c
int main(void)
{
    printf("%s\n", [Container
                    classMethod]);
    return 0;
}
```

你将在此任务中看到此示例的运行效果。

```objective-c
#include <stdio.h>
#include <Foundation/Foundation.h>

@interface Container
+ (const char *) classMethod;
@end

@implementation Container
+ (const char *) classMethod
{
    return "Hello there.";
}
@end

.
.
.
```

清单 5.3 启动 classmethod.m。

### 创建并执行类方法：

- 1. 创建一个名为 `classmethod.m` 的新程序。
- 2. 在 `classmethod.m` 中，输入清单 5.3 所示的代码。
- 此代码创建一个名为 Container 的类，其中有一个名为 classMethod 的方法，用于返回一个字符串。
- 3. 添加 `main()` 函数来执行 `classMethod` 并显示返回的字符串（清单 5.4）。
- 4. 保存 `classmethod.m`。
- 5. 运行 `classmethod.m` 程序。
- 你应该看到以下内容：Hello there.

```objective-c
#include <stdio.h>
#include <Foundation/Foundation.h>

@interface Container
+ (const char *) classMethod;
@end

@implementation Container
+ (const char *) classMethod
{
    return "Hello there.";
}
@end

int main(void)
{
    printf("%s\n", [Container classMethod]);
    return 0;
}
```

清单 5.4 classmethod.m 程序。

### 创建对象

在此任务中，你将开始创建对象。这里，你将简单地创建一个类，带有一个空的 @interface 部分（同时指示该类派生自 NSObject 类）和一个空的 @implementation 部分：

```objective-c
@interface FirstClass : NSObject
@end

@implementation FirstClass
@end
```

你将通过向类传递 new 消息来创建对象，然后显示消息 "Object created."，如下所示：

```
FirstClass *object = [FirstClass new];
printf("Object created.\n");
return 0;
```

### 创建对象：

- 1. 创建一个名为 object.m 的新程序。
- 2. 在 object.m 中，输入清单 5.5 所示的代码。
-     此代码创建 FirstClass 类。
- 3. 添加代码以创建 FirstClass 类的新对象，并显示一条指示对象已创建的消息（清单 5.6）。
- 4. 保存 object.m。
- 5. 运行 object.m 程序（编译代码时忽略关于未使用变量 "object" 的警告）。
-     你应该看到以下内容：
-     Object created.

```objective-c
#include <stdio.h>
#include <Foundation/Foundation.h>
@interface FirstClass : NSObject
@end
@implementation FirstClass
@end
.
.
.
```

清单 5.5 启动 object.m。

```objective-c
#include <stdio.h>
#include <Foundation/Foundation.h>
@interface FirstClass : NSObject
@end
@implementation FirstClass
@end
int main(void)
{
FirstClass *object = [FirstClass new];
printf("Object created.\n");
return 0;
}
```

清单 5.6 object.m 程序。

### 创建对象方法

```objective-c
#include <stdio.h>
#include <Foundation/Foundation.h>

@interface ClassWithMethod : NSObject
- (const char *) stringValue;
@end

@implementation ClassWithMethod
- (const char *) stringValue
{
    return "Hello there.";
}
@end

. . .
```

清单 5.7 启动 objectmethod.m。

虽然你可以仅使用类名来执行类方法，但你需要一个对象才能执行对象方法——而且对象方法更有用，因为类方法在数据存储方面有对象方法没有的限制。你在类中通过在 @interface 部分和 @implementation 部分中将方法的原型和定义前加上减号 "-" 来定义对象方法，如下所示，我们在此创建一个名为 stringValue 的对象方法，用于返回一个字符串：

```objective-c
@interface ClassWithMethod : NSObject
- (const char *) stringValue;
@end
```

```objective-c
@implementation ClassWithMethod
- (const char *) stringValue
{
    return "Hello there.";
}
@end
```

```objective-c
#include <stdio.h>
#include <Foundation/Foundation.h>

@interface ClassWithMethod : NSObject
- (const char *) stringValue;
@end

@implementation ClassWithMethod
- (const char *) stringValue
{
    return "Hello there.";
}
@end

int main(void)
{
    ClassWithMethod *object = [ClassWithMethod new];
    printf("%s\n", [object stringValue]);
    return 0;
}
```

清单 5.8 objectmethod.m 程序。

### 创建对象方法：

- 1. 创建一个名为 objectmethod.m 的新程序。
- 2. 在 objectmethod.m 中，输入清单 5.7 所示的代码。此代码创建 ClassWithMethod 类及其中的 stringValue 方法。
- 3. 添加代码以从 main() 函数执行 stringValue 对象方法（清单 5.8）。
- 4. 保存 objectmethod.m。
- 5. 运行 objectmethod.m 程序。你应该看到以下内容：Hello there.




## 在对象中存储数据

在上一个任务中，你了解了如何在对象中设置方法。但对象可以同时包含方法和数据。在这个任务中，你将了解如何在对象中存储数据。你还将了解如何将参数传递给对象方法。

你将数据设置为 @interface 部分中的变量。然后你的代码可以在 @implementation 部分的方法中按名称访问这些变量。例如，这里的代码存储一个整数：

```
@interface Container: NSObject
{
    int number;
}
-(void) setNumber: (int) n;
-(int) intValue;
@end
```

```
@implementation Container
-(void) setNumber: (int) n
{
    number = n;
}
@end
```

然后你可以执行这个类的对象，向它发送值 5 进行存储：[object setNumber: 5];

### 如何在对象中存储数据：

- 1. 创建一个名为 objectdata.m 的新程序。
- 2. 在 objectdata.m 中，输入清单 5-9 所示的代码。

这段代码设置了一个名为 number 的内部整数和一个名为 setNumber 的方法，用于在该整数中存储值。

```
#include <stdio.h>
#include <Foundation/Foundation.h>

@interface Container: NSObject
{
    int number;
}
-(void) setNumber: (int) n;
-(int) intValue;
@end

@implementation Container
-(void) setNumber: (int) n
{
    number = n;
}
-(int) intValue
{
    return number;
}
@end
```

清单 5-9 启动 objectdata.m。

```
#include <stdio.h>
#include <Foundation/Foundation.h>

@interface Container: NSObject
{
    int number;
}

-(void) setNumber: (int) n;
-(int) intValue;
@end

@implementation Container
-(void) setNumber: (int) n
{
    number = n;
}

-(int) intValue
{
    return number;
}
@end

int main(void)
{
    Container *object = [Container new];
    [object setNumber: 5];
    printf("The number is %i\n", [object intValue]);
    return 0;
}
```

清单 5.10 objectdata.m 程序。

- 3. 创建一个对象，设置内部存储数字的值，并显示该数字（清单 5.10）。
- 4. 保存 objectdata.m。
- 5. 运行 objectdata.m 程序。
  - 你应该看到以下内容：
  - The number is 5

## 向方法传递多个参数

当你向方法传递多个参数时，可以为参数命名以便区分。例如，你可以创建一个接受两个数字的方法，并将第二个参数命名为 second（你可以选择任何名称）：

```
- (void) setNumbers: (int) n1 second: (int) n2;
```

然后在调用此方法时，你按名称指定第二个参数的值：

```
[object setNumbers: 5 second: 10];
```

### 如何向方法传递多个参数：

- 1. 创建一个名为 multipleargs.m 的新程序。
- 2. 在 multipleargs.m 中，输入清单 5.11 所示的代码。

这段代码创建了 setNumbers 方法，它可以接受两个参数。

```
#include <stdio.h>
#include <Foundation/Foundation.h>
@interface Container: NSObject
{
    int number1;
    int number2;
}
-(void) setNumbers: (int) n1 second:
    (int) n2;
-(int) intValue1;
-(int) intValue2;
@end

@implementation Container
-(void) setNumbers: (int) n1 second:
    (int) n2
{
    number1 = n1;
    number2 = n2;
}
-(int) intValue1
{
    return number1;
}
-(int) intValue2
{
    return number2;
}
@end
```

清单 5.11 启动 multipleargs.m。

```
#include <stdio.h>
#include <Foundation/Foundation.h>
@interface Container: NSObject
{
    int number1;
    int number2;
}
-(void) setNumbers: (int) n1 second:
    (int) n2;
-(int) intValue1;
-(int) intValue2;
@end

@implementation Container
-(void) setNumbers: (int) n1 second:
    (int) n2
{
    number1 = n1;
    number2 = n2;
}
-(int) intValue1
{
    return number1;
}
-(int) intValue2
{
    return number2;
}
@end

int main(void)
{
    Container *object = [Container new];
    [object setNumbers: 5 second: 10];
    printf("The first number is %i\n",
    [object intValue1]);
    printf("The second number is %i\n",
    [object intValue2]);
    return 0;
}
```

- 3. 添加调用 setNumbers 方法的代码（清单 5.12）。
- 4. 保存 multipleargs.m。
- 5. 运行 multipleargs.m 程序。

你应该看到以下内容：
The first number is 5
The second number is 10

清单 5.12 multipleargs.m 程序。

## 将接口存储在头文件中

在 Objective-C 中，通常将类声明的接口部分（由 @interface 关键字声明的部分）放在扩展名为 .h 的独立头文件中。为了简单起见，我们在这里没有这样做，但该过程很简单。你只需将类的 @implementation 部分存储在诸如 header.h 之类的文件中。

```
#include <Foundation/Foundation.h>
@interface Container: NSObject
{
 int number;
 }
 -(void) setNumber: (int) n;
 -(int) intValue;
 @end
```

然后在程序中包含 header.h：

```
#include "header.h"
```

### 如何将接口存储在头文件中：

- 1. 创建一个名为 header.m 的新程序。
- 2. 在 header.m 中，输入清单 5.13 所示的代码。

这段代码只是我们的示例，它允许你在对象中存储数字，且接口部分在 header.h 中（确保在代码顶部使用 #include "header.h" 行）。

```
#include "header.h"
#include <stdio.h>
#include <Foundation/Foundation.h>

@implementation Container
-(void) setNumber: (int) n
{
 number = n;
}
-(int) intValue
{
 return number;
}
@end

int main(void)
{
 Container *object = [Container new];
 [object setNumber: 5];
 printf("The number is %i\n", [object intValue]);
 return 0;
}
```

清单 5.13 header.m 程序。

- 3. 保存 header.m。
- 4. 在与 header.m 相同的目录中创建 header.h 并添加清单 5.14 所示的代码

```
#import <Foundation/Foundation.h>
@interface Container: NSObject
{
   int number;
}
-(void) setNumber: (int) n;
-(int) intValue;
@end
```

清单 5.14 header.h 文件。

- 5. 保存 header.h。
- 6. 运行 header.m 程序。
  - 你应该看到以下内容：
  - The number is 5

## 将实现添加到头文件中

Objective-C 允许你将类的实现（@implementation 关键字之后的部分）与接口一起存储在头文件中（参见上一个任务）。

### 如何将接口和实现存储在头文件中：

- 1. 创建一个名为 header2.m 的新程序。
- 2. 在 header2.m 中，输入清单 5.15 所示的代码。
- 3. 保存 header2.m。
- 4. 将 Container 类的接口和实现代码添加到 header2.h（清单 5.16）。
- 5. 保存 header2.h。
- 6. 运行 header2.m 程序。你应该看到以下内容：The number is 5

```
#include "header2.h"
#include <stdio.h>
#include <Foundation/Foundation.h>
int main(void)
{
   Container *object = [Container new];
   [object setNumber: 5];
   printf("The number is %i\n", [object intValue]);
   return 0;
}
```

清单 5.15 header2.m 程序。

```
#include <Foundation/Foundation.h>
@interface Container: NSObject
{
   int number;
}
-(void) setNumber: (int) n;
-(int) intValue;
@end
#import "Container"
@implementation Container
-(void) setNumber: (int) n
{
   number = n;
}
-(int) intValue
{
   return number;
}
@end
```

清单 5.16 header2.h 文件。

```
#include "container.h"
#include <stdio.h>
#include <Foundation/Foundation.h>

int main(void)
{
    Container *object = [Container new];
    [object setNumber: 5];
    printf("The number is %i\n",
           [object intValue]);
    return 0;
}
```

清单 5.47 main.m 程序。

```
#include <Foundation/Foundation.h>
@interface Container: NSObject
{
    int number;
}
-(void) setNumber: (int) n;
-(int) intValue;
@end
```

清单 5.48 container.h 文件。

## 链接多个文件

你可以链接多个文件以创建单个可执行文件。你只需修改 make 文件（GNUmakefile）以列出所有 .m 文件，如下所示：

```
include $(GNUSTEP_MAKEFILES)/common.make

TOOL_NAME = main
main_OBJC_FILES = main.m container.m

include $(GNUSTEP_MAKEFILES)/tool.make
```

在这个任务中，你将基于三个文件（main.m、container.h 和 container.m）创建一个可执行文件。

### 如何链接多个文件：

- 1. 创建一个名为 main.m 的新程序。
- 2. 在 main.m 中，输入清单 5.17 所示的代码。
- 3. 保存 main.m。
- 4. 创建一个名为 container.h 的新文件。
- 5. 在 container.h 中，输入清单 5.18 所示的代码。
- 6. 保存 container.h。
- 7. 创建一个名为 container.m 的新文件。

续下页



- 8. 在 container.m 中，输入清单 5.19 所示的代码。
- 9. 保存 container.m。
- 10. 创建名为 GNUmakefile 的新文件。
- 11. 在 GNUmakefile 中，输入清单 5.20 所示的代码。
- 12. 保存 GNUmakefile。
- 13. 运行 main.m 程序。你应该看到以下内容：The number is 5

```objc
#include "container.h"
#include <Foundation/Foundation.h>
@implementation Container
-(void) setNumber: (int) n
{
    number = n;
}
-(int) intValue
{
    return number;
}
@end
```

清单 5.19 container.m 程序。

```makefile
include $(GNUSTEP_MAKEFILES)/common.make
TOOL_NAME = main
main_OBJC_FILES = main.m container.m
include $(GNUSTEP_MAKEFILES)/tool.make
```

清单 5.20 GNUmakefile 文件。

```objc
#include <stdio.h>
#include <Foundation/Foundation.h>

@interface Container: NSObject
{
	int number;
}
-(void) setNumber: (int) n;
-(int) intValue;
-(Container*) init: (int) n;
@end
...
```

清单 5.21 启动 constructor.m。

## 使用构造函数

在 Objective-C 以及许多面向对象编程语言中，你可以使用构造函数，这是一种在创建对象时用于初始化对象数据的特殊方法。构造函数可以命名为任意名称，但通常命名为 init。构造函数返回对象的指针，你可以通过调用超类的 init 方法来获取该指针（超类是当前类派生自的类，通常是 NSObject）。

```objc
-(Container*) init: (int) n
{
	self = [super init];

	if ( self ) {
		[self setNumber: n];
	}

	return self;
}
```

在你的代码中，创建对象时可以向构造函数传递值。例如，以下代码将对象中存储的数字初始化为 3：

```objc
Container *object = [[Container new] init: 3];
```

### 使用构造函数：

- 1. 创建名为 constructor.m 的新程序。
- 2. 在 constructor.m 中，输入清单 5.21 所示的代码。该代码使用 Container 类的接口启动 constructor.m。
- 3. 输入代码以添加类方法的实现，并使用构造函数方法创建一个新的 Container 对象，将该对象内部存储的整数初始化为 3（清单 5.22）。
- 4. 保存 constructor.m。
- 5. 运行 constructor.m 程序。你应该看到以下内容：The number is 3

```objc
#include <stdio.h>
#include <Foundation/Foundation.h>

@interface Container: NSObject
{
    int number;
}

-(void) setNumber: (int) n;
-(int) intValue;
-(Container*) init: (int) n;
@end

@implementation Container
-(void) setNumber: (int) n
{
    number = n;
}

-(int) intValue
{
    return number;
}

-(Container*) init: (int) n
{
    self = [super init];

    if ( self ) {
        [self setNumber: n];
    }

    return self;
}
@end

int main(void)
{
    Container *object = [[Container new]
        init: 3];
    printf("The number is %i\n", [object
        intValue]);
    return 0;
}
```

清单 5.22 constructor.m 程序。

## 面向对象编程

在本章中，我们将深入探讨 Objective-C 中的面向对象编程。

我们首先使用访问说明符——@public（默认）、@private 和 @protected——来设置对象成员（包括方法和数据成员，如变量）的访问权限。

我们还将探讨如何使用类变量，即与类（而不仅仅是对象）关联的变量（实际上，该类的所有对象都共享类变量）。

多态性也指对不同种类的对象使用相同的代码，我们也将了解它在 Objective-C 中的工作原理。

此外，我们还将探讨如何在尝试使用某个方法之前检查对象是否支持该方法，如何确定对象的类，以及更多内容。

## 关于访问说明符

有三个访问说明符：@public（默认值），不对成员的作用域施加任何限制；@private，将访问限制在声明成员的类中的代码；以及 @protected，将访问限制在定义成员的类及其派生类中的代码。

例如，你可以使用以下代码在对象外部访问该对象的公共变量：

```objc
#import <stdio.h>
#import <Foundation/NSObject.h>

@interface Access: NSObject {
@public
    int publicVariable;
}
@end

@implementation Access
@end

int main(void)
{
    Access *a = [Access new];

a->publicVariable = 1;
printf("The public variable is %i\n",
a->publicVariable);

    return 0;
}
```

- **提示**
  - 有关如何从另一个类派生一个类的讨论，请参见第 7 章“使用面向对象继承”。

在这里，我们通过 a->publicVariable 访问公共变量。给定对象的指针（此处为 a）时，你使用箭头表示法来访问对象的成员。如果你在 Linux、UNIX 或 Windows 上运行，还需要一个 GNUmakefile 文件。

```makefile
include $(GNUSTEP_MAKEFILES)/common.make

TOOL_NAME = access
access_OBJC_FILES = access.m

include $(GNUSTEP_MAKEFILES)/tool.make
```

但是，将变量声明为私有会将访问限制在其类实现的代码中，这意味着以下代码无法编译：

```objc
#import <stdio.h>
#import <Foundation/NSObject.h>

@interface Access: NSObject {
@private
int privateVariable;
}
@end

@implementation Access
@end

int main(void)
{
Access *a = [Access new];
a->privateVariable = 2;
printf("The private variable is %i\n", a->privateVariable);
return 0;
}
```

你将在即将到来的任务中了解如何使用所有三个访问说明符。

## 使用公共访问

公共访问是对象成员的默认设置，但你也可以使用 @public 访问说明符指示任何成员为公共。

### 使用公共访问：

- 1. 创建名为 access.m 的新程序文件。
- 2. 输入代码以创建名为 Access 且具有一个公共成员的新类（清单 6.1）。
- 3. 在 main() 函数中访问公共成员（清单 6.2）。
- 4. 保存 access.m。
- 5. 运行 access.m 程序。你应该看到以下内容：The public variable is 1

```objc
#import <stdio.h>
#import <Foundation/NSObject.h>

@interface Access: NSObject {
    @public
    int publicVariable;
}
@end

@implementation Access
@end
...
```

```objc
#import <stdio.h>
#import <Foundation/NSObject.h>

@interface Access: NSObject {
    @public
    int publicVariable;
}
@end

@implementation Access
@end

int main(void)
{
    Access *a = [Access new];
    a->publicVariable = 1;
    printf("The public variable is %i\n",
    a->publicVariable);
    return 0;
}
```

```objc
#import <stdio.h>
#import <Foundation/NSObject.h>

@interface Access: NSObject {
@public
    int publicVariable;
@private
    int privateVariable;
@end

@implementation Access
@end
...
```

清单 6.3 启动 access.m。

## 使用私有访问

你使用 @private 访问说明符将类成员设为私有。将成员设为私有会将对它们的访问限制在声明它们的类中的代码。

### 使用私有访问：

- 1. 打开前一个任务中的 access.m 程序进行编辑。
- 2. 在 access.m 中，输入清单 6.3 中突出显示的新代码。该代码创建一个私有数据成员。
- 3. 添加代码以尝试从对象外部访问私有数据成员（清单 6.4）。
- 4. 保存 access.m。
- 5. 尝试运行 access.m。
  当你尝试编译 access.m 时，你将收到警告或严重错误（取决于你的 Objective-C 版本及其运行平台），因为你正在尝试从对象外部访问私有成员。（请注意，将来警告将变为严重错误）。

```objc
#import <stdio.h>
#import <Foundation/NSObject.h>

@interface Access: NSObject {
@public
int publicVariable;
@private
int privateVariable;
@end

@implementation Access
@end

int main(void)
{
   Access *a = [Access new];

   a->publicVariable = 1;
   printf("The public variable is %i\n",
   a->publicVariable );

   a->privateVariable = 2;
   printf("The private variable is
%i\n", a->privateVariable );

   return 0;
}
```

清单 6.4 access.m 程序。





```objc
#import <stdio.h>
#import <Foundation/NSObject.h>

@interface Access: NSObject {
@public
int publicVariable;
@private
int privateVariable;
@protected
int protectedVariable;
}
@end

@implementation Access
@end
```

清单 6.5 access.m 入门。

## 使用受保护的访问权限

使用 @protected 访问说明符可以将类成员设置为受保护。将成员设置为受保护会将对它们的访问限制在声明它们的类及其派生类的代码中。

### 使用受保护的访问权限：

- 1. 打开上一任务中的 access.m 程序进行编辑。
- 2. 在 access.m 中，输入清单 6.5 中突出显示的新代码。此代码创建一个受保护的数据成员。
- 3. 添加清单 6.6 中所示的代码，该代码尝试从其包含对象外部访问受保护成员。
- 4. 保存 access.m。
- 5. 尝试运行 access.m。

当您尝试编译 access.m 时，将收到警告或硬错误（取决于您的 Objective-C 版本及其运行平台），因为您正在尝试从对象外部访问受保护成员。（请注意，警告将在未来变为硬错误。）

```objc
#import <stdio.h>
#import <Foundation/NSObject.h>

@interface Access: NSObject {
@public
    int publicVariable;
@private
    int privateVariable;
@protected
    int protectedVariable;
}
@end

@implementation Access
@end

int main(void)
{
    Access *a = [Access new];

    a->publicVariable = 1;
    printf("The public variable is %i\n",
        a->publicVariable);

    //a->privateVariable = 2;
    //printf("The private variable is
    %i\n", a->privateVariable);

    a->protectedVariable = 3;
    printf("The protected variable is %i\n",
        a->protectedVariable);

    return 0;
}
```

清单 6.6 object.m 程序。

## 使用类变量

您可以为类创建类变量，但有一个问题：该类的每个对象都共享同一个变量，因此如果一个对象更改了类变量，则该变量对所有对象都会更改。您使用 `static` 关键字创建类变量。

类变量通常很有用。例如，您可以使用类变量来跟踪程序中创建的特定类的对象数量。您将在本任务中执行此操作。

### 使用类变量：

- 1. 创建一个名为 classvariables.m 的新程序。
- 2. 在 classvariables.m 中，输入清单 6.7 中所示的代码。

此代码创建一个带有名为 count 的类变量的类。

- 3. 添加代码以创建两个对象并每次显示对象计数（清单 6.8）。
- 4. 保存 classvariables.m。
- 5. 运行 classvariables.m 程序。您应该看到以下内容：

TheClass 计数为 1
TheClass 计数为 2

```objc
#import <stdio.h>
#import <Foundation/NSObject.h>

@interface TheClass: NSObject
static int count;
+(int) getCount;
@end

@implementation TheClass
-(TheClass*) init
{
    self = [super init];
    count++;
    return self;
}

+(int) getCount
{
    return count;
}
@end

int main(void)
{
    TheClass *tc1 = [TheClass new];
    printf("TheClass count is %i\n",
           [TheClass getCount]);

    TheClass *tc2 = [TheClass new];
    printf("TheClass count is %i\n",
           [TheClass getCount]);

    return 0;
}
```

清单 6.8 classvariables.m 程序。

## 访问当前对象

有时，在执行对象中的代码时，您需要访问当前对象。例如，从构造函数中，您需要在完成配置后返回指向当前对象的指针。

要获取指向当前对象的指针，请使用 self 关键字。您以前见过 self，但它值得单独有一个任务。

### 访问当前对象：

- 1. 打开上一任务中的 classvariables.m 程序进行编辑。
- 2. 将基类构造函数返回的指针赋给 self 指针（清单 6.9）。
- 3. 使用 self 关键字获取指向当前对象的指针（清单 6.10）。

在此，您正在从构造函数中返回指向当前对象的指针。

```objc
#import <stdio.h>
#import <Foundation/NSObject.h>

@interface TheClass: NSObject
static int count;
+(int) getCount;
@end

@implementation TheClass
-(TheClass*) init
{
    self = [super init];
    count++;
    return self;
}

+(int) getCount
{
    return count;
}
@end

int main(void)
{
    TheClass *tc1 = [TheClass new];
    printf("TheClass count is %i\n",
           [TheClass getCount]);

    TheClass *tc2 = [TheClass new];
    printf("TheClass count is %i\n",
           [TheClass getCount]);

    return 0;
}
```

清单 6.10 带有指向当前对象的指针的 classvariables.m 程序。

## 为多种对象类型创建变量

在 Objective-C 中，id 类型可以表示任何类型的对象。当您有一个希望包含多种类型对象的变量时，这很有用。

在本任务中，您将创建两个不同类类型的对象，并将它们放入同一个 id 类型的变量中。

### 使用 id 类型：

- 1. 创建一个名为 id.m 的新程序。
- 2. 在 id.m 中，输入清单 6.11 中所示的代码。

此代码创建您将使用的两个类。

```objc
#import <stdio.h>
#include <Foundation/Foundation.h>

@interface Class1: NSObject
-(void) print;
@end

@implementation Class1
-(void) print
{
    printf("This is Class 1.\n");
}
@end

@interface Class2: NSObject
-(void) print;
@end

@implementation Class2
-(void) print
{
    printf("This is Class 2.\n");
}
@end
```

清单 6.11 id.m 入门。

- 3. 添加代码以创建两个不同类的对象，并将这些对象依次存储在 id 变量中（清单 6.12）。
- 4. 保存 id.m。
- 5. 运行 id.m 程序。

您应该看到以下内容：
这是 Class 1。
这是 Class 2。

```objc
#import <stdio.h>
#include <Foundation/Foundation.h>

@interface Class1: NSObject
-(void) print;
@end

@implementation Class1
-(void) print
{
    printf("This is Class 1.\n");
}
@end

@interface Class2: NSObject
-(void) print;
@end

@implementation Class2
-(void) print
{
    printf("This is Class 2.\n");
}
@end

int main(void)
{
    Class1 *c1 = [[Class1 new]];
    Class2 *c2 = [[Class2 new]];
    id container;

    container = c1;
    [container print];

    container = c2;
    [container print];

    return 0;
}
```

清单 6.12 id.m 程序。

## 验证对象是否属于某个类

您可以使用 isMemberOfClass: 方法来确定对象是否是某个类的成员。您将在下一任务中使用该方法来验证某个对象是否是某个类（此处称为 Class1）的成员。您可以通过向类发送 class 消息（如 [Class1 class]）来简单地获取类的名称。

### 使用 isMemberOfClass：

- 1. 创建一个名为 isMemberOfClass.m 的新程序。
- 2. 在 isMemberOfClass.m 中，输入清单 6.13 中所示的代码。此代码创建 Class1 类。

```objc
#import <stdio.h>
#include <Foundation/Foundation.h>

@interface Class1: NSObject
-(void) print;
@end

@implementation Class1
-(void) print
{
    printf("This is Class 1.\n");
}
@end
```

清单 6.13 isMemberOfClass.m 入门。





- 3. 添加代码以创建 Class1 类的对象，并验证该对象确实是 Class1 类的成员（清单 6.14）。
- 4. 保存 isMemberOfClass.m。
- 5. 运行 isMemberOfClass.m 程序。您应该看到以下内容：
- c1 是 Class1 的成员。

```objective-c
#import <stdio.h>
#include <Foundation/Foundation.h>

@interface Class1: NSObject
-(void) print;
@end

@implementation Class1
-(void) print
{
    printf("This is Class 1.\n");
}
@end

int main(void)
{
    Class1 *c1 = [Class1 new];

    if ( [c1 isMemberOfClass: [Class1
        class]] == YES )
    {
        printf("c1 is a member of Class1.\n" );
    }

    return 0;
}
```

清单 6.14 isMemberOfClass.m 程序。

## 使用 isKindOfClass 检查对象的类

```objective-c
#import <stdio.h>
#include <Foundation/Foundation.h>

@interface Class1: NSObject
-(void) print;
@end

@implementation Class1
-(void) print
{
    printf("This is Class 1.\n");
}
@end

.
.
.
```

清单 6.15 开始 isKindOfClass.m。

您也可以使用 isKindOfClass 来确定对象是否是某个类的成员。isMemberOfClass 和 isKindOfClass 之间有什么区别？您可以使用 isKindOfClass 来确定对象是否是某个类的成员——或者是从该类派生的任何类的成员。

例如，我们一直从 NSObject 类派生我们的类，而 isMemberOfClass 无法检测我们基于 NSObject 的任何类的这一事实，但 isKindOfClass 可以。

> **提示**
>
> 有关从一个类派生另一个类的所有详细信息，请参见第 7 章。

### 使用 isKindOfClass：

- 1. 创建一个名为 isKindOfClass.m 的新程序。
- 2. 在 isKindOfClass.m 中，输入清单 6.15 所示的代码。

此代码创建基于 NSObject 类的 Class1 类。

- 3. 添加代码以使用 isKindOfClass 确定 Class1 是否是 NSObject 类的一种（清单 6.16）。
- 4. 保存 isKindOfClass.m。
- 5. 运行 isKindOfClass.m 程序。
- 您应该看到以下内容：
- c1 是 NSObject 的一种。

```objective-c
#import <stdio.h>
#import <Foundation/Foundation.h>

@interface Class1: NSObject
-(void) print;
@end

@implementation Class1
-(void) print
{
	printf("This is Class 1.\n");
}
@end

int main(void)
{
	Class1 *c1 = [Class1 new];

	if ( [ c1 isKindOfClass: [NSObject class]] == YES )
	{
		printf("c1 is a kind of NSObject.\n" );
	}

	return 0;
}
```

清单 6.16 isKindOfClass.m 程序。

## 验证对象是否支持某个方法

在 Objective-C 中，对象可以支持方法。但您如何知道特定对象是否支持特定方法？要检查对象是否支持某个方法，可以使用 `respondsToSelector:` 函数。

### 检查对象是否会响应特定消息：

- 1. 创建一个名为 responds.m 的新程序。
- 2. 在 responds.m 中，输入清单 6.17 所示的代码。此代码创建名为 print 的方法的 Class1 类。
- 3. 输入代码以检查 Class1 的对象是否支持名为 print 的方法。（清单 6.18）。
- 4. 保存 responds.m。
- 5. 运行 responds.m 程序。您应该看到以下内容：c1 有一个 print 方法。

```objective-c
#import <stdio.h>
#include <Foundation/Foundation.h>

@interface Class1: NSObject
-(void) print;
@end

@implementation Class1
-(void) print
{
    printf("This is Class 1.\n");
}
@end

.
.
.
```

清单 6.17 开始 responds.m。

```objective-c
#import <stdio.h>
#include <Foundation/Foundation.h>

@interface Class1: NSObject
-(void) print;
@end

@implementation Class1
-(void) print
{
    printf("This is Class 1.\n");
}
@end

int main(void)
{
    Class1 *c1 = [Class1 new];

    if ([c1 respondsToSelector:
        @selector(print)] == YES ) {
        printf("c1 has a print method.\n");
    }

    return 0;
}
```

清单 6.18 responds.m 程序。

## 检查对象是否支持某个方法

除了检查对象是否支持特定方法外，您还可以检查类是否会创建支持特定方法的对象。要做到这一点，请使用 instancesRespondToSelector 方法。

### 验证类是否创建支持特定方法的对象：

- 1. 创建一个名为 instances.m 的新程序。
- 2. 在 instances.m 中，输入清单 6.19 所示的代码。
- 此代码创建支持 print 方法的 Class1 类。
- 3. 添加代码以检查从 Class1 类创建的对象是否将支持 print 方法（清单 6.20）。
- 4. 保存 instances.m。
- 5. 运行 instances.m 程序。
- 您应该看到以下内容：
- Class1 对象有一个 print 方法

```objective-c
#import <stdio.h>
#include <Foundation/Foundation.h>

@interface Class1: NSObject
-(void) print;
@end

@implementation Class1
-(void) print
{
    printf("This is Class 1\n");
}
@end
.
```

清单 6.19 开始 instances.m。

```objective-c
#import <stdio.h>
#include <Foundation/Foundation.h>

@interface Class1: NSObject
-(void) print;
@end

@implementation Class1
-(void) print
{
    printf("This is Class 1\n");
}
@end

int main(void)
{
    if ([Class1 instancesRespondToSelector:
        @selector(print)] == YES ) {
        printf(
        "Class1 objects have a print method\n"
        );
    }

    return 0;
}
```

清单 6.20 instances.m 程序。

## 使用面向对象继承

本章讨论从一个类派生另一个类的过程——这一过程称为继承。

您可以在 Objective-C 中从一个类派生另一个类。您从中派生的类称为基类，您从基类派生的新类称为派生类。

派生类可以继承基类的所有功能，并且还可以自定义该功能。例如，您可能有一个名为 Animal 的基类，用于创建通用动物。Animal 类可能有一个设置动物名称的方法 setName，以及另一个获取动物名称的方法 getName。然后，无论您想创建什么类型的动物，Animal 都可以作为其基类，所有派生的动物都将具有内置的 setName 和 getName 方法。

您可以将 Animal 用作其他类（例如 Cat 和 Dog）的基类。例如，如果您创建一个名为 Cat 的类，您可能希望不仅仅拥有 setName 和 getName 方法；例如，您可能还想添加自己的方法，即 meow 方法，它会打印出“Meow”。

## 第 7 章

如果您还从 Animal 类派生一个名为 Dog 的类，您可以向其添加一个名为 bark 的方法。

Cat 类将具有 setName、getName 和 meow 方法。Dog 类将具有 setName、getName 和 bark 方法。如您所见，尽管 Dog 和 Cat 类共享一些功能，因为它们都是动物类，但它们也已被自定义。

这就是继承的理念：当您想要创建共享一些功能的类时，使用继承。使用继承，您可以节省大量工作。在此示例中，除了 Cat 和 Dog 类之外，您还可以使用 Animal 类来派生 Tiger、Leopard、Lion、Squid 和 Ocelot 类。

您也可以有多级继承。因此，例如，您可以使用 Dog 类作为 Terrier 和 Collie 类的基类。

> **提示**
>
> 尽管 Objective-C 中的继承是一个强大的工具，但它缺少 C++ 和其他一些面向对象编程语言中具有的某些功能。例如，它缺少运算符重载和多重继承（即单个类可以从多个其他类继承）。

```objective-c
#import <stdio.h>
#include <Foundation/Foundation.h>

@interface Class1: NSObject
@end

@implementation Class1
@end

@interface Class2: Class1
@end

@implementation Class2
@end
.
.
.
```

清单 7.1 创建 inheritance.m。

```objective-c
#import <stdio.h>
#include <Foundation/Foundation.h>

@interface Class1: NSObject
@end

@implementation Class1
@end

@interface Class2: Class1
@end

@implementation Class2
@end

int main(void)
{
    printf("The inheritance worked.\n");
    return 0;
}
```

清单 7.2 access.m 程序。

## 从类继承

我们将首先了解如何从一个类继承另一个类。事实上，您一直在使用的程序已经从 NSObject 继承了类，并将该功能扩展到任何类都很容易。

在此，您将创建一个基于 NSObject 的类 Class1：

```objective-c
@interface Class1: NSObject
@end
```

然后，您将创建另一个基于 Class1 的类 Class2：

```objective-c
@interface Class2: Class1
@end
```

这些类实际上不会做任何事情——我们只是此时查看继承的语法。在后续任务中，您将向基类和派生类添加数据成员和方法。

### 从类继承：

- 1. 创建一个名为 `inheritance.m` 的新程序文件。
- 2. 在 inheritance.m 中，输入清单 7.1 所示的代码以创建 `Class1` 并基于它创建 `Class2`。
- 3. 在 `main()` 函数中显示一条消息，以指示继承已成功（清单 7.2）。
- 4. 保存 `inheritance.m`。
- 5. 运行 `inheritance.m` 程序。您应该看到以下内容：The inheritance worked。




## 继承基类数据成员

当你将一个类基于另一个类时，所有未声明为 @private 的数据成员在派生类中均可访问。

在本示例中，你将在基类中声明一个名为 data 的数据成员，并从派生类的对象中引用它。

### 继承基类数据成员：

- 1. 创建名为 inheritdata.m 的程序。
- 2. 在 inheritdata.m 中，输入清单 7.3 中高亮显示的新代码。

此代码创建带有名为 data 的数据成员的 Class1，并基于它派生一个名为 Class2 的类。请注意，该数据成员声明为 @public，这使得它可从基类中的代码、派生类中的代码以及程序中的任何其他代码访问。

```
#import <stdio.h>
#include <Foundation/Foundation.h>
@interface Class1: NSObject
{
@public
   int data;
}
@end
@implementation Class1
@end
@interface Class2: Class1
@end
@implementation Class2
@end
.
.
.
```

清单 7.3 起始 inheritdata.m。

```
#import <stdio.h>
#include <Foundation/Foundation.h>

@interface Class1: NSObject
{
    @public
    int data;
}
@end

@implementation Class1
@end

@interface Class2: Class1
@end
@implementation Class2
@end

int main(void)
{
    Class2 *c2 = [Class2 new];
    c2->data = 5;
    printf("The data is %i.\n", c2->data);
    return 0;
}
```

清单 7.4 inheritdata.m 程序。

- 3. 添加代码以创建派生类 Class2 的对象，并使用该对象访问数据成员（清单 7.4）。
- 4. 保存 inheritdata.m。
- 5. 运行 inheritdata.m 程序。
  你应该看到以下内容：
  The data is 5.

## 继承基类方法

当派生类继承基类时，除非标记为 @private，否则基类的方法在派生类中可用。

在本任务中，派生类将继承一个具有一个方法的基类，派生类将添加一个新方法。然后你将调用这两个方法以验证它们是否按预期工作。

### 继承基类方法：

- 1. 创建名为 inheritmethods.m 的程序。
- 2. 在 inheritmethods.m 中，输入清单 7.5 中高亮显示的新代码。此代码创建 Class1 和 Class2，每个类都有一个内置方法。

```
#import <stdio.h>
#include <Foundation/Foundation.h>

@interface Class1: NSObject
-(void) print;
@end

@implementation Class1
-(void) print
{
    printf("This is Class 1.\n");
}
@end

@interface Class2: Class1
-(void) print2;
@end

@implementation Class2
-(void) print2
{
    printf("This is Class 2.\n");
}
@end

.
.
.
```

清单 7.5 起始 inheritmethods.m。

```
#import <stdio.h>
#include <Foundation/Foundation.h>

@interface Class1: NSObject
-(void) print;
@end

@implementation Class1
-(void) print
{
    printf("This is Class 1.\n");
}
@end

@interface Class2: Class1
-(void) print2;
@end

@implementation Class2
-(void) print2
{
    printf("This is Class 2.\n");
}
@end

int main(void)
{
    Class2 *c2 = [Class2 new];

    [c2 print];
    [c2 print2];

    return 0;
}
```

- 3. 添加代码以创建派生类的对象，并调用基类方法和派生类方法以验证它们是否正常工作（清单 7.6）
- 4. 保存 inheritmethods.m
- 5. 运行 inheritmethods.m 程序。你应该看到以下内容：This is Class 1. This is Class 2.

清单 7.6 inheritmethods.m 程序。

## 重写基类方法

假设你有一个需要更改的基类方法。例如，假设你在基类 Class1 中有一个名为 print 的方法，它打印 "This is class 1."。显然，在派生类 Class2 中，消息应该说 "This is class 2."。

你可以通过在派生类中重新定义基类 print 方法来重写它。当你在派生类中重写方法时，重写方法必须与被重写的方法具有相同的原型（相同的返回类型和参数）。

### 重写基类方法：

- 1. 创建一个名为 override.m 的新程序。

- 2. 在 override.m 中，输入清单 7.7 所示的代码。

此代码创建 Class1 并从中派生 Class2。每个类都有一个名为 print 的方法，原型相同，因此 Class2 版本将重写 Class1 版本。

```
#import <stdio.h>
#include <Foundation/Foundation.h>

@interface Class1: NSObject
-(void) print;
@end

@implementation Class1
-(void) print
{
    printf("This is Class 1.\n");
}
@end

@interface Class2: Class1
-(void) print;
@end

@implementation Class2
-(void) print
{
    printf("This is Class 2.\n");
}
@end
.
.
.
```

清单 7.7 起始 override.m。

```
#import <stdio.h>
#include <Foundation/Foundation.h>

@interface Class1: NSObject
-(void) print;
@end

@implementation Class1
-(void) print
{
    printf("This is Class 1.\n");
}
@end

@interface Class2: Class1
-(void) print;
@end

@implementation Class2
-(void) print
{
    printf("This is Class 2.\n");
}
@end

int main(void)
{
    Class2 *c2 = [Class2 new];
    [c2 print];
    return 0;
}
```

清单 7.8 override.m 程序。

- 3. 添加代码以创建 Class2 的对象并调用重写的 print 方法（清单 7.8）。
- 4. 保存 override.m。
- 5. 运行 override.m 程序。你应该看到以下内容：This is Class 2。

## 重写基类方法

## 重载基类方法

你还可以 *重载* 方法。当你重载方法时，为其提供多个定义，Objective-C 会根据参数列表选择正确的版本——重载方法的每个版本的参数类型和数量必须不同。

### 重载基类方法：

- 1. 创建一个名为 overload.m 的新程序。
- 2. 在 overload.m 中，输入清单 7.9 所示的代码。

此代码创建 Class1 并从中派生 Class2；Class1 有一个无参数的 print 方法，Class2 有一个接受一个参数的 print 方法。

```
#import <stdio.h>
#include <Foundation/Foundation.h>

@interface Class1: NSObject
-(void) print;
@end

@implementation Class1
-(void) print
{
    printf("Hello there.\n");
}
@end

@interface Class2: Class1
-(void) print: (int) x;
@end

@implementation Class2
-(void) print: (int) x
{
    printf("Your number is %i.\n", x);
}
@end

int main(void)
{
    Class2 *c2 = [Class2 new];

    [c2 print];
    [c2 print: 5];

    return 0;
}
. . .
```

清单 7.9 起始 overload.m。

```
#import <stdio.h>
#include <Foundation/Foundation.h>

@interface Class1: NSObject
-(void) print;
@end

@implementation Class1
-(void) print
{
    printf("Hello there.\n");
}
@end

@interface Class2: Class1
-(void) print: (int) x;
@end

@implementation Class2
-(void) print: (int) x
{
    printf("Your number is %i.\n", x);
}
@end

int main(void)
{
    Class2 *c2 = [Class2 new];

    [c2 print];
    [c2 print: 5];

    return 0;
}
```

- 3. 添加代码以创建 Class2 的对象并调用两个 print 方法：一个带参数，一个不带参数（清单 7.10）。
- 4. 保存 overload.m。
- 5. 运行 overload.m 程序。你应该看到以下内容：Hello there. Your number is 5.

清单 7.10 overload.m 程序。

## 使用多级继承

Objective-C 中的继承不限于单级。类可以继承你想要的任意多级基类。本任务中的示例展示了两级继承。

### 使用多级继承：

- 1. 创建一个名为 multilevel.m 的新程序。

- 2. 在 multilevel.m 中，输入清单 7.11 所示的代码。此代码创建你将使用的三个类。

```
#import <stdio.h>
#include <Foundation/Foundation.h>
@interface Class1: NSObject
-(void) print;
@end
@implementation Class1
-(void) print
{
    printf("This is Class 1\n");
}
@end
@interface Class2: Class1
-(void) print2;
@end
@implementation Class2
-(void) print2
{
    printf("This is Class 2\n");
}
@end
@interface Class3: Class2
-(void) print3;
@end
@implementation Class3
-(void) print3
{
    printf("This is Class 3\n");
}
@end
.
.
```

清单 7.11 起始 multilevel.m。




```objectivec
#import <stdio.h>
#include <Foundation/Foundation.h>

@interface Class1: NSObject
-(void) print;
@end

@implementation Class1
-(void) print
{
    printf("This is Class 1.\n");
}
@end

@interface Class2: Class1
-(void) print2;
@end

@implementation Class2
-(void) print2
{
    printf("This is Class 2.\n");
}
@end

@interface Class3: Class2
-(void) print3;
@end

@implementation Class3
-(void) print3
{
    printf("This is Class 3.\n");
}
@end

int main(void)
{
    Class3 *c3 = [Class3 new];

    [c3 print];
    [c3 print2];
    [c3 print3];

    return 0;
}
```

清单 7.12 multilevel.m 程序。

- 3. 添加代码，创建不同类的两个对象，并将这些对象依次存储在 id 变量中（清单 7.12）。
- 4. 保存 multilevel.m。
- 5. 运行 multilevel.m 程序。您应该会看到以下内容：
   这是类 1。
   这是类 2。
   这是类 3。

## 限制访问

默认情况下，基类的数据成员和方法可供派生类中的代码访问。然而，这并不总是个好主意；例如，如果基类有一个内部变量用于跟踪派生类无需访问的某些计数。在这种情况下，可以使用 @private 访问说明符将此类数据成员标记为私有。您在上一章中见过 @private，但在此处将把它与继承一起使用。

### 阻止继承：

- 1. 创建名为 private.m 的新程序。
- 2. 在 private.m 中，输入清单 7.13 所示的代码。

此代码创建您将使用的类，并将基类的一个数据成员标记为私有。

```
#import <stdio.h>
#import <Foundation/NSObject.h>

@interface Class1: NSObject {
@private
    int privateVariable;
}
@end

@implementation Class1
@end

@interface Class2: Class1
-(void) print;
@end

@implementation Class2
-(void) print
{
    .
    .
    .
}
@end
.
.
.
```

清单 7.13 private.m 的起始代码。

```
#import <stdio.h>
#import <Foundation/NSObject.h>

@interface Class1: NSObject {
@private
    int privateVariable;
}
@end

@implementation Class1
@end

@interface Class2: Class1
-(void) print;
@end

@implementation Class2
-(void) print
{
    privateVariable = 5;
    printf("The private variable is %i.", privateVariable);
}
@end

int main(void)
{
    Class2 *c = [[Class2 new]];

    [c print];

    return 0;
}
```

清单 7.14 private.m 程序。

- 3. 添加代码，尝试使用派生类中的代码访问基类的私有变量（清单 7.14）。
- 4. 保存 private.m。
- 5. 尝试运行 private.m 程序。根据您的平台，您将收到一个严重错误（程序将无法编译）或一条警告，消息指出将来该警告将变为严重错误。

## 限制继承访问

您还可以通过将类成员标记为 @protected 来限制继承。此访问说明符比 @private 宽松；派生类仍可使用基类的受保护成员，但其他代码则不可用。也就是说，受保护成员仅可供基类及其派生类中的代码使用。您在上一章中了解过 @protected；在此处将把它与继承一起使用。

### 限制继承：

- 1. 创建名为 protected.m 的新程序。
- 2. 在 protected.m 中，输入清单 7.15 所示的代码。此代码创建您将使用的两个类。

```
#import <stdio.h>
#import <Foundation/NSObject.h>

@interface Class1: NSObject {
@protected
int protectedVariable;
}
@end

@implementation Class1
@end

@interface Class2: Class1
-(void) print;
@end

@implementation Class2
-(void) print
{
.
.
.
}
@end
.
.
.
```

清单 7.15 protected.m 的起始代码。

```
#import <stdio.h>
#import <Foundation/NSObject.h>

@interface Class1: NSObject {
@protected
    int protectedVariable;
}
@end

@implementation Class1
@end

@interface Class2: Class1
-(void) print;
@end

@implementation Class2
-(void) print
{
    protectedVariable = 5;
    printf("The protected variable is %i.", protectedVariable);
}
@end

int main(void)
{
    Class2 *c = [[Class2 new]];

    [c print];

    return 0;
}
```

- 3. 添加代码，在派生类中访问受保护的数据成员
   （清单 7.16）。
- 4. 保存 protected.m。
- 5. 运行 protected.m 程序。
   您应该会看到以下内容：
   受保护的变量是 5。

清单 7.16 protected.m 程序。

## 将构造函数与继承一起使用

如果基类有构造函数怎么办？使用 super 关键字时，可以调用基类的构造函数，并向其传递任何所需参数。super 关键字允许您在代码中访问基类。

在此任务中，您将访问基类的构造函数。

**提示**

super 指的是超类，即基类的另一个说法。

### 将构造函数与继承一起使用：

- 1. 创建名为 constructor.m 的新程序
- 2. 在 constructor.m 中，输入清单 7.17 所示的代码。

此代码创建带有名为 init 的构造函数的 Class1 类，该构造函数使用 super 关键字。

```
#import <stdio.h>
#import <Foundation/NSObject.h>
@interface TheClass: NSObject
static int count;
+(int) getCount;
@end

@implementation TheClass
-(TheClass*) init
{
    self = [super init];
    count++;
    return self;
}

+(int) getCount
{
    return count;
}
@end

int main(void)
{
    TheClass *tc1 = [TheClass new];
    printf("TheClass count is %i\n",
           [TheClass getCount]);

    TheClass *tc2 = [TheClass new];
    printf("TheClass count is %i\n",
           [TheClass getCount]);

    return 0;
}
.
.
.
```

清单 7.17 constructor.m 的起始代码。

```
#import <stdio.h>
#import <Foundation/NSObject.h>

@interface TheClass: NSObject
static int count;
+(int) getCount;
@end

@implementation TheClass
-(TheClass*) init
{
    self = [super init];
    count++;
    return self;
}

+(int) getCount
{
    return count;
}
@end

int main(void)
{
    TheClass *tc1 = [TheClass new];
    printf("TheClass count is %i\n",
    [TheClass getCount]);

    TheClass *tc2 = [TheClass new];
    printf("TheClass count is %i\n",
    [TheClass getCount]);

    return 0;
}
```

- 3. 输入代码以创建 Class1 的对象，这将调用构造函数（清单 7.18）。
- 4. 保存 constructor.m。
- 5. 运行 constructor.m 程序。您应该会看到以下内容：TheClass 计数为 1 TheClass 计数为 2

清单 7.18 constructor.m 程序。

## 使用多态性

多态性是指将相同的代码用于不同的对象：也就是说，使用多态性时，传递消息时实际使用的对象是在运行时确定的。

例如，在此任务中，您将执行相同的代码两次：

[pointerToObject print];

指针变量 pointerToObject 每次执行代码时都会保存指向不同对象的指针，因此发送消息的目标对象在代码运行时确定。

### 使用多态性：

- 1. 创建名为 polymorphism.m 的新程序。
- 2. 在 polymorphism.m 中，输入清单 7.19 所示的代码。

此代码创建您将使用的两个类。

```
#import <stdio.h>
#include <Foundation/Foundation.h>
@interface Class1: NSObject
-(void) print;
@end
@implementation Class1
-(void) print
{
    printf("This is Class 1.\n");
}
@end
@interface Class2: NSObject
-(void) print;
@end
@implementation Class2
-(void) print
{
    printf("This is Class 2.\n");
}
@end
.
.
.
```

清单 7.19 polymorphism.m 的起始代码。

```
#import <stdio.h>
#include <Foundation/Foundation.h>

@interface Class1: NSObject
-(void) print;
@end

@implementation Class1
-(void) print
{
    printf("This is Class 1.\n");
}
@end

@interface Class2: NSObject
-(void) print;
@end

@implementation Class2
-(void) print
{
    printf("This is Class 2.\n");
}
@end

int main(void)
{
    Class1 *c1 = [Class1 new];
    Class2 *c2 = [Class2 new];
    id pointerToObject;
    int loopIndex;

    pointerToObject = c1;

    for(loopIndex = 0; loopIndex < 2;
        loopIndex++){
        [pointerToObject print];
        pointerToObject = c2;
    }

    return 0;
}
```

清单 7.20 polymorphism.m 程序。

- 3. 添加代码，将指向两个对象的指针依次加载到 id 类型的变量中，并针对每个对象执行相同的代码行（清单 7.20）。
- 4. 保存 polymorphism.m。
- 5. 运行 polymorphism.m 程序。
   您应该会看到以下内容：
   这是类 1。
   这是类 2。





本页故意留空

## 分类、伪装与协议

在本章中，我们将探讨 Objective-C 面向对象编程的三个特性：分类、伪装和协议。

分类允许你通过向类添加方法来扩展类——并且你不需要访问基类代码即可做到这一点；你可以在不编辑类在代码中定义的情况下为类创建新方法。当你无法访问类的源代码，或者不想更改源代码，或者想以不同方式自定义类时，这很有用。

要使用分类，你需要创建一个包含新方法接口的新文件，使用 Objective-C 语法指示你正在扩展另一个类，然后将新方法的实现放在另一个文件中。“分类”是你添加到类中的新方法的实际名称。

伪装涉及让一个类“伪装”成另一个类。假设你有一个类 Class1，以及另一个从 Class1 派生的类 Class2。你当然可以创建 Class1 的对象。但你也可以告诉 Class2 伪装成 Class1。从那时起，在你的代码中，每当你创建 Class1 的对象时，你实际上将创建 Class2 的对象。换句话说，Class2 正在伪装成 Class1。

还有其他方法可以做到同样的事情——例如，你可以使用多态（参见上一章）。但使用伪装可能更清晰，因为你不必在代码中始终跟踪变量中存储的是什么类型的指针。

协议很像 Java 中所谓的接口。协议是方法的规范，很像其原型。当你指示某个类使用特定协议时，你指示该类实现那些方法。换句话说，协议允许你声明方法；由你在类中定义实现。

这是 Objective-C 最接近多继承的方式，在多继承中，你从多个类继承，因为使用协议，你可以确保所有派生类实现相同的方法（尽管每个类中的实际实现可能不同）。例如，如果你有两个名为 Animal 和 Pet 的基类，并希望从它们派生名为 Cat 和 Dog 的类，这很有用。你可以通过使用协议来确保 Cat 和 Dog 实现 Animal 和 Pet 的方法。当 Cat 和 Dog 使用由 Animal 和 Pet 定义的协议时，Cat 和 Dog 都会自动实现一系列方法。

### 关于分类

分类允许你通过定义新方法来扩展类，即使你无法访问该类的源代码或无法更改它。

假设你有一个类 Class1，其头文件中有一个名为 method1 的单一方法：

```objc
#include <Foundation/Foundation.h>

@interface Class1: NSObject
-(return_type) method1;
@end
```

假设该方法也在类的实现文件中定义：

```objc
#import <stdio.h>
#include <Foundation/Foundation.h>

@implementation Class1
-(return_type) method1
{
    .
    .
    .
}
@end
```

如果你想通过添加名为 method2 的新方法来扩展 Class1，你可以创建一个新头文件来列出 method2 接口，如下所示：

```objc
@interface Class1 (Extender)
-(return_type) method2;
@end
```

注意类名后括号中的术语 Extender。你可以在这里使用任何你想要的术语来指示你正在扩展基类，并为该扩展命名。当你在其自己的文件中创建 method2 的实现时，你会在括号中使用相同的术语：

```objc
#import <stdio.h>
#include <Foundation/Foundation.h>

@implementation Class1 (Extender)
-(return_type) method2
{
    .
    .
    .
}
@end
```

通过这种方式，Objective-C 允许你扩展类而无需修改其源代码文件。

### 分类：创建基类

在此任务中，你将创建一个基类，你将在下一个任务中使用分类来扩展它。你将创建一个名为 Class1 的类，其中包含一个名为 print 的方法。以下是 print 方法的样子：它只是打印消息“This is Class 1！”

```objc
-(void) print
{
    printf("This is Class 1.\n");
}
```

**要创建将被扩展的基类：**

- 1. 创建名为 class1.m 的程序。
- 2. 在 class1.m 中，输入清单 8.1 中的代码。此代码创建 Class1 类。
- 3. 在 class1.m 中，添加代码以创建 print 方法。（清单 8.2）。
- 4. 保存 class1.m。
- 5. 创建名为 class1.h 的头文件。
- 6. 在 class1.h 中，输入清单 8.3 中显示的代码。
- 7. 保存 class1.h。
- 现在你准备好扩展类了。

```objc
#import <stdio.h>
#include <Foundation/Foundation.h>
#import "Class1.h"

@implementation Class1
.
.
.
@end
```

清单 8.1 启动 class1.m。

```objc
#import <stdio.h>
#include <Foundation/Foundation.h>
#import "Class1.h"

@implementation Class1

-(void) print
{
    printf("This is Class 1.\n");
}

@end
```

清单 8.2 class1.m 程序。

```objc
#include <Foundation/Foundation.h>

@interface Class1: NSObject
-(void) print;
@end
```

清单 8.3 class1.h 文件。

### 分类：创建分类

在前一个任务中，你创建了 Class1，并配备了 print 方法。在此任务中，你将使用分类扩展 Class1 以包含一个新方法 print2。

print2 方法如下所示：

```objc
-(void) print2
{
    printf(
        "This is Class 1 extended.\n");
}
```

将此方法添加到 Class1 后，你将在下一个任务中同时调用这两个方法，method1 和 method2。

### 要向类添加分类：

- 1. 创建名为 classextender.m 的程序。
- 2. 在 classextender.m 中，输入清单 8.4 中的代码。此代码指示你想要使用分类扩展 Class1。
- 3. 在 classextender.m 中，添加代码以创建 print2 方法。（清单 8.5）。
- 4. 保存 classextender.m。
- 5. 创建名为 classextender.h 的文件。
- 6. 在 classextender.h 中，输入清单 8.6 中的代码。
- 7. 保存 classextender.h。

```objc
#import <stdio.h>
#include <Foundation/Foundation.h>
#import "Class1.h"
#import "Classextender.h"

@implementation Class1 (Extender)
.
.
.
@end
```

清单 8.4 启动 classextender.m。

```objc
#import <stdio.h>
#include <Foundation/Foundation.h>
#import "Class1.h"
#import "Classextender.h"

@implementation Class1 (Extender)
-(void) print2
{
    printf(
        "This is Class 1 extended.\n");
}
@end
```

清单 8.5 classextender.m 程序。

```objc
@interface Class1 (Extender)
-(void) print2;
@end
```

清单 8.6 classextender.h 文件。

### 分类：汇总

在前两个任务中，你创建了 Class1 并使用分类对其进行了扩展。在此任务中，你将把 Class1 类及其扩展分类投入使用。

### 要将基类与分类一起使用：

- 1. 创建名为 main.m 的新程序。
- 2. 在 main.m 中，输入清单 8.7 中显示的代码。
- 此代码包含 class1.h 和 classExtender.h 头文件，以确保你的代码了解 Class1 及其扩展分类。
- 3. 在 main.m 中，添加代码以创建 Class1 的新对象（清单 8.8）。

```objc
#import <stdio.h>
#import "Class1.h"
#import "ClassExtender.h"

int main(void)
{
    .
    .
    .
}
```

清单 8.7 启动 main.m。

```objc
#import <stdio.h>
#import "Class1.h"
#import "ClassExtender.h"

int main(void)
{
    Class1 *c1 = [Class1 new];
    .
    .
    .
}
```

清单 8.8 编辑 main.m。

- 4. 在 main.m 中，添加清单 8.9 中显示的代码。

此代码调用 Class1 类中内置的 print 方法以及你用于扩展 Class1 的 print2 方法。

- 5. 保存 main.m。

- 6. 如果你使用 Linux、UNIX 或 Windows，请创建名为 GNUmakefile 的新 makefile。

- 7. 在 GNUmakefile 中，输入清单 8.10 中显示的代码。

- 8. 保存 GNUmakefile。

- 9. 运行 main.m 分类程序。你应该看到来自 print 方法和扩展的 print2 方法的输出：

这是 Class 1。
这是 Class 1 扩展。

```objc
#import <stdio.h>
#import "Class1.h"
#import "Class1extender.h"
#import "FractionMath.h"

int main(void)
{
    Class1 *c1 = [Class1 new];

    [c1 print];
    [c1 print2];

    return 0;
}
```

```makefile
include $(GNUSTEP_MAKEFILES)/common.make

TOOL_NAME = categories
categories_OBJC_FILES = Class1.m
Class1extender.m main.m

include $(GNUSTEP_MAKEFILES)/tool.make
```





## 关于姿态（Posing）

姿态（Posing）允许一个类充当另一个类。假设你有一个类，Class1，在该类的头文件中有一个方法 method1：

```objc
#import <Foundation/Foundation.h>

@interface Class1: NSObject
-(return_type) method1;
@end
```

假设该方法也在该类的实现文件中定义：

```objc
#import <stdio.h>
#include <Foundation/Foundation.h>

@implementation Class1
-(return_type) method1
{
.
.
.
}
@end
```

现在假设该方法在另一个类的实现文件中被重新定义，并且 Class2 基于 Class1：

```objc
#import <stdio.h>
#include <Foundation/Foundation.h>

@implementation Class2 : Class1
-(return_type) method1
{
.
.
.
}
@end
```

你可以在 main 方法中让 Class2 冒充 Class1，如下所示：

```objc
[Class2 poseAsClass: [Class1 class]];
```

现在当你创建一个 Class1 对象，如下所示：

```objc
Class1 *c2 = [Class1 new];
```

```objc
[c2 method1];
```

你实际上是在创建一个 Class2 对象。这段代码中将运行的方法是 Class2 实现中定义的 method1。

这种技术作为处理多态性的快捷方式很有用，但你必须记住，在编写 poseAsClass 行之后的代码时，有一个类正在冒充另一个类。

### 姿态：创建基类

当一个类冒充另一个类时，它可以作为该类的替身。你告诉 Objective-C 一个类正在为另一个类冒充，从那时起，在你的代码中，Objective-C 使用冒充的类作为原始类，即使你在代码中使用原始类。

要创建另一个类可以冒充的基类：

- 1. 创建一个名为 class1.m 的文件。
- 2. 在 class1.m 中，输入清单 8.11 中的代码。此代码创建 Class1 类。
- 3. 在 class1.m 中，添加代码以创建 print 方法。（清单 8.12）。
- 4. 保存 class1.m。
- 5. 创建一个名为 class1.h 的文件。
- 6. 在 class1.h 中，输入清单 8.13 中的代码。
- 7. 保存 class1.h。

```objc
#import <stdio.h>
#include <Foundation/Foundation.h>
#import "Class1.h"

@implementation Class1
.
.
.
@end
```

清单 8.11 启动 class1.m。

```objc
#import <stdio.h>
#include <Foundation/Foundation.h>
#import "Class1.h"

@implementation Class1
-(void) print
{
    printf("This is Class 1.\n");
}
@end
```

清单 8.12 class1.m 程序。

```objc
#include <Foundation/Foundation.h>

@interface Class1: NSObject
-(void) print;
@end
```

清单 8.13 class1.h 文件。

### 姿态：创建派生类

一个类只能在基于它所冒充的类的情况下才能冒充另一个类，因此在此任务中，你将从基类 Class1 派生一个类。这个新类将被称为 Class2，它将重新定义 print 方法以显示一条消息，指示这是 Class2：

```objc
@implementation Class2
-(void) print
{
 printf("This is Class 2.\n");
}
```

这样，当 Class2 冒充 Class1 并且你调用 print 方法时，你将看到消息 "This is Class 2."，而不是 "This is Class 1."。

### 创建派生类：

- 1. 创建一个名为 class2.m 的文件。
- 2. 在 class2.m 中，输入清单 8.14 中的代码。此代码创建 Class2 类。
- 3. 在 class2.m 中，添加代码以创建 print 方法（清单 8.15）。
- 4. 保存 class2.m。
- 5. 创建一个名为 class2.h 的头文件。
- 6. 在 class2.h 中，输入清单 8.16 中的代码。
- 7. 保存 class2.h。

```objc
#import <stdio.h>
#include <Foundation/Foundation.h>
#import "Class1.h"
#import "Class2.h"

@implementation Class2
.
.
.

@end
```

清单 8.14 启动 class2.m。

```objc
#import <stdio.h>
#include <Foundation/Foundation.h>
#import "Class1.h"
#import "Class2.h"

@implementation Class2
-(void) print
{
 printf("This is Class 2.\n");
}
@end
```

清单 8.15 class2.m 程序。

```objc
#include <Foundation/Foundation.h>
#import "Class1.h"

@interface Class2: Class1
-(void) print;
@end
```

清单 8.16 class2.h 文件。

```objc
#import <stdio.h>
#import "Class1.h"
#import "Class2.h"

int main(void) {
    Class1 *c1 = [Class1 new];

    [c1 print];

    .
    .
    .
}
```

清单 8.17 启动 main.m。

```objc
#import <stdio.h>
#import "Class1.h"
#import "Class2.h"

int main(void) {
    Class1 *c1 = [Class1 new];

    [c1 print];

    [Class2 poseAsClass: [Class1 class]];

    Class1 *c2 = [Class1 new];

    [c2 print];

    return 0;
}
```

清单 8.18 main.m 程序。

### 姿态：全部整合在一起

要使姿态发生，你使用 poseAsClass 关键字。在此示例中，要使 Class2 冒充 Class1，你可以使用这一行：`[Class2 poseAsClass: [Class1 class]];`

从那时起，当你创建一个 Class1 对象时，你实际上将创建一个 Class2 对象，如你在此任务中所见。

### 使一个类冒充另一个类：

- 1. 创建一个名为 main.m 的新程序。
- 2. 在 main.m 中，输入清单 8.17 中显示的代码。此代码创建一个 Class1 对象并调用其 print 方法。
- 3. 添加代码以使 Class2 冒充 Class1，创建一个 Class1 对象，并调用其 print 方法（清单 8.18）。这次，实际将被调用的是 Class2 的 print 方法。
- 4. 保存 main.m。
- 5. 如果你使用 Linux、UNIX 或 Windows，请创建一个名为 GNUmakefile 的 makefile，如清单 8.19 所示。
- 6. 运行 main.m 姿态程序。
  - 你应该看到：
  - This is Class 1.
  - This is Class 2.

```makefile
include $(GNUSTEP_MAKEFILES)/common.make
TOOL_NAME = posing
posing_OBJC_FILES = Class1.m Class2.m main.m
include $(GNUSTEP_MAKEFILES)/tool.make
```

清单 8.19 GNUmakefile。

## 关于协议

协议让你可以为可在多个类中使用的方法或方法指定一个接口。例如，如果你有一个名为 print 的方法并想为其创建一个协议，你可以在一个名为 printing.h 的文件中完成此操作：

```objc
@protocol Printing
-(void) print;
@end
```

然后你可以将 printing.h 包含在其他类的接口文件中。这样做会将 print 添加到这些类的接口中，在 Class1 的头文件中：

```objc
#include <Foundation/Foundation.h>
#import "printing.h"
```

```objc
@interface Class1: NSObject
-(void) print;
@end
```

你也可以将 printing.h 包含在另一个类头文件中，用于 Class2：

```objc
#include "Class1.h"
#import "printing.h"
```

```objc
@interface Class2: Class1
@end
```

现在你可以以一种方式为 Class1 实现 print：

```objc
#import <stdio.h>
#include <Foundation/Foundation.h>
#import "Class1.h"
```

```objc
@implementation Class1
-(void) print
{
    printf("This is Class 1.\n");
}
@end
```

你可以以另一种方式为 Class2 实现 print：

```objc
#import <stdio.h>
#include <Foundation/Foundation.h>
#import "Class1.h"
#import "Class2.h"

@implementation Class2
-(void) print
{
    printf("This is Class 2.\n");
}
@end
```

然后你可以创建 Class1 和 Class2 的对象，并像这样调用它们各自的 print 方法：

```objc
#import <stdio.h>
#import "Class1.h"
#import "Class2.h"

int main(void) {
    Class1 *c1 = [Class1 new];
    [c1 print];

    Class2 *c2 = [Class2 new];
    [c2 print];

    return 0;
}
```

这些 print 方法中的每一个都将不同，因此虽然只有一个协议，但有两种不同的实现。

协议让你以这种方式定义方法的接口。虽然 Objective-C 没有真正的多重继承能力，但你可以使用多个协议（而不是类）作为派生类的基础。协议说明你正在包含哪些方法并指定它们的返回类型，但由你在派生类中实现这些方法。这正是 Objective-C 最接近多重继承的地方（在真正的多重继承中，你可以从多个基类派生一个类）。

### 协议：定义协议和接口

当你为一个方法或多个方法定义协议时，你通常将该协议存储在头文件中。你将在名为 printing.h 的文件中为名为 print 的方法创建一个名为 Printing 的协议：

```objc
@protocol Printing
-(void) print;
@end
```

然后你将在名为 ClassFirst.h 的接口文件中为一个类使用该协议：

```objc
#include <Foundation/Foundation.h>
#import "printing.h"
```

```objc
@interface Class1: NSObject
-(void) print;
@end
```

你还将在名为 ClassSecond.h 的接口文件中为从该第一个类派生的类使用 Printing 协议：

```objc
#include "Class1.h"
#import "printing.h"
```

```objc
@interface Class2: Class1
@end
```

然后你将以不同的方式为 Class1 和 Class2 实现 print 方法（在下一个任务中）。





### 定义协议和接口：

- 1. 创建一个名为 printing.h 的新文件。
- 2. 在 printing.h 中，输入清单 8.20 所示的代码。此代码为 print 方法创建协议。
- 3. 保存 printing.h。
- 4. 创建一个名为 ClassFirst.h 的新文件。
- 5. 在 ClassFirst.h 中，输入创建第一个类接口的代码，该接口使用我们定义的新协议（清单 8.21）。
- 6. 保存 ClassFirst.h。
- 7. 创建一个名为 ClassSecond.h 的新文件。
- 8. 在 ClassSecond.h 中，存储设置第二个类接口的代码，该类派生自第一个类，并且也为 print 方法使用新协议（清单 8.22）。
- 9. 保存 ClassSecond.h。

```objc
@protocol Printing
-(void) print;
@end
```

清单 8.20 printing.h 文件。

```objc
#include <Foundation/Foundation.h>
#import "printing.h"

@interface Class1: NSObject
-(void) print;
@end
```

清单 8.21 ClassFirst.h 文件。

```objc
#include "Class1.h"
#import "printing.h"

@interface Class2: Class1
@end
```

清单 8.22 ClassSecond.h 文件。

```objc
#import <stdio.h>
#include <Foundation/Foundation.h>
#import "Class1.h"

@implementation Class1
.
.
.
@end
```

清单 8.23 开始 ClassFirst.m。

```objc
#import <stdio.h>
#include <Foundation/Foundation.h>
#import "Class1.h"

@implementation Class1
-(void) print
{
    printf("This is Class 1.\n");
}
@end
```

清单 8.24 ClassFirst.m 程序。

### 协议：创建类实现

现在你已经定义了协议，并在两个类的接口中使用了它，你需要定义协议中方法的实现，这里名为 print。

使用协议定义实现：

- 1. 创建一个名为 ClassFirst.m 的新程序。
- 2. 在 ClassFirst.m 中，输入清单 8.23 所示的代码。此代码创建 Class1 的实现。
- 3. 添加创建 print 方法实现的代码（清单 8.24）。
- 4. 保存 ClassFirst.m。
- 5. 创建一个名为 ClassSecond.m 的新程序。
- 6. 在 ClassSecond.m 中，输入清单 8.25 所示的代码。此代码创建 Class2 的实现。
- 7. 在 ClassSecond.m 中，添加创建 Class2 中 print 方法实现的代码（清单 8.26）。
- 8. 保存 ClassSecond.m。

```objc
#import <stdio.h>
#include <Foundation/Foundation.h>
#import "Class1.h"
#import "Class2.h"

@implementation Class2
.
.
.
@end
```

清单 8.25 开始 ClassSecond.m。

```objc
#import <stdio.h>
#include <Foundation/Foundation.h>
#import "Class1.h"
#import "Class2.h"

@implementation Class2
-(void) print
{
    printf("This is Class 2 \n");
}
@end
```

清单 8.26 ClassSecond.m 程序。

### 协议：汇总

```objc
#import <stdio.h>
#import "Class1.h"
#import "Class2.h"

int main(void) {
    Class1 *c = [Class1 new];
    [c print];
    .
    .
    .
    return 0;
}
```

现在你已经为 print 方法定义了协议，并在两个类中实现了该方法，你可以创建这些类的对象，并在每个对象中调用 print 方法：

```objc
int main(void) {
    Class1 *c = [Class1 new];
    [c print];

    Class2 *c2 = [Class2 new];
    [c2 print];

    return 0;
}
```

清单 8.27 开始 Main.m。

```objc
#import <stdio.h>
#import "Class1.h"
#import "Class2.h"

int main(void) {
    Class1 *c = [Class1 new];
    [c print];

    Class2 *c2 = [Class2 new];
    [c2 print];

    return 0;
}
```

每个方法将打印不同的消息，因此，尽管协议为一个方法定义了接口，但实际实现取决于使用该方法的类。

使用协议：

- 1. 创建一个名为 main.m 的新程序。
- 2. 在 main.m 中，输入清单 8.27 所示的代码。
- 3. 添加创建第二个类对象并执行其 print 方法的代码（清单 8.28）。

清单 8.28 main.m 程序。

- 4. 保存 main.m。
- 5. 如果你使用 Linux、UNIX 或 Windows，请创建一个名为 GNUmakefile 的 makefile，如清单 8.29 所示。
- 6. 运行 main.m 协议程序。
  - 你应该看到以下内容：
    - 这是类 1。
    - 这是类 2。

```makefile
include $(GNUSTEP_MAKEFILES)/common.make

TOOL_NAME = protocols
protocols_OBJC_FILES = ClassFirst.m ClassSecond.m main.m

include $(GNUSTEP_MAKEFILES)/tool.make
```

清单 8.29 GNUmakefile。

## 使用数组和字典

在本章中，我们将探讨 Objective-C Foundation 类的两个重要特性：数组和字典。

你在第 7 章中看到了 C 风格的数组。那些数组让你将数据作为一组可通过索引访问的值来处理。例如，以下是创建标准数组并显示其一些信息的方法：

```c
#include <stdio.h>

int main()
{
    int scores[5] = { 92 , 73 , 57 , 98 ,
                      89 };

    printf(
        "The array is %i elements long.",
        sizeof(scores) / sizeof(int));

    return 0;
}
```

在本章中，你将使用随 Objective-C 提供的 Foundation 类来构建数组。这些数组类让你能对数组做更多事情，例如对其排序，如你将在本章中看到：

你也可以使用 Foundation 类在 Objective-C 中创建字典。Objective-C 中的字典就像数组，但它使用单词作为索引值，而不是数值。因此，虽然数组可能由 0、1、2、3 等数字索引，但字典会使用“zero”、“one”、“two”、“three”等索引术语。索引值不必是连续的；你也可以使用“banana”、“apple”和“orange”。

此外，你可以创建可变数组和字典：即长度可以在代码中动态更改的数组和字典。你将在这里看到其工作原理。

本章将介绍所有这些内容及更多，其中包括：NSArray、NSMutableArray、NSMutableDictionary 和 NSDictionary 类，以及一些其他类。

```objc
#import <Foundation/Foundation.h>

int main()
{
    NSArray *array = [[NSArray alloc]
                      initWithObjects: @"red", @"white",
                      @"blue", nil];
    .
    .
    .
    return 0;
}
```

清单 9.1 开始 createarray.m。

```objc
#import <Foundation/Foundation.h>

int main()
{
    NSArray *array = [[NSArray alloc]
                      initWithObjects: @"red", @"white",
                      @"blue", nil];
    printf("Array has been created.");
    return 0;
}
```

清单 9.2 createarray.m 程序。

## 创建数组

你可以使用 Foundation 类 NSArray 创建数组。此类数组是静态的，无法在运行时更改。

以下是创建此类数组的示例，将其初始化为 "red"、"white" 和 "blue"。

```objc
#import <Foundation/Foundation.h>
int main()
{
    NSArray *array = [[NSArray alloc]
                      initWithObjects: @"red", @"white",
                      @"blue", nil];
    .
    .
    .
}
```

### 创建静态数组：

- 1. 创建一个名为 createarray.m 的程序。
- 2. 在 createarray.m 中，输入清单 9.1 所示的代码。此代码创建数组并用数据初始化它。
- 3. 添加显示成功消息的代码（清单 9.2）。
- 4. 保存 createarray.m。
- 5. 运行 createarray.m 程序（忽略关于未使用数组变量的警告）。

你应该看到以下内容：

> 数组已创建。

### 提示

- - 以 nil 对象结束所有数组是个好主意，如前所述，请务必使用 @ 符号来区分 Objective-C 字符串和 C 风格字符串：
- - 如果你使用 Linux、UNIX 或 Windows，则需要前面章节中详细介绍的 GNUmakefile 文件。

## 访问数组元素

你在前面的任务中创建了一个数组。现在如何访问该数组中的单个元素？例如，如果你想访问 array[0] 处的元素，该怎么办？

要做到这一点，你需要向数组发送 objectAtIndex: 消息，并附上你想要访问的索引值：

```objc
#import <Foundation/Foundation.h>

int main()
{
    NSArray *array = [[NSArray alloc]
        initWithObjects: @"red", @"white",
        @"blue", nil];

    printf("array[0] = %s", [[array
        objectAtIndex: 0] cString]);
}
```

在此任务中，你将看到如何使用 objectAtIndex: 消息访问单个元素。

### 访问单个元素：

- 1. 创建一个名为 accesselements.m 的程序。
- 2. 在 accesselements.m 中，输入清单 9.3 所示的代码。此代码创建数组并用数据初始化它。
- 3. 添加使用 objectAtIndex: 消息访问所选元素的代码，并在将 Objective-C 字符串传递给 printf() 函数之前将其转换为 C 风格字符串（清单 9.4）。
- 4. 保存 accesselements.m。
- 5. 运行 accesselements.m 程序。你应该看到以下内容：array[0] = red。

```objc
#import <Foundation/Foundation.h>

int main()
{
    NSArray *array = [[NSArray alloc]
        initWithObjects: @"red", @"white",
        @"blue", nil];
    .
    .
    .
    return 0;
}
```

清单 9.3 开始 accesselements.m。

```objc
#import <Foundation/Foundation.h>

int main()
{
    NSArray *array = [[NSArray alloc]
        initWithObjects: @"red", @"white",
        @"blue", nil];

    printf("array[0] = %s", [[array
        objectAtIndex: 0] cString]);

    return 0;
}
```

清单 9.4 accesselements.m 程序。

### 提示

要将对象插入数组，请使用 insertObject:atIndex: 消息。





## 使用枚举遍历数组

```
#import <Foundation/Foundation.h>
#import <stdio.h>

int main (int argc, const char *argv[]) {
    NSAutoreleasePool *pool =
    [[NSAutoreleasePool alloc] init];
    NSArray *array = [[NSArray alloc]
    initWithObjects:
    @"red", @"white", @"blue", nil];
    NSEnumerator *enumerator = [array
    objectEnumerator];
    id obj;
    ...
    ...
}
```

清单 9.5 启动 enumerator.m。

Objective-C 提供了一种简单的方法来遍历数组：你可以使用 NSEnumerator 对象。以下是为数组创建枚举器的方法：

```
NSArray *array = [[NSArray alloc]
initWithObjects:
@"red", @"white", @"blue", nil];
```

```
NSEnumerator *enumerator = [array
objectEnumerator];
```

然后你可以使用枚举器的 nextObject 消息，在遍历数组的循环中获取下一个元素。

### 使用枚举遍历数组：

- 1. 创建名为 enumerator.m 的新程序。
- 2. 在 enumerator.m 中，输入清单 9.5 所示的代码。此代码创建数组、数组的枚举器以及用于存放数组中对象的占位符变量。

- 3. 在 enumerator.m 中，输入清单 9.6 所示的代码。

此代码使用 nextObject 消息在 while 循环中从枚举器获取下一个对象。我们还创建了一个 NSAutoreleasePool 对象来跟踪内存使用情况。

- 4. 保存 enumerator.m。
- 5. 如果你使用的是 Linux、UNIX 或 Windows，请创建名为 GNUmakefile 的新 makefile。
- 6. 运行 enumerator.m 程序。你应该会看到以下内容：

- 红色
- 白色
- 蓝色

**提示** 如果你想使用 for 循环遍历数组，可以向数组发送 count 消息以获取数组中的元素数量。

```
#import <Foundation/Foundation.h>
#import <stdio.h>

int main(int argc, const char *argv[]) {
    NSAutoreleasePool *pool = [[NSAutoreleasePool alloc] init];

    NSArray *array = [[NSArray alloc]
        initWithObjects:
        @"red", @"white", @"blue", nil];

    NSEnumerator *enumerator = [array
        objectEnumerator];
    id obj;

    while ((obj = [enumerator nextObject])) {
        printf("%s\n", [[obj description] cString]);
    }

    [pool release];

    return 0;
}
```

清单 9.6 编辑 enumerator.m。

## 创建可变数组

使用 NSArray 创建的数组是固定数组——你无法在运行时更改其长度。但是，使用 NSMutableArray 类创建的数组长度在程序运行时可以更改。

在下一个任务中，你将使用 NSMutableArray 向可变数组添加元素。

### 创建可变数组：

- 1. 创建名为 createmutablearray.m 的新程序。
- 2. 在 createmutablearray.m 中，输入清单 9.7 所示的代码。此代码创建可变数组。

清单 9.7 启动 createmutablearray.m。

- 3. 在 createmutablearray.m 中，输入清单 9.8 所示的代码。
此代码使用枚举器和 nextObject 消息在 while 循环中从枚举器获取下一个对象。

- 4. 保存 createmutablearray.m。
- 5. 如果你使用的是 Linux、UNIX 或 Windows，请创建名为 GNUmakefile 的新 makefile。
- 6. 运行 createmutablearray.m 程序。你应该会看到以下内容：

- 红色
- 白色
- 蓝色

在下一个任务中，你将向此可变数组添加元素。

```
#import <Foundation/Foundation.h>
#import <stdio.h>

int main( int argc, const char *argv[] ) {
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    NSMutableArray * array = [[NSMutableArray alloc] initWithObjects:
                              @"red", @"white", @"blue", nil];

    NSEnumerator *enumerator = [array objectEnumerator];
    id obj;

    while ( (obj = [enumerator nextObject]) ) {
        printf("%s\n", [[obj description] cString]);
    }

    [pool release];

    return 0;
}
```

清单 9.8 编辑 createmutablearray.m。

## 向可变数组添加元素

在运行时向可变数组添加新元素非常简单：你只需发送 addObject 消息。

### 向可变数组添加元素：

- 1. 创建名为 addelements.m 的文件。
- 2. 在 addelements.m 中，输入清单 9.9 所示的代码。此代码创建你将使用的可变数组，并将其初始化为 "red"、"white" 和 "blue"。
- 3. 输入代码以添加元素 “orange”、“green” 和 “azure”，然后遍历数组以打印所有元素的列表（清单 9.10）。
- 4. 保存 addelements.m。
- 5. 运行 addelements.m 程序。你应该会看到以下内容：

- 红色
- 白色
- 蓝色
- 橙色
- 绿色
- 天蓝色

```
#import <Foundation/Foundation.h>
#import <stdio.h>

int main(int argc, const char *argv[]) {
    NSAutoreleasePool *pool =
    [[NSAutoreleasePool alloc] init];

    NSMutableArray *array =
    [[NSMutableArray alloc]
        initWithObjects: @"red", @"white",
        @"blue", nil];

    NSEnumerator *enumerator = [array
        objectEnumerator];
    id obj;

    [array addObject: @"orange"];
    [array addObject: @"green"];
    [array addObject: @"azure"];

    while ((obj = [enumerator nextObject])) {
        printf("%s", [[obj description]
            cString]);
    }

    [pool release];

    return 0;
}
```

清单 9.10 addelements.m 程序。

## 对数组排序

你可以通过向数组发送 sortUsingSelector 消息来对其进行排序。例如，以下是如何使用 caseInsensitiveCompare 选择器执行不区分大小写的排序：

```
[array sortUsingSelector: @selector( caseInsensitiveCompare:)];
```

### 对数组排序：

- 1. 创建名为 sortarray.m 的文件。
- 2. 在 sortarray.m 中，输入清单 9.11 所示的代码。此代码创建数组并打印它。

- 3. 添加代码以对数组进行排序并打印它（清单 9.12）。
- 4. 保存 sortarray.m。
- 5. 运行 sortarray.m 程序。你应该会看到未排序的数组，随后是以下内容：

- 天蓝色
- 蓝色
- 绿色
- 橙色
- 红色
- 白色

```
#import <Foundation/Foundation.h>
#import <stdio.h>

int main(int argc, const char * argv[]) {
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    NSMutableArray *array = [[NSMutableArray alloc]
                             initWithObjects:@"red", @"white",
                             @"blue", nil];

    NSEnumerator *enumerator = [array objectEnumerator];
    id obj;

    [array addObject: @"orange"];
    [array addObject: @"green"];
    [array addObject: @"azure"];

    while ((obj = [enumerator nextObject])) {
        printf("%s\n", [[obj description] cString]);
    }

    printf("Sorting the array.\n");
    [array sortUsingSelector:@selector(caseInsensitiveCompare:)];

    NSEnumerator *enumerator2 = [array objectEnumerator];

    while ((obj = [enumerator2 nextObject])) {
        printf("%s\n", [[obj description] cString]);
    }

    [pool release];
    return 0;
}
```

清单 9.12 sortarray.m 程序。





## 释放数组内存

大型数组占用的内存可能非常可观。你可以通过向数组发送释放消息来释放数组所用的内存。

### 释放数组内存：

- 1. 将 sortarray 程序复制到名为 releasememory.m 的程序中。
- 2. 在 releasememory.m 中，添加清单 9.13 中高亮显示的代码。
- 3. 保存 releasememory.m。
- 4. 运行 releasememory 程序。你应该看到以下内容：

```
red
white
blue
orange
green
azure
Sorting the array.
azure
blue
green
orange
red
white
Freeing memory.
```

```
#import <Foundation/Foundation.h>
#import <stdio.h>

int main (int argc, const char *argv[]) {
    NSAutoreleasePool *pool =
    [[NSAutoreleasePool alloc] init];

    NSMutableArray *array =
    [[NSMutableArray alloc]
    initWithObjects:
    @"red", @"white", @"blue", nil];

    NSEnumerator *enumerator = [array objectEnumerator];
    id obj;

    [array addObject: @"orange"];
    [array addObject: @"green"];
    [array addObject: @"azure"];

    while ((obj = [enumerator nextObject])) {
    printf("%s\n", [[obj description] cString]);
    }

    printf("Sorting the array.\n");
    [array sortUsingSelector: @selector(caseInsensitiveCompare: )];

    NSEnumerator *enumerator2 = [array objectEnumerator];

    while ((obj = [enumerator2 nextObject])) {
    printf("%s\n", [[obj description] cString]);
    }

    printf("Freeing memory.\n");
    [array release];
    [pool release];

    return 0;
}
```

清单 9.13 releasememory.m 程序。

## 创建字典

字典允许你使用单词或其他对象作为键，并检索或存储通过该键访问的对象。在此任务中，你将创建一个字典以了解其工作原理。

### 创建字典：

- 1. 创建名为 createdictionary.m 的文件。
- 2. 在 createdictionary.m 中，输入清单 9.14 所示的代码。此代码创建字典并向其中添加键和值。

```
#import <Foundation/Foundation.h>
#import <stdio.h>

int main()
{
    NSAutoreleasePool *pool =
        [[NSAutoreleasePool alloc] init];
    NSMutableDictionary *dictionary =
        [[NSMutableDictionary alloc]
        initWithObjectsAndKeys:
        @"banana", @"fruit",
        @"orange", @"vegetable",
        @"turkey", @"meat",
        nil];
}
```

清单 9.14 启动 createdictionary.m。

```
#import <Foundation/Foundation.h>
#import <stdio.h>

int main()
{
    NSAutoreleasePool *pool =
    [[NSAutoreleasePool alloc] init];
    NSDictionary *dictionary =
    [[NSDictionary alloc]
    initWithObjectsAndKeys:
    @"banana", @"fruit",
    @"onion", @"vegetable",
    @"turkey", @"meat",
    nil];

    printf("Entry for fruit: %s\n",
    [[dictionary objectForKey:@"fruit"] cString]);

    [dictionary release];
    [pool release];

    return 0;
}
```

- 3. 添加代码以显示特定键的值（清单 9.15）。
- 4. 保存 createdictionary.m。
- 5. 运行 createdictionary.m 程序。
- 你应该看到未排序的数组，后跟以下内容：
- 水果条目：banana

清单 9.15 createdictionary.m 程序。

## 枚举字典

你可以使用枚举器对象遍历字典，就像使用枚举器遍历数组一样。在此任务中，你将使用枚举器打印字典的键和值。

### 枚举字典：

- 1. 创建名为 enumeratordictionary.m 的新程序
- 2. 在 Enumeratordictionary.m 中，输入清单 9.16 所示的代码。此代码创建你将使用的字典。

```
#import <Foundation/Foundation.h>
#import <stdio.h>

int main()
{
    NSAutoreleasePool *pool =
    [[NSAutoreleasePool alloc] init];
    NSMutableDictionary *dictionary =
    [[NSMutableDictionary alloc]
    initWithObjectsAndKeys:
    @"banana", @"fruit",
    @"onion", @"vegetable",
    @"turkey", @"meat",
    nil];
}
```

清单 9.16 启动 enumeratordictionary.m。

```
#import <Foundation/Foundation.h>
#import <stdio.h>

int main()
{
    NSAutoreleasePool *pool =
        [[NSAutoreleasePool alloc] init];
    NSDictionary *dictionary =
        [[NSDictionary alloc] initWithObjectsAndKeys:
         @"banana", @"fruit",
         @"onion", @"vegetable",
         @"turkey", @"meat",
         nil];
    NSEnumerator *enumerator = [dictionary keyEnumerator];
    id key;
    while ((key = [enumerator nextObject]))
    {
        printf("%s => %s\n",
               [[key description] cString],
               [[dictionary objectForKey: key] description] cString]);
    }
    [dictionary release];
    [pool release];

    return 0;
}
```

清单 9.17 enumeratordictionary.m 程序。

- 3. 添加代码以创建枚举器并遍历字典（清单 9.17）。
- 4. 保存 enumeratordictionary.m。
- 5. 运行 enumeratordictionary.m 程序。
- 你应该看到以下内容：
- 蔬菜 => onion
- 肉类 => turkey
- 水果 => banana

## 创建可变字典

你可以通过添加新项来扩展可变字典，或通过移除项来缩减它。在此任务中，你将了解如何创建可变字典，并在下一个任务中了解如何在代码中扩展它。

### 创建可变字典：

- 1. 创建名为 createmutabledictionary.m 的新程序。
- 2. 在 createmutabledictionary.m 中，输入清单 9.18 所示的代码。此代码创建 NSMutableDictionary 类的对象。
- 3. 添加代码以显示一条消息，指示创建过程顺利完成，并在结束程序前释放可变字典所用的内存（清单 9.19）。
- 4. 保存 createmutabledictionary.m。
- 5. 运行 createmutabledictionary.m 程序。你应该看到以下内容：已创建可变字典。

```
#import <Foundation/Foundation.h>
#import <stdio.h>

int main()
{
    NSAutoreleasePool *pool =
    [[NSAutoreleasePool alloc] init];
    NSMutableDictionary *dictionary =
    [[NSMutableDictionary alloc] init];
}
```

清单 9.18 启动 createmutabledictionary.m。

```
#import <Foundation/Foundation.h>
#import <stdio.h>

int main()
{
    NSAutoreleasePool *pool =
    [[NSAutoreleasePool alloc] init];
    NSMutableDictionary *dictionary =
    [[NSMutableDictionary alloc] init];

    printf(
    "Created mutable dictionary.\n");

    [dictionary release];
    [pool release];

    return 0;
}
```

清单 9.19 createmutabledictionary.m 程序。

## 向可变字典添加对象

在上一个任务中，你创建了一个可变字典，但未向其中添加任何数据。在此任务中，你将向可变字典添加键和值。

### 向可变字典添加对象：

- 1. 创建名为 addkeys.m 的新程序。
- 2. 在 addkeys.m 中，输入清单 9.20 所示的代码。

此代码创建可变字典，并使用 addObject 消息向字典中添加键值对。

```
#import <Foundation/Foundation.h>
#import <stdio.h>

int main()
{
    NSAutoreleasePool *pool =
    [[NSAutoreleasePool alloc] init];
    NSMutableDictionary *dictionary =
    [[NSMutableDictionary alloc] init];

    [dictionary setObject:@"banana" forKey: @"fruit"];
    [dictionary setObject:@"onion" forKey: @"vegetable"];
    [dictionary setObject:@"turkey" forKey: @"meat"];
}
```

清单 9.20 启动 addKeys.m。

- 3. 添加代码以打印可变字典的内容（清单 9.21）。
- 4. 保存 addkeys.m。
- 5. 运行 addkeys.m 程序。你应该看到以下内容：
- 蔬菜 => onion
- 肉类 => turkey
- 水果 => banana

```
#import <Foundation/Foundation.h>
#import <stdio.h>

int main()
{
    NSAutoreleasePool *pool = [[NSAutoreleasePool alloc] init];
    NSMutableDictionary *dictionary = [[NSMutableDictionary alloc] init];

    [dictionary setObject: @"banana" forKey: @"fruit"];
    [dictionary setObject: @"onion" forKey: @"vegetable"];
    [dictionary setObject: @"turkey" forKey: @"meat"];

    NSEnumerator *enumerator = [dictionary keyEnumerator];
    id key;

    while ((key = [enumerator nextObject]))
    {
        printf("%s => %s\n",
               [[key description] cString],
               [[dictionary objectForKey: key] description] cString]);
    }

    [dictionary release];
    [pool release];

    return 0;
}
```

清单 9.21 addkeys.m 程序。





## 管理 Objective-C 中的内存

在本章中，你将学习 Objective-C 中的内存管理。Objective-C 使用保留计数来跟踪你创建的所有对象，当该计数降为零时，Objective-C 会自动释放分配给对象的内存。

例如，假设你创建了两个对象：

```
Class *object1 = [[Class alloc]
                      init];
Class *object2 = [[Class alloc]
                      init];
```

现在每个对象的保留计数都是 1，你可以通过询问每个对象其保留计数并打印结果来验证：

```
printf("object1 retain count: %i\n",
       [object1 retainCount]);
printf("object2 retain count: %i\n",
       [object2 retainCount]);
```

你也可以显式地自行递增保留计数，如下所示。

```
[object1 retain];
[object2 retain];
```

当你向对象发送 retain 消息时，它会递增其自身的保留计数。因此，在这种情况下，object1 的保留计数会从 1 增加到 2 再到 3，而 object2 的保留计数会从 1 增加到 2。

要递减保留计数，你需要向对象发送 release 消息：

```
[object1 release];
[object2 release];
```

这两行代码将 object1 的保留计数降至 2，将 object2 的保留计数降至 1。

当你发送一条将对象的保留计数降至 0 的 release 消息时，Objective-C 会自动释放该对象。在本章中，你将亲自为对象实现 dealloc 方法，以了解 Objective-C 如何释放你的对象。

```
#import <Foundation/Foundation.h>
#import <stdio.h>

@interface Class1: NSObject
@end

@implementation Class1
@end

int main(void)
{
    Class1 *object1 = [[Class1 alloc]
        init];
    Class1 *object2 = [[Class1 alloc]
        init];

    .
    .
    .
}
```
清单 10.1 createobject.m 的起始代码。

## 创建测试对象

在本任务中，你将创建两个测试对象，并在后续任务中通过递增和递减保留计数来跟踪它们的保留计数。

这两个对象将是 Class1 的对象，该类目前如下所示（你将在后续任务中为该类添加方法）：

```
@interface Class1: NSObject
@end
```

```
@implementation Class1
@end
```

好了，现在让我们创建测试对象。

### 创建测试对象：

- 1. 创建名为 createobject.m 的程序。
- 2. 在 createobject.m 中，输入清单 10.1 所示的代码。此代码创建两个测试对象。
- 3. 添加显示成功消息的代码（清单 10.2）。
- 4. 保存 createobject.m。
- 5. 运行 createobject.m 程序（忽略关于未使用对象的警告）。

```
#import <Foundation/Foundation.h>
#import <stdio.h>

@interface Class1: NSObject
@end

@implementation Class1
@end

int main(void)
{
    Class1 *object1 = [[Class1 alloc]
        init];
    Class1 *object2 = [[Class1 alloc]
        init];

    printf("Created object1\n");
    printf("Created object2\n");

    return 0;
}
```
清单 10.2 createobject.m 程序。

你应该看到以下内容：Created object1 Created object2

## 显示保留计数

创建对象时，Objective-C 使用保留计数来跟踪它们。要了解该保留计数是多少，你需要向对象发送 retainCount 消息。

例如，在上一个任务中，你创建了两个新对象。

```
Class1 *object1 = [[Class1 alloc]
init];
Class1 *object2 = [[Class1 alloc]
init];
```

你可以这样显示它们的保留计数（将为 1）：

```
printf("object1 retain count: %i\n",
[object1 retainCount]);
printf("object2 retain count: %i\n",
[object2 retainCount]);
```

### 显示保留计数：

- 1. 创建名为 retaincount.m 的程序。
- 2. 在 retaincount.m 中，输入清单 10.3 所示的代码。此代码创建两个测试对象。

```
#import <Foundation/Foundation.h>
#import <stdio.h>
@interface Class1: NSObject
@end
@implementation Class1
@end
int main(void)
{
Class1 *object1 = [[Class1 alloc]
init];
Class1 *object2 = [[Class1 alloc]
init].
.
.
.
```
清单 10.3 retaincount.m 的起始代码。

```
#import <Foundation/Foundation.h>
#import <stdio.h>

@interface Class1: NSObject
@end

@implementation Class1
@end

int main(void)
{
    Class1 *object1 = [[Class1 alloc]
    init];
    Class1 *object2 = [[Class1 alloc]
    init];

    printf("object1 retain count: %i\n",
    [object1 retainCount]);
    printf("object2 retain count: %i\n",
    [object2 retainCount]);

    return 0;
}
```
清单 10.4 retaincount.m 程序。

- 3. 添加显示每个新对象保留计数的代码（清单 10.4）。
- 4. 保存 retaincount.m。
- 5. 运行 retaincount.m 程序。
- 你应该看到以下内容：
- object1 retain count: 1
- object2 retain count: 1

## 递增对象的保留计数

你可以通过向对象发送 retain 消息来自行递增其保留计数。在本任务中，你将递增两个对象的保留计数，然后验证保留计数是否确实已递增。

### 递增保留计数：

- 1. 创建名为 incrementcount.m 的新程序。
- 2. 在 incrementcount.m 中，输入清单 10.5 所示的代码。此代码创建两个测试对象并显示它们的保留计数。

```
#import <Foundation/Foundation.h>
#import <stdio.h>

@interface Class1: NSObject
@end

@implementation Class1
@end

int main(void)
{
    Class1 *object1 = [[Class1 alloc]
                       init];
    Class1 *object2 = [[Class1 alloc]
                       init];

    printf("object1 retain count: %u\n",
           [object1 retainCount]);
    printf("object2 retain count: %u\n",
           [object2 retainCount]);

    .
    .
    .
}
```
清单 10.5 Incrementcount.m 的起始代码。

```
#import <Foundation/Foundation.h>
#import <stdio.h>

@interface Class1: NSObject
@end

@implementation Class1
@end

int main(void)
{
    Class1 *object1 = [[Class1 alloc]
    init];
    Class1 *object2 = [[Class1 alloc]
    init];

    printf("object1 retain count: %i\n",
    [object1 retainCount]);
    printf("object2 retain count: %i\n",
    [object2 retainCount]);

    [object1 retain];
    [object1 retain];
    [object2 retain];

    printf("object1 retain count: %i\n",
    [object1 retainCount]);
    printf("object2 retain count: %i\n",
    [object2 retainCount]);

    return 0;
}
```
清单 10.6 incrementcount.m 程序。

- 3. 添加递增保留计数并显示结果的代码（清单 10.6）。
- 4. 保存 incrementcount.m。
- 5. 运行 incrementcount.m 程序。
- 你应该看到以下内容：
- object1 retain count: 1
- object2 retain count: 1
- object1 retain count: 3
- object2 retain count: 2

## 递减对象的保留计数

你可以通过向对象发送 release 消息来递减其保留计数。在此处执行此操作，并确认保留计数已递减。

### 递减保留计数：

- 1. 创建名为 `decrementcount.m` 的新程序
- 2. 在 `decrementcount.m` 中，输入清单 10.7 所示的代码。此代码创建两个测试对象并递增它们的保留计数。

```
#import <Foundation/Foundation.h>
#import <stdio.h>

@interface Class1: NSObject
@end

@implementation Class1
@end

int main(void)
{
    Class1 *object1 = [[Class1 alloc]
                       init];
    Class1 *object2 = [[Class1 alloc]
                       init];

    printf("object1 retain count: %u\n",
           [object1 retainCount]);
    printf("object2 retain count: %u\n",
           [object2 retainCount]);

    [object1 retain];
    [object1 retain];
    [object2 retain];

    printf("object1 retain count: %u\n",
           [object1 retainCount]);
    printf("object2 retain count: %u\n",
           [object2 retainCount]);

    .
    .
    .
}
```
清单 10.7 decrementcount.m 的起始代码。

```
#import <Foundation/Foundation.h>
#import <stdio.h>

@interface Class1: NSObject
@end

@implementation Class1
@end

int main(void)
{
    Class1 *object1 = [[Class1 alloc]
        init];
    Class1 *object2 = [[Class1 alloc]
        init];

    printf("object1 retain count: %i\n",
        [object1 retainCount]);
    printf("object2 retain count: %i\n",
        [object2 retainCount]);

    [object1 retain];
    [object2 retain];

    printf("object1 retain count: %i\n",
        [object1 retainCount]);
    printf("object2 retain count: %i\n",
        [object2 retainCount]);

    [object1 release];
    [object2 release];

    printf("object1 retain count: %i\n",
        [object1 retainCount]);
    printf("object2 retain count: %i\n",
        [object2 retainCount]);

    return 0;
}
```
清单 10.8 编辑 decrementcount.m。

- 3. 添加代码，将每个对象的保留计数递减 1 并显示每个对象的结果保留计数（清单 10.8）
- 4. 保存 decrementcount.m。
- 5. 运行 decrementcount.m 程序。你应该看到以下内容：

```
object1 retain count: 1
object2 retain count: 1
object1 retain count: 3
object2 retain count: 2
object1 retain count: 2
object2 retain count: 1
```





## 从内存中释放对象

当对象的保留计数达到零时，Objective-C 会将该对象从内存中释放。你可以通过重写对象的 dealloc 方法并在对象被释放时显示一条消息来了解此过程。

要释放对象：

- 1. 创建一个名为 dealloc.m 的新程序。
- 2. 在 dealloc.m 中，输入清单 10.9 所示的代码。

此代码重写 Class1 的 dealloc 方法以显示一条确认释放的消息。

```objectivec
#import <Foundation/Foundation.h>
#import <stdio.h>

@interface Class1: NSObject
-(void) dealloc;
@end

@implementation Class1
-(void) dealloc
{
    printf("Deallocating the object\n");
    [super dealloc];
}
@end
.
.
.
```

清单 10.9 启动 dealloc.m。

```objectivec
#import <Foundation/Foundation.h>
#import <stdio.h>

@interface Class1: NSObject
-(void) dealloc;
@end

@implementation Class1
-(void) dealloc
{
    printf("Deallocating the object\n");
    [super dealloc];
}
@end

int main(void)
{
    Class1 *object1 = [[Class1 alloc]
                        init];
    Class1 *object2 = [[Class1 alloc]
                        init];

    printf("object1 retain count: %i\n",
           [object1 retainCount]);
    printf("object2 retain count: %i\n",
           [object2 retainCount]);

    [object1 retain];
    [object1 retain];
    [object2 retain];

    printf("object1 retain count: %i\n",
           [object1 retainCount]);
    printf("object2 retain count: %i\n",
           [object2 retainCount]);

    [object1 release];
    [object2 release];

    printf("object1 retain count: %i\n",
           [object1 retainCount]);
    printf("object2 retain count: %i\n",
           [object2 retainCount]);

    [object1 release];
    [object2 release];
    [object2 release];

    return 0;
}
```

- 3. 添加清单 10.10 所示的代码。此代码创建两个 Class1 对象，并递增和递减 object1 和 object2 的保留计数，最终将其保留计数设置为零。此时，Objective-C 会释放这些对象，这由重写的 dealloc 方法发出的消息所确认。

- 4. 保存 dealloc.m。

- 5. 运行 dealloc.m 程序。
  你应该看到以下内容：
  object1 保留计数: 1
  object2 保留计数: 1
  object1 保留计数: 3
  object2 保留计数: 3
  object1 保留计数: 2
  object2 保留计数: 2
  object1 保留计数: 1
  正在释放对象
  正在释放对象

清单 10.10 编辑 dealloc.m。

## 使用自动释放池

如果你使用 alloc 或 new 创建对象，则需要自己负责管理对象的内存（如果内存是一个问题）。但对于你不使用 alloc 或 new 创建的对象，你可以让 Objective-C 使用自动释放池为你管理它们。

只需创建一个池对象，对象会自动放入其中。在程序结束时，你只需释放池即可释放所有对象。

### 如何使用自动释放池：

- 1. 创建一个名为 pool.m 的文件。
- 2. 在 pool.m 中，输入清单 10.11 所示的代码。
   此代码创建池和一个池管理的对象：string1。
- 3. 添加代码以打印对象的保留计数并在程序结束时释放池（清单 10.12）。
- 4. 保存 pool.m。
- 5. 运行 pool.m 程序。
   你应该看到以下内容：
   池管理的字符串的保留计数: 1

```objectivec
#import <Foundation/Foundation.h>
#import <stdio.h>

int main()
{
    NSAutoreleasePool *pool =
        [[NSAutoreleasePool alloc] init];
    NSString *string1 = [NSString
        stringWithString: @"Pool-managed
        string"];
    .
    .
    .
}
```

清单 10.11 启动 pool.m。

```objectivec
#import <Foundation/Foundation.h>
#import <stdio.h>

int main()
{
    NSAutoreleasePool *pool =
        [[NSAutoreleasePool alloc] init];
    NSString *string1 = [NSString
        stringWithString: @"Pool-managed
        string"];

    printf("%s's retain count: %c\n",
        [string1 cString], [string1
        retainCount]);

    [pool release];

    return 0;
}
```

清单 10.12 pool.m 程序。

```objectivec
#import <Foundation/Foundation.h>
#import <stdio.h>

int main()
{
    NSAutoreleasePool *pool =
    [[NSAutoreleasePool alloc] init];
    NSString *string1 = [NSString
    stringWithString: @"Pool-managed
    string"];
    NSString *string2 = [[NSString alloc]
    initWithString: @"Self-managed
    string"];

    printf("%s's retain count: %x\n",
    [string1 cString], [string1
    retainCount]);
    .
    .
    .
}
```

清单 10.13 编辑 pool.m。

## 使用自管理内存

如果你使用 alloc 或 new 创建对象，则需要自己负责管理其内存（如果内存是一个问题）。这意味着当你使用完一个对象并想要释放其内存时，由你来执行此操作，直到其保留计数达到零并且 Objective-C 释放它。

在此任务中，你将向之前任务的 pool.m 程序添加一个自管理对象，以便你可以比较自管理内存和池管理内存的过程。

### 如何为对象使用自管理内存：

- 1. 打开 pool.m。
- 2. 添加代码以创建自管理字符串（清单 10.13）。

- 3. 添加代码以打印自管理字符串的保留计数并释放对象（清单 10.14）。

- 4. 保存 pool.m。

- 5. 运行编辑后的 pool.m 程序。

你应该看到以下内容：
池管理的字符串的保留计数: 1
自管理的字符串的保留计数: 1

```objectivec
#import <Foundation/Foundation.h>
#import <stdio.h>

int main()
{
    NSAutoreleasePool *pool =
    [[NSAutoreleasePool alloc] init];
    NSString *string1 = [NSString
    stringWithString: @"Pool-managed
    string"];
    NSString *string2 = [[NSString alloc]
    initWithString: @"Self-managed
    string"];

    printf("%s's retain count: %x\n",
    [string1 cString], [string1
    retainCount]);

    printf("%s's retain count: %x\n",
    [string2 cString], [string2
    retainCount]);

    [string2 release];

    [pool release];

    return 0;
}
```

清单 10.14 编辑后的 pool.m 程序。

```objectivec
#import <Foundation/Foundation.h>
#import <stdio.h>

@interface Friend: NSObject
{
    NSString *firstName;
    NSString *lastName;
}
-(Friend *) initWithName: (NSString *)
first lastName: (NSString *) last;
-(void) setName: (NSString *) first
lastName: (NSString *) last;
-(void) print;
@end

@implementation Friend
-(Friend *) initWithName: (NSString *)
first lastName: (NSString *) last
{
    self = [super init];
    if (self) {
        [self setName: first lastName: last];
    }
    return self;
}

-(void) setName: (NSString *) first
lastName: (NSString *) last
{
    [self setFirst: first];
    [self setLast: last];
}

-(void) print
{
    printf("Your friend's name is %s %s",
        [firstName cString], [lastName
        cString]);
}
@end
```

清单 10.15 创建 friends.m。

## 自己释放内存：创建类

如果你创建的自定义类的对象在内部存储其他对象，则在整体对象被释放时，你负责释放内部对象。

在本章的其余任务中，你将使用一个名为 Friend 的示例类来了解此过程，该类在内部存储两个与朋友的名和姓对应的 NSString 对象。当 Friend 对象被释放时，你将手动释放这两个内部字符串。

- 要创建 Friend 类：
- 1. 创建一个名为 friends.m 的文件。
- 2. 在 friends.m 中，输入清单 10.15 所示的代码。此代码创建 Friend 类并在内部存储朋友的名和姓。
- 3. 保存 friends.m。

## 自己释放内存：存储内部对象

在此任务中，你将继续使用上一个任务中的 Friend 类。在这里，你将在内部将朋友的名和姓存储为 NSString 对象。

### 如何存储内部对象：

- 1. 打开 friends.m。

```objectivec
#import <Foundation/Foundation.h>
#import <stdio.h>

@interface Friend: NSObject
{
    NSString *firstName;
    NSString *lastName;
}
-(Friend*) initWithName: (NSString*) first
    lastName: (NSString*) last;
-(void) setName: (NSString*) first
    lastName: (NSString*) last;
-(NSString*) first;
-(void) setFirst: (NSString*) first;
-(void) setLast: (NSString*) last;
-(void) print;
@end

@implementation Friend
-(Friend*) initWithName: (NSString*) first
    lastName: (NSString*) last
{
    self = [super init];
    if (self) {
        [self setName: first lastName: last];
    }
    return self;
}

-(void) setName: (NSString*) first
    lastName: (NSString*) last
{
    [self setFirst: first];
    [self setLast: last];
}
(code continues on next page)
```

清单 10.16 编辑 friends.m。





```objc
-(void) setFirst: (NSString*) first
{
    [first retain];
    [firstName release];
    firstName = first;
}

-(void) setLast: (NSString*) last
{
    [last retain];
    [lastName release];
    lastName = last;
}

-(void) print
{
    printf("Your friend's name is %s %s",
           [firstName cString], [lastName
           cString]);
}
@end
```

清单 10.16 续

- 2. 将代码添加到 Friend 对象中，以将朋友的名和姓存储为 NSString 对象（清单 10.16）。
- 3. 保存 friends.m。

## 手动释放内存：创建 main 方法

在此任务中，你将为释放示例创建 main 方法，以便在包含对象被释放时释放任何内部对象。

### 创建 main 方法：

- 1. 打开 friends.m。
- 2. 添加代码以创建名为 dan 的 Friend 类对象（清单 10.17）。
- 3. 添加代码以打印朋友的姓名并释放 Friend 对象（清单 10.18）。
- 4. 保存 friends.m。

```objc
int main(void)
{
    NSString *first = [[NSString alloc]
        initWithString: @"Dan"];
    NSString *last = [[NSString alloc]
        initWithString: @"Green"];

    Friend *dan = [[Friend alloc]
        initWithName: first lastName: last];

    [first release];
    [last release];

    .
    .
    .
}
```

清单 10.17 编辑 friends.m。

```objc
int main(void)
{
    NSString *first = [[NSString alloc]
        initWithString: @"Dan"];
    NSString *last = [[NSString alloc]
        initWithString: @"Green"];

    Friend *dan = [[Friend alloc]
        initWithName: first lastName: last];

    [first release];
    [last release];

    [dan print];

    [dan release];

    return 0;
}
```

清单 10.18 编辑 friends.m。

```objc
#import <Foundation/Foundation.h>
#import <stdio.h>

@interface Friend: NSObject
{
    NSString *firstName;
    NSString *lastName;
}

-(id) initWithName: (NSString*)
    first lastName: (NSString*) last;
-(void) setName: (NSString*) first
    lastName: (NSString*) last;
-(void) setFirst: (NSString*) first;
-(void) setLast: (NSString*) last;
-(void) print;
@end

@implementation Friend
-(id) initWithName: (NSString*)
    first lastName: (NSString*) last
{
    self = [super init];

    if (self) {
        [self setName: first lastName: last];
    }

    return self;
}

-(void) setName: (NSString*) first
    lastName: (NSString*) last
{
    [self setFirst: first];
    [self setLast: last];
}

-(void) setFirst: (NSString*) first
{
    [first retain];
    [firstName release];
    firstName = first;
}
```

## 手动释放内存：执行释放

此任务完成了说明如何为自定义对象释放内部内存的示例。在此，当整个对象被释放时，你实际会释放内部存储的对象。

### 释放内部内存：

- 1. 打开 friends.m。
- 2. 添加代码，以便在完整的 Friend 对象被释放时释放内部字符串（清单 10.19）。

清单 10.19 编辑 friends.m。

- 3. 保存 friends.m。
- 4. 运行 friends.m 程序。

你应该会看到以下内容：
Your friend's name is Don Green
The Friends object is deallocated, and its internally stored objects, first and last, are released.

```objc
-(void) setLast: (NSString*) last
{
    [last retain];
    [lastName release];
    lastName = last;
}

-(void) print
{
    printf("Your friend's name is %s %s",
    [firstName cString], [lastName cString]);
}

-(void) dealloc
{
    [firstName release];
    [lastName release];
    [super dealloc];
}
@end

int main(void)
{
    NSString *first = [[NSString alloc]
    initWithString: @"Don"];
    NSString *last = [[NSString alloc]
    initWithString: @"Green"];

    Friend *dan = [[Friend alloc]
    initWithName: first lastName: last];

    [first release];
    [last release];

    [dan print];

    [dan release];

    return 0;
}
```

## 异常处理

错误是生活中的常态。即使是最完美的程序员，有时也会写出产生运行时错误的代码。本章介绍如何处理此类情况。

你通常会遇到两种错误：编译时错误和运行时错误。编译时错误是编译器报告的错误；在继续程序之前，你必须先修复这些错误。运行时错误发生在运行时，即使你的代码编译正常。运行时错误通常称为异常。

Objective-C 可以处理异常，但其处理方式因平台而异。在本章中，我们将使用 GNUstep 的异常处理方式，这是最常见的方法。

在此，你可以使用 NS_DURING 和 NS_HANDLER 等宏来处理发生的异常。例如，此代码创建一个自定义异常，然后报告它：

```objc
#import <Foundation/Foundation.h>
#import <stdio.h>

int main()
{
    NSAutoreleasePool *pool =
        [[NSAutoreleasePool alloc] init];
```

```objc
NS_DURING
{
    NSException *myException =
    [[NSException
    alloc] initWithName: @"MyException"
    reason: @"Meltdown!" userInfo:
    nil];

    [myException raise];

    [pool release];
}
```

```objc
NS_HANDLER
{
    fprintf("In error handler.\n");

    if ([[LocalException name]
    isEqualToString: @"MyException"])
    {
    fprintf("Meltdown error.\n");
    }
}
```

```objc
NS_ENDHANDLER
{
    fprintf("In end handler.");
}
return 0;
}
```

我们将在本章中详细介绍这些内容。

### 捕获异常

每当你的代码可能导致异常时（例如，除以零），你可以将其包装在 NS_DURING 宏中，如下所示：

```objc
#import <Foundation/Foundation.h>
#import <stdio.h>

int main()
{
    NS_DURING
    {
        .
        .
        .
    }
}

return 0;
}
```

清单 11.1 启动 main.m。

这是 GNUstep 异常处理的第一步：在 NS_DURING 宏内发生的任何异常都可以在 NS_HANDLER 宏中处理，这将在下一个任务中介绍。

要捕获异常：

- 1. 创建一个名为 main.m 的程序。
- 2. 在 main.m 中，输入清单 11.1 所示的代码。
- 3. 将容易出错的代码添加到 NS_DURING 块中（清单 11.2）。
- 4. 保存 main.m。

```objc
#import <Foundation/Foundation.h>
#import <stdio.h>

int main()
{
    NS_DURING
    {
        [Sensitive code]
    }
}

return 0;
}
```

清单 11.2 main.m 程序。

### 处理异常

当异常发生时，你可以在 NS_HANDLER 宏中处理该异常——这就是你放置异常处理代码的地方，如本任务所示。

要处理异常：

- 1. 创建一个名为 main.m 的程序。
- 2. 在 main.m 中，输入清单 11.3 所示的代码。此代码创建 NS_DURING 宏。
- 3. 输入代码以添加 NS_HANDLER 宏，该宏在发生异常时运行（清单 11.4）。
- 4. 保存 main.m。

```objc
#import <Foundation/Foundation.h>
#import <stdio.h>

int main()
{
    NS_DURING
    {
        .
        .
        .
    }

    return 0;
}
```

清单 11.3 启动 main.m。

```objc
#import <Foundation/Foundation.h>
#import <stdio.h>

int main()
{
    NS_DURING
    {
        .
        .
        .
    }

    NS_HANDLER
    {
        .
        .
        .
    }

    return 0;
}
```

清单 11.4 main.m 程序。

```objc
#import <Foundation/Foundation.h>
#import <stdio.h>

int main()
{
    NS_DURING
    {
        .
        .
        .
    }
    NS_HANDLER
    {
        .
        .
        .
    }
    return 0;
}
```

清单 11.5 启动 main.m。

### 使用结束处理程序

你可以在 NS_HANDLER 块中处理异常。在 NS_HANDLER 块中的代码运行后，你可以让另一个块（即 NS_ENDHANDLER 块）中的代码运行，从而有机会添加清理代码。

要使用结束处理程序：

- 1. 创建一个名为 main.m 的新程序。
- 2. 在 main.m 中，输入清单 11.5 所示的代码。

此代码创建 NS_DURING 和 NS_HANDLER 块。

- 3. 输入代码以添加 NS_ENDHANDLER 块，用于在 NS_HANDLER 块之后执行的代码（清单 11.6）。
- 4. 保存 main.m。

```objc
#import <Foundation/Foundation.h>
#import <stdio.h>

int main()
{
    NS_DURING
    {
        .
        .
        .
    }

    NS_HANDLER
    {
        .
        .
        .
    }

    NS_ENDHANDLER
    {
        .
        .
        .
    }

    return 0;
}
```

清单 11.6 main.m 程序。





## 创建异常

现在你将导致发生一个异常，以便你可以处理它并确认你的代码按预期工作。

在此任务中，你将创建一个异常对象；然后你将引发该异常，这会导致异常实际发生。之后，你可以捕获并处理异常。

### 创建异常：

- 1. 创建一个名为 main.m 的新程序。
- 2. 在 main.m 中，输入清单 11.7 所示的代码。

此代码创建一个异常对象并引发异常。

```
#import <Foundation/Foundation.h>
#import <stdio.h>

int main()
{
    NSAutoreleasePool *pool = [[NSAutoreleasePool alloc] init];

NS_DURING
{
    NSException *myException = [[NSException alloc] initWithName: @"MyException"
        reason: @"Meltdown" userInfo: nil];

    [myException raise];
}
[pool release];
}

NS_HANDLER
{
    .
    .
    .
}

NS_ENDHANDLER
{
    .
    .
    .
}

return 0;
}
```

清单 11.7 main.m 起始代码。

- 3. 添加代码以从异常处理程序和异常结束处理程序显示消息。（清单 11.8）。
- 4. 保存 main.m。
- 5. 运行 main.m 程序。你应该看到以下内容：In error handler. In end handler.

```
#import <Foundation/Foundation.h>
#import <stdio.h>

int main()
{
    NSAutoreleasePool *pool = 
        [[NSAutoreleasePool alloc] init];

    NS_DURING
    {
        NSException *myException = 
            [[NSException alloc] initWithName: @"MyException" 
            reason: @"MeltDown!" userInfo: nil];

        [myException raise];

        [pool release];
    }
    NS_HANDLER
    {
        printf("In error handler.\n");
    }
    NS_ENDHANDLER
    {
        printf("In end handler.");
    }
    return 0;
}
```

清单 11.8 main.m 程序。

## 检查发生了什么异常

在异常处理块中，你可以将发生的异常称为 LocalException，这是 Objective-C 中内置的对象。然后你可以通过向它发送 name 消息来查找其名称——从而确定发生了什么异常。

在此任务中，你将确定发生了什么异常并显示匹配的消息。

### 确定发生了什么异常：

- 1. 创建一个名为 main.m 的新程序。
- 2. 在 main.m 中，输入清单 11.9 所示的代码。此代码创建异常和异常处理代码。

```
#import <Foundation/Foundation.h>
#import <stdio.h>

int main()
{
    NSAutoreleasePool *pool =
    [[NSAutoreleasePool alloc] init];

    NS_DURING
    {
        NSException *myException =
        [[NSException alloc] initWithName: @"MyException"
        reason: @"Meltdown" userInfo: nil];

        [myException raise];
    }
    [pool release];
}
NS_HANDLER
{
    printf("In error handler.\n");
}

NS_ENDHANDLER
{
    printf("In end handler.\n");
}

return 0;
}
```

清单 11.9 main.m 起始代码。

- 3. 输入代码以检查异常的名称并显示它（清单 11.10）。
- 4. 保存 main.m。
- 5. 运行 main.m 程序。
  - 你应该看到以下内容：
  - In error handler.
  - Meltdown error.
  - In end handler.

```
#import <Foundation/Foundation.h>
#import <stdio.h>

int main()
{
    NSAutoreleasePool *pool =
        [[NSAutoreleasePool alloc] init];

NS_DURING
{
    NSException *myException =
        [[NSException alloc] initWithName: @"MyException"
                                     reason: @"Meltdown!" userInfo: nil];

    [myException raise];

    [pool release];
}
NS_HANDLER
{
    printf("In error handler.\n");

    if ([[LocalException name]
           isEqualToString: @"MyException"])
    {
        printf("Meltdown error.\n");
    }
}
NS_ENDHANDLER
{
    printf("In end handler.\n");

    return 0;
}

```

清单 11.10 main.m 程序。

## 处理多个异常

你也可以检查多个异常。要检查多个异常，你在 NS_HANDLER 块中使用 if/else if/else。

### 处理多个异常：

- 1. 创建一个名为 main.m 的文件。
- 2. 在 main.m 中，输入清单 11.11 所示的代码。

此代码检查多个异常。

```
NS_DURING
{
    .
    .
    .
}
NS_HANDLER
{
    if ([[LocalException name]
        isEqualToString: @"Exception1"])
    {
        .
        .
        .
    }
    else if ([[LocalException name]
        isEqualToString: @"Exception2"])
    {
        .
        .
        .
    }
}
NS_ENDHANDLER
.
.
.
}
```

清单 11.11 main.m 起始代码。

- 3. 输入代码以添加 else 块（清单 11.12）。

你将在以后的任务中使用此块，将任何未捕获的异常传回调用堆栈。

- 4. 保存 main.m。

```
NS_DURING
{
    .
    .
    .
}
NS_HANDLER
{
    if ([[LocalException name]
        isEqualToString: @"Exception1"])
    {
        .
        .
        .
    }
    else if ([[LocalException name]
        isEqualToString: @"Exception2"])
    {
        .
        .
        .
    }
    else
    {
        .
        .
        .
    }
}
NS_ENDHANDLER
.
.
}
```

清单 11.12 main.m 程序。

```
NS_DURING
{
.
.
.
}
NS_HANDLER
{
if ([[LocalException name]
    isEqualToString: @"Exception1"])
{
.
.
.
}
else if ([[LocalException name]
    isEqualToString: @"Exception2"])
{
.
.
.
}
else
{
.
.
.
}
}
NS_ENDHANDLER
.
.
.
}
```

清单 11.13 main.m 起始代码。

## 将异常传回调用堆栈

有时在处理异常时，你会想要将异常传回调用堆栈，到调用函数中的异常处理代码。你可以通过在 NS_HANDLER 块中再次引发异常来简单地做到这一点，如本任务所示。

### 将异常传回调用堆栈：

- 1. 创建一个名为 main.m 的新文件。
- 2. 在 main.m 中，输入清单 11.13 所示的代码。

此代码设置处理多个异常的框架。

- 3. 添加代码，通过再次引发异常将未捕获的异常传回调用堆栈（清单 11.14）。
- 4. 保存 main.m。

```
NS_DURING
{
    .
    .
    .
}
NS_HANDLER
{
    if ( [[LocalException name]
        isEqualToString: @"Exception1"] )
    {
        .
        .
        .
    }
    else if ( [[LocalException name]
        isEqualToString: @"Exception2"] )
    {
        .
        .
        .
    }
    else
    {
        [LocalException raise];
    }
}
NS_ENDHANDLER
    .
    .
    .
}
```

清单 11.14 main.m 程序。

## 从异常处理程序返回值

如果你的异常处理程序在一个函数中，你可能希望从该函数返回一个值——也就是说，即使函数中发生异常，你可能仍希望从该函数向调用代码返回一个值。但是，你不能仅在异常处理程序中使用 return 语句——你必须使用 NS_RETURNVALUE，如本任务所示。

### 从异常处理程序返回值：

- 1. 创建一个名为 main.m 的文件。
- 2. 在 main.m 中，输入清单 11.15 所示的代码。

此代码设置多个异常的异常处理代码。

```
NS_DURING
{
    .
    .
    .
}
NS_HANDLER
{
    if ([[LocalException name]
    isEqualToString: @"Exception1"])
    {
        .
        .
        .
    }
    else if ([[LocalException name]
    isEqualToString: @"Exception2"])
    {
        .
        .
        .
    }
    else
    {
        [LocalException raise];
    }
}
NS_ENDHANDLER
.
.
.
}
```

清单 11.15 main.m 起始代码。

- 3. 添加代码以从异常处理代码返回值（清单 11.16）。
- 4. 保存 main.m。

```
NS_DURING
{
    .
    .
    .
}
NS_HANDLER
{
    if ([[LocalException name]
        isEqualToString: @"Exception1"])
    {
        NS_VALUERETURN(0);
    }
    else if ([[LocalException name]
        isEqualToString: @"Exception2"])
    {
        NS_VALUERETURN(1);
    }
    else
    {
        [LocalException raise];
    }
}
NS_ENDHANDLER
.
.
}
```

清单 11.16 main.m 程序。

## 从异常处理程序返回 void

函数中的异常处理代码也可以从函数返回 void 值（如果你希望函数返回 void 值，但你需要一个特殊宏 NS_VALUERETURNOID 来实现这一点。

### 从异常处理程序返回 void 值：

- 1. 创建一个名为 main.m 的文件。
- 2. 在 main.m 中，输入清单 11.17 所示的代码。

此代码设置多个异常的异常处理代码。

```
NS_DURING
{
.
.
.
}
NS_HANDLER
{
if ([[LocalException name]
isEqualToString: @"Exception1"])
{
.
.
}
else if ([[LocalException name]
isEqualToString: @"Exception2"])
{
.
.
}
else
{
[LocalException raise];
}
}
NS_ENDHANDLER
.
.
}
```

清单 11.17 main.m 起始代码。





- 3. 将返回 void 的代码添加到异常处理代码中（清单 11.18）。
- 4. 保存 main.m。

```
NS_DURING
{
    .
    .
    .
}
NS_HANDLER
{
    if ([[LocalException name]
        isEqualToString: @"Exception1"])
    {
        NS_VALUERETURNVOID;
    }
    else if ([[LocalException name]
        isEqualToString: @"Exception2"])
    {
        NS_VALUERETURNVOID;
    }
    else
    {
        [LocalException raise];
    }
}
NS_ENDHANDLER
{
    .
    .
    .
}
```

清单 11.18 main.m 程序。

```
int main()
{
    NSSetUncaughtExceptionHandler(
    NSUncaughtExceptionHandler);
    .
    .
    .
}

void NSUncaughtExceptionHandler(NSException *exception)
{
    .
    .
    .
}
```

清单 11.19 启动 main.m。

## 捕获未捕获的异常

### 要捕获未捕获的异常：

- 1. 创建名为 main.m 的文件。
- 2. 在 main.m 中，输入清单 11.19 所示的代码。

此代码设置异常处理函数。

- 3. 添加您的异常处理代码（清单 11.20）。
- 4. 保存 main.m。

现在您的代码可以捕获先前未捕获的异常了。

```
int main()
{
    NSSetUncaughtExceptionHandler(
        NSUncaughtExceptionHandler);
    .
    .
    .
}

void NSUncaughtExceptionHandler(NSException
    *exception)
{
    if ([[exception name]
        isEqualToString: @"Exception1"])
    {
        .
        .
        .
    }
    else if ([[exception name]
        isEqualToString: @"Exception2"])
    {
        .
        .
        .
    }
    else
    {
        .
        .
        .
    }
}
```

清单 11.20 main.m 程序。

## 索引

### 符号

- != 不等运算符，31
- ! 非运算符，32
- $ 命令提示符，7
- %=（取模赋值运算符），17
- %（取模运算符），15
- #f 代码，9
- #i 代码，8，9
- &&（与运算符），32
- & 运算符，43，51
- *（星号），51
- *=（乘法赋值运算符），17
- *（乘法运算符），15
- +=（加法赋值运算符），17
- +（加法运算符），15
- ++（递增运算符），19-20
- +（加号），84
- --（递减运算符），19
- -=（减法赋值运算符），17
- -（减法运算符），15
- /=（除法赋值运算符），17
- /（除法运算符），15
- //（注释标记），13
- /*（注释标记），13
- /* */（注释标记），13
- <（小于运算符），31
- <=（小于或等于运算符），31
- =（赋值运算符），17
- ==（相等运算符），24，26，31
- >（大于运算符），31
- >=（大于或等于运算符），31
- @implementation 关键字，82，92，94
- @interface 关键字，82，92
- @private 访问说明符
  - 与基类数据成员，122
  - 与基类方法，124
  - 与继承，122，124，132
  - 用途，99，100
  - 使用，103-104
- @protected 访问说明符，99，100，105-106，134
- @public 访问说明符，99，100，102
- @ 符号，54，165
- { }（花括号），3，26，47，60
- ||（或运算符），32
- 二维数组，49-50

### A

- accessElements.m 程序，166
- access.m 程序，102-105，121
- 访问说明符，99-106，132-135。另请参阅特定访问说明符
- addressElements.m 程序，171-172
- adder() 函数，64-67，72-75
- 加法赋值运算符，17
- 加法运算符，15
- addKeys.m 程序，181-182
- addObject 消息，171
- 和号，32，43，51
- 与运算符，32
- app.exe 应用程序，45
- 参数，64-65，90-91
- 算术运算符，15-16
- array2.m 程序，50
- arrayloop.m 程序，48
- array.m 程序，46
- 数组，46–53，165–175
  - 访问其中的元素，166
  - 向其中添加元素，171–172
  - 创建，46，49–50，163，165，169–170
  - 定义，48
  - 初始化，47
  - 在其中插入对象，166
  - 与指针互换，53
  - 遍历，48，167–168
  - 可变，169–172
  - 传递给函数，72–73
  - 指向其中的项目，52
  - 释放用于其的内存，175
  - 排序，173–174
  - 静态，165
  - 二维，46–50
  - 与字典相比，164
- 箭头表示法，101
- assignment.m 程序，17–18
- 赋值运算符，17–18
- assert（*）
  - 在注释标记中，13
  - 用于声明指针，51
  - 在乘法赋值运算符中，17
  - 在乘法运算符中，15
- 自动释放池，194
- 计算平均值，48，50

### B

- 基类
  - 访问，136
  - 别名，136
  - 创建，145，151
  - 定义，119
  - 从中继承，122–123
  - 与类别一起使用，147–148
- 基类方法
  - 继承，124–125
  - 重载，128–129
  - 重写，126–127
- break.m 程序，42
- break 语句，41–42

### C

- C++，120
- 调用栈，向上传递异常，215–216
- caseInsensitiveCompare 选择器，173
- case 语句，29，30
- cast.m 程序，22
- 强制转换运算符，21–22
- 类别，143–148
  - 创建，146
  - 工作原理，143–144
  - 用途，141，142
  - 与基类一起使用，147–148
- 字符变量，9
- char 数据类型，11，54
- C 语言，1
- class l.h 文件，145，151
- class l.m 程序，145，151
- class extender.h 文件，146
- class extender.m 程序，146
- class2.h 文件，152
- class2.m 程序，152
- 类
  - 向其中添加类别，146
  - 向其中添加方法，141
  - 基类（另请参阅基类）
  - 创建，82–83
  - 定义，80–81
  - 派生类（另请参阅派生类）
  - 从另一个派生，119
  - 扩展，141，144，145
  - 从中继承，121
  - 使一个冒充另一个，141，149，151–154
  - 用途，79
  - 存储其实现，94
  - 存储其接口，92–93
  - 语法，80
  - 验证其创建的对象的方法支持，118
  - 验证对象是否属于其，113–116
- ClassFirst.h 文件，158
- ClassFirst.m 程序，159
- classmethod.m 程序，85
- 类方法
  - 创建，84–85
  - 定义，84
  - 定义，84
  - 执行，85
- ClassSecond.h 文件，158
- ClassSecond.m 程序，160
- 类变量，99，107–108。另请参阅变量
- classvariables.m 程序，109–110
- 代码文件，3。另请参阅程序
- 命令提示符，7
- 命令，13–14
- compare.m 程序，31
- 比较运算符，31
- 编译时错误，203
- 编译程序，6–7
- conditional.m 程序，34
- 条件运算符，53–54
- 测试条件，23–24，26，29
- 常量数据，74–75
- const 关键字，74
- constructor.m 程序，97–98，136–137
- 构造函数
  - 调用基类，136–137
  - 与继承，136–137
  - 用途，97
  - 从中返回指向当前对象的指针，109–110
  - 使用，97–98
- container.h 文件，95
- container.m 程序，96
- count 消息，168
- createarray.m 程序，165
- createdictionary.m 程序，176–177
- createmutablearray.m 程序，169–170
- createmutabledictionary.m 程序，180
- createobject.m 程序，185
- 花括号，3，26，47，60

### D

- 数据
  - 在数组中（另请参阅数组）
  - 为其声明指针，51（另请参阅指针）
  - 初始化，97
  - 标记为常量，74
  - 传递给函数，64–65，74–75
  - 从函数返回，66–67
  - 存储
    - 在对象中，88–89
    - 在变量中，8
  - 类型，11–12，54
  - 处理方式，43–44
- datatype.m 程序，11–12
- 数据类型，11–12，54
- dealloc 方法，184，192
- dealloc.m 程序，192–193
- 十进制整数，9
- 函数声明，63
- decrementcount.m 程序，190–191
- 递减运算符，19
- 函数定义，60
- 派生类
  - 创建，152
  - 定义，119
  - 与基类数据成员的继承，122–123
  - 与基类方法的继承，124–125
  - 与多重继承，142
  - 在其中重写方法，126–127
- 字典，176–182
  - 向其中添加对象，181–182
  - 创建，176–177，180
  - 枚举，178–179
  - 可变，180–182
  - 用途，176
  - 与数组相比，164
- 除法运算符，15
- do.m 程序，40
- double float 数据类型，11
- do ... while 循环，39–40

### E

- 数组元素，43，166，171–172。另请参阅数组
- else.m 程序，28
- else 语句，24，27–28，213–214
- 结束处理程序，207–208
- enumeration.m 程序，57–58
- 枚举，57–58
- enumerationdictionary.m 程序，178–179





## Index

- enumerator.m 程序，167–168
- 相等运算符，24, 26, 31
- 错误，203。另请参阅 异常
- 异常处理程序
  - 从中返回值，217–218
  - 从中返回 void 值，219–220
- 异常，203–222
  - 捕获，205
  - 捕获未捕获的，221–222
  - 检查/显示名称，211–212
  - 检查多个，213–214
  - 创建，209–210
  - 处理，206–208, 213–214
  - 向上传递调用栈，215–216

### F

- 阶乘，76
- 文件
  - 头文件（另请参阅 头文件）
  - 链接多个，95–96
  - 程序（另请参阅 程序文件）
  - 源代码，144
- float 数据类型，11, 54
- 浮点值，9, 11
- for 循环，25–35, 36–48, 168
- for.m 程序，36
- Foundation 类，54, 81, 163, 164
- Foundation 头文件，44, 45。另请参阅 头文件
- friends.m 程序，197–202
- functionargs.m 程序，65
- 函数参数，64–65
- 函数声明，63
- function.m 程序，61
- functionpassconstantarrays.m 程序，74–75
- functionpasspointers.m 程序，70–71
- functionprototypes.m 程序，77–78
- functionprototype.m 程序，63
- 函数原型，62–63, 64
- functionrecursion.m 程序，76
- functionreturn.m 程序，67
- 函数，59–78
  - 调用，60, 76
  - 创建，59–61
  - 声明，62–63
  - 已定义，3, 59
  - 定义，60, 61
  - 传递参数，64–65
  - 传递数组，72–73
  - 传递常量数据，74–75
  - 传递指针，70–71
  - 用途，59
  - 从中返回值，66–67
  - 使用指针，77–78
- 函数作用域，66–69
- functionscope.m 程序，68–69

### G

- GNUmakefile，45, 55, 56, 81, 95–96
- GNUstep
  - 命令提示符，81
  - 下载/安装，6
  - 环境变量，45
  - 异常处理，203, 205
  - shell，81
- 大于运算符，31
- 大于或等于运算符，31

### H

- header2.h 文件，94
- header2.m 程序，94
- 头文件
  - 添加实现，94
  - 文件扩展名，4
  - 用于 NS 类对象，44, 45
  - 放置函数原型，63
  - 特定
    - classextender.h，146
    - class1.h，145, 151
    - class2.h，152
    - ClassFirst.h，158
    - ClassSecond.h，158
    - container.h，95
    - header2.h，94
    - programming.h，158
    - stdio.h，63
  - 存储接口，92–93
- header.m 程序，92–93
- .h 文件扩展名，4

### I

- id.m 程序，111–112
- id 类型，111–112
- if.m 程序，26
- if 语句，23–24, 26, 27, 213–214
- implementation 关键字，82, 92, 94
- increment.m 程序，20
- 自增运算符，19–20
- 不等运算符，31
- 继承，119–139
  - 从基类数据成员，122–123
  - 来自基类方法，124–125
  - 来自类，121
  - 已定义，119
  - 工作原理，119–120
  - 多级，120, 130–131
  - 多重，142, 156
  - 覆盖基类方法，128–129
  - 覆盖基类方法，126–127
  - 与多态性，138–139
  - 用途，120
  - 限制，134–135
  - 停止，132–133
  - 与构造函数一起使用，136–137
- inheritdata.m 程序，122–123
- inheritsmethods.m 程序，124–125
- initializearray.m 程序，47
- init 方法，97
- insertObjectAtIndex 消息，166
- instances.m 程序，118
- instancesRespondToSelector 方法，118
- int 数据类型，11
- 整数变量，8, 9, 11, 68
- interface 关键字，82, 92
- 接口，定义，157–158
- 内部对象，198–199
- intValue 函数，56
- I/O 函数，4
- isKindOfClass.m 程序，115–116
- isMemberOfClass.m 程序，113–114, 115
- 迭代，循环，35

### L

- Linux
  - 在其中编译/运行程序，7
  - 在其中创建 GNUmakefile，81
  - 在其中创建 NS 类对象，45
  - 在其中创建程序，5
- LocalException 对象，211
- logical.m 程序，32
- 逻辑运算符，32
- long 数据类型，11
- long long 数据类型，11
- 循环，索引变量，25, 35
- 循环迭代，35
- 循环，35–42
  - 与数组，48, 167–168
  - 跳出，35, 41–42
  - 用于枚举字典，178–179
  - 跟踪，35
  - 用途，25, 35
  - 使用特定
    - do ... while 循环，39–40
    - for 循环，25, 35–36, 48, 168
    - while 循环，37–38
- 小于运算符，31
- 小于或等于运算符，31
- 链接文件，95–96

### M

- Mac
  - 在其中编译/运行程序，6
  - 在其中创建 NS 类对象，45
  - 在其中创建程序，5
- main 方法，200
- main.m 程序
  - 用于捕获异常，205, 221–222
  - 用于捕获异常，209–210
  - 用于处理异常，206
  - 用于处理多个异常，213–214
  - 用于识别异常，211–212
  - 用于链接多个文件，95
  - 用于让一个类伪装成另一个类，153–154
  - 用于将异常向上传递调用栈，215–216
  - 用于从异常处理程序返回值，217–220
  - 用于与类别一起使用基类，147–148
  - 用于使用结束处理程序，207–208
  - 用于使用协议，161–162
- makefile，45, 54, 55, 81
- 内存
  - 释放，192–193, 197–202
  - Objective-C 如何管理，183–184
  - 释放数组，175
  - 自管理，195–196
- 方法
  - 添加到类，141
  - 基类（另请参阅 基类方法）
  - 类（另请参阅 类方法）
  - 创建，85, 87
  - 已定义，56, 59
  - 定义实现，159–160
  - 定义协议，155–158
  - 用于初始化数据，97
  - 对象，81, 83, 87, 88
  - 重载，128–129
  - 传递参数，90–91
  - 验证对象支持，117–118
- .m 文件扩展名，3
- 取模运算符，15, 21–22
- 多级继承，120, 130–131
- multilevel.m 程序，130–131
- multilevels.m 程序，90–91
- 多个异常，213–214
- 多重继承，142, 156
- 乘法运算符，15
- 可变数组，169–172
- 可变字典，180–182

### N

- name 消息，211
- nextObj 消息，167, 168
- NeXTSTEP，44
- nil 对象，165
- not 对象，32
- NSArray 类，165
- NS 类对象，45
- NS_DURING 宏，205
- NS_ENDHANDLER 块，207–208
- NSEnumerator 对象，167
- NS_Handler 宏，205, 206, 215–216
- NSMutableArray 类，169
- NSObject 类，81
- NS_RETURNVALUE 函数，218–219
- NSString 对象，44, 54, 56
- NSUncaughtExceptionHandler 函数，221
- NS_VALUERETURNVOID 宏，219–220

### O

- objectAtIndex 消息，166
- objectdata.m 程序，88–89
- Objective-C
  - 在其中添加注释，13–14
  - 数组（另请参阅 数组）
  - 类别，141, 143–148
  - 与 C 语言，1
  - 类，79–81（另请参阅 类）
  - 在其中编译/运行程序，6–7
  - 在其中创建函数，59–61（另请参阅 函数）
  - 在其中创建程序，3–5
  - 作为跨平台语言，1
  - 数据类型，11–12, 54
  - 字典（另请参阅 字典）
  - 在其中控制程序流，23–42
  - 异常处理，203–222
  - 在其中处理数据（另请参阅 数据和继承），119–120（另请参阅 继承）
  - 内存管理，183–184, 194（另请参阅 内存）
  - 在其中进行面向对象编程，79–80, 99（另请参阅 面向对象编程）
  - 对象（另请参阅 对象）
  - 运算符（另请参阅 运算符）
  - 平台注意事项，1, viii
  - 协议，125, 155–162
  - 用途，viii
  - 在其中使用伪装，141–142, 149–154
  - 在其中使用变量，8–10（另请参阅 变量）
- objectmethod.m 程序，87
- 对象方法，81, 83, 87, 88
- object.m 程序，86, 108
- 面向对象继承，119–139
  - 来自基类数据成员，122–123
  - 来自基类方法，124–125
  - 来自类，121
  - 多级，130–131
  - 重载基类方法，128–129
  - 覆盖基类方法，126–127
  - 与多态性，138–139
  - 限制，134–135
  - 停止，132–133
  - 与构造函数一起使用，136–137
- 面向对象编程，99–118
  - 工作原理，1–2, 79–81
  - 用途，1–2, 79
- 对象
  - 访问当前，109–110
  - 与之通信，81
  - 创建，82–83, 86, 185
  - 从内存中释放，192–193
  - 为其声明保留计数，190–191
  - 已定义，1
  - 确定其类，113–116
  - 显示其保留计数，186–187
  - 递增其保留计数，188–189
  - 在其中初始化数据，97
  - 向其发送消息，81
  - 在其中存储数据，88–89
  - 内部存储，198–199
  - 语法，80–81
  - 为其使用自管理内存，195–196
  - 验证方法是否由其支持，117–118
- OOP，79, 97。另请参阅 面向对象编程
- 运算符
  - 算术，15–16
  - 赋值，17–18
  - 强制转换，21–22
  - 比较，31
  - 条件，33–34
  - 自减，19
  - 自增，19–20
  - 逻辑，32
- operators.m 程序，15–16
- 或运算符，32
- overload.m 程序，128–129
- override.m 程序，126–127

### P

- 加号，84
- 指针运算，52
- pointermath.m 程序，52
- 指针
  - 指向当前对象，109–110
  - 声明，51
  - 指向函数，77–78
  - 递增，52
  - 传递，到函数，70–71
  - 用途，43–44
  - 将数组用作，53
- pointersarray.m 程序，53
- pointers.m 程序，51
- 多态性，99, 138–139, 142, 150
- pool.m 程序，194–195, 196
- pool 对象，194
- poseAsClass 关键字，153
- 伪装，149–154
  - 创建基类，151
  - 创建派生类，152
  - 工作原理，141–142, 149–150
  - 组合在一起，153–154
  - 与多态性相比，142, 150
- 原始数据类型，11
- printf() 函数，3–4, 8, 9, 44, 54
- printing.h 文件，158
- @private 访问说明符
  - 与基类数据成员，122
  - 与基类方法，124
  - 与继承，122, 124, 132
  - 用途，99, 100
  - 使用，103–104
- private.m 程序，132–133
- 控制程序流，23–42
  - 使用 break 语句，41–42
  - 使用比较运算符，31
  - 使用条件运算符，33–34
  - 使用 do ... while 循环，39–40
  - 使用 else 语句，24, 27–28
  - 使用 if 语句，23, 26
  - 使用逻辑运算符，32
  - 使用 for 循环，25, 35–36, 168
  - 使用 switch 语句，29–30
  - 使用 while 循环，37–38
- 程序
  - 添加注释，13–14
  - 编译/运行，6–7
  - 创建，3–5
  - 控制流，23–25（另请参阅 程序流）




- 程序（续）
- 特定
- accesselements.m, 166
- access.m, 102–105, 121
- addelements.m, 171–172
- addkeys.m, 181–182
- array2.m, 50
- arrayloop.m, 48
- array.m, 46
- assignment.m, 17–18
- break.m, 42
- cast.m, 22
- classextender.m, 146
- class.m, 145, 151
- class2.m, 152
- ClassFirst.m, 159
- classmethod.m, 85
- ClassSecond.m, 160
- classvariables.m, 109–110
- compare.m, 31
- conditional.m, 34
- constructor.m, 97–98, 136–137
- container.m, 96
- createarray.m, 165
- createdictionary.m, 176–177
- createmutablearray.m, 169–170
- createmutabledictionary.m, 180
- createobject.m, 185
- datatype.m, 11–12
- dealloc.m, 192–193
- decrementcount.m, 190–191
- do.m, 40
- else.m, 28
- enumeration.m, 57–58
- enumeratordictionary.m, 178–179
- enumerator.m, 167–168
- for.m, 36
- friends.m, 197–202
- functionargs.m, 65
- function.m, 61
- functionpassconstantarrays.m, 74–75
- functionpasspointers.m, 70–71
- functionpointers.m, 77–78
- functionprototype.m, 63
- functionrecursion.m, 76
- functionreturn.m, 67
- functionscope.m, 68–69
- header2.m, 94
- header.m, 92–93
- id.m, 111–112
- if.m, 26
- increment.m, 20
- inheritdata.m, 122–123
- inheritmethods.m, 124–125
- initializerarray.m, 47
- instances.m, 118
- isKindOfClass.m, 115–116
- ismemberOfClass.m, 113–114, 115
- logical.m, 32
- main.m, 56, 147, 153, 161, 205–222
- multilevel.m, 130–131
- multipleargs.m, 90–91
- objectdata.m, 88–89
- object.m, 86, 108
- objectmethod.m, 87
- operators.m, 15–16
- overload.m, 128–129
- override.m, 126–127
- pointermath.m, 52
- pointersarray.m, 53
- pointers.m, 51
- pool.m, 194–195, 196
- private.m, 132–133
- protected.m, 134–135
- releasememory.m, 175
- responds.m, 117
- retaincount.m, 186–187
- sortarray.m, 173–174
- source.m, 45
- string.m, 54
- stringtoint.m, 56
- switch.m, 30
- temperature.m, 10
- while.m, 38
- @protected 访问说明符, 99, 100, 105–106, 134
- protected.m 程序, 134–135
- 协议, 155–162
  - 为其创建类实现, 159–160
  - 已定义, 142
  - 定义, 157–158
  - 工作原理, 155–156
  - 目的, 155
  - 使用, 161–162
  - 使用多个, 156
- 函数原型, 62–63, 64
- @public 访问说明符, 99, 100, 102

### R

- 递归, 60, 76
- releasememory.m 程序, 175
- release 消息, 184, 190
- responds.m 程序, 117
- respondsToSelector() 函数, 117
- 保留计数, 183–191
  - 递减, 184, 190–191
  - 显示, 186–187
  - 递增, 183–184, 188–189
  - 目的, 183
- retainCount 消息, 186
- retaincount.m 程序, 186–187
- retain 消息, 184, 188
- 运行时错误, 203. 另请参见 异常

### S

- 科学计数法, 9
- 作用域, 函数, 68–69
- self 关键字, 109–110
- 自托管内存, 195–196
- short 数据类型, 11
- 有符号十进制整数, 9
- sortarray.m 程序, 173–174
- sortUsingSelector 消息, 173
- 源代码文件, 144
- source.m 程序, 45
- 静态数组, 165
- stdio.h 文件, 463
- string.m 程序, 54
- 字符串, 9, 29, 44, 54–56, 165
- stringjoin.m 程序, 56
- 子字符串运算符, 15
- 超类, 97
- super 关键字, 136
- switch.m 程序, 30
- switch 语句, 29–30

### T

- temperature.m 程序, 10
- 文本字符串, 29, 44. 另请参见 字符串
- 二维数组, 49–50

### U

- UNIX
  - 编译/运行程序, 7
  - 创建 GNUmakefile, 81
  - 创建 NS 类对象, 45
  - 创建程序, 5
- 无符号十进制整数, 9

### V

- 值
  - 赋值给变量, 17–18
  - 在变量中显示, 9–10
  - 从函数返回, 66–67
- 变量
  - 向其中赋值, 17–18
  - 类变量, 99, 107–108
  - 创建, 8, 111–112
  - 在其中显示值, 9–10
  - 用于多种对象类型, 111–112
  - 公有 vs. 私有, 100–104
  - 目的, 8
  - void 值, 219–220

### W

- while 循环, 37–38
- while.m 程序, 38
- Windows
  - 编译/运行程序, 7
  - 创建 GNUmakefile, 81
  - 创建 NS 类对象, 45
  - 创建程序, 5

### X

- Xcode, 5, 6, 45

![](img/bdefa128c7e6f7af115365cf954c7d94_240_0.png)

## 免费在线阅读本书 45 天！

注册 Safari Books Online 免费试用，即可访问数千本更多图书！

购买本书后，您可在 Safari Books Online 上即时在线、可搜索地阅读本书，为期 45 天！在那里，请务必查看 Safari Books Online 的按需数字图书馆及其免费试用服务（需单独注册）。Safari Books Online 订阅者可访问世界领先出版商的数千本技术、创意和商业图书、教学视频及文章。

只需访问 www.peachpit.com/safarienabled 并输入代码 PIXTOXA，即可立即试用。
