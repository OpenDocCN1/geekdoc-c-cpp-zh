

![](img/2ce6f85dcc7178c5bc64eefc344b248b_105_0.png)

图 15.1：NetBeans 开发环境中的语法错误

## 15.2 逻辑错误

逻辑错误往往比较隐蔽，并且发生在代码编译之后。然而，当代码执行时，结果却是错误的。当 +、-、* 和 / 等算术运算符被混用时，就可能发生这种情况。另一个常见问题是括号位置放错，因为放错位置的括号会在复杂表达式中引发问题。

## 15.3 无限循环

另一种特定的逻辑错误是无限循环。无限循环是一种常见错误，会导致程序一遍又一遍地重复执行同一段代码。

要发生无限循环，while、for 或 do-while 循环的条件表达式会一直为真。导致这种情况的方式有很多，例如误用 = 而不是 == 来比较两个数字，或者使用错误的运算符，比如在 < 的位置上使用了 >。

![](img/2ce6f85dcc7178c5bc64eefc344b248b_106_0.png)

图 15.2：NetBeans 开发环境中的无限循环

## 15.4 复习题

- 1. 考虑以下函数：

```cpp
double average (double s1, double s2, double s3, s4);
{
    retun s1+s2+s3+s4/4
}
```

- (a) 找出该函数中的语法错误。
- (b) 该函数中存在一个逻辑错误。它是什么？它如何影响代码的输出？

- 2. 下面的程序可以编译，但没有得到程序员想要的结果。为什么？

```cpp
int main()
{
    int shots, goals, saves;
    double save_perce;
    char cont;

    cout.unsetf(ios::fixed);
    cout.unsetf(ios::showpoint);
    cout << "Enter the number of shots on goal:\t";
    cin >> shots;
    cout << "Enter the number of goals scored:\t";
    cin >> goals;
    cout << endl;

    saves = shots - goals;
    // Hockey shows save % as decimal to three places
    save_perce = (saves / shots);
    cout << "if there were " << shots << " shots and "
         << goals << " goals, "
         << "then the goalie's save percentage was ";

    cout.setf(ios::fixed);
    cout.setf(ios::showpoint);
    cout.precision(3);

    cout << save_perce << endl << endl;
    return 0;
}
```

## 15.5 复习答案

- 1. (a) retun 应为 return。函数头末尾多了一个分号，而 return 语句后少了一个分号。
- (b) 加法周围没有括号，因此 s4 会先除以 4，然后加到 s1 + s2 + s3 上，而不是先把四个变量相加，再将总和除以 4。

- 2. 删除未使用的变量 cont 以及 cout.unsetf 行。因为 shots 和 goals 都是整数，程序会按照寻找 int 结果的方式执行数学运算，并且不存储小数部分，即使它把结果存储在一个 double 中。将 shots、goals 和 saves 的类型改为 double，程序就会按预期工作。

## 第 16 章

### 预处理器

预处理指令是在代码开始编译之前执行的代码行。这些指令就像在开始一个项目之前把所有人召集到一个房间里，或者在赛跑之前做热身。最常用的预处理指令之一是 #include。

当我们想在代码中包含系统库或其他文件时，我们使用关键字 #include，后面跟上库名或文件名。我们分别用尖括号和引号来区分包含库和包含文件。例如，当我们想使用 cout 或 cin 这样的对象时，我们需要像这样包含 iostream 库：

```cpp
#include <iostream>
```

如果我们想包含一个文件，例如名为 myFile.h 的文件，我们可以写：

```cpp
#include "myFile.h"
```

然而，当我们包含文件时，这些文件必须与出现 #include 的文件位于同一目录中。我们在第 23 章中讨论标准模板库，并在表 16.1 中给出其他库的一个简短示例。

| 库 | 提供 | 一些常见用途 |
| --- | --- | --- |
| <iomanip> | 输入/输出操作 | setiosflags(), setfill(), setprecision() |
| <ctime> | 时间相关函数 | clock(), time() |
| <string> | string 类 | 参见第 11 章 |
| <fstream> | 文件输入和输出流 | 参见第 18 章 |

表 16.1：一些有用的库及其提供内容的示例

### 16.1 复习题

- 1. 以下哪些展示了 `#include` 语句的正确语法？（注意：其中一些可能在语法上是正确的，但不会做你期望的事情！）
  - (a) `#include <aFile.txt>`
  - (b) `#include <iostream>;`
  - (c) `include <iostream>`
  - (d) `#include myFile.txt;`
  - (e) `#include "MyFile.txt"`
  - (f) `#include <cmath>;`
  - (g) `include <cmath>`
  - (h) `include "cmath"`
  - (i) `#include <cmath>`
  - (j) `#include <iostream>;`
  - (k) `#include <iostream>`

- 2. 识别以下代码中的预处理语句：

```cpp
#include <cstdlib>
#include <iostream>
using namespace std;
int main(int argc, char *argv[])
{
    cout << "Included!" << endl;
    return 0;
}
```

- 3. 使用 cout 对象需要哪个库？
- 4. using namespace std; 是预处理指令吗？
- 5. 如果你想能够使用 pow() 函数，你需要哪个库？

### 16.2 复习答案

- 1. a、e、i 和 k。
- 2. 前两行是预处理指令。
- 3. iostream 库。
- 4. 不是。
- 5. cmath 库。

## 第 17 章

### 高级算术

C++ 中的高级算术包括不使用 <cmath> 库就无法在代码中使用的数学运算。这是超出基本运算的数学：加法 (+)、减法 (-)、乘法 (*) 和除法 (/)。正如我们之前所见，一些简单的算术可能如下所示：

```cpp
int x;
x = 1;
x += 5;
```

变量 x 被声明为整数。下一行将其设置为 1。+= 运算符将 5 加到 x 上，使 x 包含 6。执行这样的简单操作不需要任何特殊库或不寻常的命令。任何编译器看到一行代码中的 +、-、* 或 /，都能确切知道程序员期望发生什么。不过，有些数学运算需要一点额外帮助。在这种情况下，帮助就是 <cmath> 库。

<cmath> 是用于三角函数、双曲函数、指数函数、对数函数、舍入函数和绝对值函数所需的库。<cmath> 库旨在让你的生活更简单，并让 C++ 中的复杂数学更容易。在代码中使用 <cmath> 库就像在源代码文件顶部与其他库一起包含它一样简单。例如：

```cpp
#include <iostream>
#include <cmath>
```

包含 <cmath> 库之后，你可以在代码中使用某些数学函数，例如 pow(x, y)，它将参数 x 提升到参数 y 的幂，以及 sqrt(z)，它返回 z 的平方根。在你最初的几个 C++ 程序中，你可能不会使用 <cmath> 库中包含的更高级的数学函数，但有关 <cmath> 提供的函数的完整列表，请参阅本章末尾的“延伸阅读”。

### 17.1 示例

### 17.1.1 pow()

当你想将一个值或变量提升到某个幂时，调用的就是 pow 函数。看看下面的代码，我们将逐行分解。

```cpp
int x, y;
x = 4;
y = pow(x + 1, 3) + 6;
```

首先，我们声明两个变量：x 和 y。之后我们将 x 设置为 4。现在我们来到一段更有趣的代码。我们要求编译器将 x 加 1 的值提升到 3 的幂，加上 6，然后将结果放入 y。要使用 pow 函数，你必须理解它的语法。以下是分解：

```
pow( starting value , power being raised )
```

在 pow(x + 1, 3) + 6 中，我们将起始值 x + 1 提升到 3 的幂。在应用 3 的幂之前，1 被加到 x 上。在这种情况下，就是简单的 4+1 运算，得到 5。得到 5 后，我们将其提升到 3 次方，得到值 125。达到值 125 后，我们就完成了 pow 函数，并恢复使用普通运算符，将 6 加到 125 上，得到最终值 131。

毫无疑问，pow 函数还有更复杂的用法，例如在同一个代码行中多次使用 pow。你可能会在计算使用勾股定理求三角形一边长度的代码中使用多个 pow 运算。看看下面的代码，看看你是否能弄清楚输出值会是多少：

```cpp
int x, y, z;
x = 3;
y = x + 1;
z = pow(x, 2) + pow(y, 2);
cout << z;
```

如果你得到 25，那么你就答对了！在初始化变量 x 和 y 并设置它们的值（x 为 3，y 为 x+1）之后，我们将每个值提升到

