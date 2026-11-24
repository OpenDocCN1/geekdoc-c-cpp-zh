

在 Program 1-6 中包含一个格式说明符 %d。格式说明符指定了打印将按照的格式。每种数据类型都有不同的格式说明符。格式说明符写作 %x，其中 x 是 Table 1.5 中列出的字符代码。

| 序号 | 数据类型 | x | 格式说明符 | 备注 |
| :--- | :--- | :--- | :--- | :--- |
| 1. | char | c | %c | 单个字符 |
| 2. | int | i | %i | 有符号整数 |
| 3. | int | d | %d | 十进制数系统中的有符号整数 |
| 4. | unsigned int | o | %o | 八进制数系统中的无符号整数 |
| 5. | unsigned int | u | %u | 十进制数系统中的无符号整数 |
| 6. | unsigned int | x | %x | 十六进制数系统中的无符号整数 |
| 7. | unsigned int | X | %X | 十六进制数系统中的无符号整数 |
| 8. | long int | ld | %ld | 有符号长整型 |
| 9. | short int | hd | %hd | 有符号短整型 |
| 10. | unsigned long int | lu | %lu | 无符号长整型 |
| 11. | unsigned short | hu | %hu | 无符号短整型 |
| 12. | float | f | %f | 有符号单精度浮点数，形式为 [-]dddd.dddd，例如 22.25, -12.34 |
| 13. | float | e | %e | 有符号单精度浮点数，形式为 [-]d.dddd[e|+|-]ddd，例如 -234e-2, 225e-2 |
| 14. | float | E | %E | 与 %e 相同，指数使用 E |
| 15. | float | g | %g | 基于给定值和精度，以 e 或 f 形式表示的有符号值 |
| 16. | float | G | %G | 与 %g 相同，如果使用 e 格式，指数使用 E |
| 17. | double | lf | %lf | 有符号双精度浮点数 |
| 18. | 字符串类型 | s | %s | 字符串 |
| 19. | 指针类型 | p | %p | 指针 |

| 行号 | 程序文件 | 输出窗口 |
| :--- | :--- | :--- |
| 1 | //Comment: scanf function use | 输入数字 12 |
| 2 | #include<stdio.h> | 输入的数字是 12 |
| 3 | #include<math.h> | |
| 4 | { | |
| 5 | int number; | |
| 6 | printf("Enter number\n"); | |
| 7 | scanf("%d",&number); | |
| 8 | printf("The number entered is %d",number); | |
| 9 | } | |

备注：
- 第 6 行中的 \n 是一个转义序列，用于创建制表符间距
- 观察输出窗口中字符串“Enter number”与值 12 之间的制表符间距

### Program 1-7 | 说明 scanf 函数用法的程序

Program 1-7 执行时会提示用户输入一个数值。作为响应，用户输入值 12。然后输入的值由 printf 函数打印。scanf 函数用于获取输入，就像 printf 函数用于打印输出一样。使用 scanf 函数的规则如下：

- 1. scanf 函数的名称应为小写。
- 2. scanf 函数的输入（或参数）应放在括号内。
- 3. scanf 函数的第一个输入应始终是格式字符串或 char* 类型的标识符。理想情况下，scanf 函数的格式字符串应仅由空格分隔的格式说明符组成。
- 4. 输入之间用逗号分隔。
- 5. 第一个输入之后的输入应表示 l-值。例如，在 Program 1-7 的第 7 行中，第二个输入是 &number。符号 & 是地址运算符，用于查找其操作数的 l-值。因此，&number 指的是 l-值。

前向参考：参考问题 14 及其答案，以了解为什么 scanf 函数的格式字符串应仅由空格分隔的格式说明符组成。

scanf 函数根据指定格式字符串中可用的格式说明符从用户处获取输入，并将输入的值存储在指定的 l-值处。因此，Program 1-7 第 7 行中指定的 scanf 函数获取一个整数值（由于 %d 格式说明符），并将其存储在 l-值（即 &number）处。

前向参考：地址运算符，操作数（第 2 章）。

| 行号 | 程序文件 | 输出窗口 |
| :--- | :--- | :--- |
| 1 | //Comment: Add two numbers | 输入数字 12 13 |
| 2 | #include<stdio.h> | 和为 25 |
| 3 | main() | |
| 4 | { | |
| 5 | int number1, number2, number3; | |
| 6 | printf("Enter numbers "); | |
| 7 | scanf("%d %d %d", &number1, &number2); | |
| 8 | number3 = number1+number2; | |
| 9 | printf("The sum is %d",number3); | |
| 10 | } | |

### Program 1-8 | 计算用户输入两个数之和的程序

| 行号 | 程序文件 | 输出窗口 |
| :--- | :--- | :--- |
| 1 | //Comment: Swap two numbers | 输入数字 12 13 |
| 2 | #include<stdio.h> | 交换前的数字 12 13 |
| 3 | main() | 交换后的数字 13 12 |
| 4 | { | |
| 5 | int number1, number2, number3; | |
| 6 | printf("Enter numbers\n"); | |
| 7 | scanf("%d %d",&number1, &number2); | |
| 8 | printf("Numbers before swap %d %d\n",number1, number2); | |
| 9 | number3=number1; | |
| 10 | number1=number2; | |
| 11 | number2=number3; | |
| 12 | printf("Numbers after swap %d %d\n",number1, number2); | |
| 13 | } | |

### Program 1-9 | 交换两个数字的程序

| 行号 | 程序文件 | 输出窗口 |
| :--- | :--- | :--- |
| 1 | //Comment: Swap two numbers without using a third number | 输入数字 12 13 |
| 2 | #include<stdio.h> | 交换前的数字 12 13 |
| 3 | main() | 交换后的数字 13 12 |
| 4 | { | |
| 5 | int number1, number2; | |
| 6 | printf("Enter numbers\n"); | |
| 7 | scanf("%d %d",&number1, &number2); | |
| 8 | printf("Numbers before swap %d %d\n",number1, number2); | |
| 9 | number2=number1+number2; | |
| 10 | number1=number2-number1; | |
| 11 | number2=number2-number1; | |
| 12 | printf("Numbers after swap %d %d\n",number1, number2); | |
| 13 | } | |

### Program 1-10 | 不使用第三个数字交换两个数字的程序

| 行号 | 程序文件 | 输出窗口 |
| :--- | :--- | :--- |
| 1 | //Comment: Usage of sizeof operator | 字符在内存中占用 1 字节 |
| 2 | #include<stdio.h> | 整数在内存中占用 2 字节 |
| 3 | main() | 浮点数在内存中占用 4 字节 |
| 4 | { | 长整型在内存中占用 4 字节 |
| 5 | printf("Character takes %d byte in memory\n", sizeof(char)); | 双精度浮点数在内存中占用 8 字节 |
| 6 | printf("Integer takes %d bytes in memory\n", sizeof(int)); | |
| 7 | printf("Float takes %d bytes in memory\n", sizeof(float)); | |
| 8 | printf("Long takes %d bytes in memory\n", sizeof(long)); | |
| 9 | printf("Double takes %d bytes in memory\n", sizeof(double)); | |
| 10 | } | |

备注：
- 程序的输出可能会随编译器和工作环境而异

### Program 1-11 | 查找各种数据类型大小的程序

Program 1-11 使用 sizeof 运算符来查找数据类型的大小。指定的输出是使用 Borland Turbo C 3.0/4.5 执行的结果。如果使用 MS VC++ 6.0 执行，整数的大小将是 4 字节。

前向参考：sizeof 运算符（第 2 章）。

## 1.15 总结

- 1. C 是一种通用的、块结构的、过程式的、区分大小写的、自由格式的、可移植的高级语言。
- 2. 有多种 C 标准：Kernighan & Ritchie (K&R) C 标准；ANSI C/标准 C/C89 标准；ISO C/C90 标准；C99 标准。
- 3. ANSI C 和 ISO C 是最流行的 C 标准。当今大多数流行编译器都符合 ANSI 标准。
- 4. C 字符集由字母、数字、特殊字符和空白字符组成。
- 5. 标识符是指对象的名称。它可以是变量名、标签名、typedef 名称、宏名称、结构体、联合或枚举的名称。
- 6. 关键字不能构成有效的标识符名称。关键字的含义是预定义的，不可更改。
- 7. 每个标识符（标签名除外）在使用前都需要声明。可以使用声明语句进行声明。
- 8. 声明语句在使用前向编译器介绍标识符的名称及其数据类型。
- 9. 数据类型分为：基本数据类型、派生数据类型和用户定义数据类型。
- 10. 声明语句可以可选地包含类型限定符或类型修饰符或两者。
- 11. 类型限定符不修改类型。
- 12. 类型修饰符修改基类型以产生新类型。
- 13. 声明与定义不同，定义除了声明之外还为标识符分配内存。
- 14. 变量同时具有 l-值和 r-值。
- 15. 常量没有可修改的 l-值。它们只有 r-值。
- 16. C 程序由函数组成。
- 17. C 程序至少应有一个函数。始终需要一个名为 main 的函数。

## 练习题

## 概念性问题与答案

- 1. ANSI 规范中采用什么方法来定位可包含的源文件？

对于包含源文件，使用 include 指令。include 指令可以有两种形式：

#include<name-of-file>

or

#include "name-of-file"

#include name-of-file 在预先指定的目录列表中搜索源文件（包含目录的名称可以在 IDE 设置中指定）（源文件的名称给在尖括号内），

