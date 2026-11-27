

7 maxChars = sizeof(string1) - 1;
8 strncpy(string1, string2, maxChars);
9 // Put the null terminator at the end.
10 string1[maxChars] = '\0';
11 cout << string1 << endl;

注意，第 10 行写了一条语句，将空终止符放在 string1 的末尾。这是因为 maxChars 小于 string2 的长度，而 strncpy 没有自动在那里放置空终止符。

## strstr 函数

strstr 函数用于在字符串中查找另一个字符串。例如，它可以用于在较长的字符串 "Four score and seven years ago" 中查找字符串 "seven"。该函数的第一个参数是要搜索的字符串，第二个参数是要查找的字符串。如果函数在第一个字符串中找到了第二个字符串，则返回第二个字符串在第一个字符串中出现的地址。否则，它返回地址 0，即 NULL 地址。示例如下：

```
char arr[] = "Four score and seven years ago";
char *strPtr;
cout << arr << endl;
strPtr = strstr(arr, "seven"); // search for "seven"
cout << strPtr << endl;
```

在这段代码中，strstr 将在字符串 "Four score and seven years ago" 中定位字符串 "seven"。它将返回 "seven" 中第一个字符的地址，该地址将存储在指针变量 strPtr 中。如果作为完整程序的一部分运行，此段将显示以下内容：

Four score and seven years ago
seven years ago

strstr 函数在任何需要在一个或多个字符串中定位数据的程序中都很有用。例如，程序 10-6 将产品编号和描述列表存储在 C 字符串数组中。它允许用户输入全部或部分产品编号来查找产品描述。

## 程序 10-6

```
1 // This program uses the strstr function to search an array.
2 #include <iostream>
3 #include <cstring> // For strstr
4 using namespace std;
5 int main()
6 {
7 // Constants for array lengths
8 const int NUM_PRODS = 5; // Number of products
9 const int LENGTH = 27; // String length
10

// Array of products
char products[ NUM_PRODS ][ LENGTH ] =
   { "TV327 31-inch Television",
     "CD257 CD Player",
     "TA677 Answering Machine",
     "CS109 Car Stereo",
     "PC955 Personal Computer" };

char lookUp[ LENGTH ];    // To hold user's input
char *strPtr = NULL;    // To point to the found product
int index;    // Loop counter

// Prompt the user for a product number.
cout << "\nProduct Database\n\n";
cout << "Enter a product to search for: ";
cin.getline( lookUp, LENGTH );

// Search the array for a matching substring
for ( index = 0; index < NUM_PRODS; index++ )
{
   strPtr = strstr( products[ index ], lookUp );
   if ( strPtr != NULL )
      break;
}

// If a matching substring was found, display the product info.
if ( strPtr != NULL )
   cout << products[ index ] << endl;
else
   cout << "No matching product was found.\n";

return 0;
}
```

### 程序输出（示例输入以粗体显示）

Product Database
Enter a product to search for: CS [Enter]
CS109 Car Stereo

### 不同示例输入的程序输出（示例输入以粗体显示）

Product Database
Enter a product to search for: AB [Enter]
No matching product was found.

表 10-3 总结了此处讨论的字符串处理函数，以及第 4 章中讨论的 strcspn 函数。（列出的所有函数都需要 cstring 头文件。）

在程序 10-6 中，第 30 至 35 行的 for 循环遍历数组中的每个 C 字符串，调用以下语句：

```
strPtr = strstr( products[ index ], lookUp );
```

strstr 函数在 products[index] 引用的字符串中搜索用户输入的名称（存储在 lookUp 中）。如果 lookUp 在 products[index] 中被找到，则函数返回其地址。在这种情况下，以下 if 语句会导致 for 循环终止：

```
if (strPtr != NULL)
 break;
```

循环外部，第 38 至 41 行的以下 if-else 语句确定用户输入的字符串是否在数组中被找到。如果没有，它会通知用户未找到匹配的产品。否则，将显示产品编号和描述：

```
if (strPtr == NULL)
 cout << "No matching product was found.\n";
 else
 cout << products[index] << endl;
```

## strcmp 函数

由于 C 字符串存储在 char 数组中，你不能使用关系运算符来比较两个 C 字符串。要比较 C 字符串，应使用库函数 strcmp。该函数以两个 C 字符串作为参数，并返回一个整数，指示两个字符串的比较结果。以下是该函数的原型：

```
int strcmp(char *string1, char *string2);
```

该函数以两个 C 字符串作为参数（实际上是指向 C 字符串的指针），并返回一个整数结果。结果值设置如下：

- 如果两个字符串按字符逐个相等，则结果为零
- 如果 string1 在字母顺序中排在 string2 之前，则结果为负数
- 如果 string1 在字母顺序中排在 string2 之后，则结果为正数

以下是使用 strcmp 判断两个字符串是否相等的示例：

```
if (strcmp(string1, string2) == 0)
 cout << "The strings are equal.\n";
 else
 cout << "The strings are not equal.\n";
```

## 程序 10-7

```
1 // This program tests two C-strings for equality
 2 // using the strcmp function.
 3 #include <iostream>
 4 #include <string>
 5 using namespace std;
 6
 7 int main()
 8 {
 9 // Two arrays for two strings.
 10 const int LENGTH = 40;
 11 char firstString[LENGTH], secondString[LENGTH];

// Read two strings.
cout << "Enter a string: ";
cin.getline(firstString, LENGTH);
cout << " Enter another string: ";
cin.getline(secondString, LENGTH);
// Compare the strings for equality with strcmp.
if (strcmp(firstString, secondString) == 0)
   cout << "You entered the same string twice.\n";
else
   cout << "The strings are not the same.\n";
return 0;
}
```

### 程序输出（示例输入以粗体显示）

Enter a string: Alfonso [Enter]
Enter another string: Alfonso [Enter]
You entered the same string twice.

strcmp 函数在比较字符串时区分大小写。如果用户在程序 10-7 中输入 “Dog” 和 “dog”，它会报告它们不相同。大多数编译器提供 strcmp 的非标准版本，用于执行不区分大小写的比较。例如，一些编译器提供名为 strcmpi 的函数，其工作方式与 strcmp 相同，只是忽略字符的大小写。

程序 10-8 是 strcmp 用法的一个更实际示例。它要求用户输入想要购买的立体声的零件编号。零件编号包含数字、字母和连字符，因此必须存储为字符串。用户输入零件编号后，程序将显示立体声的价格。

## 程序 10-8

```
// This program uses strcmp to compare the string entered
// by the user with the valid stereo part numbers.
#include <iostream>
#include <cstring>
#include <iomanip>
using namespace std;
int main()
{
   // Price of parts.
   const double A_PRICE = 249.0,
                B_PRICE = 299.0;
   // Character array for part number.
   const int PART_LENGTH = 8;
   char partNum[PART_LENGTH];

// Instruct the user to enter a part number.
cout << "The stereo part numbers are:\n";
cout << "\t\"Boom Box, part number S147-29A\n"
     << "\t\"Shelf Model, part number S147-29B\n"
     << "Enter the part number of the stereo you\n"
     << "wish to purchase: ";
// Read a part number of at most 8 characters.
cin >> partNum;
// Determine what user entered using strcmp
// and print its price.
cout << showpoint << fixed << setprecision(2);
if (strcmp(partNum, "S147-29A") == 0)
   cout << "The price is $" << A_PRICE << endl;
else if (strcmp(partNum, "S147-29B") == 0)
   cout << "The price is $" << B_PRICE << endl;
else
   cout << partNum << " is not a valid part number.\n";
return 0;
}
```

### 程序输出（示例输入以粗体显示）

The stereo part numbers are:
Boom Box, part number S147-29A
Shelf Model, part number S147-29B
Enter the part number of the stereo you
wish to purchase: S147-29B [Enter]
The price is $299.00

## 将 ! 与 strcmp 一起使用

一些程序员在测试字符串相等性时，更喜欢将逻辑非运算符与 strcmp 一起使用。因为 0 被视为逻辑假，! 运算符将该值转换为真。表达式 !strcmp(string1, string2) 在两个字符串相同时返回真，在不同时返回假。以下两条语句执行相同的操作：

```
if (strcmp(firstString, secondString) == 0)
if (!strcmp(firstString, secondString))
```

## 字符串排序

程序经常被编写用于打印按字母顺序排序的项目列表。例如，考虑一个百货商店计算机系统，它在文件中保存客户的姓名和地址。文件中的姓名并非按字母顺序排列，而是按操作员输入的顺序排列。如果按此顺序打印列表，要定位任何特定姓名都会非常困难。列表必须在打印前排序。

由于 strcmp 返回的值基于被比较的两个字符串的相对字母顺序，因此它可以用于对字符串进行排序的程序中。程序 10-9 要求用户输入两个姓名，然后按字母顺序打印它们。

