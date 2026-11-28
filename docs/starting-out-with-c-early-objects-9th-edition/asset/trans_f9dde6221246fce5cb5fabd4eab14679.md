

程序 3-10 用于计算圆的面积，它使用了一个命名常量。该常量在第 9 行定义，在第 19 行使用。

```cpp
// This program calculates the area of a circle. The formula for the
// area of a circle is PI times the radius squared. PI is 3.14159.
#include <iostream>
#include <cmath> // Needed for the pow function
using namespace std;

int main()
{
   const double PI = 3.14159; // PI is a named constant
   double area, radius;

   cout << "This program calculates the area of a circle.\n";

   // Get the radius
   cout << "What is the radius of the circle? ";
   cin >> radius;

   // Compute and display the area
   area = PI * pow(radius, 2);
   cout << "The area is " << area << endl;
   return 0;
}
```

### 程序输出，示例输入以粗体显示
该程序计算圆的面积。
圆的半径是多少？**10.0**[Enter]
面积是 314.159

### 3.17 使用 const 限定符编写语句，为以下字面量创建命名常量：

| 常量值 | 说明 |
| :--- | :--- |
| 2.71828 | 欧拉数（在数学中称为 e） |
| 5.256E5 | 一年中的分钟数 |
| 32.2 | 重力加速度常量（英尺/秒²） |
| 9.8 | 重力加速度常量（米/秒²） |
| 1609 | 一英里中的米数 |

### 3.18 完成以下程序代码段，使其能正确将以英里/小时输入的速度转换为英尺/秒。1 英里/小时等于 1.467 英尺/秒。

```cpp
// Define a named constant called CONVERSION, whose value is 1.467.
double milesPerHour, feetPerSecond;

cout << "This program converts miles per hour to\n";
cout << "feet per second.\n";
cout << "Enter a speed in MPH: ";
cin >> milesPerHour;
// Insert a mathematical statement here to
// calculate feet per second and assign the result
// to the feetPerSecond variable.
cout << "That is " << feetPerSecond << " feet per second.\n";
```

## 多重赋值与复合赋值

**概念：** 多重赋值是指用一条语句将同一个值赋给多个变量。

C++ 允许你一次将一个值赋给多个变量。如果程序中有多个变量，例如 a、b、c 和 d，且每个变量都需要赋予相同的值，例如 12，则可以编写以下语句：

```cpp
a = b = c = d = 12;
```

语句中列出的每个变量都将被赋值为 12。之所以可行，是因为赋值操作从右到左执行。首先将 12 赋给 d。然后将 d 的值（现为 12）赋给 c。接着将 c 的值赋给 b，最后将 b 的值赋给 a。

以下是另一个示例。执行该语句后，store1 和 store2 将保存与 begInv 相同的值。

```cpp
store1 = store2 = begInv;
```

## 复合赋值运算符

程序中经常出现以下形式的赋值语句：

```cpp
number = number + 1;
```

赋值运算符右侧的表达式给出 number 加 1 的值。然后将结果赋给 number，替换之前存储的值。实际上，这条语句给 number 加 1。同样，以下语句给 number 减 5。

```cpp
number = number - 5;
```

如果你以前从未见过这种类型的语句，可能会产生一些初步的困惑，因为同一个变量名出现在赋值运算符的两侧。表 3-8 显示了以这种方式编写的其他语句示例。

### 表 3-8 改变变量值的赋值语句（假设 x = 6）

| 语句 | 作用 | 语句执行后 x 的值 |
| :--- | :--- | :--- |
| x = x + 4; | 给 x 加 4 | 10 |
| x = x - 3; | 给 x 减 3 | 3 |
| x = x * 10; | 将 x 乘以 10 | 60 |
| x = x / 2; | 将 x 除以 2 | 3 |
| x = x % 4 | 使 x 成为 x / 4 的余数 | 2 |

由于这类操作在编程中非常常见，C++ 提供了一组专门为此设计的特殊运算符。表 3-9 显示了复合赋值运算符，也称为复合运算符或算术赋值运算符。

### 表 3-9 复合赋值运算符

| 运算符 | 示例用法 | 等价于 |
| :--- | :--- | :--- |
| += | x += 5; | x = x + 5; |
| -= | y -= 2; | y = y - 2; |
| *= | z *= 10; | z = z * 10; |
| /= | a /= b; | a = a / b; |
| %= | c %= 3; | c = c % 3; |

可以看出，复合赋值运算符不要求程序员输入两次变量名。

程序 3-11 同时使用了多重赋值语句和复合赋值运算符。

### 程序 3-11

```cpp
// This program tracks the inventory of two widget stores.
// It illustrates the use of multiple and combined assignment.
#include <iostream>
using namespace std;

int main()
{
   int begInv,   // Beginning inventory for both stores
       sold,     // Number of widgets sold
       store1,   // Store 1's inventory
       store2;   // Store 2's inventory

   // Get the beginning inventory for the two stores
   cout << "One week ago, 2 new widget stores opened\n";
   cout << "at the same time with the same beginning\n";
   cout << "inventory. What was the beginning inventory? ";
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

### 程序输出，示例输入以粗体显示
一周前，2 家新的小部件商店同时开业，初始库存相同。初始库存是多少？100[Enter]
商店 1 卖出了多少个小部件？25[Enter]
商店 2 卖出了多少个小部件？15[Enter]
每家商店的当前库存：
商店 1：75
商店 2：85

更复杂的语句可以使用复合赋值运算符来表达。以下是一个示例：
result *= a + 5;
在这条语句中，result 乘以 a + 5 的和。请注意，复合赋值运算符的优先级低于常规算术运算符，因此上述语句等价于
result = result * (a + 5);

### 表 3-10 使用复合赋值运算符和算术运算符的示例

| 示例用法 | 等价于 |
| :--- | :--- |
| x += b + 5; | x = x + (b + 5); |
| y -= a * 2; | y = y - (a * 2); |
| z *= 10 - c; | z = z * (10 - c); |
| a /= b + c; | a = a / (b + c); |
| c %= d - 3; | c = c % (d - 3); |

## 检查点

### 3.19 编写一条多重赋值语句，将 0 赋给变量 total1、subtotal、tax 和 shipping。

### 3.20 使用复合赋值运算符编写语句，执行以下操作：

- A) 给 x 加 6。
- B) 从 amount 中减去 4。
- C) 将 y 乘以 4。
- D) 将 total1 除以 27。
- E) 将 x 除以 7 的余数存储在 x 中。
- F) 将 y * 5 加到 x 中。
- G) 从 total1 中减去 discount 的 4 倍。
- H) 将 increase 乘以 salesRep 的 5 倍。
- I) 将 profit 除以 shares 减去 1000。

### 3.21 以下程序段将显示什么？

```cpp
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

**概念：** cout 提供了在显示数据时对其进行格式化的方式。这会影响数据在屏幕上显示的方式。

相同的数据可以以多种不同的方式打印或显示。例如，以下所有数字的值相同，尽管外观不同：

- 720
- 720.0
- 720.00000000
- 7.2e+2
- +720.0

值的打印方式称为其格式。cout 对象具有格式化每种数据类型变量的标准方式。然而，有时你需要更多地控制数据的显示方式。例如，程序 3-12 显示三行数字，每个数字之间用空格分隔。

### 程序 3-12

```cpp
// This program displays three rows of numbers.
#include <iostream>

using namespace std;

int main()
{
   int num1 = 2897, num2 = 5,      num3 = 837,
       num4 = 34,   num5 = 7,      num6 = 1623,
       num7 = 390, num8 = 3456, num9 = 12;

   // Display the first row of numbers
   cout << num1 << " " << num2 << " " << num3 << endl;

   // Display the second row of numbers
   cout << num4 << " " << num5 << " " << num6 << endl;

   // Display the third row of numbers
   cout << num7 << " " << num8 << " " << num9 << endl;

   return 0;
}
```

### 程序输出

```
2897 5 837
34 7 1623
390 3456 12
```

