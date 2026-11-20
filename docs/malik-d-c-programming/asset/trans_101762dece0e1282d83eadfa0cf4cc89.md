

示例 2-17 进一步说明如何将数值数据输入到程序中。

## 示例 2-17

假设我们有以下语句：

```
int feet;
int inches;
```

假设输入是：

23 7

接下来，考虑以下语句：

```
cin >> feet >> inches;
```

该语句首先将数字 23 存储到变量 feet 中，然后将数字 7 存储到变量 inches 中。请注意，当这些数字通过键盘输入时，它们由空格分隔。事实上，它们可以由一个或多个空格、行，甚至制表符分隔。

以下 C++ 程序显示了前面输入语句的效果：

```
// This program illustrates how input statements work.

#include <iostream>

using namespace std;

int main()
{
   int feet;
   int inches;

   cout << "Enter two integers separated by one or more spaces: ";
   cin >> feet >> inches;
   cout << endl;

   cout << "Feet = " << feet << endl;
   cout << "Inches = " << inches << endl;

   return 0;
}
```

示例运行：在此示例运行中，用户输入被遮阴。

Enter two integers separated by one or more spaces: 23 7
Feet = 23
Inches = 7

示例 2-18 中的 C++ 程序说明如何读取字符串和数值数据。

## 示例 2-18

```
// This program illustrates how to read strings and numeric data.

#include <iostream>
#include <string>

using namespace std;

int main()
{
    string firstName;
    string lastName;
    int age;
    double weight;

    cout << "Enter first name, last name, age, "
         << "and weight, separated by spaces."
         << endl;

    cin >> firstName >> lastName;
    cin >> age >> weight;

    cout << "Name: " << firstName << " "
         << lastName << endl;

    cout << "Age: " << age << endl;
    cout << "Weight: " << weight << endl;

    return 0;
}
```

示例运行：在此示例运行中，用户输入被遮阴。

Enter first name, last name, age, and weight, separated by spaces.
Sheila Mann 23 120.5
Name: Sheila Mann
Age: 23
Weight: 120.5

前面的程序工作原理如下：第 1 到 4 行的语句声明了类型为 string 的变量 firstName 和 lastName、类型为 int 的变量 age 以及类型为 double 的变量 weight。第 5 行的语句是一条输出语句，告诉用户该做什么。（这样的输出语句称为提示行。）如示例运行所示，程序的输入为：
Sheila Mann 23 120.5

第 6 行的语句首先读取并将字符串 Sheila 存储到变量 firstName 中，然后跳过 Sheila 后的空格，读取并将字符串 Mann 存储到变量 lastName 中。接下来，第 7 行的语句跳过 Mann 后的空格，读取并将 23 存储到变量 age 中，然后跳过 23 后的空格，读取并将 120.5 存储到变量 weight 中。

第 8、9 和 10 行的语句生成示例运行的第三、第四和第五行。

> 在程序执行期间，如果一行中输入了多个值，这些值必须至少由一个空格或制表符分隔。或者，每行可以输入一个值。

## 变量初始化

请记住，初始化变量有两种方法：使用赋值语句和使用读取语句。考虑以下声明：

```
int feet;
int inches;
```

考虑以下两组代码：

```
(a) feet = 35;
 inches = 6;
 cout << "Total inches = "
 << 12 * feet + inches;

(b) cout << "Enter feet: ";
 cin >> feet;
 cout << endl;
 cout << "Enter inches: ";
 cin >> inches;
 cout << endl;
 cout << "Total inches = "
 << 12 * feet + inches;
```

在 (a) 中，feet 和 inches 使用赋值语句初始化，在 (b) 中，这些变量使用输入语句初始化。但是，每次执行 (a) 中的代码时，除非您编辑源代码、更改值、重新编译并运行，否则 feet 和 inches 都将初始化为相同的值。另一方面，在 (b) 中，每次运行程序时，系统都会提示您输入 feet 和 inches 的值。因此，读取语句比赋值语句灵活得多。

有时有必要使用赋值语句初始化变量。尤其是当变量仅用于内部计算而不用于读取和存储数据时，情况更是如此。

请回顾，C++ 在声明变量时不会自动初始化变量。有些变量可以在声明时初始化，而其他变量则必须使用赋值语句或读取语句进行初始化。

**注意**
编译程序时，一些较新的 IDE 可能会发出警告消息，如果程序在未首先正确初始化变量的情况下使用了该变量的值。在这种情况下，如果您忽略警告并执行程序，程序可能会伴随错误消息异常终止。

**注意**
假设您想使用输入语句将字符存储到 `char` 变量中。在程序执行期间，当您输入字符时，不包括单引号。例如，假设 `ch` 是一个 `char` 变量。考虑以下输入语句：
`cin >> ch;`
如果您想使用此语句将 K 存储到 `ch` 中，在程序执行期间，您只需输入 K。同样，如果您想使用输入语句将字符串存储到 `string` 变量中，在程序执行期间，您只需输入字符串，不包括双引号。

## 示例 2-19

此示例进一步说明赋值语句和输入语句如何操作变量。考虑以下声明：

```
int count, temp;
double length, width, area;
char ch;
string name;
```

另外，假设以下语句按给定顺序执行。

- 1. count = 1;
- 2. count = count + 1;
- 3. cin >> length >> width;
- 4. area = length * width;
- 5. cin >> name;
- 6. length = length + 2;
- 7. width = 2 * length - 5 * width;
- 8. area = length * width;
- 9. cin >> ch;
- 10. temp = count + static_cast<int>(ch);

此外，假设输入为：
10.5 4.0 Amy A

此行有四个值，10.5、4.0、Amy 和 A，每个值都由空格与其他值分隔。

让我们现在确定最后一条语句执行后声明变量的值。为了明确显示特定语句如何更改变量的值，显示了每条语句执行后的变量值。（在图 2-4 中，框中的问号 [?] 表示框中的值未知。）

在语句 1 执行之前，所有变量均未初始化，如图 2-4 所示。

![](img/aa84ba351d82a9d82a66bc1df372151c_118_0.png)

图 2-4 语句 1 执行前的变量

接下来，我们显示每条语句执行后的变量值。

| 语句后 | 变量的值 | 语句 | 说明 |
|---|---|---|---|
| 1 | count=1, temp=?, length=?, width=?, area=?, ch=?, name=? | count = 1; | 将 1 存储到 count。 |
| 2 | count=2, temp=?, length=?, width=?, area=?, ch=?, name=? | count = count + 1; | count + 1 = 1 + 1 = 2。将 2 存储到 count。此语句用此新值替换 count 的旧值。 |
| 3 | count=2, temp=?, length=10.5, width=4.0, area=?, ch=?, name=? | cin >> length >> width; | 读取两个数字，即 10.5 和 4.0，并将第一个数字存储到 length，将第二个存储到 width。 |
| 4 | count=2, temp=?, length=10.5, width=4.0, area=42.0, ch=?, name=? | area = length * width; | length * width = 10.5 * 4.0 = 42.0。将 42.0 存储到 area。 |
| 5 | count=2, temp=?, length=10.5, width=4.0, area=42.0, ch=?, name=Amy | cin >> name; | 从键盘读取下一个输入 Amy，并将其存储到 name。 |
| 6 | count=2, temp=?, length=12.5, width=4.0, area=42.0, ch=?, name=Amy | length = length + 2; | length + 2 = 10.5 + 2 = 12.5。将 12.5 存储到 length。此语句用此新值替换 length 的旧值。 |
| 7 | count=2, temp=?, length=12.5, width=5.0, area=42.0, ch=?, name=Amy | width = 2 * length - 5 * width; | 2 * length - 5 * width = 2 * 12.5 - 5 * 4.0 = 5.0。将 5.0 存储到 width。此语句用此新值替换 width 的旧值。 |
| 8 | count=2, temp=?, length=12.5, width=5.0, area=62.5, ch=?, name=Amy | area = length * width; | length * width = 12.5 * 5.0 = 62.5。将 62.5 存储到 area。此语句用此新值替换 area 的旧值。 |
| 9 | count=2, temp=?, length=12.5, width=5.0, area=62.5, ch=A, name=Amy | cin >> ch; | 从键盘读取下一个输入 A，并将其存储到 ch。 |
| 10 | count=2, temp=67, length=12.5, width=5.0, area=62.5, ch=A, name=Amy | temp = count + static_cast<int>(ch); | count + static_cast<int>(ch) = 2 + static_cast<int>('A') = 2 + 65 = 67。将 67 存储到 temp。 |

**注意** 当程序出错且生成的结果不是您预期的结果时，您应该对为变量赋值的语句进行演练。示例 2-19 说明如何对程序进行演练。这是一种非常有效的调试技术。本书配套网站包含一个 C++ 程序，该程序显示示例 2-19 开头列出的 10 条语句的效果。该程序名为 Example_2_19.cpp。

**注意** 如果将计算结果为浮点值的表达式的值（未使用强制转换运算符）赋给类型为 int 的变量，则小数部分将被丢弃。在这种情况下，编译器很可能会发出关于隐式类型转换的警告消息。

