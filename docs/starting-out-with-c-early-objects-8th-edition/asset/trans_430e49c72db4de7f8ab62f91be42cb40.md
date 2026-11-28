

程序 12-9 演示了这些类的用法。

## 程序 12-9

```cpp
// This program illustrates the use of sstream objects.
#include <sstream>
#include <iostream>
#include <string>
using namespace std;

int main()
{
    string str = "John 20 50";     // String to read from
    const char *cstr = "Amy 30 42"; // C-string to read from
    istringstream istr1(str);         // istr1 will read from str
    istringstream istr2;              // istr2 will read from cstr
    ostringstream ostr;               // The ostringstream object

    string name;
    int score1, score2, average_score;

    // Read name and scores and compute average then write to ostr
    istr1 >> name >> score1 >> score2;
    average_score = (score1 + score2) / 2;
    ostr << name << " has average score " << average_score << "\n";

    // Set istr2 to read from the C string and repeat the above
    istr2.str(cstr);
    istr2 >> name >> score1 >> score2;
    average_score = (score1 + score2) / 2;
    ostr << name << " has average score " << average_score << "\n";

    // Switch to hexadecimal output on ostr
    ostr << hex;

    // Write Amy's scores in hexadecimal
    ostr << name << "'s scores in hexadecimal are: " << score1
         << " and " << score2 << "\n";

    // Extract the string from ostr and print it to the screen
    cout << ostr.str();

    return 0;
}
```

## 程序输出

John 的平均分是 35
Amy 的平均分是 36
Amy 的十六进制得分是：1e 和 2a

请注意，这些类具有 ostream 和 istream 对象的全部功能，包括
使用不同进制（如八进制和十六进制）将数字转换为字符串的能力。
虽然这些类是在数值和字符串形式之间进行转换的首选方法，
但你也应该了解表 12-3 中显示的 C++ 库函数。这些函数仅适用于 C 字符串。

## 表 12-3（有关这些函数的更多信息，请参阅 C++ 参考手册。）

| 函数 | 描述 |
| :--- | :--- |
| atoi | 接受一个 C 字符串作为参数。该函数将 C 字符串转换为整数并返回该值。<br>示例用法：num = atoi("4569"); |
| atol | 接受一个 C 字符串作为参数。该函数将 C 字符串转换为长整数并返回该值。<br>示例用法：lnum = atol("500000"); |
| atof | 接受一个 C 字符串作为参数。该函数将 C 字符串转换为 double 并返回该值。使用此函数将 C 字符串转换为 float 或 double。<br>示例用法：fnum = atof("3.14159"); |
| itoa | 将整数转换为 C 字符串。第一个参数 value 是整数。结果将存储在第二个参数 string 所指向的位置。第三个参数 base 是一个整数。它指定转换后的整数应以哪种编号系统表示（8 = 八进制，10 = 十进制，16 = 十六进制，等等）。<br>示例用法：itoa(value, string, base); |

atoi 函数将字符串转换为整数。它接受一个 C 字符串参数并返回转换后的整数值。以下是使用示例：

```cpp
int num;
num = atoi("1000");
```

在这些语句中，atoi 将字符串“1000”转换为整数 1000。一旦变量 num 被赋予此值，它就可以用于数学运算或任何需要数值的任务。

注意：atoi 函数以及本节讨论的其他函数都需要包含 cstdlib 头文件。

atol 函数的工作方式与 atoi 类似，只是返回值是长整型。以下是一个示例：

```cpp
long bigNum;
bigNum = atol("500000");
```

如预期，atof 函数接受一个 C 字符串参数并将其转换为 double。返回数值型 double 值，如下所示：

```cpp
double fnum;
fnum = atof("12.67");
```

注意：如果将无法转换为数值的字符串传递给这些函数中的任何一个，则 C++ 未定义该函数的行为。但是，许多编译器会执行转换过程，直到遇到无效字符为止。例如，atoi("123x5") 可能会返回整数 123。如果这些函数无法成功转换其参数，则可能返回 0。

itoa 函数与 atoi 类似，但其工作方向相反。它将数值型整数转换为整数的字符串表示形式。itoa 函数接受三个参数：要转换的整数值、指向内存中要存储字符串的位置的指针，以及表示转换值进制的数字。以下是一个示例：

```cpp
const int SIZE = 15;
char numArray[SIZE];
itoa(1200, numArray, 10);
cout << numArray << endl;
```

此程序段将整数值 1200 转换为字符串。字符串存储在数组 numArray 中。第三个参数 10 表示数字应以十进制（即基数为 10 的记数法）编写。cout 语句的输出是

1200

警告！一如既往，C++ 不执行数组边界检查。确保传递给 itoa 的数组地址的数组足够大，能够容纳转换后的数字，包括空终止符。

现在让我们来看看程序 12-10，它使用字符串转数字转换函数 atoi。它允许用户输入一系列值，或输入字母 Q 或 q 退出。然后计算并显示数字的平均值。

## 程序 12-10

```cpp
// This program demonstrates the strcmp and atoi functions.
#include <iostream>
#include <cstring> // For strcmp
#include <cstdlib> // For atoi
using namespace std;

int main()
{
   // Array used to read numbers in string form
   const int LENGTH = 20;
   char input[LENGTH];

   int   total = 0; // Running total
   int count = 0; // Number of numbers read
   double average; // Average

   // Read numbers and compute total of numbers
   cout << "This program will average a series of numbers.\n";
   cout << "Enter the first number or Q to quit: ";
   cin.getline(input, LENGTH);
   while((strcmp(input,"Q")!= 0)&&(strcmp(input,"q")!= 0))
   {
      // Keep a running total
      total += atoi(input);

      // Keep track of how many numbers are entered
      count++;

      // Are there more?
      cout << "Enter the next number or Q to quit: ";
      cin.getline(input, LENGTH);
   }

   // Compute and print average
   if (count != 0)
   {
      average = double(total) / count;
      cout << "average: " << average << endl;
   }

   return 0;
}
```

程序输出，示例输入以粗体显示
此程序将对一系列数字求平均值。
请输入第一个数字，或输入 Q 退出：74[回车]
请输入下一个数字，或输入 Q 退出：98[回车]
请输入下一个数字，或输入 Q 退出：23[回车]
请输入下一个数字，或输入 Q 退出：54[回车]
请输入下一个数字，或输入 Q 退出：Q[回车]
平均值：62.25

回顾，strcmp 比较两个 C 字符串。如果它们相同，则返回 0。否则返回非零值。以下 while 语句使用 strcmp 来确定 input 中的字符串是 “Q” 还是 “q”。

```cpp
while ( (strcmp(input, "Q") != 0)&&(strcmp(input, "q") != 0) )
```

如果用户没有输入 “Q” 或 “q”，程序将使用 atoi 将 input 中的字符串转换为整数，并通过以下语句将其值添加到 total 中：

```cpp
total += atoi(input); // Keep a running total
```

然后系统会要求用户输入下一个数字。当所有数字都输入完毕后，用户通过输入 “Q” 或 “q” 来终止循环。如果输入了一个或多个数字，则会显示它们的平均值。

## 检查点

- 12.8 为以下每个函数编写简短描述。
  - A) atoi
  - B) atol
  - C) atof
  - D) itoa

- 12.9 编写一条语句，将 C 字符串 “10” 转换为整数，并将结果存储在变量 num 中。

- 12.10 编写一条语句，将 C 字符串 “100000” 转换为长整型，并将结果存储在变量 num 中。

