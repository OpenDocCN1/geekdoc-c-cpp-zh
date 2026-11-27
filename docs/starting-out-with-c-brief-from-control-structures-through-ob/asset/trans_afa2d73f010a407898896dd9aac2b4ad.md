

## 4.12 关于变量定义和作用域的更多内容

**概念：** 变量的作用域仅限于其定义所在的块。

C++允许你在程序中几乎任何位置创建变量。程序4-20是对程序4-17的修改，用于确定用户是否符合贷款资格。变量income和years的定义已移至程序中较晚的位置。

### 程序4-20

```
1 // This program demonstrates late variable definition
2 #include <iostream>
3 using namespace std;
4 
5 int main()
6 {
7 // Get the annual income.
8 cout << "What is your annual income? ";
9 double income; // Variable definition
10 cin >> income;
11 
12 // Get the number of years at the current job.
13 cout << "How many years have you worked at "
14 << "your current job? ";
15 int years; // Variable definition
16 cin >> years;
17 
18 // Determine the user's loan qualifications.
19 if (income >= 35000 || years > 5)
20 cout << "You qualify.\n";
21 else
22 {
23 cout << "You must earn at least $35,000 or have\n";
24 cout << "been employed for more than 5 years.\n";
25 }
26 return 0;
27 }
```

在函数顶部定义函数的所有变量是一种常见做法。有时，尤其是在较长的程序中，在程序使用变量的附近定义变量是个好主意。这使得变量的用途更加明显。

回顾第2章，变量的作用域定义为变量可以使用的程序部分。

在程序4-20中，变量income的作用域是程序中第9行到第26行的部分。变量years的作用域是程序中第15行到第26行的部分。

变量income和years定义在函数main的花括号内。在一组花括号内定义的变量具有局部作用域或块作用域。它们只能在从定义到块的右花括号之间的程序部分中使用。

你可以在任何块内定义变量。例如，查看程序4-21。这个贷款程序的版本将变量years定义在if语句的块内。变量years的作用域是程序中第17行到第26行的部分。

### 程序4-21

```
1 // This program demonstrates a variable defined in an inner block.
2
3 #include <iostream>
4 using namespace std;
5
6 int main()
7 {
8 // Get the annual income.
9 cout << "What is your annual income? ";
10 double income; //variable definition
11 cin >> income;
12
13 if (income >= 35000)
14 {
15 // Get the number of years at the current job.
16 cout << "How many years have you worked at "
17 << "your current job? ";
18 int years; //variable definition
19 cin >> years;
20
21 if (years > 5)
22 cout << "You qualify.\n";
23 else
24 {
25 cout << "You must have been employed for\n";
26 cout << "more than 5 years to qualify.\n";
27 }
28 }
29 else
30 {
31 cout << "You must earn at least $35,000 to\n";
32 cout << "qualify.\n";
33 }
34 return 0;
35 }
```

请注意，变量years的作用域仅限于其定义所在的块。在变量定义之前或块的右花括号之后，该变量不可见。这对任何在一组花括号内定义的变量都适用。

> **注意：** 当程序运行并进入构成变量作用域的代码部分时，可以说该变量进入作用域。这仅仅意味着变量现在可见，程序可以引用它。同样，当变量离开作用域时，它将不再可用。

### 同名变量

当一个块嵌套在另一个块内部时，内部块中定义的变量可能与外部块中定义的变量具有相同的名称。但是，只要内部块中的变量可见，外部块中的变量就会被隐藏。程序4-22对此进行了说明。

### 程序4-22

```
1 // This program uses two variables with the name number.
2 #include <iostream>
3 using namespace std;
4
5 int main()
6 {
7 // Define a variable named number.
8 int number;
9
10 cout << "Enter a number greater than 0: ";
11 cin >> number;
12 if (number > 0)
13 {
14 int number; // Another variable named number.
15 cout << "Now enter another number: ";
16 cin >> number;
17 cout << "The second number you entered was ";
18 cout << number << endl;
19 }
20 cout << "Your first number was " << number << endl;
21 return 0;
22 }
```

程序输出，示例输入以粗体显示
Enter a number greater than 0: 2 [Enter]
Now enter another number: 7 [Enter]
The second number you entered was 7
Your first number was 2

程序4-22有两个名为number的独立变量。内部块（属于if语句）中的cin和cout语句只能处理该块中定义的number变量。一旦程序离开该块，内部number就会离开作用域，从而显露出外部number变量。

> **警告！** 虽然在嵌套块内定义变量完全可以接受，但你应该避免给它们起与外部块中变量相同的名称。很容易将一个变量与另一个混淆。

### 检查点

4.25 下面的程序骨架要求用户输入两个数字，然后将它们相乘。第一个应该是负数，第二个应该是正数。为两个数字编写输入验证代码。

```
#include <iostream>
using namespace std;

int main()
{
    int first, second, result;

    cout << "Enter a negative integer: ";
    cin >> first;
    cout << "Now enter a positive integer: ";
    cin >> second;

    // Write input validation code
    //

    result = first * second;
    cout << first << " times " << second << " is "
         << result << endl;

    return 0;
}
```

4.26 找出并修复下面程序中的错误：

```
#include <iostream>
using namespace std;

int main()
{
    cout << "This program calculates the area of a "
         << "rectangle. Enter the length: ";
    cin >> length;
    cout << "Enter the width: ";
    cin >> width;
    int length, width, area;
    area = length * width;
    cout << "The area is " << area << endl;
    return 0;
}
```

4.27 如果用户为test1输入40，为test2输入30，下面的程序会显示什么？

```
#include <iostream>
using namespace std;

int main()
{
    cout << "Enter your first test score: ";
    int test1;
    cin >> test1;
    cout << "Enter your second test score: ";
    int test2;
    cin >> test2;
    int sum = test1 + test2;
    if (sum > 50)
    {
        test1 += 10;
        test2 += 10;
        int sum = test1 + test2;
    }
    cout << "Test 1: " << test1 << endl;
    cout << "Test 2: " << test2 << endl;
    cout << "sum : " << sum << endl;
    return 0;
}
```

## 4.13 比较字符串

**概念：** 必须使用strcmp库函数来比较C字符串。

关系运算符可用于比较数字，但不能用于比较C字符串。程序4-23要求用户输入两个字符串，将它们作为C字符串存储在数组中，并错误地尝试使用相等运算符来比较它们。

### 程序4-23

```
// This program illustrates that you cannot compare C-strings
// with relational operators. Although it appears to test the
// strings for equality, that is NOT what happens.
#include <iostream>
using namespace std;
int main()
{
   const int SIZE = 40;
   char firstString[SIZE], secondString[SIZE];
   // Get two strings.
   cout << "Enter a string: ";
   cin.getline(firstString, SIZE);
   cout << "Enter another string: ";
   cin.getline(secondString, SIZE);
   // Can you use the == operator to compare them?
   if (firstString == secondString)
      cout << "You entered the same string twice.\n";
   else
      cout << "The strings are not the same.\n";
   return 0;
}
```

程序输出，示例输入以粗体显示
Enter a string: Alfonso [Enter]
Enter another string: Alfonso [Enter]
The strings are not the same.

即使输入了两个相同的字符串，程序也会始终报告它们不相同。这是因为C++处理C字符串的方式。当你使用数组名或字符串字面量时，你实际上是在处理数组或字面量的*内存地址*。在第19行，以下语句正在比较firstString和secondString的内存地址：

```
if (firstString == secondString)
```

因为firstString和secondString的地址不相同（两个数组在内存中不位于同一位置），比较结果始终为假。

### strcmp函数

在C++中，C字符串比较使用库函数strcmp完成。要使用strcmp函数，必须包含cstring头文件。该函数的一般格式如下：

```
strcmp(string1, string2);
```

该函数将string1的内容与string2的内容进行比较，并返回以下值之一：

- 如果两个字符串相同，strcmp返回0。
- 如果string1 < string2，strcmp返回一个负数。
- 如果string1 > string2，strcmp返回一个正数。

一般来说，strcmp比较两个字符串中每个字符的ASCII码。如果它遍历两个字符串都未发现不同的字符，则返回0。但是，一旦它发现两个对应字符的代码不同，就会停止比较。如果string2中字符的ASCII码高于string1中的代码，则返回负数。但是，如果string2中的代码低于string1中的代码，则返回正数。以下是使用strcmp判断两个字符串是否相等的if/else语句格式：

```
if (strcmp(string1, string2) == 0)
    statement; // The strings are the same
else
    statement; // The strings are NOT the same
```

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_235_0.png)

程序4-23错误地使用关系运算符测试了两个C字符串，可以使用strcmp函数正确重写，如程序4-24所示。

