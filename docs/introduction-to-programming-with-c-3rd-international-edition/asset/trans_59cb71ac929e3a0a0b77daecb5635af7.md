

以下是示例运行：

```
Enter three points for a triangle: 1.5 -3.4 4.6 5 9.5 -3.4 [Enter]
The area of the triangle is 33.6
```

- 2.20 (直线斜率) 编写一个程序，提示用户输入两个点 (x1, y1) 和 (x2, y2) 的坐标，并显示连接这两点的直线的斜率。斜率的公式为 (y2 − y1)/(x2 − x1)。以下是示例运行：

```
Enter the coordinates for two points: 4.5 -5.5 6.6 -6.5 [Enter]
The slope for the line that connects two points (4.5, -5.5) and (6.6, -6.5) is -0.47619
```

- 2.21 (驾驶成本) 编写一个程序，提示用户输入行驶距离、汽车的燃油效率（每加仑英里数）以及每加仑的价格，并显示行程的费用。以下是示例运行：

```
Enter the driving distance: 900.5 [Enter]
Enter miles per gallon: 25.5 [Enter]
Enter price per gallon: 3.55 [Enter]
The cost of driving: $125.36
```

## 第 2.13–2.16 节

- 2.22 (金融应用：计算利息) 如果你知道余额和年利率，可以使用以下公式计算下次月度付款的利息：

```
interest = balance x (annualInterestRate/1200)
```

编写一个程序，读取余额和年利率，并显示下个月的利息。以下是示例运行：

```
Enter balance and interest rate (e.g., 3 for 3%): 1000 3.5 [Enter]
The interest is 2.91667
```

- 2.23 (金融应用：未来投资价值) 编写一个程序，读取投资金额、年利率和年数，并使用以下公式显示未来投资价值：

```
futureInvestmentValue = investmentAmount x (1 + monthlyInterestRate)^(numberOfYears*12)
```

例如，如果你输入金额 1000、年利率 3.25% 和年数 1，则未来投资价值为 1032.98。以下是示例运行：

```
Enter investment amount: 1000 [Enter]
Enter annual interest rate in percentage: 4.25 [Enter]
Enter number of years: 1 [Enter]
Accumulated value is $1043.34
```

- 2.24 (金融应用：货币单位) 重写清单 2.12 ComputeChange.cpp，以修复将 float 值转换为 int 值时可能出现的精度损失。将输入作为一个整数，其最后两位数字表示美分。例如，输入 1156 表示 11 美元和 56 美分。

## 选择结构

## 目标

- 声明 `bool` 变量并使用关系运算符编写布尔表达式 (§3.2)。
- 使用单向 `if` 语句实现选择控制 (§3.3)。
- 使用双向 `if` 语句实现选择控制 (§3.4)。
- 使用嵌套 `if` 和多向 `if-else` 语句实现选择控制 (§3.5)。
- 避免 `if` 语句中的常见错误和陷阱 (§3.6)。
- 使用选择语句编写各种示例（BMI、ComputeTax、SubtractionQuiz） (§§3.7–3.9)。
- 使用 `rand` 函数生成随机数，并使用 `srand` 函数设置种子 (§3.9)。
- 使用逻辑运算符 (`&&`、`||` 和 `!`) 组合条件 (§3.10)。
- 使用带有组合条件的选择语句进行编程 (LeapYear, Lottery) (§§3.11–3.12)。
- 使用 `switch` 语句实现选择控制 (§3.13)。
- 使用条件表达式编写表达式 (§3.14)。
- 考察运算符优先级和运算符结合性的规则 (§3.15)。
- 调试错误 (§3.16)。

## 3.1 引言

程序可以根据条件决定执行哪些语句。

如果你在清单 2.2 ComputeAreaWithConsoleInput.cpp 中为半径输入负值，程序会显示无效结果。如果半径为负数，你不希望程序计算面积。如何处理这种情况？

像所有高级编程语言一样，C++ 提供了选择语句：允许你选择具有替代方案的操作的语句。你可以使用以下选择语句替换清单 2.2 中的第 12–15 行：

```
if (radius < 0)
{
    cout << "Incorrect input" << endl;
}
else
{
    area = radius * radius * PI;
    cout << "The area for the circle of radius " << radius
        << " is " << area << endl;
}
```

选择语句使用布尔表达式作为条件。布尔表达式是求值为布尔值（true 或 false）的表达式。我们现在介绍布尔类型和关系运算符。

## 3.2 bool 数据类型

bool 数据类型声明一个值为 true 或 false 的变量。

如何比较两个值，例如判断半径是否大于 0、等于 0 或小于 0？C++ 提供了六个关系运算符，如表 3.1 所示，可用于比较两个值（表中假设半径为 5）。

| 运算符 | 数学符号 | 名称 | 示例（半径为 5） | 结果 |
| :--- | :--- | :--- | :--- | :--- |
| < | < | 小于 | radius < 0 | false |
| <= | <= | 小于或等于 | radius <= 0 | false |
| > | > | 大于 | radius > 0 | true |
| >= | >= | 大于或等于 | radius >= 0 | true |
| == | == | 等于 | radius == 0 | false |
| != | != | 不等于 | radius != 0 | true |

> 注意 相等性测试运算符是两个等号 (==)，而不是单个等号 (=)。后一个符号用于赋值。

比较的结果是布尔值：true 或 false。保存布尔值的变量称为布尔变量。bool 数据类型用于声明布尔变量。例如，以下语句将 true 赋值给变量 lightsOn：

```
bool lightsOn = true;
```

true 和 false 是布尔字面量，就像数字 10 一样。它们是关键字，不能在程序中用作标识符。在内部，C++ 使用 1 表示 true，使用 0 表示 false。如果将 bool 值显示到控制台，当其值为 true 时显示 1，当其值为 false 时显示 0。例如，

```
cout << (4 < 5);
```

显示 1，因为 4 < 5 为 true。

```
cout << (4 > 5);
```

显示 0，因为 4 > 5 为 false。

注意 在 C++ 中，你可以将数值赋给 bool 变量。任何非零值都求值为 true，零值求值为 false。例如，在以下赋值语句之后，b1 和 b3 变为 true，b2 变为 false。

```
bool b1 = -1.5; // Same as bool b1 = true
bool b2 = 0; // Same as bool b2 = false
bool b3 = 1.5; // Same as bool b3 = true
```

- 3.1 列出六个关系运算符。

- 3.2 假设 x 为 1，显示以下布尔表达式的结果：
  - (x > 0)
  - (x < 0)
  - (x == 0)
  - (x != 0)
  - (x >= 1)
  - (x <= 1)

- 3.3 显示以下代码的打印输出：

```
bool b = true;
int i = b;
cout << b << endl;
cout << i << endl;
```

## 3.3 if 语句

if 语句是一种结构，使程序能够指定替代执行路径。

你迄今编写的程序按顺序执行。但是，通常存在必须提供替代路径的情况。C++ 提供了几种类型的选择语句：单向 if 语句、双向 if-else 语句、嵌套 if 语句、switch 语句和条件表达式。

单向 if 语句仅在条件为 true 时执行一个操作。单向 if 语句的语法如下所示：

```
if (boolean-expression)
{
 statement(s);
}
```

图 3.1a 中的流程图说明了 C++ 如何执行 if 语句的语法。流程图是描述算法或过程的图表，以各种类型的框表示步骤，并通过箭头连接它们以显示顺序。这些框中表示过程操作，连接它们的箭头表示控制流。菱形框用于表示布尔条件，矩形框用于表示语句。

![](img/ee1edca5e149dc7b6a059a942086b278_98_0.png)

图 3.1 如果 boolean-expression 求值为 true，则 if 语句执行语句。

如果 boolean-expression 求值为 true，则执行块中的语句。例如，请参见以下代码：

```
if (radius >= 0)
{
    area = radius * radius * PI;
    cout << "The area for the circle of " <<
        "radius " << radius << " is " << area;
}
```

前面语句的流程图如图 3.1b 所示。如果 radius 的值大于或等于 0，则计算面积并显示结果；否则，块中的两条语句将不会执行。

boolean-expression 用括号括起来。例如，下面 (a) 中的代码是错误的。修正后的版本如 (b) 所示。

![](img/ee1edca5e149dc7b6a059a942086b278_98_1.png)

