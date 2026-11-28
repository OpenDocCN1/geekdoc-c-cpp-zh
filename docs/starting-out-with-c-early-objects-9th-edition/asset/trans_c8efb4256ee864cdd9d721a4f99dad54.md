

在操作数周围加上括号，而不是在数据类型周围。这种类型转换表示法称为函数式表示法。下面是一个示例。

```
booksPerMonth = double(books) / months;
```

## 检查点

3.14 假设有以下变量定义：
int a = 5, b = 12;
double x = 3.4, z = 9.1;
下列表达式的值是多少？

- A) b / a
- B) x * a
- C) static_cast<double>(b / a)
- D) static_cast<double>(b) / a
- E) b / static_cast<double>(a)
- F) static_cast<double>(b) / static_cast<double>(a)
- G) b / static_cast<int>(x)
- H) static_cast<int>(x) * static_cast<int>(z)
- I) static_cast<int>(x * z)
- J) static_cast<double>(static_cast<int>(x) * static_cast<int>(z))

3.15 如果在 cin 语句要求用户输入字母时输入大写 B，以下程序代码会显示什么？

```
char letter;

cout << "The ASCII values of uppercase letters are "
<< static_cast<int>('A') << " - "
<< static_cast<int>('Z') << endl;

cout << "The ASCII values of lowercase letters are "
<< static_cast<int>('a') << " - "
<< static_cast<int>('z') << endl << endl;

cout << "Enter a letter and I will tell you its ASCII code: ";
cin >> letter;
cout << "The ASCII code for " << letter << " is "
<< static_cast<int>(letter) << endl;
```

3.16 以下程序代码会显示什么？

```
int integer1 = 19,
    integer2 = 2;
double doubleVal;

doubleVal = integer1 / integer2;
cout << doubleVal << endl;

doubleVal = static_cast<double>(integer1) / integer2;
cout << doubleVal << endl;

doubleVal = static_cast<double>(integer1 / integer2);
cout << doubleVal << endl;
```

## 3.4 溢出和下溢

概念：当一个值无法适应变量数据类型提供的位数时，就会发生溢出或下溢。

就像如果你试图往桶里装比它能容纳的更多的水，桶就会溢出一样，如果你试图在变量中存储一个需要比它可用位数更多的位的值，变量也会遇到类似的问题。让我们看一个例子。假设一个使用 2 字节内存的 short int 中存储了以下值。

```
0 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1
```

这是 32,767 的二进制表示，是该数据类型能容纳的最大值。不深入探讨负数存储的细节，有必要理解的是，对于同时存储正数和负数的整数数据类型，高阶位（即最左边的位）为 0 的数被解释为正数，高阶位为 1 的数被解释为负数。如果在上面存储的值上加 1，变量现在将保存以下位模式。

```
1 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0
```

但这不是 32,768。相反，它被解释为一个负数，这并非本意。一个二进制 1 已经“流入”高位位置。这称为溢出。

同样，当一个整数变量保存其数据类型负范围的最末端值，并从中减去 1 时，其高阶位中的 1 将变为 0，而结果数将被解释为正数。这是溢出的另一个示例。

除了溢出，浮点值也可能发生下溢。当一个值太接近零，以至于小到需要比变量能存储的更多精度位数来表示它时，就会发生这种情况。程序 3-9 说明了溢出和下溢。

```
// This program demonstrates overflow and underflow.
#include <iostream>
using namespace std;

int main()
{
   // Set intVar to the maximum value a short int can hold
   short intVar = 32767;

   // Set floatVar to a number too small to fit in a float
   float floatVar = 3.0E-47;

   // Display intVar
   cout << "Original value of intVar " << intVar << endl;

   // Add 1 to intVar to make it overflow
   intVar = intVar + 1;
   cout << "intVar after overflow " << intVar << endl;

   // Subtract 1 from intVar to make it overflow again
   intVar = intVar - 1;
   cout << "intVar after 2nd overflow " << intVar << endl;

   // Display floatVar
   cout << "Value of very tiny floatVar " << floatVar;
   return 0;
}
```

### 程序输出

```
Original value of intVar 32767
intVar after overflow -32768
intVar after 2nd overflow 32767
Value of very tiny floatVar 0
```

虽然有些系统在发生溢出或下溢时会显示错误消息，但大多数系统不会。变量现在仅仅保存一个错误的值，程序继续运行。因此，为每个变量选择具有足够位数来存储你将存入其中的值的数据类型非常重要。

## 3.5 命名常量

> 概念：字面量可以赋予名称，在程序中以符号形式表示它们。

在第 2 章中，你学到在程序运行时不会改变的值可以作为字面量存储。然而，有时这并不理想。例如，假设以下语句出现在一个计算贷款相关数据的银行程序中：

```
amount = balance * 0.069;
```

在这样的程序中，会出现两个潜在问题。首先，除了原程序员之外，任何人都不清楚 0.069 是什么。它看起来像是一个利率，但在某些情况下，贷款支付会有相关费用。在不仔细检查程序其余部分的情况下，如何确定此语句的目的？

第二个问题是，如果这个数字在整个程序的其他计算中使用，并且需要定期更改。假设这个数字是利率，如果利率从 6.9% 变为 7.2% 怎么办？程序员将不得不在源代码中搜索该数字的每个出现位置。

使用命名常量可以解决这两个问题。命名常量（也称为常量变量）类似于变量，但其内容是只读的，在程序运行时不能更改。以下是命名常量的定义：

```
const double INTEREST_RATE = 0.069;
```

它看起来就像一个常规变量定义，只是关键字 const 出现在数据类型名称之前。关键字 const 是一个限定符，告诉编译器将变量设为只读。这确保了其值在程序执行期间保持不变。如果程序中的任何语句尝试更改其值，编译程序时会出现错误。命名常量可以有任何合法的 C++ 标识符名称，但许多程序员在名称中使用全大写字母，就像我们在这里所做的那样，以将其与常规变量区分开来。

定义命名常量时，必须用一个值对其进行初始化。不能先定义它，然后再用赋值语句为其赋值。

```
const double INTEREST_RATE; // illegal
INTEREST_RATE = 0.069; // illegal
```

使用命名常量的额外好处是它们使程序更具自我文档化。一旦命名常量 INTEREST_RATE 被正确定义，程序语句

```
newAmount = balance * 0.069;
```

可以更改为读取

```
newAmount = balance * INTEREST_RATE;
```

新程序员可以阅读第二条语句并更好地了解正在发生的事情。很明显，balance 正在乘以利率。这种方法的另一个好处是，可以轻松地对程序进行广泛更改。假设利率在程序中出现在十几个不同的语句中。如果利率发生变化，命名常量定义中的初始化值是唯一需要修改的值。如果利率增加到 7.2%，则定义只需更改为以下内容：

```
const double INTEREST_RATE = 0.072;
```

然后程序即可重新编译。每个使用 INTEREST_RATE 的语句都将使用新值。

命名常量还可以帮助防止程序代码中的拼写错误。例如，假设你在执行各种几何计算的程序中使用数字 3.14159 作为 PI 的值。每次在程序代码中键入数字 3.14159 时，都有可能在一个或多个数字上出错。为了帮助防止此类错误，你可以为 PI 定义一个命名常量，并根据所需精度用所需的小数位数对其进行初始化。然后，你可以在所有需要其值的公式中使用该常量。

