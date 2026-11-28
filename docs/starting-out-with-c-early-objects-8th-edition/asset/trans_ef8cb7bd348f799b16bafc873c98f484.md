

## 程序 5-9（续）

### 程序输出，示例输入以粗体显示

```
Health Club Membership Menu

1. Standard Adult Membership
2. Child Membership
3. Senior Citizen Membership
4. Quit the Program

Enter your choice: 1[Enter]
For how many months? 4[Enter]
The total charges are $480.00

Health Club Membership Menu

1. Standard Adult Membership
2. Child Membership
3. Senior Citizen Membership
4. Quit the Program

Enter your choice: 4[Enter]
```

## 检查点

### 5.4 以下程序段将显示什么？

```
A) int count = 3;
do
    cout << "Hello World\n";
    count--;
while (count < 1);
```

```
B) int val = 5;
do
    cout << val << " ";
while (val >= 5);
```

```
C) int count = 0, number = 0, limit = 4;
do
{
    number += 2;
    count++;
} while (count < limit);
cout << number << " " << count << endl;
```

### 5.5 编写一个带 do-while 循环的程序段，显示用户输入的整数是奇数还是偶数。然后代码应询问用户是否想测试另一个数字。只要用户输入 Y 或 y，循环就应重复。在 do-while 循环的测试表达式中使用逻辑 OR 运算符。

### 5.6 修改你对问题 5.5 的答案，在 do-while 循环的测试表达式中使用 toupper 函数。

## 5.6 for 循环

CONCEPT: for 循环是一种预测试循环，它在单个循环头中合并了循环控制变量的初始化、测试和更新。

![](img/34e6087a6b084e502c9233c5b61bc3ee_292_0.png)

一般来说，循环分为两类：条件循环和计数控制循环。条件循环在特定条件存在时一直执行。例如，输入验证循环在输入值无效时一直执行。编写条件循环时，你无法知道它将迭代多少次。

有时你知道循环必须执行的确切迭代次数。重复特定次数的循环称为计数控制循环。例如，如果循环要求用户输入一年中每个月的销售额，它将迭代十二次。本质上，循环计数到十二，并在每次计数时要求用户输入销售额。计数控制循环必须具备三个要素：

- 1. 必须将计数器变量初始化为起始值。
- 2. 必须通过将计数器变量与最终值进行比较来测试它。当计数器变量达到最终值时，循环终止。
- 3. 必须在每次迭代期间更新计数器变量。这通常通过递增变量来完成。

计数控制循环非常常见，以至于 C++ 提供了一种专门用于它们的循环类型。它称为 for 循环。for 循环专门设计用于初始化、测试和更新计数器变量。for 循环的格式如下。

```
for (initialization; test; update)
{
    statement;
    statement;
    // Place as many statements
    // here as necessary.
}
```

与你使用过的其他循环一样，如果循环体中只有一条语句，可以省略花括号。

for 循环的第一行是循环头。在关键字 for 之后，括号内有三个表达式，用分号分隔。（注意第三个表达式后没有分号。）第一个表达式是初始化表达式。它通常用于将计数器初始化为其起始值。这是循环执行的第一个操作，并且只执行一次。

第二个表达式是测试表达式。它以与 while 和 do-while 循环中的测试表达式相同的方式测试条件，并控制循环的执行。只要此条件为真，for 循环的循环体就会重复。for 循环是预测试循环，因此它在每次迭代之前评估测试表达式。

第三个表达式是更新表达式。它在每次迭代结束时执行。通常，这是一条递增循环计数器变量的语句。

下面是一个简单的 for 循环示例，打印五次“Hello”：

```
for (count = 1; count <= 5; count++)
    cout << "Hello" << endl;
```

在此循环中，初始化表达式是 count = 1，测试表达式是 count <= 5，更新表达式是 count++。循环体有一条语句，即 cout 语句。图 5-5 说明了循环执行期间发生的事件序列。注意，只要测试表达式为真，步骤 2 到 4 就会重复。

### 图 5-5

![](img/34e6087a6b084e502c9233c5b61bc3ee_293_0.png)

图 5-6 以流程图的形式显示了循环的逻辑。

### 图 5-6

![](img/34e6087a6b084e502c9233c5b61bc3ee_293_1.png)

注意计数器变量 count 如何用于控制循环迭代的次数。在循环执行期间，该变量的值从 1 变到 5，当测试表达式 count <= 5 变为假时，循环终止。还要注意，在此示例中，count 变量仅在循环头中使用，以控制循环迭代次数。它不用于任何其他目的。但是，也可以在循环体中使用计数器变量。例如，查看以下代码：

```
for (number = 1; number <= 5; number++)
    cout << number << " ";
```

此循环中的计数器变量是 number。除了控制迭代次数外，它还在循环体中使用。此循环将产生以下输出：

```
1 2 3 4 5
```

如你所见，循环在每次迭代期间显示 number 变量的内容。

程序 5-10 是程序 5-6 的新版本，它使用 for 循环而不是 while 循环来显示数字 1–5 及其平方。

### 程序 5-10

```cpp
// This program uses a for loop to display the numbers 1-5
// and their squares.
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
   int num;

   cout << "Number Square\n";
   cout << "---------------\n";
   for (num = 1; num <= 5; num++)
      cout << setw(4) << num << setw(7) << (num * num) << endl;
   return 0;
}
```

| 数字 | 平方 |
| :--- | :--- |
| 1 | 1 |
| 2 | 4 |
| 3 | 9 |
| 4 | 16 |
| 5 | 25 |

### for 循环是预测试循环

因为 for 循环在执行迭代之前测试其测试表达式，所以可以编写一个永远不会迭代的 for 循环。下面是一个示例：

```cpp
for (count = 11; count <= 10; count++)
   cout << "Hello" << endl;
```

因为变量 count 被初始化为使测试表达式从一开始就为假的值，所以此循环一开始就终止。

### 避免在 for 循环体中修改计数器变量

虽然在循环体内使用计数器变量是可以的（如我们在程序 5-10 中所做的那样），但要小心不要在那里放置修改它的语句。对计数器变量的所有修改都应在更新表达式中进行，该表达式会在每次迭代结束时自动执行。如果循环体中的语句也修改计数器变量，循环可能不会在你预期的时候终止。例如，以下循环在每次迭代中递增 x 两次：

```
for (x = 1; x <= 10; x++)
{
    cout << x << endl;
    x++; // Wrong!
}
```

### 更新表达式的其他形式

在更新表达式中，你不仅限于将循环控制变量递增 1。下面是一个循环，通过向其计数器添加 2 来显示 2 到 100 之间的所有偶数：

```
for (num = 2; num <= 100; num += 2)
    cout << num << endl;
```

下面是一个从 10 倒计时到 0 的循环：

```
for (num = 10; num >= 0; num--)
    cout << num << endl;
```

### 在 for 循环的初始化表达式中定义变量

计数器变量不仅可以在初始化表达式中初始化，还可以在那里定义。以下代码显示了一个示例。这是程序 5-10 中循环的修改版本。

```
for (int num = 1; num <= 5; num++)
    cout << setw(4) << num << setw(7) << (num * num) << endl;
```

在此循环中，num 变量在初始化表达式中既被定义又被初始化。如果计数器变量仅在循环中使用，则将其定义在循环头中被视为良好的编程实践。这使变量的目的更加清晰。

但是，当变量在 for 循环的初始化表达式中定义时，变量的作用域仅限于循环。这意味着你无法在循环外的语句中访问该变量。例如，以下程序段无法编译，因为最后的 cout 语句无法访问变量 count。

```
for (int count = 1; count <= 10; count++)
    cout << count << endl;

cout << "count is now " << count << endl; // ERROR!
```

