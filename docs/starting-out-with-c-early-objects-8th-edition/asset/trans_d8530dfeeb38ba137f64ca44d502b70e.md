

## 程序 12-16

```
1 // This program demonstrates the MyString class. Be sure to
2 // compile this program with mystring.cpp.
3 #include <iostream>
4 #include "mystring.h"
5 using namespace std;
6
7 int main()
8 {
9     MyString name1("Billy"), name2("Sue");
10    MyString name3("Joe");
11    MyString string1("ABC"), string2("DEF");
12
13    cout << "name1: " << name1.getValue() << endl;
14    cout << "name2: " << name2.getValue() << endl;
15    cout << "name3: " << name3.getValue() << endl;
16    cout << "string1: " << string1.getValue() << endl;
17    cout << "string2: " << string2.getValue() << endl;
18    if (name1 == name2)
19        cout << "name1 is equal to name2.\n";
20    else
21        cout << "name1 is not equal to name2.\n";
22    if (name3 == "Joe")
23        cout << "name3 is equal to Joe.\n";
24    else
25        cout << "name3 is not equal to Joe.\n";
26    if (string1 > string2)
27        cout << "string1 is greater than string2.\n";
28    else
29        cout << "string1 is not greater than string2.\n";
30    if (string1 < string2)
31        cout << "string1 is less than string2.\n";
32    else
33        cout << "string1 is not less than string2.\n";
34    if (string1 >= string2)
35        cout << "string1 is greater than or equal to "
36            << "string2.\n";
37    else
38        cout << "string1 is not greater than or equal to "
39            << "string2.\n";
40    if (string1 >= "ABC")
41        cout << "string1 is greater than or equal to "
42            << "ABC.\n";
43    else
44        cout << "string1 is not greater than or equal to "
45            << "ABC.\n";
46    if (string1 <= string2)
47        cout << "string1 is less than or equal to "
48            << "string2.\n";
49    else
50        cout << "string1 is not less than or equal to "
51            << "string2.\n";
52    if (string2 <= "DEF")
53        cout << "string2 is less than or equal to "
54        << "DEF.\n";
55    else
56        cout << "string2 is not less than or equal to "
57        << "DEF.\n";
58    return 0;
59 }
```

## 程序输出

```
name1: Billy
name2: Sue
name3: Joe
string1: ABC
string2: DEF
name1 is not equal to name2.
name3 is equal to Joe.
string1 is not greater than string2.
string1 is less than string2.
string1 is not greater than or equal to string2.
string1 is greater than or equal to ABC.
string1 is less than or equal to string2.
string2 is less than or equal to DEF.
```

## 12.7 高级软件企业案例研究

你是高级软件企业的一名暑期实习生，你的老板要求你开发一个能够格式化美元金额字符串表示的函数。具体来说，他希望你在字符串的适当位置添加逗号和美元符号（$）。例如，当函数接收到值为 "1084567.89" 的字符串对象或 C 字符串时，它应返回字符串 "$1,084,567.89"。

在审查了表 12-6 中列出的 String 类成员并仔细考虑问题后，你决定使用 find 方法。这将让你找到输入字符串中小数点的索引。从该点开始，你可以在字符串中向前回溯，每隔三个位置插入一个逗号。然后通过在开头插入一个 $ 符号来完成。很快，你就得到了解决方案以及程序 12-17 清单中所示的演示程序。

## 程序 12-17

```
1 // This program demonstrates the use of the string find
2 // and insert member functions.
3 #include <iostream>
4 #include <string>
5 using namespace std;
6
7 string dollarFormat(string ); // Prototype
8
int main(void)
{
    string input; // User input
    // Get the dollar amount from the user
    cout << "Enter a dollar amount in the form nnnn.nn : ";
    cin >> input;
    // Display the formatted dollar amount
    cout << "Formatted amount: " << dollarFormat(input) << endl;
    return 0;
}
//****************************************************************
// Returns a $-formatted version of the input string *
//****************************************************************
string dollarFormat(string original)
{
    string formatted = original;
    int dp = formatted.find('.'); // Position of decimal point
    int pos = dp; // Search for comma position
    while (pos > 3)
    {
        pos = pos - 3;
        formatted.insert(pos, ",");
    }
    formatted.insert(0, "$");
    return formatted;
}
```

## 程序输出（示例输入以粗体显示）

输入美元金额，格式为 nnnn.nn：1084567.89[回车]
以下是格式化后的金额：$1,084,567.89

## 12.8 将所有内容联系起来：程序执行环境

大多数操作系统为每个正在执行的程序提供一个执行环境，该环境由一组形式为 name=value 的字符串组成。

这个等式的名称部分称为环境变量，值部分用于为该特定环境变量指定字符串值。例如，请查看作者某台机器上运行的 C++ 程序的执行环境的部分清单：

```
1 COMPUTERNAME=GCM-RED
2 ComSpec=C:\Windows\system32\cmd.exe
3 HOMEDRIVE=C:
4 HOMEPATH=\Users\gcm
5 LOGONSERVER=\\GCM-RED
6 NUMBER_OF_PROCESSORS=4
7 OS=Windows_NT
8 SESSIONNAME=Console
9 SystemDrive=C:
10 SystemRoot=C:\Windows
11 USERDOMAIN=gcm-Red
12 USERNAME=gcm
13 windir=C:\Windows
```

在第 1 行中，COMPUTERNAME 是环境变量，GCM-VISTA1 是关联的值。

检查其执行环境的程序可以获取当前登录用户及其运行机器的信息。根据操作系统的不同，程序还可以收集机器所连接网络的信息。例如，通过检查上面的清单，我们可以知道用户的登录名是 gcm（第 12 行），用户的主文件夹是 \Users\gcm（第 4 行），且机器的操作系统是 Microsoft Windows 的一个版本（第 7 行）。此外，我们可以知道该计算机有四个中央处理器（第 6 行），且机器的网络名称是 GCM-RED（第 1 行）。

操作系统将程序的环境存储为指向 C 字符串的指针数组。为了标记数组的末尾，系统将数组的最后一个条目设置为 0。然后，它将此数组的基地址传递给程序。当程序开始执行时，C++ 运行时系统设置一个变量

```
char **environ;
```

来指向环境数组的开头。

基本上，environ 变量是与你的程序可执行代码链接的库代码中定义的全局变量。在 C++ 中，函数可以通过声明变量并在声明前加上关键字 extern 来访问在单独文件中定义的全局变量。这意味着你可以通过在程序中包含此声明来访问环境：

```
extern char ** environ;
```

在第 10 章中，你学到如果 environ 是指向项目数组开头的指针，则可以使用表示法

```
environ[k]
```

来访问该数组的各个组件。通过将变量 k 从 0 开始并反复递增 k，你可以遍历数组并检查每个环境字符串，如程序 12-18 所示。

## 程序 12-18

```
// This program prints its environment variables.
#include <iostream>
using namespace std;

int main(int argc, char** argv)
{
    extern char **environ; // Needed to access the environment
    int k = 0;
    while(environ[k] != 0) // Is it last C-string in environment?
    {
        // Print the string
        cout << environ[k] << "\n";
        k++;
    }
    return 0;
}
```

此程序的输出将因运行程序的用户和程序运行的机器而异。它将类似于本节开头所示的内容。

## 复习问题与练习

### 填空题

- 1. 一个(n) ______ 在内存中表示为以空字符结尾的字符数组。
- 2. 在程序中使用 C 字符串库函数之前，需要 ______ 语句。
- 3. ______ 在你的程序中写成由双引号括起来的字符序列。
- 4. 编译器使用类型 ______ 作为字符串字面量的类型。
- 5. ______ 用于标记 C 字符串的末尾。
- 6. ______ 类可用于从内存中的字符串对象读取输入。
- 7. ______ 类可用于向内存中的字符串对象写入输出。
- 8. ______ 函数返回字符串的长度。
- 9. 将两个字符串 ______ 意味着将一个字符串追加到另一个字符串。
- 10. ______ 函数连接两个字符串。
- 11. ______ 函数将一个字符串复制到另一个字符串。
- 12. ______ 函数在另一个字符串中搜索一个字符串。
- 13. ______ 函数比较两个字符串。

