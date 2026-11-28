

```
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

strcat 函数将 string2 的内容复制到 string1 的末尾。在此示例中，在调用 strcat 之前，string1 包含字符串 "Hello "。调用之后，它包含字符串 "Hello World!"。图 12-2 显示了函数调用前后两个数组的内容。

### 图 12-2

![](img/b0fd593dc94af7459b788a558d2ae110_855_0.png)

请注意，string1 中的最后一个字符（在空终止符之前）是一个空格。strcat 函数不会插入空格，因此程序员有责任确保如果需要，空格已经存在。程序员还负责确保保存 string1 的数组足够大，能够容纳 string1 加上 string2 加上空终止符。以下是一个程序段，它在调用 strcat 之前使用 sizeof 运算符来测试数组的大小：

```
if (sizeof(string1) >= (strlen(string1) + strlen(string2) + 1))
    strcat(string1, string2);
else
    cout << "String1 is not large enough for both strings.\n";
```

> 警告！如果保存第一个字符串的数组不足以容纳两个字符串，strcat 将溢出数组的边界。

## strcpy 函数

strcpy 函数可用于将一个 C 字符串复制到另一个。以下是其用法示例：

```
const int SIZE = 20;
char name[SIZE];
strcpy(name, "Albert Einstein");
```

第二个 C 字符串被复制到第一个 C 字符串参数指定的地址。如果第一个参数引用的位置中已经存储了任何内容，它将被覆盖，如以下程序段所示：

```
char string1[] = "Hello ";
cout << string1 << endl;
strcpy(string1, "World!");
cout << string1;
```

输出如下：

```
Hello
World!
```

> 警告！忠实于 C++ 的本质，strcpy 不执行边界检查。如果第一个参数指定的数组不足以容纳第二个参数指定的字符串，则该数组将溢出。

## 比较 C 字符串

赋值运算符和关系运算符可用于 C++ string 类，因为它们已被重载以与该类一起工作。但是，正如赋值运算符不能用于给 C 字符串赋值一样，关系运算符 <、<=、>、>=、!= 和 == 也不能用于比较 C 字符串。这是因为当与 C 字符串一起使用时，这些运算符比较存储 C 字符串的地址，而不是比较构成 C 字符串的实际字符序列。程序 12-4 显示了尝试使用相等运算符比较 C 字符串时的错误结果。

### 程序 12-4

```
1 // This program illustrates that you cannot compare
2 // C-strings with relational operators. Although it
3 // appears to test the strings for equality, that is
4 // not what happens.
5 #include <iostream>
6 using namespace std;
7
```

### 程序 12-4（续）

```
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

### 程序输出（示例输入以粗体显示）

输入一个字符串：**Alfonso**[Enter]
输入另一个字符串：**Alfonso**[Enter]
字符串不相同。

虽然可能输入两个相同的字符串，但程序 12-4 总会报告它们不相等。这是因为表达式

```
firstString == secondString
```

在 if 语句中使用的表达式比较两个数组的内存地址，而不是比较存储在这些地址处的字符串。由于这些地址不同，比较结果为 false。事实上，在 C++ 中，即使是比较

```
"abc" == "abc"
```

通常也会得出 false 的结果。这是因为大多数编译器不会检查字符串字面量是否之前出现过，而会将两个字符串存储在不同的内存地址中。编译器随后会比较这两个不同的地址，使结果为 false。

## strcmp 函数

要正确比较 C 字符串，应使用库函数 strcmp。该函数接受两个 C 字符串作为参数，并返回一个整数，指示两个字符串的比较情况。其原型为，

```
int strcmp(char *string1, char *string2);
```

表示该函数接受两个 C 字符串作为参数（回顾 char * 是 C 字符串的类型）并返回一个整数结果。结果的值根据以下约定设置：

- 如果两个字符串按字符逐个相等，则结果为零。
- 如果 string1 在字母顺序中位于 string2 之前，则结果为负数。
- 如果 string1 在字母顺序中位于 string2 之后，则结果为正数。

以下是使用 strcmp 判断两个字符串是否相等的示例：

```
if (strcmp(string1, string2) == 0)
    cout << "The strings are equal";
else
    cout << "The strings are not equal";
```

使用关系运算符错误地测试两个 C 字符串的程序 12-4，可以使用 strcmp 函数正确重写，如程序 12-5 所示。

### 程序 12-5

```
1 // This program correctly tests two C-strings for
2 // equality with the strcmp function.
3 #include <iostream>
4 #include <cstring>
5 using namespace std;
6
7 int main()
8 {
9 // Two arrays for two strings
10 const int LENGTH = 40;
11 char firstString[LENGTH], secondString[LENGTH];
12
13 // Read two strings
14 cout << "Enter a string: ";
15 cin.getline(firstString, LENGTH);
16 cout << "Enter another string: ";
17 cin.getline(secondString, LENGTH);
18
19 // Compare the strings for equality with strcmp
20 if (strcmp(firstString, secondString) == 0)
21 cout << "You entered the same string twice.\n";
22 else
23 cout << "The strings are not the same.\n";
24
25 return 0;
26 }
```

### 程序输出（示例输入以粗体显示）

```
Enter a string: **Alfonso**[Enter]
Enter another string: **Alfonso**[Enter]
You entered the same string twice.
```

strcmp 函数在比较字符串时区分大小写。如果用户在程序 12-5 中输入“Dog”和“dog”，它将报告它们不相同。一些编译器提供非标准的 strcmp 版本，执行不区分大小写的比较。此类函数与 strcmp 的工作方式相同，只是忽略字符的大小写。

程序 12-6 是 strcmp 用法的一个更实际的示例。它要求用户输入想要购买的计算机零件的编号。零件编号包含数字、字母和连字符，因此必须存储为字符串。用户输入零件编号后，程序将显示其价格。

### 程序 12-6

```
1 // This program uses strcmp to compare the string entered
2 // by the user with the valid part numbers.
3 #include <iostream>
4 #include <cstring>
5 #include <iomanip>
6 using namespace std;
7
8 int main()
9 {
10 // Price of items
11 const double A_PRICE = 49.0, B_PRICE = 69.95;
12
13 // Character array for part number
14 const int PART_LENGTH = 8;
15 char partNum[PART_LENGTH];
16
17 // Instruct the user to enter a part number
18 cout << "The computer part numbers are:\n";
19 cout << "\tBlu-ray Disk Drive, part number S147-29A\n";
20 cout << "\tWireless Router, part number S147-29B\n";
21 cout << "Enter the part number of the item you\n";
22 cout << "wish to purchase: ";
23
24 // Read a part number of at most 8 characters
25 cin >> setw(9);
26 cin >> partNum;
27
28 // Determine what user entered using strcmp
29 // and print its price
30 cout << showpoint << fixed << setprecision(2);
31 if (strcmp(partNum, "S147-29A") == 0)
32 cout << "The price is $" << A_PRICE << endl;
33 else if (strcmp(partNum, "S147-29B") == 0)
34 cout << "The price is $" << B_PRICE << endl;
35 else
36 cout << partNum << " is not a valid part number.\n";
37
38 return 0;
39 }
```

### 程序输出（示例输入以粗体显示）

计算机零件编号如下：
Blu-ray Disk Drive，零件编号 S147-29A
Wireless Router，零件编号 S147-29B
输入您希望购买的物品的零件编号：
S147-29A[Enter]
价格为 $49.00

