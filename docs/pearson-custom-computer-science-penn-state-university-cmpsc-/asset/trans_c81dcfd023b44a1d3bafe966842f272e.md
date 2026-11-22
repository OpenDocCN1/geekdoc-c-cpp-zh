

## 程序 22（续）

```
cout << "Enter a number: ";
cin >> number; // Read an integer
cout << "Enter a character: ";
ch = cin.get(); // Read a character
cout << "Thank You!\n";
return 0;
}
```

## 程序输出（示例输入以粗体显示）

Enter a number: 100 [Enter]
Enter a character: Thank You!

当此程序运行时，第 12 行允许用户输入一个数字，但看起来好像第 14 行的语句被跳过了。这是因为 `cin >>` 和 `cin.get` 使用略有不同的技术来读取数据。

在程序的示例运行中，当第 12 行执行时，用户输入了 100 并按下了 [Enter] 键。按下 [Enter] 键会导致一个换行符（ '\n' ）被存储在键盘缓冲区中，如图 5 所示。第 12 行的 `cin >>` 语句开始读取用户输入的数据，并在遇到换行符时停止读取。这在图 6 中显示。换行符未被读取，但仍留在键盘缓冲区中。

## 图 5

![](img/ea048bc65e8ee21d98a0fbb890f80641_128_0.png)

## 图 6

![](img/ea048bc65e8ee21d98a0fbb890f80641_128_1.png)

当第 14 行中的 `cin.get` 函数执行时，它开始从上一次输入操作停止的位置读取键盘缓冲区。这意味着 `cin.get` 读取了换行符，而没有给用户机会输入更多内容。您可以通过使用下一节中描述的 `cin.ignore` 函数来补救这种情况。

## 使用 cin.ignore

要解决之前描述的问题，您可以使用 cin 对象的另一个名为 ignore 的成员函数。cin.ignore 函数告诉 cin 对象跳过键盘缓冲区中的一个或多个字符。其一般形式如下：

```
cin.ignore(n, c);
```

括号中显示的参数是可选的。如果使用，n 是一个整数，c 是一个字符。它们告诉 cin 跳过 n 个字符，或者直到遇到字符 c 为止。例如，以下语句导致 cin 跳过接下来的 20 个字符，或者直到遇到换行符，以先发生者为准：

```
cin.ignore(20, '\n');
```

如果不使用任何参数，cin 将只跳过紧接着的下一个字符。示例如下：

```
cin.ignore();
```

程序 23 是程序 22 的修改版本，演示了该函数。请注意，对 cin.ignore 的调用已插入在第 13 行，紧跟在 cin >> 语句之后。

## 程序 23

```
// This program successfully uses both
// cin >> and cin.get() for keyboard input.
#include <iostream>
using namespace std;

int main()
{
   char ch;
   int number;

   cout << "Enter a number: ";
   cin >> number;
   cin.ignore(); // Skip the newline character
   cout << "Enter a character: ";
   ch = cin.get();
   cout << "Thank You!\n";
   return 0;
}
```

## 程序输出（示例输入以粗体显示）

Enter a number: 100 [Enter]
Enter a character: Z [Enter]
Thank You!

## string 成员函数和运算符

C++ string 对象也具有许多成员函数。例如，如果您想知道存储在 string 对象中的字符串的长度，可以调用该对象的 length 成员函数。以下是使用它的示例。

```
string state = "Texas";
int size = state.length();
```

第一条语句创建一个名为 state 的 string 对象，并用字符串 "Texas" 对其进行初始化。第二条语句定义一个名为 size 的 int 变量，并用 state 对象中字符串的长度对其进行初始化。此代码执行后，size 变量将保存值 5。

某些运算符也适用于 string 对象。其中之一是 + 运算符。您已经遇到过用于添加两个数值的 + 运算符。由于字符串不能相加，当此运算符用于字符串操作数时，它会将它们连接起来，即将它们合并在一起。假设程序中有以下定义和初始化。

```
string greeting1 = "Hello ";
string greeting2;
string name1 = "World";
string name2 = "People";
```

以下语句说明字符串连接的工作原理。

```
greeting2 = greeting1 + name1; // greeting2 now holds "Hello World"
greeting1 = greeting1 + name2; // greeting1 now holds "Hello People"
```

请注意，存储在 greeting1 中的字符串以空格作为其最后一个字符。如果没有空格，greeting2 将被分配字符串 "HelloWorld"。

前面示例中的最后一条语句也可以使用 += 复合赋值运算符来编写，以达到相同的结果：

```
greeting1 += name2;
```

## 更多数学库函数

概念：C++ 运行时库提供了几个用于执行复杂数学运算的函数。

本章前面您学习了使用 pow 函数将一个数字乘以幂。C++ 库有许多其他用于执行专业数学运算的函数。这些函数在科学和特殊用途程序中很有用。表 13 显示了其中几个函数，每个函数都需要 cmath 头文件。

| 函数 | 示例 | 描述 |
|---|---|---|
| abs | `y = abs(x);` | 返回参数的绝对值。参数和返回值均为整数。 |
| cos | `y = cos(x);` | 返回参数的余弦。参数应为以弧度表示的角度。返回类型和参数均为双精度浮点型。 |
| exp | `y = exp(x);` | 计算参数的指数函数，即 x。返回类型和参数均为双精度浮点型。 |
| fmod | `y = fmod(x, z);` | 以双精度浮点型返回第一个参数除以第二个参数的余数。其工作方式类似于取模运算符，但参数为双精度浮点型。（取模运算符仅适用于整数。）注意不要将零作为第二个参数传递。这样做会导致除以零。 |
| log | `y = log(x);` | 返回参数的自然对数。返回类型和参数均为双精度浮点型。 |
| log10 | `y = log10(x);` | 返回参数的以 10 为底的对数。返回类型和参数均为双精度浮点型。 |
| sin | `y = sin(x);` | 返回参数的正弦。参数应为以弧度表示的角度。返回类型和参数均为双精度浮点型。 |
| sqrt | `y = sqrt(x);` | 返回参数的平方根。返回类型和参数均为双精度浮点型。 |
| tan | `y = tan(x);` | 返回参数的正切。参数应为以弧度表示的角度。返回类型和参数均为双精度浮点型。 |

这些函数的使用都与 pow 函数一样简单。以下程序段演示了 sqrt 函数，该函数返回一个数字的平方根：

```
cout << "Enter a number: ";
cin >> num;
s = sqrt(num);
cout << "The square root of " << num << " is " << s << endl;
```

以下是程序段的输出，用户输入的数字为 25：

```
Enter a number: 25
The square root of 25 is 5
```

程序 24 展示了使用 sqrt 函数来计算直角三角形的斜边。该程序使用以下公式，该公式取自勾股定理：

c = √a² + b²

在公式中，c 是斜边的长度，a 和 b 是三角形其他两边的长度。

## 程序 24

```
// This program asks for the lengths of the two sides of a
// right triangle. The length of the hypotenuse is then
// calculated and displayed.
#include <iostream>
#include <iomanip> // For setprecision
#include <cmath> // For the sqrt and pow functions
using namespace std;

int main()
{
   double a, b, c;

   cout << "Enter the length of side a: ";
   cin >> a;
   cout << "Enter the length of side b: ";
   cin >> b;
   c = sqrt(pow(a, 2.0) + pow(b, 2.0));
   cout << "The length of the hypotenuse is ";
   cout << setprecision(2) << c << endl;
   return 0;
}
```

## 程序输出（示例输入以粗体显示）

Enter the length of side a: 5.0 [Enter]
Enter the length of side b: 12.0 [Enter]
The length of the hypotenuse is 13

以下语句取自程序 24，用于计算三角形两边平方和的平方根：

```
c = sqrt(pow(a, 2.0) + pow(b, 2.0));
```

请注意，以下数学表达式用作 sqrt 函数的参数：

```
pow(a, 2.0) + pow(b, 2.0)
```

该表达式调用两次 pow 函数：一次用于计算 a 的平方，另一次用于计算 b 的平方。然后将这两个平方相加，并将和传递给 sqrt 函数。

## 随机数

随机数对许多不同的编程任务都很有用。以下只是几个示例：

- 随机数通常用于游戏。例如，允许玩家掷骰子的计算机游戏使用随机数来表示骰子的值。显示从洗好的牌组中抽取卡片的程序使用随机数来表示卡片的面值。

