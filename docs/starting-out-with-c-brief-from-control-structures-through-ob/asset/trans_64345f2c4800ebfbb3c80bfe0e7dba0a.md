

在这个程序中，客户编号预期由三个字母字母后跟四个数字数字组成。testNum 函数接受一个数组参数，并使用第 45 到 49 行中的以下循环测试前三个字符：

```
for (count = 0; count < 3; count++)
{
    if (!isalpha(custNum[count]))
        return false;
}
```

isalpha 函数在其参数为字母字符时返回 true。if 语句中使用了 ! 运算符来确定被测试的字符是否不是字母。如果前三个字符中的任何一个符合此情况，函数 testNum 返回 false。同样，接下来的四个字符会被测试以确定它们是否为数字数字，使用第 52 到 56 行中的以下循环：

```
for (count = 3; count < size - 1; count++)
{
    if (!isdigit(custNum[count]))
        return false;
}
```

isdigit 函数在其参数为 0 到 9 中任何数字的字符表示时返回 true。再次使用 ! 运算符来确定被测试的字符不是数字。如果最后四个字符中的任何一个符合此情况，函数 testNum 返回 false。如果客户编号格式正确，函数将循环遍历两个循环而不返回 false。在这种情况下，函数中的最后一行是 return true 语句，指示客户编号有效。

## 10.2 字符大小写转换

概念：C++ 库提供用于将字符转换为大写或小写的函数。

C++ 库提供两个函数，toupper 和 tolower，用于转换字符的大小写。这些函数在表 10-2 中描述。（这些函数在头文件 cctype 中原型化，因此请务必包含它。）

| 函数 | 描述 |
| :--- | :--- |
| toupper | 返回其参数的大写等效字符。 |
| tolower | 返回其参数的小写等效字符。 |

表 10-2 中的每个函数都接受一个单字符参数。如果参数是小写字母，toupper 函数返回其大写等效字符。例如，以下语句将在屏幕上显示字符 A：

```
cout << toupper('a');
```

如果参数已经是大写字母，toupper 将其原样返回。以下语句会导致显示字符 z：

```
cout << toupper('z');
```

传递给 toupper 的任何非字母参数都将原样返回。以下每个语句都会不做任何更改地显示 toupper 的参数：

```
cout << toupper('*'); // Displays *
cout << toupper('&'); // Displays &
cout << toupper('7'); // Displays 7
```

toupper 和 tolower 并不会实际导致字符参数发生变化，它们只是返回参数的大写或小写等效字符。例如，在以下程序段中，变量 letter 被设置为值 'A'。tolower 函数返回字符 'a'，但 letter 仍然包含 'A'。

```
char letter = 'A';
cout << tolower(letter) << endl;
cout << letter << endl;
```

这些语句将导致显示以下内容：

```
a
A
```

程序 10-3 在输入验证循环中演示了 toupper 函数。

### Program 10-3

```
// This program calculates the area of a circle. It asks the user
// if he or she wishes to continue. A loop that demonstrates the
// toupper function repeats until the user enters 'y', 'Y',
// 'n', or 'N'.
#include <iostream>
#include <cctype>
#include <iomanip>
using namespace std;

int main()
{
    const double PI = 3.14159; // Constant for pi
    double radius; // The circle's radius
    char goAgain; // To hold Y or N

    cout << "This program calculates the area of a circle.\n";
    cout << fixed << setprecision(2);

    do
    {
        // Get the radius and display the area.
        cout << "\nEnter the circle's radius: ";
        cin >> radius;
        cout << "The area is " << (PI * radius * radius);
        cout << endl;

        // Does the user want to do this again?
        cout << "Calculate another? (Y or N) ";
        cin >> goAgain;
        // Validate the input.
        while (toupper(goAgain) != 'Y' && toupper(goAgain) != 'N')
        {
           cout << "Please enter Y or N: ";
           cin >> goAgain;
        }
    } while (toupper(goAgain) == 'Y');
    return 0;
}
```

### 程序输出，示例输入以粗体显示

This program calculates the area of a circle.
Enter the circle's radius: **10** [回车]
The area is 314.16
Calculate another? (Y or N) **b** [回车]
Please enter Y or N: **y** [回车]
Enter the circle's radius: **1** [回车]
The area is 3.14
Calculate another? (Y or N) **n** [回车]

在第 28 行和第 29 行，系统提示用户输入 Y 或 N，以指示是否要计算另一个面积。我们不希望程序如此挑剔，以至于只接受大写 Y 或大写 N。小写 y 或小写 n 也是可接受的。

输入验证循环必须编写为拒绝除 'Y'、'y'、'N' 或 'n' 以外的任何内容。一种方法是在四个关系表达式中测试 goAgain 变量，如下所示：

```
while (goAgain != 'Y' && goAgain != 'y' && goAgain != 'N' && goAgain != 'N')
```

尽管这段代码没有问题，我们可以使用 toupper 函数获取 goAgain 的大写等效字符，并只进行两次比较。这是在第 32 行采用的方法：

```
while (toupper(goAgain) != 'Y' && toupper(goAgain) != 'N')
```

另一种方法是使用 tolower 函数获取 goAgain 的小写等效字符。这是一个示例：

```
while (tolower(goAgain) != 'y' && tolower(goAgain) != 'n')
```

任一种方法都会产生相同的结果。

### 检查点

- 10.1 为以下每个函数编写简短描述：
- isalpha
- isalnum
- isdigit
- islower
- isprint
- ispunct
- isupper
- isspace
- toupper
- tolower

- 10.2 编写一条语句，将 char 变量 big 的内容转换为小写。转换后的值应赋给变量 little。

- 10.3 编写一个 if 语句，如果变量 ch 包含数字，则显示单词 "数字"。否则，应显示 "不是数字。"。

- 10.4 以下语句的输出是什么？
- cout << toupper(tolower('A'));

- 10.5 编写一个循环，询问用户 "您是否要重复程序或退出？(R/Q)"。循环应重复，直到用户输入 R 或 Q（不区分大小写）。

## 10.3 C-字符串内部存储回顾

概念：在 C++ 中，C-字符串是存储在连续内存位置并以空字符终止的字符序列。

在本节中，我们将讨论字符串、字符串字面量和 C-字符串。虽然您以前遇到过这些术语，但请确保理解每个术语的含义以及它们之间的区别。

字符串是描述任何连续字符序列的通用术语。一个单词、一个句子、一个人姓名和一首歌曲的标题都是字符串。在程序中，字符串可能是常量或变量性质，并可以以多种方式存储。

字符串字面量或字符串常量是程序中字符串的字面表示。在 C++ 中，字符串字面量用双引号括起来，例如：

> "您的名字是什么？"

C-字符串一词描述的是字符存储在连续内存位置并后跟空字符（或空终止符）的字符串。请回顾，空字符或空终止符是一个存储 ASCII 码 0 的字节。例如，图 10-1 说明了字符串 "Bailey" 在内存中作为 C-字符串的存储方式。

### Figure 10-1

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_574_0.png)

> 注意：请记住，\0（"斜杠零"）是表示空终止符的转义序列。它代表 ASCII 码 0。

空终止符的目的是标记 C-字符串的结束。没有它，函数将无法知道 C-字符串参数的长度。

### 字符串字面量

字符串字面量或字符串常量用一组双引号（" "）括起来。例如，这里有五个字符串字面量：

- "祝您愉快。"
- "您的名字是什么？"
- "John Smith"
- "请输入您的年龄："
- "零件编号 4501789"

程序中的所有字符串字面量都作为 C-字符串存储在内存中，并自动追加空终止符。例如，请查看程序 10-4。

### Program 10-4

```
// This program contains string literals.
#include <iostream>
using namespace std;

int main()
{
   char again;

   do
   {
      cout << "C++ programming is great fun!" << endl;
      cout << "Do you want to see the message again? ";
      cin >> again;
   } while (again == 'Y' || again == 'y');

   return 0;
}
```

此程序包含两个字符串字面量：
"C++ programming is great fun!"
"Do you want to see the message again? "

虽然这些字符串未存储在数组中，但它们仍然是程序数据的一部分。第一个字符串占用 30 字节内存（包括空终止符），第二个字符串占用 39 字节。它们在内存中以以下形式出现：

