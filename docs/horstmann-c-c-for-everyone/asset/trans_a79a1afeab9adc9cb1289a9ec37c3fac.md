

![](img/a735f9b626e35f219906b2e4385b73b7_104_0.png)

### 图 1 if 语句流程图

![](img/a735f9b626e35f219906b2e4385b73b7_104_1.png)

### 图 2 没有 else 分支的 if 语句流程图

该语句的 else 分支中无需执行任何操作。在这种情况下，你可以完全省略它，如本示例所示：

```
int actual_floor = floor;
if (floor > 13)
{
    actual_floor--;
} // No else needed
```

请参见图 2 查看流程图。

以下程序展示了 if 语句的实际应用。该程序会询问所需楼层，然后输出实际楼层。

![](img/a735f9b626e35f219906b2e4385b73b7_104_2.png)

if 语句就像道路上的岔路口。根据决策结果，程序会执行不同的部分。

### ch03/elevator1.cpp

```
#include <iostream>
using namespace std;
int main()
{
    int floor;
    cout << "Floor: ";
    cin >> floor;
    int actual_floor;
    if (floor > 13)
        actual_floor = floor - 1;
    else
        actual_floor = floor;
    cout << "The elevator will travel to the actual floor "
         << actual_floor << endl;
    return 0;
}
```

### 程序运行

```
Floor: 20
The elevator will travel to the actual floor 19
```

### 语法 3.1 if 语句

![](img/a735f9b626e35f219906b2e4385b73b7_105_0.png)

![](img/a735f9b626e35f219906b2e4385b73b7_106_0.png)

- 1. 在一些亚洲国家，数字 14 被认为是不吉利的。一些建筑物业主谨慎行事，跳过 *第十三层和第十四层*。你会如何修改示例程序来处理这样的建筑？

- 2. 考虑以下用于计算折扣价格的 if 语句：
```
if (original_price > 100)
{
  discounted_price = original_price - 20;
}
else
{
  discounted_price = original_price - 10;
}
```
如果原价为 95、100、105，折扣价格分别是多少？

- 3. 将此 if 语句与自检 2 中的 if 语句进行比较：
```
if (original_price < 100)
{
  discounted_price = original_price - 10;
}
else
{
  discounted_price = original_price - 20;
}
```
两条语句是否总是计算出相同的值？如果不是，值在何时会不同？

- 4. 考虑以下用于计算折扣价格的语句：
```
discounted_price = original_price;
if (original_price > 100)
{
  discounted_price = original_price - 10;
}
```
如果原价为 95、100、105，折扣价格分别是多少？

- 5. 变量 fuel_amount 和 fuel_capacity 分别保存车辆的实际燃油量和油箱容量。如果油箱中剩余燃油不足 10%，状态灯应显示红色；否则显示绿色。通过打印 "red" 或 "green" 来模拟此过程。

## 实践

现在你可以尝试本章末尾的练习：R3.3、R3.4、P3.16。

![](img/a735f9b626e35f219906b2e4385b73b7_106_1.png)

### 大括号布局

![](img/a735f9b626e35f219906b2e4385b73b7_106_2.png)

程序员在代码中对齐大括号的方式各不相同。在本书中，我们遵循一个简单的规则：使 { 和 } 上下对齐。

```
if (floor > 13)
{
  floor--;
}
```

这种风格使匹配的大括号易于识别。

![](img/a735f9b626e35f219906b2e4385b73b7_106_3.png)

正确对齐代码可以使程序更易于阅读。

一些程序员将左大括号放在 if 语句的同一行上：

```
if (floor > 13) {
  floor--;
}
```

这种风格使匹配大括号变得更困难，但可以节省一行代码，从而无需滚动即可在屏幕上查看更多代码。两种风格都有其热情的拥护者。

重要的是，你要选择一种布局风格，并在给定的编程项目中始终如一地使用。你选择哪种风格可能取决于个人偏好，或你需要遵循的编码风格指南。

### 始终使用大括号

![](img/a735f9b626e35f219906b2e4385b73b7_107_0.png)

当 if 语句的主体只包含一条语句时，可以不使用大括号。例如，以下是合法的：

```
if (floor > 13)
  floor--;
```

但是，始终包含大括号是个好主意：

```
if (floor > 13) {
  floor--;
}
```

大括号可以使代码更易于阅读，并且不太可能出现常见错误 3.1 中描述的那种错误。

### if 条件后的分号

![](img/a735f9b626e35f219906b2e4385b73b7_107_1.png)

以下代码片段有一个不幸的错误：

```
if (floor > 13) ; // ERROR
  floor--;
}
```

if 条件后不应有分号。编译器将此语句解释如下：如果 Floor 大于 13，则执行由单个分号表示的语句，即什么都不做的语句。花括号括起来的语句不再属于 if 语句。它始终会被执行。即使 floor 的值不大于 13，它也会被递减。

在 else 保留字后放置分号也是错误的：

```
if (floor > 13) {
  actual_floor = floor - 1;
} else ;
{
  actual_floor = floor;
}
```

在这种情况下，如果 floor > 13 不成立，则执行什么都不做的语句。这是 if 语句的结束。接下来的由花括号括起来的语句在两种情况下都会执行；也就是说，actual_floor 始终被设置为 floor。

## 编程提示 3.3

![](img/a735f9b626e35f219906b2e4385b73b7_108_0.png)

### 制表符

块结构化代码具有以下特性：嵌套语句会缩进一级或多级：

```
int main()
{
    int floor;
    ...
    if (floor > 13)
    {
        floor--;
    }
    else
    {
    }
    ...
    return 0;
}
0   1   2   Indentation level
```

如何将光标从最左列移动到适当的缩进级别？一种完全合理的策略是按足够多次空格键。但是，许多程序员改用 Tab 键。Tab 键会将光标移动到下一个缩进级别。

![](img/a735f9b626e35f219906b2e4385b73b7_108_1.png)

虽然 Tab 键很不错，但一些编辑器使用制表符字符进行对齐，这并不那么好。当你将文件发送给他人或打印机时，制表符字符可能会导致问题。对制表符字符的宽度没有普遍一致的规定，有些软件会完全忽略制表符。因此，最好使用空格而不是制表符保存文件。大多数编辑器都有设置，可以自动将所有制表符转换为空格。查看开发环境的文档，了解如何启用此有用设置。

## 特别专题 3.1

![](img/a735f9b626e35f219906b2e4385b73b7_108_2.png)

### 选择运算符

C++ 有一种形式为 condition ? value1 : value2 的选择运算符。

该表达式的值要么是 value1（如果测试通过），要么是 value2（如果测试失败）。例如，我们可以这样计算实际楼层号：

```
actual_floor = floor > 13 ? floor - 1 : floor;
```

这相当于

```
if (floor > 13)
    actual_floor = floor - 1;
else
    actual_floor = floor;
```

你可以在任何需要值的地方使用选择运算符，例如：

```
cout << "Actual floor: " << ((floor > 13 ? floor - 1 : floor);
```

本书不使用选择运算符，但它是一个方便的结构，你会在许多 C++ 程序中发现它。

## 编程提示 3.4

### 避免分支中的重复

检查是否在每个分支中重复了代码。如果是，将其移出 if 语句。以下是这种重复的示例：

```
if (floor > 13)
{
    actual_floor = floor - 1;
    cout << "Actual Floor: " << actual_floor << endl;
}
else
{
    actual_floor = floor;
    cout << "Actual Floor: " << actual_floor << endl;
}
```

两个分支中的输出语句完全相同。这不是错误——程序将正确运行。但是，你可以通过移动重复的语句来简化程序，如下所示：

```
if (floor > 13)
{
    actual_floor = floor - 1;
}
else
{
    actual_floor = floor;
}
cout << "Actual Floor: " << actual_floor << endl;
```

当程序需要长期维护时，删除重复尤为重要。当存在两组效果相同的语句时，很容易出现程序员修改了一组而没有修改另一组的情况。

## 3.2 比较数字和字符串

关系运算符（< <= > >= == !=）用于比较数字和字符串。

每个 if 语句都包含一个条件。在许多情况下，条件涉及比较两个值。例如，在之前的示例中，我们测试了 floor > 13。比较 > 称为关系运算符。C++ 有六个关系运算符（参见表 1）。如你所见，只有两个 C++ 关系运算符（> 和 <）看起来符合数学符号的预期。计算机键盘上没有 ≥、≤ 或 ≠ 的键，但 >=、<= 和 != 运算符很容易记住，因为它们看起来相似。== 运算符最初会让大多数 C++ 新手感到困惑。在 C++ 中，== 已经有含义，即赋值。

![](img/a735f9b626e35f219906b2e4385b73b7_109_0.png)

在 C++ 中，你使用关系运算符来检查一个值是否大于另一个值。

