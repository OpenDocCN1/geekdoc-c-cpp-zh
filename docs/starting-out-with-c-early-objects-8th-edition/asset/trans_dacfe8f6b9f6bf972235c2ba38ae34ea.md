

### 图 3-6

![](img/34e6087a6b084e502c9233c5b61bc3ee_149_0.png)

当第 4 行中的 `cin >>` 语句读取用户输入的数据时，它在遇到换行符时停止。换行符未被读取，但仍留在键盘缓冲区中。从键盘读取数据的输入语句仅在键盘缓冲区为空时才等待用户输入值，但现在它不为空。当第 6 行中的 `cin.get` 函数执行时，它从之前输入操作停止的位置开始读取键盘缓冲区，并找到换行符。因此它使用该换行符，并不等待用户输入另一个值。您可以通过使用下一节中描述的 `cin.ignore` 函数来补救这种情况。

### 使用 cin.ignore

`cin.ignore` 函数告诉 `cin` 对象跳过键盘缓冲区中的一个或多个字符。其一般形式如下：

```
cin.ignore(n, c);
```

括号中显示的参数是可选的。如果使用它们，n 是整数，c 是字符。它们告诉 `cin` 跳过 n 个字符，或直到遇到字符 c。例如，以下语句导致 `cin` 跳过接下来的 20 个字符，或直到遇到换行符，以先发生者为准：

```
cin.ignore(20, '\n');
```

如果不使用任何参数，cin 将只跳过下一个字符。示例如下：

```
cin.ignore();
```

以前当 `cin >>` 和 `cin.get` 语句混合使用时出现的问题，可以通过在 `cin >>` 语句后插入 `cin.ignore` 语句来避免，如下所示。这会绕过 `cin >>` 留下的换行符，迫使 `cin.get` 等待用户输入另一个字符。

```
cout << "Enter a number: ";
cin >> number;
cin.ignore(); // Skip the newline character
cout << "Enter a character: ";
cin.get(ch);
cout << "Thank You!" << endl;
```

### 有用的 string 成员函数和运算符

C++ string 对象也拥有许多成员函数。例如，如果您想知道存储在 string 对象中的字符串的长度，可以调用该对象的 `length` 成员函数。以下是使用示例。

```
string state = "New Jersey";
int size = state.length();
```

第一条语句创建一个名为 `state` 的 `string` 对象，并用字符串“New Jersey”对其进行初始化。第二条语句定义一个名为 `size` 的 `int` 变量，并用 `state` 对象中字符串的长度对其进行初始化。此代码执行后，`size` 变量将保存值 10。“New”和“Jersey”之间的空格是一个字符，并且与其他任何字符一样被计数。另一方面，您在第 2 章中学习的标记字符串字面量末尾的 ‘\0’ 空字符不被计数。

另一个有用的成员函数是 `assign`。该函数的一个版本允许您将一组重复字符分配给字符串，而无需计算字符。例如，假设您已声明一个名为 `spaces` 的 `string` 对象，并希望为其分配 22 个空格。您可以使用这样的字符串字面量来完成：

```
spaces = " ";
```

然而，在字符串字面量中计算要包含的空格数量很繁琐，且容易数错。使用 `string` 类的 `assign` 成员函数会容易得多，如下所示。

```
spaces.assign(22, ' ');
```

`string` 类还具有用于处理字符串的特殊运算符。其中之一是 `+` 运算符。

您已经使用 `+` 运算符来相加两个数值。因为字符串不能相加，当此运算符用于字符串操作数时，它会将它们 *连接* 在一起，即将它们合并。假设程序中有以下定义和初始化。

```
string greeting1 = "Hello ",
       greeting2;
string word1   = "World";
string word2   = "People";
```

以下语句说明字符串连接的工作原理。

```
greeting2 = greeting1 + word1; // greeting2 now holds "Hello World"
greeting1 = greeting1 + word2; // greeting1 now holds "Hello People"
```

请注意，存储在 `greeting1` 中的字符串以空格作为其最后一个字符。如果没有该空格，`greeting2` 将被分配字符串“HelloWorld”。

最后一条语句也可以使用 `+=` 复合赋值运算符来编写，如下所示：

```
greeting1 += word2;
```

程序 3-25 使用了我们刚刚介绍的 `string` 类成员函数和字符串连接运算符。您将在后续章节中了解许多其他有用的 `string` 类成员函数和运算符。

```
1 // This program displays the user's name surrounded by stars.
2 // It uses the + operator and several string class member functions.
3 #include <iostream>
4 #include <string> // Header file needed to use string objects
5 using namespace std;
```

### 程序 3-25（续）

```
int main()
{
    string firstName, lastName, fullName;
    string stars;
    int numStars;

    cout << "Please enter your first name: ";
    getline(cin, firstName);

    cout << "Please enter your last name: ";
    getline(cin, lastName);

    fullName = firstName + " " + lastName;

    numStars = fullName.length();
    stars.assign(numStars, '*');

    cout << endl;
    cout << stars << endl;
    cout << fullName << endl;
    cout << stars << endl;

    return 0;
}
```

**带有示例输入的程序输出（示例输入以粗体显示）**
请输入您的名字：**玛丽·露**[回车]
请输入您的姓氏：**圣·热尔曼**[回车]

*********************************
Mary Lou St. Germaine
*********************************

### 3.9 使用 C 字符串

**概念：** C 字符串提供了另一种存储和处理字符串的方式。

在 C 语言中，以及在引入 `string` 类之前的 C++ 中，字符串是作为一组单独字符存储的。会设置一组连续的 1 字节内存单元来存放它们，每个单元仅存放字符串中的一个字符。这样一组内存单元称为一个 *数组*。您将在第 8 章中了解更多数组的内容，但目前您只需要知道如何设置一个数组，并使用它来存放和处理构成字符串的字符。

由于这是在 C 中创建字符串变量的方式，以这种方式定义的字符串称为 C 字符串。以下语句将 `word` 定义为将保存 C 字符串的字符数组，并将其初始化为 "Hello"。

```
char word[10] = "Hello";
```

请注意，定义 word 的方式与定义任何其他变量的方式相似。首先指定数据类型，然后给出变量名。唯一的区别是变量名后面的 [10]。这称为大小说明符。它告诉要设置多少个内存单元来存放 C 字符串中的字符。

与字符串字面量一样，空字符会自动追加到 C 字符串的末尾以标记其结束。图 3-7 显示了 word 变量在内存中的内容。请注意，10 个内存单元的编号为 0–9。

### 图 3-7

| H | e | l | l | o | \0 | | | |
|---|---|---|---|---|---|---|---|---|---|
| [0] | [1] | [2] | [3] | [4] | [5] | [6] | [7] | [8] | [9] |

因为必须为空终止符保留一个空间，word 只能容纳最多九个字符的字符串。

与 string 对象一样，C 字符串可以使用 cin 输入其内容，并可以使用 cout 显示其内容。程序 3-26 说明了这一点。因为第 8 行中变量名被定义为具有 12 个内存单元，它可以存储最多 11 个字符的姓名。请注意，使用 C 字符串不需要特殊的头文件。

### 程序 3-26

```
// This program uses cin >> to read a word into a C-string.
#include <iostream>
using namespace std;

int main()
{
   const int SIZE = 12;
   char name[SIZE]; // name is a set of 12 memory cells

   cout << "Please enter your first name: ";
   cin >> name;
   cout << "Hello, " << name << endl;
   return 0;
}
```

**带有示例输入的程序输出（示例输入以粗体显示）**

> 请输入您的名字：Sebastian[回车]
> Hello, Sebastian

除了使用 `cin >>` 和 `cout <<` 进行输入和显示之外，使用 string 对象和 C 字符串的几乎所有其他方面都不同。这是因为 `string` 类包含函数和运算符，使程序员无需担心处理字符串的许多细节。然而，使用 C 字符串时，处理这些事项是程序员的责任。

由于 C 字符串比 string 对象更难使用，您可能会想知道为什么要学习它们。有两个原因。首先，您可能会遇到使用它们的旧程序，因此您需要理解它们。其次，即使

