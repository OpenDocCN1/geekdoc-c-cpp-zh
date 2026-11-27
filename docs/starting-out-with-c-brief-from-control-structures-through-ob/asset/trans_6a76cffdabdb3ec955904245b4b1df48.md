
10.10 完成后，以下程序骨架将在数组 place 中搜索字符串“Windy”。如果 place 包含“Windy”，程序将显示消息“Windy found.”。否则，它将显示“Windy not found.”。

```
#include <iostream>
// include any other necessary header files
using namespace std;

int main()
{
   char place[] = "The Windy City";
   // Complete the program. It should search the array place
   // for the string “Windy” and display the message “Windy
   // found” if it finds the string. Otherwise, it should
   // display the message “Windy not found.”

   return 0;
}
```

## 10.5 字符串/数值转换函数

**概念：** C++ 库提供将数字的字符串表示转换为数值数据类型以及反之的函数。这些函数需要包含 `cstdlib` 头文件。

将数字存储为字符串与存储为数值之间存在很大差异。字符串“26792”实际上不是数字，而是表示数字各个位数的一系列 ASCII 代码。它占用六个字节的内存（包括空终止符）。因为它不是实际数字，除非先将其转换为数值，否则无法对其进行数学运算。

C++ 库中存在多个函数，用于将数字的字符串表示转换为数值，反之亦然。表 10-4 列出了其中一些函数。请注意，所有这些函数都需要 `cstdlib` 头文件。

| 函数 | 描述 |
| :--- | :--- |
| atoi | 接受 C 字符串作为参数。该函数将 C 字符串转换为整数并返回该值。示例用法：num = atoi("4569"); |
| atol | 接受 C 字符串作为参数。该函数将 C 字符串转换为长整数并返回该值。示例用法：lnum = atol("500000"); |
| atof | 接受 C 字符串作为参数。该函数将 C 字符串转换为双精度浮点数并返回该值。示例用法：fnum = atof("3.14159"); |
| itoa | 将整数转换为 C 字符串。* 第一个参数 value 是整数。结果将存储在第二个参数 string 所指向的位置。第三个参数 base 是整数。它指定转换后的整数应以何种进制表示（8 = 八进制，10 = 十进制，16 = 十六进制，等等）。示例用法：itoa(value, string, base); |

*并非所有编译器都支持 `itoa` 函数。

## atoi 函数

atoi 函数将字符串转换为整数。它接受 C 字符串参数并返回转换后的整数值。以下是使用示例：

```
int num;
num = atoi("1000");
```

在这些语句中，atoi 将字符串 "1000" 转换为整数 1000。一旦变量 num 被赋予此值，它就可以用于数学运算或任何需要数值的任务。

## atol 函数

atol 函数的工作方式与 atoi 类似，只是返回值为长整数。以下是示例：

```
long bigNum;
bigNum = atol("5000000");
```

## atof 函数

atof 函数接受 C 字符串参数并将其转换为双精度浮点数。返回数值型双精度浮点数，如下所示：

```
double num;
num = atof("12.67");
```

虽然 atof 函数返回 double，但你仍然可以使用它将 C 字符串转换为 float。例如，请查看以下代码。

```
float x;
x = atof("3.4");
```

atof 函数将字符串 "3.4" 转换为双精度浮点数值 3.4。因为 3.4 在 float 的范围内，它可以存储在 float 变量中而不会丢失数据。

> **注意：** 如果将无法转换为数值的字符串传递给这些函数中的任何一个，C++ 未定义该函数的行为。但是，许多编译器会执行转换过程，直到遇到无效字符为止。例如，atoi("123x5") 可能会返回整数 123。如果这些函数无法成功转换其参数，则可能返回 0。

## itoa 函数

itoa 函数与 atoi 类似，但其工作方向相反。它将数值型整数转换为整数的字符串表示。itoa 函数接受三个参数：要转换的整数值、指向内存中存储字符串位置的指针，以及表示转换值进制的数字。以下是示例：

```
char numArray[10];
itoa(1200, numArray, 10);
cout << numArray << endl;
```

此程序段将整数值 1200 转换为字符串。字符串存储在数组 numArray 中。第三个参数 10 表示数字应以十进制或基 10 表示法编写。cout 语句的输出是

1200

> **警告！** 与往常一样，C++ 不执行数组边界检查。确保传递给 atoi 的数组地址的数组足够大，能够容纳转换后的数字，包括空终止符。

现在让我们来看看程序 10-7，它使用字符串转数值转换函数 atoi。它允许用户输入一系列值，或输入字母 q 或 Q 退出。然后计算并显示数字的平均值。

## 程序 10-7

```
// This program demonstrates the atoi function.
#include <iostream>
#include <cctype> // For tolower
#include <cstring> // For strcmp
#include <cstdlib> // For atol
using namespace std;
int main()
{
   const int SIZE = 20; // Array size
   char input[SIZE]; // To hold user input
   int total = 0; // Accumulator
   int count = 0; // Loop counter
   double average; // To hold the average of numbers
   // Get the first number.
   cout << "This program will average a series of numbers.\n";
   cout << "Enter the first number or Q to quit: ";
   cin.getline(input, SIZE);
   // Process the number and subsequent numbers.
   while (tolower(input[0]) != 'q')
   {
      total += atoi(input); // Keep a running total
      count++; // Count the numbers entered
      // Get the next number.
      cout << "Enter the next number or Q to quit: ";
      cin.getline(input, SIZE);
   }
   // If any numbers were entered, display their average.
   if (count != 0)
   {
      average = static_cast<double>(total) / count;
      cout << "Average: " << average << endl;
   }
   return 0;
}
```

## 程序输出（示例输入以粗体显示）

此程序将对一系列数字求平均值。

输入第一个数字或 Q 退出：74 [回车]

输入下一个数字或 Q 退出：98 [回车]

输入下一个数字或 Q 退出：23 [回车]

输入下一个数字或 Q 退出：54 [回车]

输入下一个数字或 Q 退出：Q [回车]

平均值：62.25

在第 22 行，以下 while 语句使用 tolower 函数来确定用户输入的第一个字符是“q”还是“Q”。

```
while (tolower(input[0]) != 'q')
```

如果用户没有输入‘Q’或‘q’，循环将执行一次迭代。第 24 行的以下语句使用 atoi 将 input 中的字符串转换为整数，并将其值添加到 total：

```
total += atoi(input); // Keep a running total
```

第 25 行更新计数器，然后提示用户输入下一个数字。当所有数字都输入后，用户通过输入‘q’或‘Q’来终止循环。如果输入了一个或多个数字，将显示它们的平均值。

字符串转数值转换函数还可以帮助解决一个常见的输入问题。回顾第 3 章，使用 cin >> 然后调用 cin.get 会引起问题，因为 >> 运算符将换行符留在键盘缓冲区中。当 cin.get 函数执行时，它在键盘缓冲区中看到的第一个字符是换行符，因此不会再读取更多内容。

当程序使用 cin >> 然后调用 cin.getline 来读取一行输入时，也会出现同样的问题。例如，请查看以下代码。（假设 idNumber 是 int，name 是 char 数组。）

```
1 // Get the user's ID number.
2
3 cout << "What is your ID number? ";
4 cin >> idNumber;
5
6 // Get the user's name.
7 cout << "What is your name? ";
8 cin.getline(name, NAME_SIZE);
```

假设当第 3 行的 cin >> 语句执行时，用户输入 25 并按回车键。值 25 将存储在 idNumber 中，换行符将留在键盘缓冲区中。当第 7 行调用 cin.getline 函数时，它在键盘缓冲区中看到的第一个字符是换行符，因此不会再读取更多内容。看起来第 7 行的语句被跳过了。

本书采用的一种解决方法是在调用 cin.getline 之前调用 cin.ignore 来跳过换行符。另一种方法是使用
