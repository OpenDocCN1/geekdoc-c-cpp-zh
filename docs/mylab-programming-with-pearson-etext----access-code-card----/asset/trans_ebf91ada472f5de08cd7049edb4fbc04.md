

int main()
{
   int widthValue = 4;
   char sentence[ 10 ];

   cout << "Enter a sentence:" << endl;
   cin.width( 5 ); // Input only 5 characters from sentence

   // set field width, then display characters based on that width
   while ( cin >> sentence )
   {
      cout.width( widthValue++ );
      cout << sentence << endl;
      cin.width( 5 ); // Input 5 more characters from sentence
   } // end while

   // end main
```

![](img/0310f3cd20c160f0738f75124d000f05_612_0.png)

图 13.10 | 类 ios_base 的 width 成员函数。（第 2 部分，共 2 部分。）

## 13.6.4 用户定义的输出流操纵符

你可以创建自己的流操纵符。图 13.11 展示了如何创建和使用新的非参数化流操纵符 bell（第 8–11 行）、carriageReturn（第 14–17 行）、tab（第 20–23 行）和 endl（第 27–30 行）。对于输出流操纵符，返回类型和参数必须为 ostream& 类型。当第 35 行将 endl 操纵符 \n 插入输出流时，将调用函数 endl，第 29 行将转义序列 \n 和 flush 操纵符（用于刷新输出缓冲区）输出到标准输出流 cout。同样，当第 35–44 行将操纵符 tab、bell 和 carriageReturn 插入输出流时，将调用它们各自的函数——tab（第 20 行）、bell（第 8 行）和 carriageReturn（第 14 行），这些函数随后输出各种转义序列。

```cpp
// Fig. 13.11: fig13_11.cpp
// Creating and testing user-defined, nonparameterized
// stream manipulators.
#include <iostream>
using namespace std;
```

图 13.11 | 用户定义的非参数化流操纵符。（第 1 部分，共 2 部分。）

```cpp
// bell manipulator (using escape sequence \a)
ostream& bell( ostream& output )
{
   return output << "\a"; // issue system beep
} // end bell manipulator

// carriageReturn manipulator (using escape sequence \r)
ostream& carriageReturn( ostream& output )
{
   return output << "\r"; // issue carriage return
} // end carriageReturn manipulator

// tab manipulator (using escape sequence \t)
ostream& tab( ostream& output )
{
   return output << "\t"; // issue tab
} // end tab manipulator

// endl manipulator (using escape sequence \n and flush stream
// manipulator to simulate endl)
ostream& endl( ostream& output )
{
   return output << "\n" << flush; // issue endl-like end of line
} // end endl manipulator
```

```cpp
int main()
{
   // use tab and endl manipulators
   cout << "Testing the tab manipulator:" << endl
      << 'a' << '\t' << 'b' << '\t' << 'c' << endl;

   cout << "Testing the carriageReturn and bell manipulators:"
      << endl << "-----"; // ...

   cout << bell; // use bell manipulator

   // use carriageReturn and endl manipulators
   cout << carriageReturn << "-----" << endl;
} // end main
```

> 测试 tab 操纵符：
> a
> b
> c
> 测试 carriageReturn 和 bell 操纵符：
> -----...

图 13.11 | 用户定义的非参数化流操纵符。（第 2 部分，共 2 部分。）

## 13.7 流格式状态和流操纵符

各种流操纵符可用于指定在流 I/O 操作期间执行的格式化类型。流操纵符控制输出的格式设置。图 13.12 列出了控制给定流格式状态的每个流操纵符。所有这些操纵符都属于类 ios_base。我们将在接下来的几个部分中展示这些流操纵符的大多数示例。

| 操纵符 | 描述 |
| :--- | :--- |
| skipws | 跳过输入流上的空白字符。使用流操纵符 noskipws 可重置此设置。 |
| left | 在字段中左对齐输出。如果需要，填充字符出现在右侧。 |
| right | 在字段中右对齐输出。如果需要，填充字符出现在左侧。 |
| internal | 指示数字的符号应在字段中左对齐，而数字的数值应在同一字段中右对齐（即，填充字符出现在符号和数字之间）。 |
| boolalpha | 指定 bool 值应显示为单词 true 或 false。操纵符 noboolalpha 将流重新设置为将 bool 值显示为 1（true）和 0（false）。 |
| dec | 指定整数应被视为十进制（基数 10）值。 |
| oct | 指定整数应被视为八进制（基数 8）值。 |
| hex | 指定整数应被视为十六进制（基数 16）值。 |
| showbase | 指定数字的基数应在数字之前输出（八进制前导 0；十六进制前导 0x 或 0X）。使用流操纵符 noshowbase 可重置此设置。 |
| showpoint | 指定浮点数应带小数点输出。通常与 fixed 连用，以保证小数点右侧有特定数量的数字，即使它们是零。使用流操纵符 noshowpoint 可重置此设置。 |
| uppercase | 指定在十六进制整数中应使用大写字母（即 X 和 A 到 F），并在以科学计数法表示浮点值时使用大写 E。使用流操纵符 nouppercase 可重置此设置。 |
| showpos | 指定正数应前置加号（+）。使用流操纵符 noshowpos 可重置此设置。 |
| scientific | 指定以科学计数法输出浮点值。 |
| fixed | 指定以定点表示法输出浮点值，小数点右侧有特定数量的数字。 |

图 13.12 | 来自 <iostream> 的流格式状态操纵符。

### 13.7.1 尾随零和小数点（showpoint）

流操纵符 showpoint 是一种粘性设置，它强制浮点数带小数点和尾随零输出。例如，不使用 showpoint 时，浮点值 79.0 打印为 79；使用 showpoint 时，打印为 79.000000（或由当前精度指定的任意数量的尾随零）。要重置 showpoint 设置，请输出流操纵符 noshowpoint。图 13.13 中的程序展示了如何使用流操纵符 showpoint 来控制浮点值的尾随零和小数点打印。请回顾，浮点数的默认精度为 6。当既不使用 fixed 也不使用 scientific 流操纵符时，精度表示要显示的有效数字位数（即要显示的总位数），而不是小数点后的位数。

```cpp
// Fig. 13.13: fig13_13.cpp
// Controlling the printing of trailing zeros and
// decimal points in floating-point values.
#include <iostream>
using namespace std;
int main()
{
   // display double values with default stream format
   cout << "Before using showpoint:" << endl
      << setprecision(9) << endl
      << "9.9900 prints as: " << 9.9900 << endl
      << "9.9000 prints as: " << 9.9000 << endl
      << "9.0000 prints as: " << 9.0000 << endl << endl;

   // display double value after showpoint
   cout << showpoint
      << "After using showpoint:" << endl
      << "9.9900 prints as: " << 9.9900 << endl
      << "9.9000 prints as: " << 9.9000 << endl
      << "9.0000 prints as: " << 9.0000 << endl;
} // end main
```

未使用 showpoint
9.9900 打印为：9.99
9.9000 打印为：9.9
9.0000 打印为：9

使用 showpoint 后
9.9900 打印为：9.99000
9.9000 打印为：9.90000
9.0000 打印为：9.00000

图 13.13 | 控制浮点值的尾随零和小数点打印。

### 13.7.2 对齐（left、right 和 internal）

流操纵符 left 和 right 分别使字段能够使用右侧填充字符左对齐，或使用左侧填充字符右对齐。填充字符由 fill 成员函数或 setfill 参数化流操纵符指定（我们将在第 13.7.3 节中讨论）。图 13.14 使用 setw、left 和 right 操纵符在字段中对整数数据进行左对齐和右对齐。

```cpp
// Fig. 13.14: fig13_14.cpp
// Left and right justification with stream manipulators left and right.
#include <iostream>
```

图 13.14 | 使用流操纵符 left 和 right 进行左对齐和右对齐。（第 1 部分，共 2 部分。）

