

## 有时候数字并不是数字

如程序 2-7 所示，在变量名周围加上引号会使其成为字符串字面量。当字符串字面量被发送到 cout 时，它们会按照引号内出现的样子原样打印。你可能已经注意到，endl 流操纵器的书写周围没有加引号。如果我们在程序中放入以下行，它会打印出单词 endl，而不是导致后续输出从新行开始。

```
cout << "endl"; // Wrong!
```

事实上，将双引号放在任何不打算作为字符串的内容周围都会创建某种类型的错误。例如，在程序 2-7 中，数字 5 被赋值给了变量 number。以这种方式编写赋值语句将是不正确的：

```
number = "5"; // Wrong!
```

在这一行中，5 不再是整数。它是一个字符串。因为 number 被定义为整数变量，你只能在其中存储整数。整数 5 和字符串 "5" 不是同一件事。

数字可以表示为字符串这一事实经常让初学者感到困惑。请记住，字符串是供人类阅读的。它们要打印在计算机屏幕或纸上。然而，数字主要用于数学运算。你不能对字符串进行数学运算，也不能在不先将数字转换为字符串的情况下在屏幕上显示数字。幸运的是，当你向 cout 发送数字时，它会自动处理这种转换。

## 字面量

变量之所以被称为“变量”，是因为其值可能会改变。另一方面，字面量是在程序执行期间无法更改的值。出于这个原因，字面量也被称为常量。许多程序员在字面量持有字符串或字符时称其为字面量，在持有数字（如整数）时称其为常量。程序 2-8 包含整数常量、字符串字面量和一个变量。

### 程序 2-8

```
// This program uses integer constants, string literals, and a variable.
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

### 程序 2-8（续）

```
Program Output
On Sunday we sold 20 bushels of apples.
On Monday we sold 15 bushels of apples.
```

当然，变量是 apples。表 2-3 列出了程序中找到的字面量。

| 整数常量 | 字符串字面量 |
|---|---|
| 20 | "On Sunday we sold" |
| 15 | "On Monday we sold" |
| 0 | "bushels of apples. \n" |

字面量用于什么？正如你从程序 2-8 中所见，它们通常用于将已知值存储在变量中，并在屏幕上显示消息。

## 检查点

- 2.6 以下哪些是合法的 C++ 赋值语句？
  - a. a = 7;
  - b. 7 = a;
  - c. 7 = 7;

- 2.7 列出以下内容中出现的所有变量和字面量。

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

- 2.8 当上述 main 函数运行时，屏幕上会显示什么？

- 2.9 当以下 main 函数运行时，屏幕上会显示什么？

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

> **概念：** 变量名应指示变量的用途。

标识符是程序员定义的名称，代表程序中的某个元素。变量名是标识符的示例。在 C++ 中，你可以选择自己的变量名，只要不使用任何 C++ 关键字。关键字构成了语言的“核心”，并具有特定用途。表 2-4 显示了 C++ 关键字的完整列表。请注意，它们都是小写。

| and | continue | if | public | try |
|:---|:---|:---|:---|:---|
| and_eq | default | inline | register | typedef |
| asm | delete | int | reinterpret_cast | typeid |
| auto | do | long | return | typename |
| bitand | double | mutable | short | union |
| bitor | dynamic_cast | namespace | signed | unsigned |
| bool | else | new | sizeof | using |
| break | enum | not | static | virtual |
| case | explicit | not_eq | static_cast | void |
| catch | export | operator | struct | volatile |
| char | extern | or | switch | wchar_t |
| class | false | or_eq | template | while |
| compl | float | private | this | xor |
| const | for | protected | throw | xor_eq |
| const_cast | friend | | true | |

你应始终为变量选择指示其用途的名称。你可能会想给变量起这样的名字：

```
int x;
```

然而，这个相当不具描述性的名称 x 没有任何关于变量用途的线索。这里是一个更好的示例：

```
int itemsOrdered;
```

名称 itemsOrdered 让任何阅读程序的人都能了解变量的用途。这种编码方式有助于产生自文档化程序，这意味着你只需阅读代码就能了解程序在做什么。由于现实世界中的程序通常有数千行代码，因此它们尽可能自文档化非常重要。

你可能已经注意到变量名 itemsOrdered 中大小写字母的混合。虽然 C++ 的所有关键字都必须用小写编写，但你可以在变量名中使用大写字母。

itemsOrdered 中的 o 之所以大写，是为了提高可读性。通常，“items ordered”是两个词。然而，变量名中不能有空格，因此这两个词必须合并为一个。当“items”和“ordered”粘在一起时，你会得到一个如下所示的变量定义：

```
int itemsordered;
```

将第二个词及其后续词的首字母大写，使得像 `itemsOrdered` 这样的变量名更易于阅读，并且是本书中用于命名变量的惯例。然而，这种编码风格不是必需的。你可以自由使用全小写字母、全大写字母或两者的任何组合。事实上，一些程序员使用下划线字符来分隔变量名中的单词，如下所示，

```
int items_ordered;
```

### 合法标识符

无论你采用哪种风格，都要保持一致，并使变量名尽可能合理。以下是所有 C++ 标识符必须遵循的一些具体规则。

- 第一个字符必须是 a 到 z、A 到 Z 的字母之一，或下划线字符 (_)。
- 在第一个字符之后，你可以使用 a 到 z 或 A 到 Z 的字母、0 到 9 的数字，或下划线。
- 大写和小写字符是不同的。这意味着 `itemsOrdered` 与 `itemsordered` 不同。

表 2-5 列出了变量名，并指示每个在 C++ 中是合法还是非法。

| 变量名 | 合法或非法 |
|---|---|
| dayOfWeek | 合法。 |
| 3dGraph | 非法。变量名不能以数字开头。 |
| _employee_num | 合法。 |
| June1997 | 合法。 |
| Mixture#3 | 非法。变量名只能使用字母、数字和下划线。 |

## 2.7 整数数据类型

> **概念：** 有多种不同的数据类型。变量根据其数据类型分类，这决定了可以在其中存储的信息类型。整数变量只能存储整数。

计算机程序从现实世界中收集数据片段，并以各种方式操纵它们。有多种不同的数据类型。例如，在数值信息领域，有整数和小数。有负数和正数。然后是文本信息。例如，姓名和地址，

