

## 程序 2-7（续）

### 程序输出

The value of number is 5
Now the value of number is 7

让我们更仔细地看看这个程序。首先看第 7 行。

```
int number;
```

这称为变量定义。它告诉编译器变量的名称以及它将保存的数据类型。请注意，定义先给出数据类型，然后是变量名，并以分号结尾。该变量的名称为 number。单词 int 代表 integer，因此 number 只能用于保存整数。

> 注意：程序中使用的每个变量都必须有定义。在 C++ 中，变量定义可以出现在程序中的任何位置，只要它在变量被使用之前出现即可。稍后你将学习定义变量的最佳位置。

现在看第 9 行。

```
number = 5;
```

这是一条赋值语句，= 符号称为赋值运算符。该运算符将其右侧的值（5）复制到其左侧命名的变量（number）中。这一行不会在计算机屏幕上打印任何内容。它在后台静默运行，将值存储在 RAM 中。此行执行后，number 将被设置为 5。

> 注意：赋值语句左侧的项必须是变量。说 5 = number; 是不正确的；

现在看第 10 行。

```
cout << "The value of number is " << number << endl;
```

请注意，发送到 cout 的第一个项周围有引号。这让 C++ 知道它是一个字符串，并且应按原样显示。发送到 cout 的第二个项是变量名。

当你将变量名发送到 cout 时，它会打印变量的内容，因此会显示以下行。

The value of number is 5

回顾第 1 章，变量之所以称为变量，是因为它们的值可以改变。第 12 行的赋值语句用 7 替换了 number 中存储的先前值。

```
number = 7;
```

因此，第 13 行的最终 cout 语句

```
cout << "Now the value of number is " << number << endl;
```

会导致打印以下输出。

Now the value of number is 7

## 2.5 字面量

**概念：** 字面量是直接写入程序代码中的一段数据。

字面量是直接写入程序代码中的一段数据。字面量最常见的用途之一是给变量赋值。在程序 2-7 中，以下语句将字面量值 5 赋给了变量 number。

`number = 5;`

字面量的另一个常见用途是在屏幕上显示内容。在程序 2-7 中，一个字符串字面量被发送到 cout 以显示以下单词

`The value of number is`

字面量可以是字符、字符串或数值。程序 2-8 使用了一个变量和多个字面量。

```cpp
// This program uses integer literals, string literals, and a variable.
#include <iostream>
using namespace std;

int main()
{
   int apples;

   apples = 20;
   cout << "On Sunday we sold " << apples << " bushels of apples. \n";
   apples = 15;
   cout << "On Monday we sold " << apples << " bushels of apples. \n";
   return 0;
}
```

```
On Sunday we sold 20 bushels of apples.
On Monday we sold 15 bushels of apples.
```

当然，变量是 apples。表 2-3 列出了程序中的字面量。

| 整数字面量 | 字符串字面量 |
| :--- | :--- |
| 20 | "On Sunday we sold" |
| 15 | "On Monday we sold" |
| 0 | "bushels of apples. \n" |

## 有时数字并不是数字

如程序 2-7 和 2-8 所示，在一个或多个单词周围加上引号会使它们成为字符串字面量。当字符串字面量被发送到 cout 时，它们会按引号内的原样打印。你可能已经注意到，endl 流操作符编写时周围没有引号。如果我们在程序中放入以下行，它将打印出单词 endl，而不是导致后续输出从新行开始。

```
cout << "endl"; // Wrong!
```

事实上，在任何不打算作为字符串的内容周围加上双引号都会导致某种类型的错误。

例如，在程序 2-8 的第 9 行，整数字面量 20 被用于将值 20 赋给变量 apples。以这种方式编写语句是不正确的：

```
apples = "20"; // Wrong!
```

加上引号后，20 不再是整数。它是一个字符串。因为 apples 被定义为整数变量，所以只能在其中存储整数。整数 20 和字符串“20”不是同一回事。数字可以表示为字符串这一事实经常让初学者感到困惑。只需记住，字符串是供人类阅读的。它们要打印在计算机屏幕或纸上。然而，数字主要用于数学运算。你不能对字符串进行数学运算，也不能在将数字转换为字符串之前在屏幕上显示数字。幸运的是，当你向 cout 发送数字时，它会自动处理此转换。

### 检查点

- 2.6 以下哪些是合法的 C++ 赋值语句？
  - a. a = 7;
  - b. 7 = a;
  - c. 7 = 7;

2.7 列出以下出现的所有变量和字面量。

```
int main()
{
   int little;
   int big;
   little = 2;
   big = 2000;
   cout << "The little number is " << little << endl;
   cout << "The big number is " << big << endl;
   return 0;
}
```

2.8 当上述 main 函数运行时，屏幕上会显示什么？

2.9 当以下 main 函数运行时，屏幕上会显示什么？

```
int main()
{
   int number;

   number = 712;
   cout << "The value is " << "number" << endl;
   return 0;
}
```

## 2.6 标识符

**概念：** 变量名应指示变量的用途。

*标识符* 是程序员定义的名称，代表程序中的某个元素。变量名是标识符的示例。在 C++ 中，你可以选择自己的变量名，只要不使用任何 *关键字* 即可。关键字构成了语言的“核心”并具有特定用途。表 2-4 显示了 C++ 关键字的完整列表。请注意，它们都是小写。

| alignas | const | for | private | throw |
| :--- | :--- | :--- | :--- | :--- |
| alignof | constexpr | friend | protected | true |
| and | const_cast | goto | public | try |
| and_eq | continue | if | register | typedef |
| asm | decltype | inline | reinterpret_cast | typeid |
| auto | default | int | return | typename |
| bitand | delete | long | short | union |
| bitor | do | mutable | signed | unsigned |
| bool | double | namespace | sizeof | using |
| break | dynamic_cast | new | static | virtual |
| case | else | noexcept | static_assert | void |
| catch | enum | not | static_cast | volatile |
| char | explicit | not_eq | struct | wchar_t |
| char16_t | export | nullptr | switch | while |
| char32_t | extern | operator | template | xor |
| class | false | or | this | xor_eq |
| compl | float | or_eq | thread_local | |

你应始终为变量选择指示其用途的名称。你可能会想给变量起如下名称：

```
int x;
```

然而，相当不具描述性的名称 x 无法透露变量的用途。以下是更好的示例。

```
int itemsOrdered;
```

名称 `itemsOrdered` 让任何阅读程序的人都能了解变量的用途。这种编码方式有助于生成自文档化程序，这意味着你只需阅读代码就能了解程序在做什么。因为现实世界中的程序通常有数千行代码，因此它们尽可能自文档化非常重要。

你可能已经注意到变量名 `itemsOrdered` 中大小写字母的混合。虽然所有 C++ 关键字都必须用小写编写，但你可以在变量名中使用大写字母。

将 `itemsOrdered` 中的 `O` 大写的原因是为了提高可读性。通常“items ordered”是两个单词。但是，变量名中不能有空格，因此必须将两个单词合并为一个。当将“items”和“ordered”粘合在一起时，你会得到如下的变量定义：

```
int itemsOrdered;
```

将第二个单词及其后任何单词的首字母大写，使 `itemsOrdered` 等变量名更易读，并且是本书用于命名变量的惯例。但是，这种编码风格不是必需的。你可以自由使用全小写字母、全大写字母或两者的任何组合。事实上，有些程序员使用下划线字符来分隔变量名中的单词，如下所示。

```
int items_ordered;
```

### 合法标识符

无论你采用哪种风格，都要保持一致，并使变量名尽可能合理。所有 C++ 标识符都必须遵循以下一些具体规则。

- 第一个字符必须是 a 到 z、A 到 Z 的字母之一，或下划线字符 (_)。
- 在第一个字符之后，你可以使用 a 到 z 或 A 到 Z 的字母、0 到 9 的数字或下划线。
- 大写和小写字符是不同的。这意味着 `ItemsOrdered` 与 `itemsOrdered` 不同。

表 2-5 列出了变量名，并指示每个在 C++ 中是否合法。

## 表 2-5 一些 C++ 变量名

| 变量名 | 合法或非法 |
| :--- | :--- |
| dayOfWeek | 合法。 |
| 3dGraph | 非法。变量名不能以数字开头。 |
| _employee_num | 合法。 |
| June1997 | 合法。 |
| Mixture#3 | 非法。变量名只能使用字母、数字和下划线。 |

