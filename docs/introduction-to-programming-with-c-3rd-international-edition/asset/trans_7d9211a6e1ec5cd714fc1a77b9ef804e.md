
## 常见错误 4：冗余测试布尔值

在测试条件中测试布尔变量是否为真或假时，像代码 (a) 中那样使用相等性测试运算符是多余的：

![](img/ee1edca5e149dc7b6a059a942086b278_105_0.png)

相反，直接测试布尔变量更好，如 (b) 所示。这样做的另一个好理由是避免难以检测的错误。在测试条件中使用 = 运算符而不是 == 运算符来比较两个项目的相等性是一个常见错误。这可能导致以下错误语句：

```
if (even = true)
    cout << "It is even.";
```

该语句将 true 赋值给 even，因此 even 始终为真。所以，if 语句的条件始终为真。

## 常见错误 5：悬挂 else 歧义

下面代码 (a) 中有两个 if 子句和一个 else 子句。else 子句匹配哪个 if 子句？缩进表明 else 子句匹配第一个 if 子句。然而，else 子句实际上匹配第二个 if 子句。这种情况称为悬挂 else 歧义。else 子句始终匹配同一块中最近的未匹配 if 子句。因此，(a) 中的语句等价于代码 (b)。悬挂 else 歧义

![](img/ee1edca5e149dc7b6a059a942086b278_105_1.png)

由于 (i > j) 为假，(a) 和 (b) 中的语句都不会显示任何内容。为了强制 else 子句匹配第一个 if 子句，必须添加一对花括号：

```
int i = 1, j = 2, k = 3;

if (i > j)
{
    if (i > k)
        cout << "A";
}
else
    cout << "B";
```

该语句显示 B。

## 常见错误 6：两个浮点值的相等性测试

如第 2.16 节常见错误 3 中所讨论，浮点数精度有限，涉及浮点数的计算可能引入舍入误差。因此，两个浮点值的相等性测试不可靠。例如，你期望以下代码显示 x is 0.5，但令人惊讶的是，它显示 x is not 0.5。

```
double x = 1.0 - 0.1 - 0.1 - 0.1 - 0.1 - 0.1;
if (x == 0.5)
    cout << "x is 0.5" << endl;
else
    cout << "x is not 0.5" << endl;
```

这里，x 不完全等于 0.5，但非常接近 0.5。你无法可靠地测试两个浮点值的相等性。然而，你可以通过测试两个数的差是否小于某个阈值来比较它们是否足够接近。也就是说，如果 |x – y| < ε（ε 为一个非常小的值），则两个数 x 和 y 非常接近。ε 是一个希腊字母，读作 epsilon，常用于表示一个非常小的值。通常，对于 double 类型的两个值，将 ε 设置为 10^-14；对于 float 类型的两个值，将 ε 设置为 10^-7。例如，以下代码用于比较两个 float 类型的值。

```
const double EPSILON = 1E-14;
double x = 1.0 - 0.1 - 0.1 - 0.1 - 0.1 - 0.1;
if (abs(x - 0.5) < EPSILON)
    cout << "x is approximately 0.5" << endl;
```

将显示
x 约为 0.5

cmath 库文件中的 abs(a) 函数可用于返回 a 的绝对值。

## 常见陷阱 1：简化布尔变量赋值

通常，新程序员会编写将测试条件赋值给布尔变量的代码，如代码 (a) 所示：

![](img/ee1edca5e149dc7b6a059a942086b278_106_0.png)

这不是错误，但最好像 (b) 所示那样编写。

## 常见陷阱 2：避免不同情况中的重复代码

通常，新程序员会在不同情况中编写应合并在一处的重复代码。例如，以下语句中高亮显示的代码是重复的：

```
if (inState)
{
    tuition = 5000;
    cout << "The tuition is " << tuition << endl;
}
else
{
    tuition = 15000;
    cout << "The tuition is " << tuition << endl;
}
```

这不是错误，但最好按以下方式编写：

```
if (inState)
{
    tuition = 5000;
}
else
{
    tuition = 15000;
}
cout << "The tuition is " << tuition << endl;
```

新代码消除了重复，使代码易于维护，因为如果语句被修改，你只需在一处进行更改。

## 常见陷阱 3：整数值可用作布尔值

在 C++ 中，布尔值 true 被视为 1，false 被视为 0。数值可以用作布尔值。特别是，C++ 将非零值转换为 true，将 0 转换为 false。布尔值可以用作整数。这可能导致潜在的逻辑错误。例如，以下代码 (a) 存在逻辑错误。假设 amount 为 40，代码将显示 Amount is more than 50，因为 !amount 求值为 0，而 0 <= 50 为真。正确的代码应如 (b) 所示。

```
if (!amount <= 50)
cout << "Amount is more than 50";
```

```
if (!(amount <= 50))
cout << "Amount is more than 50";
```

## 3.12 显示以下代码的输出：

![](img/ee1edca5e149dc7b6a059a942086b278_107_0.png)

```
int amount = 5;
if (amount >= 100)
{
cout << "Amount is " << amount << " ";
cout << "Tax is " << amount * 0.03;
}
```

```
int amount = 5;
if (amount > 100)
cout << "Amount is " << amount << " ";
cout << "Tax is " << amount * 0.03;
```

```
int amount = 5;
if (amount >= 100);
cout << "Amount is " << amount << " ";
cout << "Tax is " << amount * 0.03;
```

```
int amount = 0;
if (amount = 0)
cout << "Amount is zero";
else
cout << "Amount is not zero";
```

## 3.13 以下哪些语句是等价的？哪些缩进正确？

```
if (i > 0)
if (j > 0)
x = 0;
else
if (k > 0) y = 0;
else z = 0;
```

```
if (i > 0) {
if (j > 0)
x = 0;
else if (k > 0)
y = 0;
}
else z = 0;
```

```
if (i > 0)
if (j > 0)
x = 0;
else if (k > 0)
y = 0;
z = 0;
```

```
if (i > 0)
if (j > 0)
x = 0;
else if (k > 0)
y = 0;
else z = 0;
```

## 3.14 使用布尔表达式重写以下语句：

```
if (count % 10 == 0)
    newLine = true;
else
    newLine = false;
```

## 3.15 以下语句正确吗？哪个更好？

```
if (age < 16)
    cout <<
    "Cannot get a driver's license";
if (age >= 16)
    cout <<
    "Can get a driver's License";
```

```
if (age < 16)
    cout <<
    "Cannot get a driver's license";
else
    cout <<
    "Can get a driver's license";
```

## 3.16 如果 number 为 14、15 和 30，以下代码的输出是什么？

```
if (number % 2 == 0)
    cout << number << " is even";
if (number % 5 == 0)
    cout << number << " is multiple of 5";
```

```
if (number % 2 == 0)
    cout << number << " is even";
else if (number % 5 == 0)
    cout << number << " is multiple of 5";
```

## 3.7 案例研究：计算身体质量指数

可以使用嵌套 if 语句编写一个解释身体质量指数的程序。

身体质量指数 (BMI) 是基于身高和体重的健康度量。你可以通过以千克为单位的体重除以以米为单位的身高的平方来计算 BMI。20 岁及以上人群的 BMI 解释如下：

| BMI | 解释 |
| --- | --- |
| BMI < 18.5 | 体重过轻 |
| 18.5 <= BMI < 25.0 | 正常 |
| 25.0 <= BMI < 30.0 | 超重 |
| 30.0 <= BMI | 肥胖 |

编写一个程序，提示用户输入以磅为单位的体重和以英寸为单位的身高，并显示 BMI。请注意，1 磅为 0.45359237 千克，1 英寸为 0.0254 米。清单 3.2 给出了该程序。

## 清单 3.2 ComputeAndInterpretBMI.cpp

```
#include <iostream>

using namespace std;

int main()
{
    // Prompt the user to enter weight in pounds
    cout << "Enter weight in pounds: ";
    double weight;
    cin >> weight; // input weight
    // Prompt the user to enter height in inches
    cout << "Enter height in inches: ";
    double height;
    cin >> height; // input height
    const double KILOGRAMS_PER_POUND = 0.45359237; // Constant
    const double METERS_PER_INCH = 0.0254; // Constant
    // Compute BMI
    double weightInKilograms = weight * KILOGRAMS_PER_POUND;
    double heightInMeters = height * METERS_PER_INCH;
    double bmi = weightInKilograms / (heightInMeters * heightInMeters);
    // Display result
    cout << "BMI is " << bmi << endl;
    if (bmi < 18.5)
        cout << "Underweight" << endl;
    else if (bmi < 25)
        cout << "Normal" << endl;
    else if (bmi < 30)
        cout << "Overweight" << endl;
    else
        cout << "Obese" << endl;
    return 0;
}
```

![](img/ee1edca5e149dc7b6a059a942086b278_109_0.png)

| 行号 | 体重 | 身高 | 体重(千克) | 身高(米) | BMI | 输出 |
|---|---|---|---|---|---|---|
| 9 | 146 | | | | | |
| 14 | | 70 | | | | |
| 20 | | | 66.22448602 | | | |
| 21 | | | | 1.778 | | |
| 22 | | | | | 20.9486 | |
| 26 | | | | | | BMI is |
| 32 | | | | | | 20.9486 Normal |

常量 KILOGRAMS_PER_POUND 和 METERS_PER_INCH 在第 16–17 行定义。在此处使用常量使程序易于阅读。
你应该通过输入涵盖所有可能 BMI 情况的数据来测试程序，以确保程序在所有情况下都能正常工作。
