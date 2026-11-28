

表示该函数接受两个C字符串作为参数（回顾char *是C字符串的类型）并返回一个整数结果。结果的值根据以下约定设置：

- 如果两个字符串按字符逐个相等，则结果为零
- 如果string1在字母顺序中位于string2之前，则结果为负数
- 如果string1在字母顺序中位于string2之后，则结果为正数

以下是使用strcmp判断两个字符串是否相等的示例：

```
if (strcmp(string1, string2) == 0)
    cout << "The strings are equal";
else
    cout << "The strings are not equal";
```

程序12-4错误地使用关系运算符测试了两个C字符串，可以使用strcmp函数正确重写，如程序12-5所示。

## Program 12-5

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

程序输出，示例输入以粗体显示
Enter a string: Alfonso[Enter]
Enter another string: Alfonso[Enter]
You entered the same string twice.

strcmp函数在比较字符串时区分大小写。如果用户在程序12-5中输入“Dog”和“dog”，它将报告它们不相同。一些编译器提供执行不区分大小写比较的非标准strcmp版本。此类函数的工作方式与strcmp相同，只是忽略字符的大小写。

程序12-6是strcmp使用的更实际示例。它要求用户输入想要购买的计算机零件编号。零件编号包含数字、字母和连字符，因此必须存储为字符串。一旦用户输入零件编号，程序将显示其价格。

## Program 12-6

```
// This program uses strcmp to compare the string entered
// by the user with the valid part numbers.
#include <iostream>
#include <cstring>
#include <iomanip>
using namespace std;

int main()
{
   // Price of items
   const double A_PRICE = 49.0, B_PRICE = 69.95;

   // Character array for part number
   const int PART_LENGTH = 8;
   char partNum[PART_LENGTH];

   // Instruct the user to enter a part number
   cout << "The computer part numbers are:\n";
   cout << "\tBlu-ray Disk Drive, part number S147-29A\n";
   cout << "\tWireless Router, part number S147-29B\n";
   cout << "Enter the part number of the item you\n";
   cout << "wish to purchase: ";

   // Read a part number of at most 8 characters
   cin >> setw(9);
   cin >> partNum;

   // Determine what user entered using strcmp
   // and print its price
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

### Program 12-6 (continued)

```
Program Output with Example Input Shown in Bold
The computer part numbers are:
  Blu-ray Disk Drive, part number S147-29A
  Wireless Router, part number S147-29B
Enter the part number of the item you
wish to purchase: S147-29A[Enter]
The price is $49.00
```

## 将！与strcmp一起使用

一些程序员在使用strcmp测试字符串相等时，更喜欢使用逻辑非运算符。由于0被视为逻辑假，!运算符将该值转换为真。表达式!strcmp(string1, string2)在两个字符串相同时返回真，在不同时返回假。执行时，以下两条语句的效果完全相同。

```
if(strcmp(str1, str2) == 0) cout << "equal";
if(!strcmp(str1, str2)) cout << "equal";
```

## 对字符串排序

由于strcmp返回所比较的两个字符串的相对字母顺序信息，因此可以用于对C字符串列表进行排序。程序12-7对此进行了简单说明：它要求用户输入两个姓名，然后按升序字母顺序打印它们。

## Program 12-7

```
// This program uses the return value of strcmp to
// alphabetically order two strings entered by the user.
#include <iostream>
#include <cstring>
using namespace std;

int main()
{
    // Two arrays to hold two strings
    const int NAME_LENGTH = 30;
    char name1[NAME_LENGTH], name2[NAME_LENGTH];
    // Read two strings
    cout << "Enter a name (last name first): ";
    cin.getline(name1, NAME_LENGTH);
    cout << "Enter another name: ";
    cin.getline(name2, NAME_LENGTH);
```

### Program 12-7 (continued)

```
// Print the two strings in alphabetical order
cout << "Here are the names sorted alphabetically:\n";
if (strcmp(name1, name2) < 0)
    cout << name1 << endl << name2 << endl;
else if (strcmp(name1, name2) > 0)
    cout << name2 << endl << name1 << endl;
else
    cout << "You entered the same name twice!\n";
return 0;
}
```

### 程序输出，示例输入以粗体显示

Enter a name (last name first): Smith, Richard[Enter]
Enter another name: Jones, John[Enter]
Here are the names sorted alphabetically:
Jones, John
Smith, Richard

表12-1总结了此处讨论的字符串处理函数以及其他函数。（列出的所有函数都需要cstring头文件。）

## 表12-1（有关这些函数的更多信息，请参阅C++参考手册。）

| Function | Description |
| :--- | :--- |
| strlen | 接受一个C字符串作为参数。返回C字符串的长度（不包括空终止符）。示例用法：len = strlen(name); |
| strcat | 接受两个C字符串作为参数。该函数将第二个字符串的内容追加到第一个C字符串。（第一个字符串被修改，第二个字符串保持不变。）示例用法：strcat(string1, string2); |
| strcpy | 接受两个C字符串作为参数。该函数将第二个C字符串复制到第一个C字符串。第二个C字符串保持不变。示例用法：strcpy(string1, string2); |
| strncpy | 最多将string2的n个字符复制到string1。如果string2的字符数少于n个，则用'\0'字符填充string1，直到总共写入n个字符。如果string2的字符数为n个或更多，则复制前n个字符，且string1不以空字符结尾。示例用法：strncpy(string1, string2, n); |
| strcmp | 接受两个C字符串参数。如果string1和string2相同，则此函数返回0。如果string2在字母顺序上大于string1，则返回负数。如果string2在字母顺序上小于string1，则返回正数。示例用法：if (strcmp(string1, string2)) |
| strstr | 在string1中搜索string2的第一次出现。如果找到string2的出现，则函数返回指向它的指针。否则，它返回NULL指针（地址0）。示例用法：cout << strstr(string1, string2); |

## strstr函数

表12-1中的最后一个函数是strstr，用于在字符串中搜索另一个字符串。例如，它可以用于在较大的字符串“Four score and seven years ago”中搜索字符串“seven”。函数的第一个参数是要搜索的字符串，第二个参数是要查找的字符串。如果函数在第一个字符串中找到第二个字符串，则返回第二个字符串在第一个字符串中出现的地址。否则，它返回地址0，即NULL地址。以下是一个示例：

```
char array[] = "Four score and seven years ago";
char *strPtr;
cout << array << endl;
strPtr = strstr(array, "seven"); // search for "seven"
cout << strPtr << endl;
```

在前面的程序片段中，strstr将在字符串“Four score and seven years ago”中定位字符串“seven”。它将返回“seven”中第一个字符的地址，该地址将存储在指针变量strPtr中。如果作为完整程序的一部分运行，该片段将显示以下内容：

```
Four score and seven years ago
seven years ago
```

strstr函数在任何需要在一个或多个字符串中定位信息的程序中都很有用。例如，程序12-8在C字符串数组中存储了产品编号和描述的数据库。它允许用户通过输入全部或部分产品编号来查找产品描述。

## Program 12-8

```
// This program uses the strstr function to search an array
// of strings for a name.
#include <iostream>
#include <cstring> // For strstr
using namespace std;

int main()
{
   const int   N_ITEMS = 5,      // Maximum number of items
               S_LENGTH = 31;    // maximum length of description

   // Array of product descriptions
   char prods[N_ITEMS][S_LENGTH] = {"TV327  31 inch Television",
                                    "CD257  CD Player",
                                    "TA677  Answering Machine",
                                    "CS109  Car Stereo",
                                    "PC955  Personal Computer"};
```

（程序继续）

