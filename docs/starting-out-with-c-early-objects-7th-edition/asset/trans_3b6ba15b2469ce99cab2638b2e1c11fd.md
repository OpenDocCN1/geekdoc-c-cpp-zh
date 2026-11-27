
由程序员显式分配。

表示 C 字符串的第三种方法是使用指向 char 的指针来指向由其他两种方法之一已分配存储空间的 C 字符串。以下是以这种方式使用 C 字符串的一些示例：

```
char name[20] = "John Q. Public"; // Point to an existing C-
p = name; // string
p = "Joe Q. Public"; // Point to another C-string
cs.misc = p; // Point to another C-string
major = &cs.misc; // Point to another C-string
```

使用指针变量表示 C 字符串的一大优势是能够使指针指向不同的 C 字符串。

使用指向 char 的指针作为 C 字符串的另一种方法是定义指针，然后将其设置为指向 new 运算符返回的动态分配的存储空间。程序 12-4 对此进行了说明。

## 程序 12-4

```
1 // This program illustrates dynamic allocation
2 // of storage for C-strings.
3 #include <iostream>
4 #include <cstring>
5 using namespace std;
6
7 int main()
8 {
9    char * name; // Allocate memory for
10   int len; // name pointer.
11
12   // Request the array size.
13   cout << "Enter your name: ";
14   cin >> len;
15   name = new char[len + 1]; // Allocate memory
16   cout << "Enter your name: "; // for name.
17   cin >> name;
18   // Display the string.
19   cout << "Here is your name: ";
20   cout << name << endl;
21   return 0;
22 }
```

## 程序输出（示例输入以粗体显示）

```
Enter your name: George[Enter]
Hello George
```

使用指向 char 的指针作为 C 字符串时的一个常见错误是，在指针未指向正确分配的 C 字符串时使用该指针。例如，下面的代码

```
char *name;
cout << "Enter your name: ";
cin >> name;
```

是错误的，因为程序试图将字符串读入 name 所指向的内存位置，而 name 尚未被正确初始化。

## 12.2 用于处理 C 字符串的库函数

概念：C++ 库提供了许多用于处理 C 字符串的函数。

C++ 库提供了许多可用于处理 C 字符串的函数。有用于确定字符串长度、将一个字符串复制到另一个字符串、连接两个字符串以及搜索一个字符串在另一个字符串中出现位置的函数。要使用这些函数，必须包含 cstring 头文件。

### strlen 函数

strlen 函数将 C 字符串作为其参数传递，并返回字符串的长度。这是字符数，直到但不包括空终止符。例如，在代码段中

```
char str[20] = "Hello";
int len = strlen(str);
```

变量 len 中将存储数字 5。

字符串的长度不应与持有它的数组的大小混淆。请记住，传递给字符串的唯一信息是 C 字符串的开头。它不知道数组在哪里结束，因此会查找空终止符以指示字符串的结束。

### 传递 C 字符串参数

由于 C 字符串是指向 char 的指针，C 字符串处理函数接受 char 数组或等价地指向 char 的指针作为参数。C 字符串可以以 C 字符串可能采用的三种形式之一传递给函数：

- 存储 C 字符串的数组名
- 持有 C 字符串地址的指针变量

### strcat 函数

C 字符串处理函数的另一个示例是 strcpy。strcpy 函数接受两个字符串作为参数并将它们连接，返回一个由第一个字符串的所有字符后跟第二个字符串的字符组成的单个字符串。以下是其用法示例：

```
char string1[20] = "Hello ";
char string2[7] = "World";
char string3[27] = "";
cout << string1 << endl;
cout << string2 << endl;
cout << string3 << endl;
```

这些语句将产生以下输出：

```
Hello
World
```

`strcat` 函数将 string2 的内容复制到 string1 的末尾。在此示例中，在调用 `strcat` 之前，string1 包含字符串 "Hello "。调用后，它包含字符串 "Hello World"。图 12-2 显示了函数调用前后两个数组的内容。

### 图 12-2

```
Before the call to strcat (string1, string2):
string1:
H e l l o \0 ...
string2:
W o r l d \0 ...
```

```
After the call to strcat (string1, string2):
string1:
H e l l o   W o r l d \0 ...
string2:
W o r l d \0 ...
```

请注意，string1 中的最后一个字符（在空终止符之前）是一个空格。`strcat` 函数不会插入空格，因此程序员有责任确保如果需要，空格已经存在。程序员还负责确保持有 string1 的数组足够大，能够容纳组合后的字符串。程序 12-10 显示了在使用 `strcat` 运算符测试数组大小之前如何测试数组大小，在调用 `strcat` 之前：

```
if (strlen(string1) + strlen(string2) + 1
    > SIZE)
    strcat(string1, string2);
else
    printf("Error: String is not large enough for both
    strings.\n");
```

警告！如果持有第一个字符串的数组不够大，无法容纳两个字符串，strcat 将溢出数组的边界。

### strcpy 函数

回顾第 8 章，一个数组不能使用 = 运算符赋值给另一个数组。必须逐个赋值每个元素，通常在循环内进行。您在第 3 章中已经遇到过的 strcpy 函数，可用于将一个字符串复制到另一个字符串。以下是其用法示例：

```
char name[20];
strcpy(name, "Albert Einstein");
```

strcpy 函数的参数都是 C 字符串。第二个 C 字符串被复制到第一个 C 字符串参数指定的地址。

如果第一个参数引用的位置中已经存储了任何内容，它将被覆盖，如下面的代码段所示：

```
char str1[20] = "Hello";
cout << str1 << endl;
strcpy(str1, "Goodbye");
cout << str1 << endl;
return 0;
```

输出如下：

- Hello
- Goodbye

警告：忠实于 C++ 的本质，string 不执行边界检查。如果第一个参数指定的数组不够大，无法容纳第二个参数指定的字符串，则该数组将溢出。

### 比较 C 字符串

赋值运算符和关系运算符适用于 C++ string 类，因为它们已被重载以用于该类。然而，正如赋值运算符不能用于给 C 字符串赋值一样，关系运算符不能用于比较 C 字符串。这是因为在与 C 字符串一起使用时，这些运算符比较存储 C 字符串的地址，而不是比较构成 C 字符串的实际字符序列。程序 12-5 显示了尝试使用相等运算符比较 C 字符串时的错误结果。

### 程序 12-5

```
// This program illustrates that you cannot compare
// C-strings with relational operators. Although it
// appears to test the strings for equality, that is
// not what happens.
#include <iostream>
#include <cstring>
using namespace std;

int main()
{
    // Two strings for holding two strings.
    char firstString[LENGTH], // LENGTH = 80
         secondString[LENGTH];

    // Read two strings.
    cout << "Enter a string: ";
    cin.getline(firstString, LENGTH);
    cout << "Enter another string: ";
    cin.getline(secondString, LENGTH);

    // Attempt to compare the two strings using ==.
    if (firstString == secondString)
        cout << "You entered the same string twice.\n";
    else
        cout << "The strings are not the same.\n";

    return 0;
}
```

### 程序输出（示例输入以粗体显示）

Enter a string: Alfonso[Enter]
Enter another string: Alfonso[Enter]
The strings are not the same.

即使输入了两个相同的字符串，程序 12-5 也始终会报告它们不相等。这是因为 if 语句中使用的表达式比较的是两个数组的内存地址，而不是比较存储在这些地址处的字符串字符。由于这些地址不同，比较结果为 false。事实上，在 C++ 中，即使是比较

```
"abc" == "abc"
```
