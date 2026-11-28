

## 指向 char 的指针

如前所述，C 字符串可以表示为字符串字面量或字符数组。这两种方法都会分配一个数组，然后使用数组的地址作为指向 char 的指针来实际表示字符串。两者的区别在于，在第一种情况下，用于存储字符串的数组由编译器隐式分配，而在第二种情况下，数组由程序员显式分配。

表示 C 字符串的第三种方法是使用指向 char 的指针来指向由其他两种方法之一已分配存储空间的 C 字符串。以下是以这种方式使用 C 字符串的一些示例：

```cpp
char name[] = "John Q. Public";
char *p;
p = name;        // Point to an existing C-string
cout << p << endl; // Print
p = "Jane Doe";   // Point to another C-string
cout << p << endl; // Print
```

使用指针变量表示 C 字符串的一大优势是能够使指针指向不同的 C 字符串。

将指向 char 的指针用作 C 字符串的另一种方法是定义指针，然后将其设置为指向 new 运算符返回的动态分配的存储空间。程序 12-3 对此进行了说明。

### 程序 12-3

```cpp
// This program illustrates dynamic allocation
// of storage for C-strings.
#include <iostream>
using namespace std;

int main()
{
   const int NAME_LENGTH = 50; // Maximum length
   char *pname;                // Address of array

   // Allocate the array
   pname = new char[NAME_LENGTH];

   // Read a string
   cout << "Enter your name: ";
   cin.getline(pname, NAME_LENGTH);

   // Display the string
   cout << "Hello " << pname;
   return 0;
}
```

### 程序输出（示例输入以粗体显示）

Enter your name: **乔治**[Enter]
您好 乔治

使用指向 char 的指针作为 C 字符串时的一个常见错误是，在指针未指向正确分配的 C 字符串时使用该指针。例如，下面的代码

```cpp
char *pname;
cout << "Enter your name: ";
cin >> pname;
```

这段代码是错误的，因为程序试图将字符串读入 pname 指向的内存位置，而 pname 尚未被正确初始化。

## 12.2 用于处理 C 字符串的库函数

概念：C++ 库提供了许多用于处理 C 字符串的函数。

C++ 库提供了许多可用于处理 C 字符串的函数。有用于确定字符串长度、连接两个字符串、比较两个字符串以及在另一个字符串中查找一个字符串出现位置的函数。使用这些函数必须包含 cstring 头文件。

### strlen 函数

strlen 函数将 C 字符串作为其参数传递，并返回字符串的长度。这是字符数，直到但不包括空终止符。例如，在以下代码片段中

```cpp
char str[] = "Hello";
int length = strlen(str);
```

变量 length 中将存储数字 5。

不应将字符串的长度与存储它的数组的大小混淆。请记住，传递给 strlen 的唯一信息是 C 字符串的开头。它不知道数组在哪里结束，因此会查找空终止符以指示字符串的结束。

### 传递 C 字符串参数

由于 C 字符串是指向 char 的指针，C 字符串处理函数接受的参数是 char 数组，或等价地，指向 char 的指针。C 字符串可以以 C 字符串可能采用的三种形式之一传递给函数：

- 字符串字面量
- 存储 C 字符串的数组名
- 保存 C 字符串地址的指针变量

### strcat 函数

C 字符串处理函数的另一个示例是 strcat。strcat 函数接受两个字符串作为参数并将它们连接起来，返回一个单个字符串，该字符串由第一个字符串的所有字符后跟第二个字符串的字符组成。以下是其用法示例：

```cpp
const int SIZE = 13;
char string1[SIZE] = "Hello ";
char string2[] = "World!";
cout << string1 << endl;
cout << string2 << endl;
strcat(string1, string2);
cout << string1 << endl;
```

这些语句将产生以下输出：

```
Hello
World!
Hello World!
```

strcat 函数将 string2 的内容复制到 string1 的末尾。在此示例中，在调用 strcat 之前，string1 包含字符串“Hello ”。调用后，它包含字符串“Hello World!”。图 12-2 显示了函数调用前后两个数组的内容。

### 图 12-2

调用 strcat (string1, string2) 之前：

string1

| H | e | l | l | o |   | \0 |   |   |   |   |   |   |
|---|---|---|---|---|---|---|---|---|---|---|---|---|

string2

| W | o | r | l | d | ! | \0 |
|---|---|---|---|---|---|---|

调用 strcat (string1, string2) 之后：

string1

| H | e | l | l | o |   | W | o | r | l | d | ! | \0 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|

string2

| W | o | r | l | d | ! | \0 |
|---|---|---|---|---|---|---|

请注意，string1 中的最后一个字符（在空终止符之前）是一个空格。strcat 函数不会插入空格，因此程序员有责任确保如果需要，空格已经存在。程序员还负责确保存储 string1 的数组足够大，能够容纳 string1 加上 string2 再加上一个空终止符。以下是一个程序片段，它在调用 strcat 之前使用 sizeof 运算符来测试数组的大小：

```cpp
if (sizeof(string1) >= (strlen(string1) + strlen(string2) + 1))
    strcat(string1, string2);
else
    cout << "String1 is not large enough for both strings.\n";
```

> **警告！** 如果存储第一个字符串的数组不足以容纳两个字符串，strcat 将溢出数组的边界。

### strcpy 函数

回顾第 8 章，一个数组不能使用 = 运算符赋值给另一个数组。必须逐个赋值每个元素，通常在循环中进行。strcpy 函数（您在第 3 已经遇到过）可用于将一个字符串复制到另一个字符串。以下是其用法示例：

```cpp
const int SIZE = 20;
char name[SIZE];
strcpy(name, "Albert Einstein");
```

strcpy 函数的两个参数都是 C 字符串。第二个 C 字符串将被复制到第一个 C 字符串参数指定的地址。

如果第一个参数引用的位置中已经存储了任何内容，它将被覆盖，如以下程序片段所示：

```cpp
char string1[] = "Hello ";
cout << string1 << endl;
strcpy(string1, "World!");
cout << string1;
```

以下是输出：

```
Hello
World!
```

> 警告！符合 C++ 的特性，strcpy 不执行边界检查。如果第一个参数指定的数组不足以容纳第二个参数指定的字符串，则该数组将溢出。

### 比较 C 字符串

赋值运算符和关系运算符适用于 C++ string 类，因为它们已被重载以用于该类。然而，正如赋值运算符不能用于给 C 字符串赋值一样，关系运算符 <=、<、>、>=、!= 和 == 也不能用于比较 C 字符串。这是因为在与 C 字符串一起使用时，这些运算符比较存储 C 字符串的地址，而不是比较构成 C 字符串的实际字符序列。程序 12-4 显示了尝试使用相等运算符比较 C 字符串时的错误结果。

### 程序 12-4

```cpp
1 // This program illustrates that you cannot compare
2 // C-strings with relational operators. Although it
3 // appears to test the strings for equality, that is
4 // not what happens.
5 #include <iostream>
6 using namespace std;
7
int main()
{
    // Two arrays for holding two strings
    const int LENGTH = 40;
    char firstString[LENGTH], secondString[LENGTH];
    // Read two strings
    cout << "Enter a string: ";
    cin.getline(firstString, LENGTH);
    cout << "Enter another string: ";
    cin.getline(secondString, LENGTH);
    // Attempt to compare the two strings using ==
    if (firstString == secondString)
        cout << "You entered the same string twice.\n";
    else
        cout << "The strings are not the same.\n";
    return 0;
}
```

**程序输出（示例输入以粗体显示）**
请输入一个字符串：**阿尔方索[Enter]**
请输入另一个字符串：**阿尔方索[Enter]**
字符串不相同。

虽然可能输入两个相同的字符串，但程序 12-4 总会报告它们不相等。这是因为 if 语句中使用的表达式

firstString == secondString

比较两个数组的内存地址，而不是比较存储在这些地址中的字符串。由于这些地址不同，比较结果为 false。事实上，在 C++ 中，即使是比较

"abc" == "abc"

通常也会产生 false 结果。这是因为大多数编译器不会检查字符串字面量是否之前遇到过，而会将两个字符串存储在不同的内存地址。编译器随后会比较这两个不同的地址，使结果为 false。

### strcmp 函数

要正确比较 C 字符串，应使用库函数 strcmp。该函数接受两个 C 字符串作为参数，并返回一个整数，指示两个字符串的比较情况。其原型为，

```cpp
int strcmp(char *string1, char *string2);

