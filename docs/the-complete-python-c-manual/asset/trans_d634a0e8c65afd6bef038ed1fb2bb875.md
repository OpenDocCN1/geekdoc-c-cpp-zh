

## 循环与决策

![](img/b81521b57a17d06e8550659ac0dc5b51_123_0.png)

循环与重复是任何编程语言中最重要的因素之一。合理使用循环可以创建出完全按照你意图运行、且无故障或错误地交付预期结果的程序。

如果代码中没有循环和决策事件，你的程序将永远无法为用户提供任何选择。正是这种对“选择”的理解，提升了你作为程序员的技能，并能编写出更好的代码。

| 页码 | 主题 |
| --- | --- |
| 126 | While 循环 |
| 128 | For 循环 |
| 130 | Do... While 循环 |
| 132 | If 语句 |
| 134 | If... Else 语句 |

## While 循环

While 循环的功能是在某个条件保持为真时，重复执行一条语句或一组语句。当 While 循环开始时，它会先测试循环条件及其中的语句，然后再执行循环的其余部分。

### 真或假？

While 循环是 C++ 代码循环中最常见的形式之一。只要条件为真，它们就会反复运行循环内的代码。一旦条件为假，代码将正常继续执行。

### 步骤 1

清除目前为止所做的内容，创建一个新的 C++ 文件。目前不需要任何额外的头文件，因此按常规添加标准头文件：

```
#include <iostream>
using namespace std;
int main ()
{
}
```

![](img/b81521b57a17d06e8550659ac0dc5b51_125_0.png)

### 步骤 2

创建一个简单的 While 循环。输入以下代码，构建并运行（我们在屏幕截图中添加了注释）：

```
{
int num = 1;
while (num < 30 )
{
cout << "Number: " << num << endl;
num = num + 1;
}
return 0;
}
```

![](img/b81521b57a17d06e8550659ac0dc5b51_125_1.png)

### 步骤 3

首先你需要创建一个条件，因此使用名为 num 的变量并将其值设为 1。现在创建 While 循环，声明只要 num 小于 30，循环就为真。在循环内，num 的值会被显示并加 1，直到大于 30。

![](img/b81521b57a17d06e8550659ac0dc5b51_125_2.png)

### 步骤 4

这里我们引入了一些新元素。首先是 While 循环的开括号和闭括号。这是因为我们的循环是一个复合语句，即一组语句；还要注意，While 语句后面没有分号。你现在还有 return 0，这是结束代码的一种简洁且推荐的方式。

![](img/b81521b57a17d06e8550659ac0dc5b51_125_3.png)

### 步骤 5

如果你不需要看到 num 不断增加的值，可以省略复合 While 语句，而是直接让 num 自身递增直到达到 30，然后再显示该值：

```
{
int num = 1;
while (num < 30 )
num++;
cout << "Number: " << num << endl;
return 0;
}
```

### 步骤 6

请务必记住，不要在 While 语句末尾添加分号。为什么呢？正如你所知，分号代表 C++ 代码行的结束。如果你在 While 语句末尾放置一个分号，你的循环将永远卡住，直到你关闭程序。

![](img/b81521b57a17d06e8550659ac0dc5b51_126_0.png)

### 步骤 9

你可以进一步扩展代码，使诗中的每个词每秒出现一次。为此，你需要引入一个新库 <windows.h>。这是一个仅适用于 Windows 的库，在其中你可以使用 Sleep() 函数：

```
#include <iostream>
#include <fstream>
#include <windows.h>
using namespace std;

int main ()
{
    string word;
    ifstream newfile ("C:\\users\\david\\Documents\\Cimmeria.txt");
    cout << "Cimmeria, by Robert E Howard: \n" << endl;
    while (newfile >> word)
    {
        cout << word << endl;
        Sleep(1000);
    }
    return 0;
}
```

### 步骤 7

在我们的示例中，如果执行代码语句，num 的值将为 1，由 int 语句设置。当代码遇到 While 语句时，它读取：只要 1 小于 30 这个条件为真，就循环。分号结束了这一行，因此循环重复；但它永远不会给 num 加 1，因为它不会继续执行复合语句。

![](img/b81521b57a17d06e8550659ac0dc5b51_126_1.png)

### 步骤 8

你可以操纵 While 语句，根据循环内的代码显示不同的结果。例如，要逐词读取诗歌《Cimmeria》，你将输入：

```
#include <iostream>
#include <fstream>
using namespace std;

int main ()
{
    string word;
    ifstream newfile ("C:\\users\\david\\Documents\\Cimmeria.txt");
    cout << "Cimmeria, by Robert E Howard: \n" << endl;
    while (newfile >> word)
    {
        cout << word << endl;
    }
    return 0;
}
```

### 步骤 10

Sleep() 以毫秒为单位工作，因此 Sleep(1000) 是一秒，Sleep(10000) 是十秒，以此类推。将睡眠函数（及其所需的头文件）与 While 循环相结合，使你能够编写一些有趣的倒计时代码。

```
#include <iostream>
#include <windows.h>
using namespace std;

int main ()
{
    int a = 10;
    while (a != 0)
    {
        cout << a << endl;
        a = a - 1;
        Sleep(1000);
    }
    cout << "\nBlast Off!" << endl;
    return 0;
}
```

## For 循环

在某些方面，For 循环的工作方式与 While 循环非常相似，尽管其结构不同。For 循环分为三个阶段：初始化器、条件和增量步骤。一旦设置完成，循环就会重复自身，直到条件变为假。

### 循环循环

For 循环的初始化阶段只执行一次，这设置了循环的起始引用点。循环会计算条件以判断其为真还是假，然后执行增量。随后，循环重复第二和第三阶段。

### 步骤 1

创建一个新的 C++ 文件，包含标准头文件：

```cpp
#include <iostream>
using namespace std;
int main ()
{
}
```

![](img/b81521b57a17d06e8550659ac0dc5b51_127_0.png)

### 步骤 2

从简单开始，创建一个从 1 计数到 30 的 For 循环，并在每次递增时将值显示到屏幕上：

```cpp
{
//For Loop Begins
for (int num = 1; num < 30; num = num + 1)
{
cout << "Number: " << num << endl;
}
return 0;
}
```

### 步骤 3

了解 For 循环的过程，首先创建一个名为 num 的整数并将其值设为 1。接下来，设置条件，在此例中为 num 小于 30。最后一个阶段是创建增量；在这里，即 num 的值加 1。

![](img/b81521b57a17d06e8550659ac0dc5b51_127_1.png)

### 步骤 4

循环之后，你在花括号（大括号）中创建了一个复合语句，用于显示整数 num 的当前值。每次 For 循环重复自身（即循环的第二和第三阶段）时，它都会加 1，直到条件 <30 为假。随后循环结束，代码继续，并以 return 0 简洁地结束。

![](img/b81521b57a17d06e8550659ac0dc5b51_127_2.png)

### 步骤 5

在 C++ 中，For 循环是一个相当整洁的包，全部包含在其自身的括号中，而循环外的其他元素则显示在下方。如果你想创建一个 10 秒倒计时，可以使用：

```cpp
#include <iostream>
#include <windows.h>
using namespace std;
int main ()
{
//For Loop Begins
for (int a = 10; a != 0; a = a - 1)
{
cout << a << endl;
Sleep(1000);
}
cout << "\nBlast Off!" << endl;
return 0;
}
```

### 步骤 6

使用倒计时代码时，不要忘记包含 windows.h 库，以便可以使用 Sleep 命令。构建并运行代码；在命令控制台中，你可以看到数字 10 到 1 每秒递减一次，直到达到零并出现“起飞！”。

![](img/b81521b57a17d06e8550659ac0dc5b51_128_0.png)

### 步骤 9

以下是一个 For 循环示例，用于显示用户输入数字的乘法表。对学生很有用：

```cpp
{
    int n;
    cout << "Enter a number to view its times table: ";
    cin >> n;
    for (int i = 1; i <= 12; ++i) {
        cout << n << " x " << i << " = " << n * i << endl;
    }
    return 0;
}
```

![](img/b81521b57a17d06e8550659ac0dc5b51_128_1.png)

### 步骤 7

当然，你可以在 For 循环中包含更多内容，包括一些用户输入：

```cpp
int i, n, fact = 1;
cout << "Enter a whole number: ";
cin >> n;
for (i = 1; i <= n; ++i) {
    fact *= i;
}
cout << "\nFactorial of " << n << " = " << fact << endl;
return 0;
}
```

![](img/b81521b57a17d06e8550659ac0dc5b51_128_2.png)

### 步骤 10

整数 i 的值可以从 12 扩展到你想要的任何数字，在此过程中显示一个非常大的乘法表（或一个小的乘法表）。当然，For 循环中的数据类型不必是整数；只要有效，就可以工作。

```cpp
for (float i = 0.00; i < 1.00; i += 0.01) {
    cout << i << endl;
}
return 0;
}
```

![](img/b81521b57a17d06e8550659ac0dc5b51_128_3.png)

### 步骤 8

步骤 7 中的代码，在构建并运行后，会要求输入一个数字，然后通过 For 循环显示该数字的阶乘。用户的数字存储在整数 n 中，随后是整数 i，用于检查条件是否为真或假，每次加 1 并将其与用户的数字 n 进行比较。

![](img/b81521b57a17d06e8550659ac0dc5b51_128_4.png)

