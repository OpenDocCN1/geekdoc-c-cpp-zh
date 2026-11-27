

#include <iostream>
using namespace std;

#define GREETING1 "This program calculates the number *"
#define GREETING2 "of candy pieces sold."
#define GREETING3 "How many pieces of candy have you sold? "
#define RESULTS "The number of candy pieces sold: "
#define TOTAL_COMMISSION "Candy pieces you get for commission: "
#define COMMISSION_RATE .20

int main()
{
    int jars, PIECES_PER_JAR = 1800;
    int candy, pieces;
    double commission;

    cout << GREETING1;
    cout << GREETING2 << endl;
    cout << GREETING3;
    cin >> jars;

    pieces = jars * PIECES_PER_JAR;
    candy = pieces;
    commission = pieces * COMMISSION_RATE;
    cout << TOTAL_COMMISSION << commission << endl;

    return 0;
}

3.20 完成以下程序骨架，使其能正确将输入的英里/小时转换为英尺/秒。1英里/小时等于1.467英尺/秒。

```
#include <iostream>
using namespace std;

int main()
{
    // define a named constant called CONVERSION
    // with the value 1.467
    double milesPerHour, feetPerSecond;
    cout << "This program converts miles per hour to";
    cout << " feet per second.\n";
    cout << "Enter a speed in MPH: ";
    cin >> milesPerHour;
    // Insert a mathematical statement here to
    // convert miles per hour into feet per second
    // and store the result in the variable
    // feetPerSecond
    cout << "That is " << feetPerSecond << " feet per second.\n";
    return 0;
}
```

## 3.7 多重赋值与复合赋值

概念：多重赋值是指用一条语句将同一个值赋给多个变量。

C++允许你一次将一个值赋给多个变量。如果程序中有多个变量，例如a、b、c和d，并且每个变量都需要赋一个值，例如12，则可以构造以下语句：

```
a = b = c = d = 12;
```

值12将被赋给语句中列出的每个变量。之所以有效，是因为赋值操作从右到左执行。首先将12赋给d。然后将d的值（现在是12）赋给c。接着将c的值赋给b，最后将b的值赋给a。

程序3-13使用以下多重赋值语句将用户输入的值存储到两个不同的变量中：

```
total = another = getNum();
```

### 复合赋值运算符

程序中经常会有以下形式的赋值语句：

```
number = number + 1;
```

![](img/c9f24889fd2f47832bbfd58a740f2229_212_0.png)

赋值运算符右侧的表达式给出number加1的值。然后将结果赋给x，替换之前存储在那里的值。实际上，这条语句给x加1——以类似方式给x减5。以下语句给x减5：

```
x = x - 5;
```

如果你以前从未见过这种类型的语句，可能会一开始感到困惑，因为同一个变量出现在赋值运算符的两侧。表3-8显示了以这种方式编写的其他语句示例。

### 表3-8 改变变量值的赋值语句（假设x = 6）

| 语句 | 作用 | 语句后x的值 |
| :--- | :--- | :--- |
| x = x + 4; | 给x加4 | 10 |
| x = x - 3; | 给x减3 | 3 |
| x = x * 10; | 将x乘以10 | 60 |
| x = x / 2; | 将x除以2 | 3 |
| x = x % 4; | 使x成为x / 4的余数 | 2 |

由于这类操作在编程中非常常见，C++提供了一组专门为此类任务设计的特殊运算符。表3-9显示了复合赋值运算符，也称为复合赋值运算符或算术赋值运算符。

### 表3-9 复合赋值运算符

| 运算符 | 等效用法 | 等效于 |
| :--- | :--- | :--- |
| += | a += 5 | a = a + 5 |
| -= | y -= 21 | y = y - 21 |
| *= | x *= 10 | x = x * 10 |
| /= | a /= b | a = a / b |
| %= | a %= 3 | a = a % 3 |

如你所见，复合赋值运算符不需要程序两次键入变量名。此外，它们清楚地表明语句中发生了什么。程序3-13展示了复合赋值运算符。

### 程序3-13

```cpp
// This program tracks the inventory of two widgets stores.
// It illustrates the use of multiple and combined assignment.
#include <iostream>
using namespace std;
int main()
{
  int begInv, // Beginning inventory for both stores
      store1, // Number of widgets at store 1
      store2; // Store 2's inventory
// Get the beginning inventory
cout << "Enter the beginning inventory: "; // Get the beginning inventory
cin >> begInv; // Get the beginning inventory
// Store the beginning inventory in both
store1 = store2 = begInv; // Store the beginning inventory
// Store each store's inventory
store1 = store2 = begInv;
}
```

```
22   # Get the number of widgets sold at each store
23   num1 = int(input('How many widgets has store 1 sold? '))
24   num2 = int(input('How many widgets has store 2 sold? '))
25   num3 = int(input('How many widgets has store 3 sold? '))
26   # Adjust store 1's inventory
27   store1 -= num1
28   # Adjust store 2's inventory
29   store2 -= num2
30   # Adjust store 3's inventory
31   store3 -= num3
32   # Display each store's current inventory
33   print('Store 1:', store1)
34   print('Store 2:', store2)
35   print('Store 3:', store3)
36   return 0
```

程序输出（示例输入以粗体显示）
商店1卖出了多少个小部件？100[Enter]
商店2卖出了多少个小部件？25[Enter]
商店3卖出了多少个小部件？30[Enter]
商店1 15
商店2 75
商店3 95

更复杂的语句可以使用复合赋值运算符来表达。以下是一个示例：

```
result = a + b
```

在此语句中，`result`被`a` + `b`的和相乘。请注意，复合赋值运算符的优先级低于常规算术运算符。上述语句等同于

```
result = result * (a + b);
```

这与以下语句不同：

```
result = result * a + b;
```

### 表3-10 使用复合赋值运算符和算术运算符的示例

| 示例用法 | 等效于 |
|---|---|
| `a += b + 5;` | `a = a + (b + 5);` |
| `y -= x - 2;` | `y = y - (x - 2);` |
| `z *= 10 - z;` | `z = z * (10 - z);` |
| `a /= b % 2;` | `a = a / (b % 2);` |
| `c %= b - 5;` | `c = c % (b - 5);` |

### 检查点

3.21 编写一个多重赋值语句，将0赋给变量total、subtotal、tax和shipping。

3.22 使用复合赋值运算符编写语句以执行以下操作：

- A) 给x加4。
- B) 从amount中减去4。
- C) 将y乘以4。
- D) 将total除以27。
- E) 将x除以7的余数存储在x中。
- F) 将y * 5加到x中。
- G) 从total中减去discount乘以4。
- H) 将increase乘以salesTax再乘以5。
- I) 将profit除以shares减去1000。

3.23 以下程序将显示什么？

```
#include <iostream>
using namespace std;

int main()
{
   int num1 = 10, num2 = 20;
   cout << "num1 = " << num1 << endl;
   cout << "num2 = " << num2 << endl;
   cout << "num1 + num2 = " << num1 + num2 << endl;
   return 0;
}
```

## 3.8 格式化输出

概念：cout提供在显示数据时对其进行格式化的方式。这会影响数据在屏幕上显示的方式。

相同的数据可以以多种不同的方式打印或显示。例如，以下所有数字的值相同，尽管外观不同：

- 100.0
- 100.00
- 100.000000
- 7.2e1
- 100.0

值的打印方式称为其格式化。cout对象具有格式化每种数据类型数字的标准方式。然而，有时你需要控制数据的显示方式。例如，程序3-14显示三行数字，每个数字之间用空格分隔。

