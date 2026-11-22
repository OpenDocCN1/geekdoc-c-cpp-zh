

## do 语句

do 语句与 while 语句类似，但这里循环会一直执行直到条件变为假，或者只要条件为真循环就继续执行。条件在循环末尾进行测试。do 语句的语法是

```
do
{
Statements;
} while (condition);
```

以下代码展示了如何使用 do 语句设置一个执行 10 次的循环：

```
/* Execute 10 times */
k = 0;
do
{
Statements;
k++;
} while (k < 10);
```

如果循环内部未修改条件，如以下示例所示，将形成一个无限循环。这里 k 始终小于 10：

```
/* An endless loop */
k = 0;
do
{
Statements;
} while (k < 10);
```

如果条件始终设置为真，也会创建一个无限循环。

## goto 语句

虽然不推荐，但 goto 语句可以与 if 语句一起用于在程序中创建迭代。以下示例展示了如何使用 goto 和 if 语句设置一个执行 10 次的循环：

```
/* Execute 10 times */
k = 0;
Loop:
Statements;
k++;
if(k < 10) goto Loop;
```

## 2.7 mikroC Pro for PIC 函数

以下显示了一个示例函数定义。这个名为 Mult 的函数接收两个整数参数 a 和 b 并返回它们的乘积。请注意，return 语句中使用括号是可选的。

```
int Mult(int a, int b)
{
    return (a*b);
}
```

当调用函数时，它通常期望接收函数参数列表中表达的参数数量。例如，上述函数可以这样调用：

```
z = Mult(x,y);
```

其中变量 z 的数据类型为 int。在上述示例中，当调用函数时，变量 x 在进入函数 Mult 时被复制给 a，变量 y 被复制给 b。

有些函数不返回任何数据，这类函数的数据类型必须声明为 void。示例如下：

```
void LED(unsigned char D)
{
    PORTB = D;
}
```

void 函数可以在没有任何赋值语句的情况下调用，但必须使用括号来告诉编译器正在进行函数调用。

## 2.8 mikroC Pro for PIC 库函数

mikroC Pro for PIC 提供了一大套可用于我们程序的库函数。mikroC Pro for PIC 用户手册为每个库函数提供了带示例的详细描述。表 2.2 按功能顺序列出了 mikroC Pro for PIC 库函数。

## 表 2.2：mikroC Pro for PIC 库函数

| Library | Description |
| :--- | :--- |
| ADC | 模数转换函数 |
| CAN | CAN 总线函数 |
| CANSPI | 基于 SPI 的 CAN 总线函数 |
| Compact flash | Compact flash 存储器函数 |
| EEPROM | EEPROM 存储器读写函数 |
| Ethernet | 以太网函数 |
| SPI ethernet | 基于 SPI 的以太网函数 |
| Flash memory | Flash 存储器函数 |
| Graphics LCD | 标准图形 LCD 函数 |
| T6963C graphics LCD | 基于 T6963C 的图形 LCD 函数 |
| °C | °C 函数 |
| Keypad | 键盘函数 |
| LCD | 标准 LCD 函数 |
| Manchester code | Manchester 码函数 |
| Multimedia | 多媒体函数 |
| One Wire | 单总线函数 |
| PS/2 | PS/2 函数 |
| PWM | PWM 函数 |
| RS-485 | RS-485 通信函数 |
| Sound | 声音函数 |
| SPI | SPI 总线函数 |
| USART | USART 串行通信函数 |
| Util | 实用工具函数 |
| SPI graphics LCD | 基于 SPI 的图形 LCD 函数 |
| Port expander | 端口扩展器函数 |
| SPI LCD | 基于 SPI 的 LCD 函数 |
| ANSI C Ctype | C Ctype 函数 |
| ANSI C Math | C Math 函数 |
| ANSI C Stdlib | C Stdlib 函数 |
| ANSI C String | C String 函数 |
| Conversion | 转换函数 |
| Trigonometry | 三角函数 |
| Time | 时间函数 |

## 2.9 小结

本章介绍了 mikroC Pro for PIC 语言。C 程序可能包含若干函数、变量和主程序。主程序的开始由语句 void main() 指示。

变量存储计算过程中使用的值。C 中的所有变量必须在使用前声明。变量可以是 8 位字符、16 位整数、32 位长整型或浮点数。常量存储在 PIC 微控制器的闪存程序存储器中，因此使用它们可以节省宝贵且有限的 RAM。

本章通过示例描述了各种流程控制和迭代语句，如 if、switch、while、do、break 等等。

指针用于存储变量的地址。如下一章将看到，指针可用于在函数及其调用点之间来回传递信息。例如，指针可用于在主程序和函数之间传递变量。

库函数通过提供可在我们的程序中调用和使用的现成且经过测试的例程，简化了程序员的任务。还给出了如何在主程序中使用各种库函数的示例。

## 2.10 练习

- 1. 编写一个 C 程序，将 PORTC 的位 0 和位 7 设置为逻辑 1。
- 2. 编写一个 C 程序，连续倒计时并将计数发送到 PORTB。
- 3. 编写一个 C 程序，将 10 元素数组的每个元素乘以数字 2。
- 4. 需要编写一个 C 程序来添加两个矩阵 P 和 Q。假设每个矩阵的维度为 3 x 3，并将结果存储在另一个名为 W 的矩阵中。
- 5. 什么是程序重复？描述 C 中 while、do-while 和 for 循环的操作。
- 6. 什么是数组？编写示例语句来定义以下数组：
  - a. 一个包含 10 个整数的数组。
  - b. 一个包含 30 个浮点数的数组。
  - c. 一个具有 6 行和 10 列的二维数组。
- 7. 以下每个循环迭代多少次，变量 j 在每种情况下的最终值是多少？
  - a. `for(j = 0; j < 5; j++)`
  - b. `for(j = 1; j < 10; j++)`
  - c. `for(j = 0; j < 10; j++)`
  - d. `for(j = 0; j <= 10; j += 2)`
  - e. `for(j = 10; j > 0; j -= 2)`
- 8. 编写一个程序来计算存储在数组中的数字的平均值。假设数组名为 M 且包含 20 个元素。
- 9. 为以下测试推导等效的 if-else 语句：
  - a. `(a > b) ? 0 : 1`
  - b. `(x < y) ? (a > b) : (c > d)`
- 10. 你对以下 for 循环有什么看法：
  ```
  Cnt = 0;
  for(;;)
  {
  Cnt++;
  }
  ```

- 11. 编写一个函数来计算矩形的周长。该函数应接收矩形的两个边作为浮点数，然后返回周长作为浮点数。

- 12. 编写一个函数将英寸转换为厘米。该函数应接收英寸作为浮点数，然后计算等效的厘米数。

- 13. 一个 LED 连接到 PIC18F45K22 微控制器的端口引脚 RB7。编写一个程序来闪烁 LED，使得开启时间为 5 秒，关闭时间为 3 秒。

- 14. 编写一个函数来对二维矩阵执行以下操作：
  - a. 矩阵加法
  - b. 矩阵减法
  - c. 矩阵乘法

# MPLAB X IDE 和 MPLAB XC8 C 编程语言

## 章节大纲

- 3.1 PICDEM PIC18 Explorer 开发板 26
  - 3.1.1 Explorer 开发板上的模块连接 28
  - 3.1.2 使用 PICkit 3 进行编程/调试 29
- 3.2 MPLAB X IDE 29
- 3.3 MPLAB XC8 编译器 29
  - 3.3.1 使用 MPLAB X 对其他开发板进行编程 39
  - 3.3.2 XC8 语言的特性 42
    - 程序模板 43
    - 变量类型 44
    - 常量 44
    - 持久性限定符 45
    - 访问单个 I/O 引脚 45
    - 访问变量的单个位 45
    - 指定配置位 45
    - C 程序中的汇编语言指令 45
    - 中断服务例程 46
    - 程序启动 46
    - MPLAB XC8 软件库函数 46
    - MPLAB XC8 外设库 49
- 3.4 小结 50
- 3.5 练习 50

本章将详细介绍另一种流行的 PIC C 编程语言/编译器 MPLAB XC8 以及由 Microchip Inc. 开发的 MPLAB X IDE（集成开发环境）。

本章以教程形式组织，以便用户能够快速熟悉并开始使用编译器和 IDE。本章给出的示例中使用了流行的 PICDEM PIC18 Explorer 开发板。

在深入了解 MPLAB XC8 编程语言和 MPLAB X IDE 的细节之前，值得先了解 PICDEM Explorer 开发板的特性。

建议：如果您不熟悉使用 C 语言进行编程，则在继续本章之前应先阅读第 2 章。

