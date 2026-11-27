
以下是程序片段的输出，用户输入的数字为 25：

```
Enter a number: 25
The square root of 25 is 5
```

程序 3-24 展示了如何使用 sqrt 函数来计算直角三角形的斜边。该程序使用以下公式，该公式源自勾股定理：

$c = \sqrt{a^2 + b^2}$

在公式中，c 是斜边的长度，a 和 b 是三角形另外两边的长度。

### 程序 3-24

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

### 带有粗体示例输入的程序输出

```
Enter the length of side a: **5.0 [Enter]**
Enter the length of side b: **12.0 [Enter]**
The length of the hypotenuse is 13
```

以下取自程序 3-24 的语句，用于计算三角形两边平方和的平方根：

```
c = sqrt(pow(a, 2.0) + pow(b, 2.0));
```

请注意，以下数学表达式被用作 sqrt 函数的参数：

```
pow(a, 2.0) + pow(b, 2.0)
```

该表达式调用 pow 函数两次：一次用于计算 a 的平方，另一次用于计算 b 的平方。然后将这两个平方相加，并将和发送给 sqrt 函数。

## 随机数

某些编程技术需要使用随机生成的数字。C++ 库提供了一个名为 `rand()` 的函数用于此目的。（`rand()` 需要头文件 `cstdlib`）。该函数返回的数字是 int 类型。以下是其用法示例：

```
y = rand();
```

该语句执行后，变量 y 将包含一个随机数。实际上，`rand()` 生成的数字是伪随机数。该函数使用一种算法，每次在同一系统上重复运行程序时都会生成相同的数字序列。例如，假设执行以下语句：

```
cout << rand() << endl;
cout << rand() << endl;
cout << rand() << endl;
```

显示的三个数字看起来是随机的，但每次运行程序时都会生成相同的三个值。为了对 `rand()` 的结果进行随机化，必须使用 `srand()` 函数。`srand()` 接受一个 unsigned int 参数，该参数作为算法的种子值。通过指定不同的种子值，`rand()` 将生成不同的随机数序列。

获取唯一种子值的常见做法是调用 `time` 函数，该函数是标准库的一部分。`time` 函数返回自 1970 年 1 月 1 日午夜以来经过的秒数。`time` 函数需要头文件 `ctime`，并且你向该函数传递 0 作为参数。程序 3-25 演示了这一点。该程序每次执行时都应生成三个不同的随机数。

### 程序 3-25

```
1 // This program demonstrates random numbers.
2
3 #include <iostream>
4 #include <cstdlib> // For rand and srand
5 #include <ctime> // For the time function
6 using namespace std;
7
8 int main()
9 {
10 // Get the system time.
11 unsigned seed = time(0);
12
13 // Seed the random number generator.
14 srand(seed);
15
16 // Display three random numbers.
17 cout << rand() << endl;
18 cout << rand() << endl;
19 cout << rand() << endl;
20 return 0;
21 }
```

### 程序输出

```
23861
20884
21941
```

**注意：** 如果要限制随机数的范围，请使用以下公式。

```
y = 1 + rand() % maxRange;
```

maxRange 值是范围的上限。例如，如果要生成 1 到 100 范围内的随机数，请使用以下语句。

```
y = 1 + rand() % 100;
```

该语句的工作原理如下：请查看以下表达式。

```
rand() % 100
```

假设 rand() 返回 37894，则上述表达式的值为 94。这是因为 37894 除以 100 等于 378 余 94。（取模运算符返回余数。）但是，如果 rand() 返回一个可以被 100 整除的数字，例如 500，会怎样？上述表达式将返回 0。如果我们想要 1 到 100 范围内的数字，必须将结果加 1。这就是为什么我们使用表达式 1 + rand() % 100。

### 检查点

- 3.20 为以下每个函数编写简短描述：cos log sin exp log10 sqrt fmod pow tan

- 3.21 假设变量 angle1 和 angle2 存储以弧度表示的角度。编写一条语句，将 angle1 的正弦与 angle2 的余弦相加，并将结果存储在变量 x 中。

- 3.22 要查找一个数的立方根（第三次方根），将其提升到 1/3 次方。要查找一个数的四次方根，将其提升到 1/4 次方。编写一条语句，查找变量 x 的五次方根，并将结果存储在变量 y 中。

- 3.23 角度 a 的余割为 1/sin a。编写一条语句，计算变量 a 中存储的角度的余割，并将其存储在变量 y 中。

## 3.10 调试重点：手动跟踪程序

手动跟踪是一种调试过程，你假装自己是执行程序的计算机。你逐条逐条地执行程序的语句。查看每条语句时，你会记录该语句执行后每个变量的内容。此过程在查找数学错误和其他逻辑错误时通常很有帮助。

要手动跟踪程序，你需要构建一个图表，为每个变量设置一列。图表中的行对应程序中的行。例如，程序 3-26 附带了一个手动跟踪图表。该程序使用以下四个变量：num1、num2、num3 和 avg。请注意，手动跟踪图表为每个变量设置了一列，并为 main 函数中的每一行代码设置了一行。

### 程序 3-26

```
1 // This program asks for three numbers, then
2 // displays the average of the numbers.
3 #include <iostream>
4 using namespace std;
5
6 int main()
7 {
8    double num1, num2, num3, avg;

10   cout << "Enter the first number: ";
11   cin >> num1;
12   cout << "Enter the second number: ";
13   cin >> num2;
14   cout << "Enter the third number: ";
15   cin >> num3;
16

17   avg = num1 + num2 + num3 / 3;

19   cout << "The average is " << avg << endl;
20

21   return 0;
22 }
```

| num1 | num2 | num3 | avg |
| :--- | :--- | :--- | :--- |
| | | | |
| | | | |
| | | | |
| | | | |
| | | | |
| | | | |
| | | | |
| | | | |
| | | | |

这个程序要求用户输入三个数字，然后显示这些数字的平均值，但它有一个错误。它不会显示正确的平均值。该程序的示例会话输出如下。

### 带有粗体示例输入的程序输出

```
Enter the first number: 10 [Enter]
Enter the second number: 20 [Enter]
Enter the third number: 30 [Enter]
The average is 40
```

10、20 和 30 的正确平均值是 20，而不是 40。为了找到错误，我们将手动跟踪该程序。要手动跟踪此程序，你需要逐条执行语句，观察正在进行的操作，然后记录语句执行后变量的内容。手动跟踪完成后，图表将如下所示。在不知道变量内容的位置，我们在图表中写了问号。

### 程序 3-26（已填充手动跟踪图表）

```
1 // This program asks for three numbers, then
2 // displays the average of the numbers.
3 #include <iostream>
4 using namespace std;
5
6 int main()
7 {
8 double num1, num2, num3, avg;
9

10 cout << "Enter the first number: ";
11 cin >> num1;
12

13 cout << "Enter the second number: ";
14 cin >> num2;
15

16 cout << "Enter the third number: ";
17 cin >> num3;
18

19 avg = num1 + num2 + num3 / 3;
20

21 cout << "The average is " << avg << endl;
22

23 return 0;
24 }
```

| num1 | num2 | num3 | avg |
| :--- | :--- | :--- | :--- |
| ? | ? | ? | ? |
| ? | ? | ? | ? |
| 10 | ? | ? | ? |
| 10 | ? | ? | ? |
| 10 | 20 | ? | ? |
| 10 | 20 | ? | ? |
| 10 | 20 | 30 | ? |
| 10 | 20 | 30 | 40 |
| 10 | 20 | 30 | 40 |

你看到错误了吗？通过检查第 14 行执行数学运算的语句，我们发现了一个错误。除法运算在加法运算之前执行，因此我们必须将该语句重写为

avg = (num1 + num2 + num3) / 3;

手动跟踪是一个简单的过程，它将你的注意力集中在程序的每条语句上。这通常可以帮助你定位不明显的错误。

## 3.11 问题解决重点：案例研究

General Crates, Inc. 公司建造定制设计的木箱。考虑材料和人工成本，GCI 建造一个木箱的成本为每立方英尺 0.23 美元。反过来，他们向客户收取每立方英尺 0.50 美元的木箱费用。你被要求编写一个程序，计算 GCI 建造的任何木箱的体积（立方英尺）、成本、客户价格和利润。
