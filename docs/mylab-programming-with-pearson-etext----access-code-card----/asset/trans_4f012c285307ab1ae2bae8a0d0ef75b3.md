

| 运算符 | 名称 | 描述 |
| :--- | :--- | :--- |
| & | 按位与 | 如果两个操作数中对应的位都为 1，则结果中的位设置为 1。 |
| | | 按位包含或 | 如果两个操作数中对应的位中*有一个或两个*为 1，则结果中的位设置为 1。 |
| ^ | 按位异或 | 如果两个操作数中对应的位中*恰好一个*为 1，则结果中的位设置为 1。 |
| << | 左移 | 将第一个操作数的位向左移动第二个操作数指定的位数；从右侧用 0 位填充。 |
| >> | 带符号扩展的右移 | 将第一个操作数的位向右移动第二个操作数指定的位数；从左侧填充的方法取决于*机器*。 |
| ~ | 按位取反 | 所有 0 位设置为 1，所有 1 位设置为 0。 |

图 22.5 | 按位运算符。

## 打印整型值的二进制表示

使用按位运算符时，以二进制表示形式打印值以说明其精确效果很有用。图 22.6 的程序以每组八位的形式打印无符号整数的二进制表示。

```cpp
// Fig. 22.6: fig22_06.cpp
// Printing an unsigned integer in bits.
#include <iostream>
#include <iomanip>

using namespace std;

void displayBits( unsigned ); // prototype

int main()
{
   unsigned inputValue = 0; // integral value to print in binary

   cout << "Enter an unsigned integer: ";
   cin >> inputValue;
   displayBits( inputValue );
   } // end main

// display bits of an unsigned integer value
void displayBits( unsigned value )
{
   const int SHIFT = 8 * sizeof( unsigned ) - 1;
   const unsigned MASK = 1 << SHIFT;

   cout << setw( 10 ) << value << " = ";
   // display bits
   for ( unsigned i = 1; i <= SHIFT + 1; ++i )
   {
      cout << ( value & MASK ? '1' : '0' );
      value <<= 1; // shift value left by 1

      if ( i % 8 == 0 ) // output a space after 8 bits
         cout << ' ';
   } // end for

   cout << endl;
} // end function displayBits
```

图 22.6 | 以位形式打印无符号整数。（第 1 部分，共 2 部分）。

图 22.6 | 以位形式打印无符号整数。（第 2 部分，共 2 部分）。

函数 displayBits（第 19–37 行）使用按位与运算符将变量 value 与常量 MASK 结合。通常，按位与运算符与一个称为掩码的操作数一起使用——该整数值中特定位设置为 1。掩码用于隐藏值中的某些位，同时选择其他位。在 displayBits 中，第 22 行将常量 MASK 赋值为 1 << SHIFT。常量 SHIFT 的值在第 21 行通过表达式

```
8 * sizeof( unsigned ) - 1
```

计算得出，该表达式将无符号对象在内存中所需的字节数乘以 8（一个字节的位数）以得到存储无符号对象所需的总位数，然后减去 1。在将无符号整数表示为四字节内存的计算机上，1 << SHIFT 的位表示为

```
10000000 00000000 00000000 00000000
```

左移运算符将值 1 从低位（最右侧位）移动到 MASK 中的高位（最左侧位），并从右侧填充 0 位。第 29 行为变量 value 的当前最左侧位打印 1 或 0。假设变量 value 包含 65000（00000000 00000000 11111101 11010000）。当使用 & 将 value 和 MASK 结合时，变量 value 中除了高位以外的所有位都会被“屏蔽”（隐藏），因为任何位与 0 进行“与”运算都会得到 0。如果最左侧位为 1，则 value & MASK 的求值结果为

```
00000000 00000000 11111101 11010000 (value)
10000000 00000000 00000000 00000000 (MASK)
---------------------------------------
00000000 00000000 00000000 00000000 (value & MASK)
```

这被解释为假，并打印 0。然后，第 30 行使用表达式 value <<= 1（即 value = value << 1）将变量 value 左移一位。这些步骤对变量 value 的每一位重复执行。最终，值为 1 的位会移动到最左侧位置，位操作如下所示：

```
11111101 11110100 00000000 00000000 (value)
10000000 00000000 00000000 00000000 (MASK)
-----------------------------------
10000000 00000000 00000000 00000000 (value & MASK)
```

因为两个最左侧位都是 1，所以表达式的结果非零（真），并打印 1。图 22.7 总结了使用按位与运算符组合两个位的结果。

| 位 1 | 位 2 | 位 1 & 位 2 |
|---|---|---|
| 0 | 0 | 0 |
| 1 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 1 | 1 |

图 22.7 | 使用按位与运算符 (&) 组合两个位的结果。

> **常见编程错误 22.2**
> 将逻辑与运算符 (&&) 用于按位与运算符 (&)，或反之，均属逻辑错误。

图 22.8 的程序演示了按位与运算符、按位包含或运算符、按位异或运算符和按位取反运算符。函数 displayBits（第 48–66 行）打印无符号整数值。

```cpp
// Fig. 22.8: fig22_08.cpp
// Bitwise AND, inclusive OR,
// exclusive OR and complement operators.
#include <iostream>
#include <iomanip>
using namespace std;

void displayBits( unsigned ); // prototype

int main()
{
   // demonstrate bitwise &
   unsigned number1 = 2179876355;
   unsigned mask = 1;
   cout << "The result of combining the following\n";
   displayBits( number1 );
   displayBits( mask );
   cout << "\nUsing the bitwise AND operator &\nis\n";
   displayBits( number1 & mask );

   // demonstrate bitwise |
   number1 = 5;
   unsigned bitset1 = 241;
   cout << "\nThe result of combining the following\n";
   displayBits( number1 );
   displayBits( bitset1 );
   cout << "\nUsing the bitwise inclusive OR operator | is\n";
   displayBits( number1 | bitset1 );
   // demonstrate bitwise exclusive OR
   number1 = 139;
   unsigned bitset2 = 199;
   cout << "\nThe result of combining the following\n";
   displayBits( number1 );
   displayBits( bitset2 );
   cout << "\nUsing the bitwise exclusive OR operator ^ is\n";
   displayBits( number1 ^ bitset2 );
   // demonstrate bitwise complement
   number1 = 21845;
   cout << "\nThe one's complement of\n";
   displayBits( number1 );
   cout << "\n is ~\n";
   displayBits( ~number1 );
} // end main

// display bits of an unsigned integer value
void displayBits( unsigned value )
{
   const int SHIFT = 8 * sizeof( unsigned ) - 1;
   const unsigned MASK = 1 << SHIFT;
   cout << setw( 10 ) << value << " = ";
   // display bits
   for ( unsigned i = 1; i <= SHIFT + 1; ++i )
   {
      cout << ( value & MASK ? '1' : '0' );
      value <<= 1; // shift value left by 1
      if ( i % 8 == 0 ) // output a space after 8 bits
         cout << ' ';
   } // end for
   cout << endl;
} // end function displayBits
```

图 22.8 | 按位与、包含或、异或和取反运算符。（第 1 部分，共 3 部分）。

组合以下内容的结果是
2179876355 = 10000001 11101110 01000110 00000011
1 = 00000000 00000000 00000000 00000001
使用按位与运算符 &
1 = 00000000 00000000 00000000 00000001

组合以下内容的结果是
15 = 00000000 00000000 00000000 00001111
241 = 00000000 00000000 00000000 11110001
使用按位包含或运算符 | 是
255 = 00000000 00000000 00000000 11111111

组合以下内容的结果是
139 = 00000000 00000000 00000000 10001011
199 = 00000000 00000000 00000000 11000111
使用按位异或运算符 ^ 是
76 = 00000000 00000000 00000000 01001100

的按位取反是
21845 = 00000000 00000000 01010101 01010101
是
4294945450 = 11111111 11111111 10101010 10101010

图 22.8 | 按位与、包含或、异或和取反运算符。（第 3 部分，共 3 部分）。

## 按位与运算符 (&)

在图 22.8 中，第 13 行将 2179876355（10000001 11101110 01000110 00000011）赋值给变量 number1，第 14 行将 1（00000000 00000000 00000000 00000001）赋值给变量 mask。当在表达式 number1 & mask（第 19 行）中使用按位与运算符 (&) 将 mask 和 number1 结合时，结果为 00000000 00000000 00000000 00000001。变量 number1 中除了低位以外的所有位都通过与常量 MASK 进行“与”运算而被“屏蔽”（隐藏）。

## 按位包含或运算符 (|)

按位包含或运算符用于将操作数中的特定位设置为 1。在图 22.8 中，第 22 行将 15（00000000 00000000 00000000 00001111）赋值给变量 number1，第 23 行将 241（00000000 00000000 00000000 11110001）赋值给变量 setBits。当在表达式 number1 | setBits（第 28 行）中使用按位包含或运算符将 number1 和 setBits 结合时，结果为 255（00000000 00000000 00000000 11111111）。图 22.9 总结了使用按位包含或运算符组合两个位的结果。

> **常见编程错误 22.3**
> 将逻辑或运算符 (||) 用于按位或运算符 (|)，或反之，均属逻辑错误。

| 位 1 | 位 2 | 位 1 或 位 2 |
|---|---|---|
| 0 | 0 | 0 |
| 1 | 0 | 1 |
| 0 | 1 | 1 |
| 1 | 1 | 1 |

图 22.9 | 使用按位包含或运算符 (|) 组合两个位。

