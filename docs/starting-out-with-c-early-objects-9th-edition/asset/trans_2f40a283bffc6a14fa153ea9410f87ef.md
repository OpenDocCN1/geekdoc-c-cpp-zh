

传递给 toupper 的值不必是字符常量。它也可以是字符变量，如下所示：

```
char letter1 = 'b';
char letter2 = toupper(letter1); // Now letter2's value is 'B'
```

toupper 函数在用于 do-while 循环的测试表达式时尤其有用。它可以测试存储用户输入的变量，以查看当询问循环是否应再次迭代时，用户是否输入了 'Y' 或 'y'。以下两个 do-while 测试在逻辑上是等价的：

```
while (again == 'Y' || again == 'y');
while (toupper(again) == 'Y');
```

重要的是要理解，这个最后的测试表达式不会改变 again 变量中存储的值。相反，它将 toupper 返回的值与字符常量进行比较。要实际更改 again 中存储的值，必须将函数返回的值赋给它，如下所示：

```
again = toupper(again);
```

C++ 提供了一个类似的函数，用于将大写字母转换为其小写等效字母。该函数名为 tolower（发音为“to lower”）。以下是其用法的两个示例：

```
while (tolower(again) == 'y');
again = tolower(again);
```

> 注意：要使用 toupper 和 tolower，必须在程序中包含 cctype 文件。可以使用以下语句包含它：
> #include <cctype>

## 将 do-while 与菜单一起使用

do-while 循环是重复菜单的不错选择。回顾显示健身俱乐部套餐菜单的程序 4-27。程序 5-11 是该程序的修改版，它使用 do-while 循环重复程序，直到用户从菜单中选择第 4 项。

## 程序 5-11

```
// This menu-driven Health Club membership program carries out the
// appropriate actions based on the menu choice entered. A do-while loop
// allows the program to repeat until the user selects menu choice 4.
#include <iostream>
#include <iomanip>
using namespace std;
```

## 程序 5-11（续）

```cpp
int main()
{
    // Constants for membership rates
    const double ADULT_RATE = 120.0;
    const double CHILD_RATE = 60.0;
    const double SENIOR_RATE = 100.0;

    int choice;       // Menu choice
    int months;       // Number of months
    double charges;   // Monthly charges

    do
    { // Display the menu and get the user's choice
        cout << "\n Health Club Membership Menu\n\n";
        cout << "1. Standard Adult Membership\n";
        cout << "2. Child Membership\n";
        cout << "3. Senior Citizen Membership\n";
        cout << "4. Quit the Program\n\n";
        cout << "Enter your choice: ";
        cin >> choice;

        // Validate the menu selection
        while ((choice < 1) || (choice > 4))
        {
            cout << "Please enter 1, 2, 3, or 4: ";
            cin >> choice;
        }

        // Process the user's choice
        if (choice != 4)
        {
            cout << "For how many months? ";
            cin >> months;

            // Compute charges based on user input
            switch (choice)
            {
                case 1: charges = months * ADULT_RATE;
                    break;
                case 2: charges = months * CHILD_RATE;
                    break;
                case 3: charges = months * SENIOR_RATE;
            }

            // Display the monthly charges
            cout << fixed << showpoint << setprecision(2);
            cout << "The total charges are $" << charges << endl;
        }
    } while (choice != 4); // Loop again if the user did not
    // select choice 4 to quit

    return 0;
}
```

## 程序 5-11（续）

## 带有示例输入的程序输出（示例输入以粗体显示）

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

- 5.7 以下程序段将显示什么？

- A) int count = 3;
   do
     cout << "Hello World\n";
     count--;
   while (count < 1);

- B) int val = 5;
   do
     cout << val << " ";
   while (val >= 5);

- C) int count = 0, number = 0, limit = 4;
   do
   {
     number += 2;
     count++;
   } while (count < limit);
   cout << number << " " << count << endl;

- 5.8 编写一个带有 do-while 循环的程序段，用于显示用户输入的整数是奇数还是偶数。然后代码应询问用户是否要测试另一个数字。只要用户输入 'Y' 或 'y'，循环就应重复。在 do-while 循环的测试表达式中使用逻辑 OR 运算符。

- 5.9 修改你对第 5.8 题的答案，在 do-while 循环的测试表达式中使用 toupper 函数。

## 5.8 for 循环

**概念：** for 循环是一种预测试循环，它在单个循环头中组合了循环控制变量的初始化、测试和更新。

![](img/b0fd593dc94af7459b788a558d2ae110_305_0.png)

一般来说，循环分为两类：条件循环和计数控制循环。*条件循环* 只要特定条件存在就会执行。例如，输入验证循环会一直执行，只要输入值无效。编写条件循环时，你无法知道它将迭代多少次。

有时，你确切知道循环必须执行的迭代次数。重复特定次数的循环称为 *计数控制循环*。例如，如果一个循环要求用户输入一年中每个月的销售额，它将迭代十二次。本质上，循环计数到十二，每次计数时都要求用户输入一个销售额。计数控制循环必须具备三个要素：

- 1. 它必须将计数器变量初始化为起始值。
- 2. 它必须通过将计数器变量与最终值进行比较来测试该变量。当计数器变量达到其最终值时，循环终止。
- 3. 它必须在每次迭代期间更新计数器变量。这通常通过递增变量来完成。

你已经了解如何使用 `while` 循环创建计数控制循环。然而，计数控制循环非常常见，因此 C++ 提供了另一种特别适合它们的循环类型。它称为 for 循环。for 循环专门用于初始化、测试和更新计数器变量。以下是 for 循环的格式。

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

for 循环的第一行是 *循环头*。在关键字 `for` 之后，括号内有三个表达式，用分号分隔。（注意第三个表达式后没有分号。）第一个表达式是 *初始化表达式*。它通常用于将计数器初始化为其起始值。这是循环执行的第一个操作，并且只执行一次。

第二个表达式是 *测试表达式*。它以与 `while` 和 `do-while` 循环中的测试表达式相同的方式测试条件，并控制循环的执行。只要此条件为真，for 循环的主体就会重复。与 `while` 循环一样，for 循环是一种预测试循环，因此它在每次迭代之前都会计算测试表达式。

第三个表达式是更新表达式。它在每次迭代结束时执行，在再次测试测试表达式之前。通常，这是一条递增循环计数器变量的语句。

以下是一个简单的 for 循环示例，它打印五次“Hello”：

```
for (count = 1; count <= 5; count++)
cout << "Hello" << endl;
```

在这个循环中，初始化表达式是 count = 1，测试表达式是 count <= 5，更新表达式是 count++。循环体有一条语句，即 cout 语句。图 5-6 说明了循环执行期间发生的事件序列。注意，只要测试表达式为真，步骤 2 到 4 就会重复。

### 图 5-6

![](img/b0fd593dc94af7459b788a558d2ae110_306_0.png)

图 5-7 以流程图的形式显示了循环的逻辑。

### 图 5-7

![](img/b0fd593dc94af7459b788a558d2ae110_306_1.png)

