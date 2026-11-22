

## 专注于问题解决：案例研究

通用木箱公司（General Crates, Inc.）生产定制设计的木箱。考虑材料和人工成本，GCI 建造一个木箱的成本为每立方英尺 0.23 美元。反过来，他们向客户收取每立方英尺 0.50 美元的费用。你被要求编写一个程序，计算 GCI 建造的任何木箱的体积（立方英尺）、成本、客户价格和利润。

## 变量

表 14 显示了所需的命名常量和变量。

| 常量或变量 | 描述 |
|---|---|
| COST_PER_CUBIC_FOOT | 一个命名常量，声明为 double 类型并初始化为 0.23。这表示建造木箱的成本，每立方英尺。 |
| CHARGE_PER_CUBIC_FOOT | 一个命名常量，声明为 double 类型并初始化为 0.5。这表示每立方英尺收取的木箱费用。 |
| length | 一个 double 变量，用于存储木箱的长度，由用户输入。 |
| width | 一个 double 变量，用于存储木箱的宽度，由用户输入。 |
| height | 一个 double 变量，用于存储木箱的高度，由用户输入。 |
| volume | 一个 double 变量，用于存储木箱的体积。该变量中存储的值是计算得出的。 |
| cost | 一个 double 变量，用于存储建造木箱的成本。该变量中存储的值是计算得出的。 |
| charge | 一个 double 变量，用于存储向客户收取的木箱费用。该变量中存储的值是计算得出的。 |
| profit | 一个 double 变量，用于存储 GCI 从木箱中获得的利润。该变量中存储的值是计算得出的。 |

## 程序设计

程序必须执行以下一般步骤：

- 1. 要求用户输入木箱的尺寸（木箱的长度、宽度和高度）。
- 2. 计算木箱的体积、建造木箱的成本、向客户收取的费用以及获得的利润。
- 3. 显示步骤 2 中计算的数据。

该程序的一般层次结构图如图 7 所示。

## Figure 7

![](img/ea048bc65e8ee21d98a0fbb890f80641_139_0.png)

“获取木箱尺寸”步骤在图 8 中有更详细的展示。

## Figure 8

![](img/ea048bc65e8ee21d98a0fbb890f80641_139_1.png)

“计算体积、成本、客户费用和利润”步骤在图 9 中有更详细的展示。

## Figure 9

![](img/ea048bc65e8ee21d98a0fbb890f80641_139_2.png)

“显示计算数据”步骤在图 10 中有更详细的展示。

## Figure 10

![](img/ea048bc65e8ee21d98a0fbb890f80641_139_3.png)

程序的伪代码如下：

- 要求用户输入木箱的长度。
- 要求用户输入木箱的宽度。
- 要求用户输入木箱的高度。
- 计算木箱的体积。
- 计算建造木箱的成本。
- 计算木箱的客户费用。
- 计算从木箱中获得的利润。
- 显示木箱的体积。
- 显示建造木箱的成本。
- 显示木箱的客户费用。
- 显示从木箱中获得的利润。

## 计算

将使用以下公式计算木箱的体积、成本、费用和利润：

- volume = length × width × height
- cost = volume × 0.23
- charge = volume × 0.5
- profit = charge - cost

## 程序

最后一步是将伪代码扩展为最终程序，如程序 28 所示。

## Program 28

```
// This program is used by General Crates, Inc. to calculate
// the volume, cost, customer charge, and profit of a crate
// of any size. It calculates this data from user input, which
// consists of the dimensions of the crate.
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
   // Constants for cost and amount charged
   const double COST_PER_CUBIC_FOOT = 0.23;
   const double CHARGE_PER_CUBIC_FOOT = 0.5;

   // Variables
   double length,     // The crate's length
          width,      // The crate's width
          height,     // The crate's height
          volume,     // The volume of the crate
          cost,       // The cost to build the crate
```

## 表达式与交互性

```
charge, // The customer charge for the crate
profit; // The profit made on the crate
// Set the desired output formatting for numbers.
cout << setprecision(2) << fixed << showpoint;
// Prompt the user for the crate's length, width, and height
cout << "Enter the dimensions of the crate (in feet):\n";
cout << "Length: ";
cin >> length;
cout << "Width: ";
cin >> width;
cout << "Height: ";
cin >> height;
// Calculate the crate's volume, the cost to produce it,
// the charge to the customer, and the profit.
volume = length * width * height;
cost = volume * COST_PER_CUBIC_FOOT;
charge = volume * CHARGE_PER_CUBIC_FOOT;
profit = charge - cost;
// Display the calculated data.
cout << "The volume of the crate is ";
cout << volume << " cubic feet.\n";
cout << "Cost to build: $" << cost << endl;
cout << "Charge to customer: $" << charge << endl;
cout << "Profit: $" << profit << endl;
return 0;
}
```

## 程序输出（示例输入以粗体显示）

```
Enter the dimensions of the crate (in feet):
Length: 10 [Enter]
Width: 8 [Enter]
Height: 4 [Enter]
The volume of the crate is 320.00 cubic feet.
Cost to build: $73.60
Charge to customer: $160.00
Profit: $86.40
```

## 程序输出（不同示例输入以粗体显示）

```
Enter the dimensions of the crate (in feet):
Length: 12.5 [Enter]
Width: 10.5 [Enter]
Height: 8 [Enter]
The volume of the crate is 1050.00 cubic feet.
Cost to build: $241.50
Charge to customer: $525.00
Profit: $283.50
```

## 复习问题与练习

### 简答题

- 1. 假定已定义以下变量：

```
int age;
double pay;
char section;
```

编写一条 cin 语句，将输入读入这些变量中的每一个。

- 2. 假定已按以下方式定义一个 string 对象：

```
string description;
```

A) 编写一条 cin 语句，读入一个单词的字符串。

B) 编写一条语句，读入可以包含由空格分隔的多个单词的字符串。

- 3. 以下程序必须包含哪些头文件？

```
int main()
{
    double amount = 89.7;
    cout << setprecision << fixed;
    cout << setw(8) << amount << endl;
    return 0;
}
```

- 4. 在 Value 列中写出每个表达式的值，以完成以下表格。

| 表达式 | 值 |
| --- | --- |
| 28 / 4 - 2 | |
| 6 + 12 * 2 - 8 | |
| 4 + 8 * 2 | |
| 6 + 17 % 3 - 2 | |
| 2 + 22 * (9 - 7) | |
| (8 + 7) * 2 | |
| (16 + 7) % 2 - 1 | |
| 12 / (10 - 6) | |
| (19 - 3) * (2 + 2) / 4 | |

- 5. 为以下代数表达式编写 C++ 表达式：

```
a = 12x

z = 5x + 14y + 6k

y = x⁴

g = (b + 12) / 4k

c = a³ / (b²k⁴)
```

- 6. 假定程序有以下变量定义：

```
int units;
float mass;
double weight;
```

和以下语句：

```
weight = mass * units;
```

将发生哪种自动数据类型转换？

A) mass 被降级为 int，units 保持为 int，且 mass * units 的结果为 int。

B) units 被提升为 float，mass 保持为 float，且 mass * units 的结果为 float。

C) units 被提升为 float，mass 保持为 float，且 mass * units 的结果为 double。

- 7. 假定程序有以下变量定义：

```
int a, b = 2;
float c = 4.2;
```

和以下语句：

```
a = b * c;
```

变量 a 中将存储什么值？

A) 8.4

B) 8

C) 0

D) 以上都不是

- 8. 假定 qty 和 salesReps 都是整数。使用类型转换表达式重写以下语句，使其不再执行整数除法。

```
unitsEach = qty / salesReps;
```

- 9. 重写以下变量定义，使该变量成为一个命名常量。

```
int rate;
```

- 10. 在右侧列中编写带复合赋值运算符的语句，以完成以下表格。这些语句应与左侧列中的语句等效。

| 带赋值运算符的语句 | 带复合赋值运算符的语句 |
| :--- | :--- |
| x = x + 5; | |
| total = total + subtotal; | |
| dist = dist / rep; | |
| ppl = ppl * period; | |
| inv = inv - shrinkage; | |
| num = num % 2; | |

