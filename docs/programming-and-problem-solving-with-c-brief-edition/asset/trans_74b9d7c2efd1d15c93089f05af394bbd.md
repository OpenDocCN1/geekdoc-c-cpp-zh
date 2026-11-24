

length 和 size 函数返回类型为 string::size_type 的无符号整数值。不过，大多数 C++ 编译器允许你将结果声明为 int 类型。

```
string firstName;
int len;
```

```
firstName = "Alexandra";
len = firstName.length();
```

在离开 length 和 size 函数之前，我们应当就标识符的大小写惯例做一些说明。在第 2 章给出的准则中，我们说过，在本书中，程序员定义的函数和数据类型的名称以大写字母开头。在后面章节中编写自己的函数和数据类型时，我们遵循这一惯例。然而，我们无法控制 C++ 标准库提供的项目的大小写。标准库中的标识符通常全部使用小写字母。

## 查找函数

find 函数在字符串中搜索特定子串的第一次出现，并返回一个无符号整数值（类型为 string::size_type），给出搜索结果。作为参数传递给函数的子串可以是字符串常量或字符串表达式。如果 str1 和 str2 为 string 类型，以下所有函数调用均有效：

```
str1.find("the") str1.find(str2) str1.find(str2 + "abc")
```

在三种情况下，都会搜索 str1，以查看指定的子串是否可以在其中找到。如果可以，函数返回匹配在 str1 中开始的位置。（位置从 0 开始编号，因此字符串中的第一个字符在位置 0，第二个字符在位置 1，依此类推。）对于成功的搜索，匹配必须精确，包括相同的大小写。如果找不到子串，函数将返回特殊值 string::npos，这是一个命名常量，意为“字符串中不存在的位置”。（string::npos 是 string::size_type 类型可能的最大值，在许多机器上是类似 4294967295 这样的数字。这个值适合表示“无效位置”，因为字符串操作不允许任何字符串变得这么长。）

给定以下代码段

```
string phrase;
string::size_type position;
phrase = "The dog and the cat";
```

语句

```
position = phrase.find("the");
```

将值 12 赋给 position，而语句

```
position = phrase.find("rat");
```

将值 string::npos 赋给 position，因为没有匹配项。

传递给 find 函数的参数也可以是 char 值。在这种情况下，find 在字符串中搜索该字符的第一次出现并返回其位置（如果未找到该字符，则返回 string::npos）。例如，以下程序

![](img/2f70687b46b1c97cd2f65c31b526af4b_149_0.png)

输出

![](img/2f70687b46b1c97cd2f65c31b526af4b_149_1.png)

这是 theString 中小写 a 第一次出现的位置。

以下是 find 函数调用的更多示例，假设已执行以下代码段：

```
string str1;
string str2;
str1 = "Programming and Problem Solving";
str2 = "gram";
```

| 函数调用 | 函数返回的值 |
|---|---|
| str1.find("and") | 12 |
| str1.find("Programming") | 0 |
| str2.find("and") | string::npos |
| str1.find("Pro") | 0 |
| str1.find("ro" + str2) | 1 |
| str1.find("Pr" + str2) | string::npos |
| str1.find( ' ' ) | 11 |

在第四个示例中，str1 中有两个子串 "Pro" 的副本，但 find 仅返回第一个副本的位置。还要注意，这些副本可以是独立的单词，也可以是单词的一部分——find 只是尝试匹配参数列表中给出的字符序列。最后一个示例表明，参数可以简单到只有一个字符，甚至是一个空格。

## 子串函数

substr 函数返回字符串的特定子串。假设 myString 为 string 类型，以下是一个示例函数调用：

```
myString.substr(5, 20)
```

第一个参数是一个无符号整数，指定字符串中的位置；第二个参数是一个无符号整数，指定所需子串的长度。函数返回从指定位置开始并延续第二个参数所给字符数的字符串片段。请注意，substr 不会更改 myString。相反，它返回一个新的临时字符串值，该值是字符串一部分的副本。以下是一些示例，假设已执行以下语句

```
myString = "Programming and Problem Solving":
```

已执行。

| 函数调用 | 函数返回值中包含的字符串 |
| :--- | :--- |
| myString.substr(0, 7) | "Program" |
| myString.substr(7, 8) | "ming and" |
| myString.substr(10, 0) | "" |
| myString.substr(24, 40) | "Solving" |
| myString.substr(40, 24) | 无；程序会以执行错误消息终止 |

在第三个示例中，指定长度为 0 会产生空字符串作为结果。第四个示例显示，如果第二个参数指定的字符数多于起始位置之后存在的字符数，会发生什么情况：substr 返回从起始位置到字符串末尾的字符。最后一个示例说明，第一个参数（位置）不能超过字符串的末尾。

因为 substr 返回 string 类型的值，你可以将其与连接运算符 (+) 一起使用，以复制字符串片段并将它们连接起来形成新字符串。find 和 length 函数在确定要作为参数传递给 substr 的字符串片段的位置和结束位置时很有用。

以下是一个使用 find 和 substr 将字符串拆分为部分的程序。

```
/* SubstrOps program
// This program demonstrates find and substr operations
//////////////////////////////////////////////////
#include <iostream>
#include <string> // For string type
using namespace std;

int main()
{
    string name = "Olivia Johnson Peterson";
    int index;
    index = name.find( ' ');
    cout << "First Name: " << name.substr(0, index) << endl;
    name = name.substr(index+1, name.length()-1);
    index = name.find( ' ');
    cout << "Middle Name: " << name.substr(0, index) << endl;
    name = name.substr(index+1, name.length()-1);
    cout << "Last Name: " << name;
    return 0;
}
```

输出：

![](img/2f70687b46b1c97cd2f65c31b526af4b_151_0.png)

该程序使用 `find` 定位第一个空格，并使用 `substr` 提取从第一个字符开始、一直到第一个空格之前的子串。该子串存储在 `firstName` 中。原始字符串被重新定义为包含第一个空格之后直到末尾的字符串。该过程重复以提取中间名。剩余字符串存储在 `lastName` 中。也许这个过程看起来微不足道——毕竟，我们本可以直接创建三个单独的字符串。然而，在第 4 章中，当我们研究如何从键盘读取字符串时，这个通用算法将证明在将输入字符串拆分为不同部分时很有用。

## 在字符串中访问字符：at 函数

有时，直接按位置访问字符会非常有用。C++ 允许我们轻松地做到这一点。你可以使用 `at` 函数访问字符串中的单个字符。以下是对该函数的示例调用：

```
someCharVariable = someString.at(somePosition);
```

在字符串中，第一个字符在位置 0，第二个字符在位置 1，依此类推。因此，`somePosition` 的值必须大于或等于 0，且小于或等于字符串长度减 1。例如，如果 `inputStr` 是字符串对象，`letter` 是 char 变量，则语句

```
letter = inputStr.at(2);
```

访问字符串中位置 2 处的字符（第三个字符）并将其复制到 letter。使用超出允许范围的值调用 at 会生成错误消息。

## 转换为小写和大写

在处理字符数据时，你有时可能需要将小写字母转换为大写，或者反之亦然。幸运的是，进行这些转换所需的编程技术很简单——只需简单调用一个库函数即可。通过头文件 <cctype>，标准库提供了两个名为 toupper 和 tolower 的值返回函数。以下是它们的描述：

| 头文件 | 函数 | 函数类型 | 函数值 |
| :--- | :--- | :--- | :--- |
| <cctype> | toupper (ch) | char* | 如果 ch 是小写字母，则为 ch 的大写等效字符；否则为 ch |
| <cctype> | tolower (ch) | char | 如果 ch 是大写字母，则为 ch 的小写等效字符；否则为 ch |

*从技术上讲，参数和返回值均为 int 类型。从概念上讲，这些函数操作字符数据。*

如果条件不满足，每个函数返回的值只是原始字符。例如，tolower(‘M’) 返回字符 ‘m’，而 tolower(‘+’) 返回 ‘+’。

以下程序使用 toupper 确保字符串的首字母大写。首先访问首字母并将其更改为大写。然后，将字符串与删除第一个字符后的原始字符串进行连接。

```cpp
//************************************************************
// This program demonstrates the use of substr and toupper
//************************************************************
#include <iostream>
#include <string>
#include <cctype>
using namespace std;

int main()
{
   string firstName = "mary";
   string lastName = "melrose";
   char ch;

   ch = toupper(lastName.at(0));
   lastName = ch + lastName.substr(1, lastName.length());
   ch = toupper(firstName.at(0));
   firstName = ch + firstName.substr(1, firstName.length());
   cout << firstName << " " <<
   lastName << endl;
   return 0;
}
```

