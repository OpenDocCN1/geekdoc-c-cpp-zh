

```cpp
if (isalpha(input))
    cout << "That's an alphabetic character.\n";
if (isdigit(input))
    cout << "That's a numeric digit.\n";
if (islower(input))
    cout << "The letter you entered is lowercase.\n";
if (isupper(input))
    cout << "The letter you entered is uppercase.\n";
if (isspace(input))
    cout << "That's a whitespace character.\n";
return 0;
}
```

### 程序输出（示例输入以粗体显示）

Enter any character: A [Enter]
The character you entered is: A
That's an alphabetic character.
The letter you entered is uppercase.

### 程序输出（不同示例输入以粗体显示）

Enter any character: 7 [Enter]
The character you entered is: 7
That's a numeric digit.

程序 2 展示了字符测试函数的一个更实际的应用。它测试一个七位客户编号，以确定其格式是否正确。

### 程序 2

```cpp
// This program tests a customer number to determine whether
// it is in the proper format.
#include <iostream>
#include <cctype>
using namespace std;
// Function prototype
bool testNum(char [], int);
int main()
{
    const int SIZE = 8; // Array size
    char customer[SIZE]; // To hold a customer number
    // Get the customer number.
    cout << "Enter a customer number in the form ";
    cout << "LLLNNNN\n";
    cout << "(LLL = letters and NNNN = numbers): ";
    cin.getline(customer, SIZE);
```

### 程序 2（续）

```cpp
// Determine whether it is valid.
if (testNum(customer, SIZE))
   cout << "That's a valid customer number.\n";
else
{
   cout << "That is not the proper format of the ";
   cout << "customer number.\nHere is an example:\n";
   cout << " ABC1234\n";
}
return 0;
}
//**************************************************************
// Definition of function testNum. *
// This function determines whether the custNum parameter *
// holds a valid customer number. The size parameter is *
// the size of the custNum array. *
//**************************************************************
bool testNum(char custNum[], int size)
{
   int count; // Loop counter
   // Test the first three characters for alphabetic letters.
   for (count = 0; count < 3; count++)
   {
      if (!isalpha(custNum[count]))
         return false;
   }
   // Test the remaining characters for numeric digits.
   for (count = 3; count < size - 1; count++)
   {
      if (!isdigit(custNum[count]))
         return false;
   }
   return true;
}
```

### 程序输出（示例输入以粗体显示）

Enter a customer number in the form LLLNNNN
(LLL = letters and NNNN = numbers): RQS4567 [Enter]
(That's a valid customer number.)

### 程序输出（不同示例输入以粗体显示）

Enter a customer number in the form LLLNNNN
(LLL = letters and NNNN = numbers): AX467T9 [Enter]
That is not the proper format of the customer number.
Here is an example:
ABC1234

在本程序中，客户编号预期由三个字母字符后跟四个数字字符组成。testNum 函数接受一个数组参数，并使用第 45 至 49 行中的以下循环测试前三个字符：

```cpp
for (count = 0; count < 3; count++)
{
 if (!isalpha(custNum[count]))
 return false;
}
```

isalpha 函数如果其参数是字母字符，则返回 true。if 语句中使用了 ! 运算符来确定被测试的字符是否不是字母。如果前三个字符中的任何一个满足此条件，函数 testNum 将返回 false。同样，接下来的四个字符会被测试以确定它们是否为数字字符，使用第 52 至 56 行中的以下循环：

```cpp
for (count = 3; count < size - 1; count++)
{
 if (!isdigit(custNum[count]))
 return false;
}
```

isdigit 函数如果其参数是 0 到 9 中任何数字的字符表示，则返回 true。再次使用 ! 运算符来确定被测试的字符不是数字。如果最后四个字符中的任何一个满足此条件，函数 testNum 将返回 false。如果客户编号格式正确，函数将循环遍历两个循环而不返回 false。在这种情况下，函数中的最后一行是 return true 语句，指示客户编号有效。

## 2 字符大小写转换

### 概念：C++ 库提供用于将字符转换为大写或小写的函数。

C++ 库提供了两个函数，toupper 和 tolower，用于转换字符的大小写。这些函数在表 2 中有描述。（这些函数在头文件 cctype 中原型声明，因此请务必包含它。）

| 函数 | 描述 |
|---|---|
| toupper | 返回其参数的大写等效字符。 |
| tolower | 返回其参数的小写等效字符。 |

表 2 中的每个函数都接受一个单字符参数。如果参数是小写字母，toupper 函数返回其大写等效字符。例如，以下语句将在屏幕上显示字符 A：

```cpp
cout << toupper('a');
```

如果参数已经是大写字母，toupper 将其原样返回。以下语句会导致显示字符 z：

```cpp
cout << toupper('Z');
```

传递给 toupper 的任何非字母参数都将原样返回。以下每条语句都会显示 toupper 的参数，不做任何更改：

```cpp
cout << toupper('*'); // Displays *
cout << toupper('8'); // Displays 8
cout << toupper('$'); // Displays $
```

toupper 和 tolower 并不会实际更改字符参数，它们只是返回参数的大写或小写等效字符。例如，在以下程序片段中，变量 letter 被设置为值 'A'。tolower 函数返回字符 'a'，但 letter 仍然包含 'A'。

```cpp
char letter = 'A';
cout << tolower(letter) << endl;
cout << letter << endl;
```

这些语句会导致显示以下内容：

```
a
A
```

程序 3 演示了在输入验证循环中使用 toupper 函数。

### 程序 3

```cpp
// This program calculates the area of a circle. It asks the user
// if he or she wishes to continue. A loop that demonstrates the
// toupper function repeats until the user enters 'y', 'Y',
// 'n', or 'N'.
#include <iostream>
#include <cctype>
#include <iomanip>
using namespace std;
int main()
{
   const double PI = 3.14159; // Constant for pi
   double radius; // The circle's radius
   char goAgain; // To hold Y or N
   cout << "This program calculates the area of a circle.\n";
   cout << fixed << setprecision(2);
   do
   {
      // Get the radius and display the area.
      cout << "Enter the circle's radius: ";
      cin >> radius;
      cout << "The area is " << (PI * radius * radius);
      cout << endl;
      // Does the user want to do this again?
      cout << "Calculate another? (Y or N) ";
      cin >> goAgain;

      // Validate the input.
      while (toupper(goAgain) != 'Y' && toupper(goAgain) != 'N')
      {
          cout << "Please enter Y or N: ";
          cin >> goAgain;
      }
   } while (toupper(goAgain) == 'Y');
   return 0;
}
```

### 程序输出（示例输入以粗体显示）

This program calculates the area of a circle.
Enter the circle's radius: 10 [Enter]
The area is 314.16
Calculate another? (Y or N) b [Enter]
Please enter Y or N: y [Enter]
Enter the circle's radius: 1 [Enter]
The area is 3.14
Calculate another? (Y or N) n [Enter]

在第 28 行和第 29 行，系统提示用户输入 Y 或 N，以指示是否要计算另一个面积。我们不希望程序如此挑剔，以至于只接受大写 Y 或大写 N。小写 y 或小写 n 也是可接受的。输入验证循环必须编写为拒绝除 'Y'、'y'、'N' 或 'n' 以外的任何内容。一种方法是如下所示在四个关系表达式中测试 goAgain 变量：

```cpp
while (goAgain != 'Y' && goAgain != 'y' &&
       goAgain != 'N' && goAgain != 'n')
```

虽然这段代码没有问题，但我们可以使用 toupper 函数获取 goAgain 的大写等效字符，并只进行两次比较。这是在第 32 行采用的方法：

```cpp
while (toupper(goAgain) != 'Y' && toupper(goAgain) != 'N')
```

另一种方法是使用 tolower 函数获取 goAgain 的小写等效字符。以下是示例：

```cpp
while (tolower(goAgain) != 'y' && tolower(goAgain) != 'n')
```

无论采用哪种方法，结果都将相同。

