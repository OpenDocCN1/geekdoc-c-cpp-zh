

- 1.40 如果你的程序需要从文件读取数据，但文件不存在，运行此程序时会发生错误。这是什么类型的错误？

- 1.41 假设你编写一个计算矩形周长的程序，但错误地将程序写成计算矩形面积。这是什么类型的错误？

- 1.42 找出并修复以下代码中的错误：

```
int main()
{
   cout << "Welcome to C++";
   return 0;
}
```

## Key Terms

| assembler 30 | linker 38 |
| assembly language 29 | logic error 42 |
| bit 24 | low-level language 30 |
| block 35 | machine language 29 |
| block comment 35 | main function 35 |
| bus 22 | memory 25 |
| byte 24 | modem 28 |
| cable modem 28 | motherboard 23 |
| central processing unit (CPU) 23 | namespace 34 |
| comment 35 | network interface card (NIC) 28 |
| compile error 41 | object file 38 |
| compiler 30 | operating system (OS) 32 |
| console 34 | paragraph comment 35 |
| console input 34 | pixel 28 |
| console output 35 | preprocessor 38 |
| dot pitch 28 | program 22 |
| digital subscriber line (DSL) 28 | programming 22 |
| encoding scheme 24 | runtime error 42 |
| header 22 | screen resolution 28 |
| hardware file 34 | software 22 |
| high-level language 30 | source code 30 |
| integrated development environment (IDE) 39 | source program 30 |
| interpreter 30 | statement 30 |
| keyword (or reserved word) 35 | statement terminator 35 |
| library 34 | storage device 25 |
| line comment 35 | stream insertion operator 35 |
| | syntax error 41 |

## CHAPTER SUMMARY

- 1. 计算机是一种存储和处理数据的电子设备。

- 2. 计算机包括硬件和软件。

- 3. 硬件是计算机可触摸的物理部分。

- 4. 计算机程序，即软件，是控制硬件并使其执行任务的不可见指令。

- 5. 计算机编程是为计算机执行而编写指令（即代码）的过程。

- 6. 中央处理器 (CPU) 是计算机的大脑。它从内存中获取指令并执行它们。

- 7. 计算机使用 0 和 1，因为数字设备有两个稳定状态，惯例上称为零和一。

- 8. 位是二进制数字 0 或 1。

- 9. 字节是 8 位的序列。

- 10. 千字节约为 1,000 字节，兆字节约为 100 万字节，吉字节约为 10 亿字节，太字节约为 1,000 吉字节。

- 11. 内存存储数据和程序指令以供 CPU 执行。

- 12. 内存单元是字节的有序序列。

- 13. 内存是易失性的，因为断电时信息会丢失。

- 14. 程序和数据永久存储在存储设备上，当计算机实际使用它们时，会被移动到内存中。

- 15. 机器语言是内置在每台计算机中的一组原始指令。

- 16. 汇编语言是一种低级编程语言，其中使用助记符来表示每条机器语言指令。

- 17. 高级语言类似英语，易于学习和编程。

- 18. 用高级语言编写的程序称为源程序。

- 19. 编译器是一种将源程序翻译成机器语言程序的软件程序。

- 20. 操作系统 (OS) 是管理和控制计算机活动的程序。

- 21. C++ 是 C 的扩展。C++ 添加了一些改进 C 语言的功能。最重要的是，它添加了对使用类进行面向对象编程的支持。

- 22. C++ 源文件以 .cpp 扩展名结尾。

- 23. #include 是预处理器指令。所有预处理器指令都以符号 # 开头。

- 24. cout 对象配合流插入运算符 (<<) 可用于在控制台上显示字符串。

- 25. 每个 C++ 程序都从主函数开始执行。函数是包含语句的结构。

- 26. C++ 中的每条语句必须以分号 (;) 结尾，称为语句终止符。

- 27. 在 C++ 中，注释以一行上的两个斜杠 (//) 开头，称为行注释，或者位于 /* 和 */ 之间，跨越一行或多行，称为块注释或段落注释。

- 28. 关键字或保留字对编译器具有特定含义，不能在程序中用于其他目的。关键字示例包括 using、namespace、int 和 return。

- 29. C++ 源程序区分大小写。

- 30. 你可以从命令窗口开发 C++ 应用程序，或使用诸如 Visual C++ 或 Dev-C++ 之类的 IDE。

- 31. 编程错误可分为三种类型：语法错误、运行时错误和逻辑错误。编译器报告的错误称为语法错误或编译错误。运行时错误是导致程序异常终止的错误。当程序未按预期运行时，会发生逻辑错误。

## Quiz

在 www.cs.armstrong.edu/liang/cpp3e/quiz.html 在线回答本章测验。

## PROGRAMMING EXERCISES

> **注意** 偶数编号练习的解答在配套网站上提供。所有练习的解答在教师资源网站上提供。难度等级评为：简单（无星号）、中等（*）、困难（**）或挑战性（***）。

### 第 1.6-1.9 节

- 1.1 (显示两条消息) 编写一个程序，显示 Introduction to Computers 和 Welcome to Object-Oriented Programming。

- 1.2 (显示五条消息) 编写一个程序，显示 Welcome to C++ 五次。

- *1.3 (显示图案) 编写一个程序，显示以下图案：

```
*       *********
**      ********
***     *******
****    ******
*****   *****
******    ****
*******     ***
********      **
*********       *
```

- 1.4 (打印表格) 编写一个程序，显示以下表格：

| p | p^5 | p^10 |
|---|---|---|
| 5 | 25 | 50 |
| 10 | 50 | 100 |
| 25 | 125 | 250 |
| 50 | 250 | 500 |

- 1.5 (计算表达式) 编写一个程序，显示 \(\frac{1.2 \times 0.1 + 3.3 \times 0.3}{0.09 + 0.001}\) 的结果。

- 1.6 (奇数求和) 编写一个程序，显示前十个奇数的和

- 1.7 (近似 \(\pi\)) 可以使用以下公式计算 \(\pi\)：

\(\pi = \sqrt{6 \times (1 + \frac{1}{4} + \frac{1}{9} + \frac{1}{16} + \frac{1}{25} + \dots)}\)

编写一个程序，显示 \(\sqrt{6 \times (1 + \frac{1}{4} + \frac{1}{9} + \frac{1}{16} + \frac{1}{25})}\) 和 \(\sqrt{6 \times (1 + \frac{1}{4} + \frac{1}{9} + \frac{1}{16} + \frac{1}{25} + \frac{1}{36})}\) 的结果。在程序中使用 1.0 代替 1。

- 1.8 (等边三角形的面积和周长) 编写一个程序，显示三边均为 9.2 的等边三角形的面积和周长，使用以下公式：

area = 1.732 x (side)^2 / 4
perimeter = 3 x side

- 1.9 (正方形的面积和周长) 编写一个程序，显示边长为 5.2 的正方形的面积和周长，使用以下公式：

area = (side)^2 and perimeter = 4 x side

- 1.10 (克平均销售额) 假设一名供应商在 15 分钟 30 秒内销售 6 千克杂货。编写一个程序，显示每小时的平均销售额（以克为单位）（注意：1 千克等于 1000 克）。

- *1.11 (人口预测) 美国人口普查局基于以下假设预测人口：

  - 每 7 秒出生一人
  - 每 13 秒死亡一人
  - 每 45 秒新增一名移民

编写一个程序，显示未来五年每年的人口。假设当前人口为 312,032,486，一年有 365 天。提示：在 C++ 中，如果两个整数进行除法，结果为商。小数部分被截断。

