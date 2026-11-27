

警告！因为 stringCopy 函数不知道第二个数组的大小，程序员有责任确保第二个数组足够大，能够容纳第一个数组中的字符串。

程序 10-13 使用另一个 C 字符串处理函数：nameSlice。该程序提示用户输入名和姓，中间用空格分隔。该函数在字符串中查找空格，并将其替换为空终止符。实际上，这会从字符串中“截断”姓氏。

### 程序 10-13

```
// This program uses the function nameSlice to cut the last
// name off of a string that contains the user's first and
// last names.
#include <iostream>
using namespace std;

void nameSlice(char []); // Function prototype

int main()
{
   const int SIZE = 41; // Array size
   char name[SIZE]; // To hold the user's name

   cout << "Enter your first and last names, separated ";
        cout << "by a space.\n";
   cin.getline(name, SIZE);
   nameSlice(name);
   cout << "Your first name is: " << name << endl;
   return 0;
}

//***************************************************************
// Definition of function nameSlice. This function accepts a *
// character array as its argument. It scans the array looking *
// for a space. When it finds one, it replaces it with a null *
// terminator. *
//***************************************************************

void nameSlice(char userName[])
{
   int count = 0; // Loop counter

   // Locate the first space, or the null terminator if there
   // are no spaces.
   while (userName[count] != ' ' && userName[count] != '\0')
      count++;

   // If a space was found, replace it with a null terminator.
   if (userName[count] == ' ')
      userName[count] = '\0';
}
```

```
Program Output with Example Input Shown in Bold
Enter your first and last names, separated by a space:
Jimmy Jones [Enter]
Your first name is: Jimmy
```

第 35 行和第 36 行中的以下循环从数组的第一个字符开始，扫描字符串查找空格或空终止符：

```
while (userName[count] != ' ' && userName[count] != '\0')
    count++;
```

如果 userName[count] 中的字符不是空格或空终止符，则 count 递增，并检查下一个字符。对于示例输入“Jimmy Jones”，循环在 userName[5] 处找到分隔“Jimmy”和“Jones”的空格。当循环停止时，count 设置为 5。如图 10-3 所示。

### 图 10-3

![](img/cb50af9c16179642c9b2f83307a76847_598_0.png)

> 注意：如果循环遇到空终止符，也会停止。这样可以防止在用户未输入空格时越过数组边界。

循环结束后，userName[count] 将包含空格或空终止符。如果包含空格，则第 39 行和第 40 行中的以下 if 语句将其替换为空终止符：

```
if (userName[count] == ' ')
    userName[count] = '\0';
```

如图 10-4 所示。

### 图 10-4

![](img/cb50af9c16179642c9b2f83307a76847_598_1.png)

新的空终止符现在成为字符串的结尾。

## 使用指针传递 C 字符串参数

指针对于编写处理 C 字符串的函数非常有用。如果将字符串的起始地址传递给指针参数变量，则可以假设，从该地址到存放空终止符的字节之间的所有字符都属于该字符串。（不必知道存放字符串的数组的长度。）

程序 10-14 演示了一个名为 countChars 的函数，该函数使用指针来统计特定字符在 C 字符串中出现的次数。

### 程序 10-14

```
// This program demonstrates a function, countChars, that counts
// the number of times a specific character appears in a string.
#include <iostream>
using namespace std;

int countChars(char *, char); // Function prototype

int main()
{
   const int SIZE = 51; // Array size
   char userString[SIZE]; // To hold a string
   char letter; // The character to count

   // Get a string from the user.
   cout << "Enter a string (up to 50 characters): ";
   cin.getline(userString, SIZE);

   // Choose a character whose occurrences within the string will be counted.
   cout << "Enter a character and I will tell you how many\n";
   cout << " times it appears in the string: ";
   cin >> letter;

   // Display the number of times the character appears.
   cout << letter << " appears ";
   cout << countChars(userString, letter) << " times.\n";
   return 0;
}

/********************************************************************
 * Definition of countChars. The parameter strPtr is a pointer     *
 * that points to a string. The parameter ch is a character that   *
 * the function searches for in the string. The function returns   *
 * the number of times the character appears in the string.        *
********************************************************************/

int countChars(char *strPtr, char ch)
{
   int times = 0; // Number of times ch appears in the string

   // Step through the string counting occurrences of ch.
   while (*strPtr != '\0')
   {
       if (*strPtr == ch) // If the current character equals ch..
           times++; // ... increment the counter
       strPtr++; // Go to the next char in the string.
   }

   return times;
}
```

程序输出，示例输入以粗体显示

```
Enter a string (up to 50 characters): Starting Out with C++ [Enter]
Enter a character and I will tell you how many
times it appears in the string: t [Enter]
t appears 4 times.
```

在 countChars 函数中，strPtr 指向要搜索的 C 字符串，ch 包含要查找的字符。第 41 行到第 46 行中的 while 循环会一直重复，直到 strPtr 指向的字符不是空终止符：

```
while (*strPtr != '\0')
```

在循环内部，第 43 行中的 if 语句将 strPtr 指向的字符与 ch 中的字符进行比较：

```
if (*strPtr == ch)
```

如果两者相等，则在第 44 行中递增变量 times。（times 保存字符出现次数的运行总计。）循环中的最后一条语句是

```
strPtr++;
```

该语句递增 strPtr 中的地址。这会导致 strPtr 指向字符串中的下一个字符。然后，循环重新开始。当 strPtr 最终到达空终止符时，循环终止，函数返回 times 中的值。

有关另一个示例，请参阅字符串操作案例研究，可从图书配套网站 www.pearsonhighered.com/gaddis 下载。

## 检查点

myprogramminglab www.myprogramminglab.com

## 10.16 以下程序的输出是什么？

```
#include <iostream>
using namespace std;

// Function Prototype
void mess(char []);

int main()
{
    char stuff[] = "Tom Talbot Tried Trains";
    cout << stuff << endl;
    mess(stuff);
    cout << stuff << endl;
    return 0;
}

// Definition of function mess
void mess(char str[])
{
    int step = 0;
    while (str[step] != '\0')
    {
        if (str[step] == 'T')
            str[step] = 'D';
        step++;
    }
}
```

## 10.7 关于 C++ string 类的更多内容

![](img/cb50af9c16179642c9b2f83307a76847_601_0.png)

string 类是一种抽象数据类型。这意味着它不是像 int 或 char 这样的内置原始数据类型。相反，它是随 C++ 语言提供的程序员定义的数据类型。它提供了许多功能，使存储和处理字符串变得简单直观。

### 使用 string 类

使用 string 类的第一步是 #include 字符串头文件。可以使用以下预处理器指令来完成：

```
#include <string>
```

现在你可以定义一个 string 对象了。定义 string 对象类似于定义原始类型的变量。例如，以下语句定义了一个名为 movieTitle 的 string 对象。

```
string movieTitle;
```

使用赋值运算符将字符串值赋给 movieTitle 对象，如以下语句所示。

```
movieTitle = "Wheels of Fury";
```

