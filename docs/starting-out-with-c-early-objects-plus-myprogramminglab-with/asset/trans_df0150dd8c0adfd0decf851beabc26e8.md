

```cpp
int main()
{
    const int PIECES_PER_JAR = 1860;
    int jars, pieces;
    double commission;

    cout << GREETING1;
    cout << GREETING2 << endl;
    cout << QUESTION;
    cin >> jars;

    pieces = jars * PIECES_PER_JAR;
    cout << RESULTS << pieces << endl;
    commission = pieces * COMMISSION_RATE;
    cout << YOUR_COMMISSION << commission << endl;

    return 0;
}
```

3.20 完成以下程序代码段，使其能正确将以英里每小时输入的速度转换为英尺每秒。一英里每小时等于1.467英尺每秒。

```cpp
// Define a named constant called CONVERSION, whose value is 1.467.
double milesPerHour, feetPerSecond;

cout << "This program converts miles per hour to\\n";
cout << "feet per second.\\n";
cout << "Enter a speed in MPH: ";
cin >> milesPerHour;

// Insert a mathematical statement here to
// calculate feet per second and assign the result
// to the feetPerSecond variable.
cout << "That is " << feetPerSecond << " feet per second.\\n";
```

## 3.6 多重赋值与组合赋值

**概念：** 多重赋值是指用一条语句将相同的值赋给多个变量。

C++允许你一次将一个值赋给多个变量。如果程序中有多个变量，例如a、b、c和d，且每个变量都需要赋予相同的值（如12），则可以编写以下语句：
`a = b = c = d = 12;`

值12将被赋给语句中列出的每个变量。之所以有效，是因为赋值操作从右到左执行。首先将12赋给d。然后将d的值（现在是12）赋给c。接着将c的值赋给b，最后将b的值赋给a。

以下是另一个示例。执行该语句后，store1和store2将持有与begInv相同的值。

```
store1 = store2 = begInv;
```

### 组合赋值运算符

程序中经常出现以下形式的赋值语句：

```
number = number + 1;
```

赋值运算符右侧的表达式给出number加1的值。然后将结果赋给number，替换之前存储的值。实际上，这条语句给number加1。同样，以下语句从number中减去5。

```
number = number - 5;
```

如果你以前从未见过这种类型的语句，可能会感到最初的困惑，因为同一个变量名出现在赋值运算符的两侧。表3-8显示了以这种方式编写的其他语句示例。

| 语句 | 作用 | 语句后x的值 |
| :--- | :--- | :--- |
| x = x + 4; | 给x加4 | 10 |
| x = x - 3; | 从x减3 | 3 |
| x = x * 10; | 将x乘以10 | 60 |
| x = x / 2; | 将x除以2 | 3 |
| x = x % 4; | 使x成为x除以4的余数 | 2 |

由于这类操作在编程中非常常见，C++提供了一组专门为此类任务设计的特殊运算符。表3-9显示了组合赋值运算符，也称为复合运算符或算术赋值运算符。

| 运算符 | 示例用法 | 等价于 |
| :--- | :--- | :--- |
| += | x += 5; | x = x + 5; |
| -= | y -= 2; | y = y - 2; |
| *= | z *= 10; | z = z * 10; |
| /= | a /= b; | a = a / b; |
| %= | c %= 3; | c = c % 3; |

如你所见，组合赋值运算符不需要程序员两次键入变量名。此外，它们清楚地表明语句中正在发生什么。

### 程序3-13

程序3-13同时使用了多重赋值语句和组合赋值运算符。

```cpp
// This program tracks the inventory of two widget stores.
// It illustrates the use of multiple and combined assignment.
#include <iostream>
using namespace std;

int main()
{
   int begInv,       // Beginning inventory for both stores
       sold,         // Number of widgets sold
       store1,       // Store 1's inventory
       store2;       // Store 2's inventory

   // Get the beginning inventory for the two stores
   cout << "One week ago, 2 new widget stores opened\n";
   cout << "at the same time with the same beginning inventory.\n";
   cout << "Inventory. What was the beginning inventory? ";
   cin >> begInv;

   // Set each store's inventory
   store1 = store2 = begInv;

   // Get the number of widgets sold at each store
   cout << "How many widgets has store 1 sold? ";
   cin >> sold;
   store1 -= sold;   // Adjust store 1's inventory

   cout << "How many widgets has store 2 sold? ";
   cin >> sold;
   store2 -= sold;   // Adjust store 2's inventory

   // Display each store's current inventory
   cout << "\nThe current inventory of each store:\n";
   cout << "Store 1: " << store1 << endl;
   cout << "Store 2: " << store2 << endl;
   return 0;
}
```

### 程序输出（示例输入以粗体显示）

一周前，2家新的小部件商店同时开业
初始库存相同。初始库存是多少？100[Enter]
商店1卖出了多少个小部件？25[Enter]
商店2卖出了多少个小部件？15[Enter]

每家商店的当前库存：
商店1：75
商店2：85

可以使用组合赋值运算符表达更复杂的语句。以下是一个示例：

```
result *= a + 5;
```

在此语句中，result乘以a + 5的和。请注意，组合赋值运算符的优先级低于常规算术运算符。上述语句等价于

```
result = result * (a + 5);
```

这与以下语句不同：

```
result = result * a + 5;
```

表3-10显示了使用组合赋值运算符的其他示例。

表3-10 使用组合赋值运算符和算术运算符的示例

| 示例用法 | 等价于 |
|---|---|
| x += b + 5; | x = x + (b + 5); |
| y -= a * 2; | y = y - (a * 2); |
| z *= 10 - c; | z = z * (10 - c); |
| a /= b + c; | a = a / (b + c); |
| c %= d - 3; | c = c % (d - 3); |

### 检查点

- 3.21 编写一条多重赋值语句，将0赋给变量total、subtotal、tax和shipping。

- 3.22 使用组合赋值运算符编写语句，执行以下操作：
  - A) 给x加6。
  - B) 从amount减去4。
  - C) 将y乘以4。
  - D) 将total除以27。
  - E) 将x除以7的余数存储在x中。
  - F) 将y * 5加到x。
  - G) 从total减去discount乘以4。
  - H) 将increase乘以salesRep再乘以5。
  - I) 将profit除以shares减去1000。

- 3.23 以下程序段将显示什么？

```
int unis, duo, tres;

unis = duo = tres = 5;
unis += 4;
duo *= 2;
tres -= 4;
unis /= 3;
duo += tres;
cout << unis << endl << duo << endl << tres << endl;
```

## 3.7 格式化输出

**概念：** cout提供在显示数据时对其进行格式化的方式。这会影响数据在屏幕上显示的方式。

相同的数据可以以多种不同的方式打印或显示。例如，以下所有数字的值相同，尽管外观不同：

- 720
- 720.0
- 720.0000000
- 7.2e+2
- +720.0

值的打印方式称为其*格式化*。cout对象具有格式化每种数据类型变量的标准方式。然而，有时你需要更多地控制数据的显示方式。例如，程序3-14显示三行数字，每个数字之间用空格分隔。

```cpp
// This program displays three rows of numbers.
#include <iostream>
using namespace std;

int main()
{
   int num1 = 2897, num2 = 5,    num3 = 837,
       num4 = 34,    num5 = 7,   num6 = 1623,
       num7 = 390,   num8 = 3456, num9 = 12;

   // Display the first row of numbers
   cout << num1 << " " << num2 << " " << num3 << endl;

   // Display the second row of numbers
   cout << num4 << " " << num5 << " " << num6 << endl;

   // Display the third row of numbers
   cout << num7 << " " << num8 << " " << num9 << endl;

   return 0;
}
```

```
程序输出
2897 5 837
34 7 1623
390 3456 12
```

