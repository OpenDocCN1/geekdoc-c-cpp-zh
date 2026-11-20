

```
if (expression)
statement1
else
statement2
```

花点时间来审视这种语法。它以保留字 `if` 开头，后跟包含在括号内的逻辑表达式，后跟一条语句，后跟保留字 `else`，后跟第二条语句。语句 1 和 2 是任何有效的 C++ 语句。在双向选择中，如果表达式的值为 `true`，则执行 statement1。如果表达式的值为 `false`，则执行 statement2。图 4-3 显示了 if...else 语句（双向选择）的执行流程。

![](img/aa84ba351d82a9d82a66bc1df372151c_243_0.png)

## 示例 4-6

考虑以下语句：

```
if (hours > 40.0)
    wages = 40.0 * rate +
           1.5 * rate * (hours - 40.0);    //Line 1
                                            //Line 2
else
    wages = hours * rate;                   //Line 3
                                            //Line 4
```

如果变量 `hours` 的值大于 40.0，则工资包含加班费。假设 `hours` 为 50。if 语句中第 1 行的表达式求值为 `true`，因此执行第 2 行的语句。另一方面，如果 `hours` 为 30 或任何小于或等于 40 的数，if 语句中第 1 行的表达式求值为 `false`。在这种情况下，程序跳过第 2 行的语句并执行第 4 行的语句——即，保留字 `else` 之后的语句执行。

## 示例 4-7

以下程序确定员工的周薪。如果工作时长超过 40，则工资包含加班费。

```
//Program: Weekly wages
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
   double wages, rate, hours;
   cout << fixed << showpoint << setprecision(2);
   cout << "Line 8: Enter working hours and rate: ";
   cin >> hours >> rate;

   if (hours > 40.0)
      wages = 40.0 * rate +
         1.5 * rate * (hours - 40.0);
   else
      wages = hours * rate;

   cout << endl;
   cout << "Line 15: The wages are $" << wages << endl;

   return 0;
}
```

示例运行：在此示例运行中，用户输入部分已加阴影。

第 8 行：输入工作时长和费率：50.00 12.50

第 15 行：工资为 $687.50

第 6 行的语句声明了程序中使用的变量。第 7 行的语句将浮点数的输出设置为固定小数格式，包含小数点、尾随零和两位小数。第 8 行的语句提示用户输入工作时长和费率。第 9 行的语句将这些值分别输入到变量 `hours` 和 `rate` 中。第 10 行的语句检查变量 `hours` 的值是否大于 40.0。如果 `hours` 大于 40.0，则由第 11 行的语句计算工资，其中包含加班费。否则，由第 13 行的语句计算工资。第 15 行的语句输出工资。

在双向选择语句中，在表达式之后、statement1 之前加上分号会产生语法错误。如果 if 语句以分号结尾，则 statement1 不再属于 if 语句，if...else 语句的 else 部分独立存在。C++ 中没有独立的 else 语句。也就是说，它不能与 if 语句分离。

## 示例 4-8

以下语句展示了一个语法错误的示例：

```
if (hours > 40.0);                                        //Line 1
    wages = 40.0 * rate +
        1.5 * rate * (hours - 40.0);                      //Line 2
else                                                      //Line 3
    wages = hours * rate;                                 //Line 4
```

if 语句末尾的分号（参见第 1 行）结束了 if 语句，因此第 2 行的语句将 else 子句与 if 语句分开。也就是说，else 独立存在。因为 C++ 中没有独立的 else 语句，这段代码会产生语法错误。如示例 4-5 所示，在单向选择中，if 语句末尾的分号是逻辑错误；而如本示例所示，在双向选择中，它是语法错误。

现在让我们考虑另一个 if 语句示例，并检查可能出现的一些语义错误。

## 示例 4-9

考虑以下语句：

```
if (score >= 60)                                          //Line 1
    cout << "Passing" << endl;                            //Line 2
    cout << "Failing" << endl;                            //Line 3
```

如果表达式 `(score >= 60)` 求值为 `false`，则第 2 行的输出语句不执行。因此输出将是 Failing。也就是说，这组语句执行的操作与 if...else 语句相同。它将执行第 3 行的输出语句，而不是第 2 行的输出语句。例如，如果 `score` 的值为 50，这些语句将输出以下行：

Failing

但是，如果表达式 `(score >= 60)` 求值为 `true`，程序将执行两个输出语句，产生非常不理想的结果。例如，如果 `score` 的值为 70，这些语句将输出以下行：

Passing
Failing

if 语句仅控制第 2 行语句的执行。第 3 行的语句始终执行。

现在逻辑（布尔）表达式 `(score >= 60)` 求值为 `true` 或 `false`。因此我们使用了两个不同的 `score` 值——一个使逻辑（布尔）表达式求值为 `true`，另一个使其求值为 `false`。这是彻底测试代码的一个示例。

根据 `score` 的值打印 Passing 或 Failing 的正确代码是：

```cpp
if (score >= 60)
    cout << "Passing" << endl;
else
    cout << "Failing" << endl;
```

## int 数据类型与逻辑（布尔）表达式

早期版本的 C++ 没有提供具有逻辑（或布尔）值 `true` 和 `false` 的内置数据类型。因为逻辑表达式的求值结果为 1 或 0，逻辑表达式的值存储在数据类型为 `int` 的变量中。因此，你可以使用 `int` 数据类型来操作逻辑（布尔）表达式。

回顾，非零值被视为 `true`。现在，考虑以下声明：

```cpp
int legalAge;
int age;
```

和赋值语句：

```cpp
legalAge = 21;
```

如果将 `legalAge` 视为逻辑变量，则此语句赋给 `legalAge` 的值为 `true`。

赋值语句：

```cpp
legalAge = (age >= 21);
```

如果 `age` 的值大于或等于 21，则将值 1 赋给 `legalAge`。如果 `age` 的值小于 21，则该语句将值 0 赋给 `legalAge`。

值得注意的是，`! (true)` 求值为 `true`。但是，`! (!36)` 求值为 0，因为作为逻辑表达式，36 求值为 1，因此 `! (36)` 求值为 0，而 `! (!36) = ! (0) = 1`。

## bool 数据类型与逻辑（布尔）表达式

较新版本的 C++ 包含一个内置数据类型 `bool`，它具有逻辑（布尔）值 `true` 和 `false`。因此，你可以使用 `bool` 数据类型来操作逻辑（布尔）表达式。回顾，在 C++ 中，`bool`、`true` 和 `false` 是保留字。此外，标识符 `true` 的值为 1，标识符 `false` 的值为 0。现在，考虑以下声明：

```cpp
bool legalAge;
int age;
```

语句：

```
legalAge = true;
```

将变量 `legalAge` 的值设置为 `true`。语句：

```
legalAge = (age >= 21);
```

如果 `age` 的值大于或等于 21，则将值 `true` 赋给 `legalAge`。如果 `age` 的值小于 21，则该语句将值 `false` 赋给 `legalAge`。例如，如果 `age` 的值为 25，则赋给 `legalAge` 的值为 `true`——即 1。同样，如果 `age` 的值为 16，则赋给 `legalAge` 的值为 `false`——即 0。

你可以使用 `int` 变量或 `bool` 变量来存储逻辑表达式的值。为了清晰起见，本书使用 `bool` 变量来存储逻辑表达式的值。

## 逻辑（布尔）运算符与逻辑表达式

示例 4-3 和 4-7 展示了如何在程序中使用选择语句。但是，这些示例中使用的逻辑表达式涉及单个关系运算符的求值。在某些情况下，逻辑表达式是两个或多个逻辑表达式的组合。例如，假设 `weight` 和 `height` 是 `double` 变量。考虑以下逻辑表达式：

```
weight > 180 && height < 6.0
```

这个逻辑表达式是逻辑表达式 `weight > 180` 和 `height < 6.0` 的组合，这些逻辑表达式使用“和”连接。那么，我们如何在 C++ 中对这种表达式求值并实现它？

本节描述如何形成和求值由其他逻辑表达式组合而成的逻辑表达式。**逻辑（布尔）运算符**使你能够组合逻辑表达式。C++ 有三个逻辑（布尔）运算符，如表 4-2 所示。

## 表 4-2 C++ 中的逻辑（布尔）运算符

| 运算符 | 描述 |
| :--- | :--- |
| ! | 非 |
| && | 与 |
| || | 或 |

逻辑运算符仅将逻辑值作为操作数，并且仅产生逻辑值作为结果。运算符 `!` 是一元运算符，因此只有一个操作数。运算符 `&&` 和 `||` 是二元运算符，且这些运算符内部没有空格。表 4-3、表 4-4 和 表 4-5 定义了这些运算符。
