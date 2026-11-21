

### 图 6.9 | 掷六面骰子 6,000,000 次。（第 1 部分，共 2 部分）。

```cpp
// Fig. 6.9: fig06_09.cpp
// Rolling a six-sided die 6,000,000 times.
#include <iostream>
#include <iomanip>
#include <cstdlib> // contains function prototype for rand
using namespace std;

int main()
{
   unsigned int frequency1 = 0; // count of 1s rolled
   unsigned int frequency2 = 0; // count of 2s rolled
   unsigned int frequency3 = 0; // count of 3s rolled
   unsigned int frequency4 = 0; // count of 4s rolled
   unsigned int frequency5 = 0; // count of 5s rolled
   unsigned int frequency6 = 0; // count of 6s rolled

   // summarize results of 6,000,000 rolls of a die
   for ( unsigned int roll = 1; roll <= 6000000; ++roll )
   {
      unsigned int face = 1 + rand() % 6; // random number from 1 to 6

      // determine roll value 1-6 and increment appropriate counter
      switch ( face )
      {
      case 1: // increment the 1s counter
         ++frequency1;
         break;
      case 2: // increment the 2s counter
         ++frequency2;
         break;
      case 3: // increment the 3s counter
         ++frequency3;
         break;
      case 4: // increment the 4s counter
         ++frequency4;
         break;
      case 5: // increment the 5s counter
         ++frequency5;
         break;
      case 6: // increment the 6s counter
         ++frequency6;
         break; // invalid value
      default: // invalid value
         cout << "Program should never get here!";
      } // end switch
   } // end for

   cout << "Face" << setw( 13 ) << "Frequency" << endl; // output headers
   cout << " 1" << setw( 13 ) << frequency1
      << "\n 2" << setw( 13 ) << frequency2
      << "\n 3" << setw( 13 ) << frequency3
      << "\n 4" << setw( 13 ) << frequency4
      << "\n 5" << setw( 13 ) << frequency5
      << "\n 6" << setw( 13 ) << frequency6 << endl;
} // end main
```

| 面值 | 频次 |
| :--- | :--- |
| 1 | 999702 |
| 2 | 1000823 |
| 3 | 999378 |
| 4 | 998898 |
| 5 | 1000777 |
| 6 | 1000422 |

### 图 6.9 | 掷六面骰子 6,000,000 次。（第 2 部分，共 2 部分）

如输出所示，我们可以通过对 rand 生成的值进行缩放和平移来模拟掷六面骰子。程序绝不应该进入 switch 结构中的 default 情况（第 43–44 行），因为 switch 的控制表达式（face）的值始终在 1–6 范围内；但是，出于良好实践，我们提供了 default 情况。在学习完第 7 章的数组后，我们将展示如何用一条单行语句优雅地替换图 6.9 中的整个 switch 结构。

> **错误预防提示 6.3** 在 switch 中提供 default 情况以捕获错误，即使你绝对、百分之百确定没有任何 bug！

## 对随机数生成器进行随机化

再次执行图 6.8 的程序会产生

| 6 | 6 | 5 | 5 | 6 |
| 5 | 1 | 1 | 5 | 3 |
| 6 | 6 | 2 | 4 | 2 |
| 6 | 2 | 3 | 4 | 1 |

程序打印出与图 6.8 中显示的完全相同的值序列。这些怎么可能是随机数呢？在调试模拟程序时，这种可重复性对于证明程序修正能正常工作至关重要。

rand 函数实际上生成伪随机数。反复调用 rand 会产生一系列看似随机的数字。但是，每次程序执行时，该序列都会重复。一旦程序经过彻底调试，就可以使其在每次执行时产生不同的随机数序列。这称为随机化，并通过 C++ 标准库函数 srand 实现。srand 函数接受一个无符号整数参数，并为 rand 函数设置种子，以便在每次执行时产生不同的随机数序列。C++11 提供了额外的随机数功能，可以生成非确定性随机数——一组无法预测的随机数。此类随机数生成器用于模拟和安全场景，在这些场景中，可预测性是不希望的。第 6.9 节介绍了 C++11 随机数生成功能。

> **良好编程实践 6.1**
>
> 确保程序在每次执行时以不同的方式（且仅一次）对随机数生成器播种；否则，攻击者很容易确定将要生成的伪随机数序列。

## 使用 srand 对随机数生成器播种

图 6.10 演示了 srand 函数。该程序使用数据类型 unsigned int。int 至少由两个字节表示，在 32 位系统上通常为四个字节，在 64 位系统上可多达八个字节。int 可以有正值和负值。unsigned int 类型的变量也至少占用两个字节的内存。四字节 unsigned int 只能具有 0–4294967295 范围内的非负值。srand 函数接受一个 unsigned int 值作为参数。srand 函数的原型位于头文件 <cstdlib> 中。

```cpp
// Fig. 6.10: fig06_10.cpp
// Randomizing the die-rolling program.
#include <iostream>
#include <cstdlib> // contains prototypes for functions srand and rand
#include <ctime> // contains prototype for function time
using namespace std;

int main()
{
   unsigned int seed = 0; // stores the seed entered by the user

   cout << "Enter seed: ";
   cin >> seed; // seed random number generator
   srand( seed ); // seed random number generator

   // loop 10 times
   for ( unsigned int counter = 1; counter <= 10; ++counter )
   {
      // pick random number from 1 to 6 and output it
      cout << setw( 10 ) << ( 1 + rand() % 6 );

      // if counter is divisible by 5, start a new line of output
      if ( counter % 5 == 0 )
         cout << endl;
   } // end for

} // end main
```

输入种子：67
6 1 4 6 2
1 6 1 6 4

输入种子：432
4 6 3 1 6
3 1 5 4 2

![](img/0310f3cd20c160f0738f75124d000f05_254_0.png)

### 图 6.10 | 对掷骰子程序进行随机化。（第 2 部分，共 2 部分）

只要用户输入不同的种子，该程序每次执行时都会生成不同的随机数序列。我们在第一个和第三个示例输出中使用了相同的种子，因此在这些输出中都显示了相同的 10 个数字序列。

## 使用当前时间对随机数生成器播种

为了在不每次输入种子的情况下进行随机化，我们可以使用类似的语句

```
srand( static_cast< unsigned int >( time( 0 ) ) );
```

这会导致计算机读取其时钟以获取种子值。time 函数（如前面语句中所示，参数为 0）通常以自 1970 年 1 月 1 日格林威治标准时间（GMT）午夜以来的秒数形式返回当前时间。此值（类型为 time_t）被转换为 unsigned int 并用作随机数生成器的种子——前面语句中的 static_cast 消除了编译器警告，如果将 time_t 值传递给期望 unsigned int 的函数，就会发出该警告。time 函数的原型位于 <ctime> 中。

## 缩放和平移随机数

此前，我们使用以下语句模拟掷六面骰子

```
face = 1 + rand() % 6;
```

该语句始终将一个（随机）整数赋值给变量 face，范围为 1 <= face <= 6。该范围的宽度（即范围内连续整数的数量）为 6，范围内的起始数字为 1。参考前面的语句，我们可以看到，范围的宽度由用于对 rand 进行取模运算的数字（即 6）决定，范围的起始数字等于加到表达式 rand % 6 的数字（即 1）。我们可以将此结果概括为

```
number = shiftingValue + rand() % scalingFactor;
```

其中，shiftingValue 等于所需连续整数范围中的第一个数字，scalingFactor 等于所需连续整数范围的宽度。

## 6.8 案例研究：机会游戏：介绍 enum

最流行的机会游戏之一是一种称为“craps”的骰子游戏，在全球的赌场和小巷中都有玩家。该游戏规则简单明了：

> 玩家掷两个骰子。每个骰子有六个面，面上分别有 1、2、3、4、5 和 6 个点。骰子停止滚动后，计算两个向上点数之和。如果第一次掷出的和是 7 或 11，玩家获胜。如果第一次掷出的和是 2、3 或 12（称为“craps”），玩家输掉（即“庄家”获胜）。如果第一次掷出的和是 4、5、6、8、9 或 10，则该和成为玩家的“点数”。要获胜，必须继续掷骰子直到“掷出点数”。如果在掷出点数之前掷出 7，玩家输掉。

