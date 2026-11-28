

确保编译器拥有所需信息的一种方法是将函数定义放在对该函数的所有调用之前。程序 6-1 到 6-4 采用了这种方法。另一种方法是使用函数原型来声明函数。程序 6-1 中有一个 displayMessage 函数的原型：

```
void displayMessage();
```

这个原型与函数头很相似，只是末尾有一个分号。该语句告诉编译器，函数 displayMessage 不使用任何参数，并且返回类型为 void，这意味着它不返回值。

![](img/9245f44394d422ccff065269d9e9978e_359_0.png)

> 注意：函数原型也称为函数声明。

![](img/9245f44394d422ccff065269d9e9978e_359_1.png)

> 警告！你必须将函数定义或函数原型放在对函数的所有调用之前。否则程序将无法编译。

函数原型通常放在程序的顶部附近，以便编译器在任何函数调用之前“看到”它们。程序 6-5 是程序 6-3 的修改版。函数 first 和 second 的定义已被放置在 main 之后，而它们的函数原型已被放置在 main 之上，紧跟在 using namespace std 语句之后。

### 程序 6-5

```
// This program has three functions: main, first, and second.
// It uses function prototypes.
#include <iostream>
using namespace std;

// Function prototypes
void first();
void second();

int main()
{
   cout << "I am starting in function main.\n";
   first(); // Call function first
   second(); // Call function second
   cout << "Back in function main again.\n";
   return 0;
}

****************************************
* first                                  *
* This function displays a message.    *
*****************************************/
void first()
{
   cout << "I am now inside the function first.\n";
}

27 /************************************************************
28 * second *
29 * This function displays a message. *
30 ************************************************************/
31
32 void second()
33 {
34 cout << "I am now inside the function second.\n";
35 }
```

程序输出与程序 6-3 的输出相同。

当编译器读取程序 6-5 时，它会在读取这些函数的定义之前，先遇到第 13 行和第 14 行中对函数 first 和 second 的调用。但是，由于函数原型的存在，编译器已经知道 first 和 second 的返回类型和参数信息。除了 main 之外，程序中的每个函数都应该有一个原型。main 永远不需要原型，因为它是程序的起点。

> 注意：虽然有些程序员将 main 放在程序的最后，但许多人更喜欢将其放在第一位，因为它是程序的起点。

## 6.4 向函数发送数据

概念：当调用函数时，程序可以向函数发送值。

发送到函数中的值称为参数。你已经熟悉如何在函数调用中使用参数。在以下语句中，函数 pow 被调用并传入两个参数 2.0 和 4.0：

```
result = pow(2.0, 4.0);
```

参数是一种特殊变量，用于保存作为参数传递到函数中的值。通过使用参数，你可以设计自己的函数来以这种方式接受数据。以下是一个带有参数的函数定义。该参数是 num。

```
void displayValue(int num)
{
   cout << "The value is " << num << endl;
}
```

请注意，参数变量是在括号内定义的 (int num)。因为它被声明为整数，所以函数 displayValue 可以接受整数值作为参数。程序 6-6 是一个使用此函数的完整程序。

### 程序 6-6

```
// This program demonstrates a function with a parameter.
#include <iostream>
using namespace std;
// Function prototype
void displayValue(int num);
int main()
{
   cout << "I am passing 5 to displayValue.\n";
   displayValue(5); // Call displayValue with argument 5
   cout << "Now I am back in main.\n";
   return 0;
}
/*************************************************************
 * displayValue *
 * This function uses an integer parameter *
 * whose value is displayed. *
 *************************************************************/
void displayValue(int num)
{
   cout << "The value is " << num << endl;
}
```

### 程序输出

I am passing 5 to displayValue.
The value is 5
Now I am back in main.

请注意第 6 行中 displayValue 的函数原型：

```
void displayValue(int num); // Function prototype
```

它列出了函数参数变量的数据类型和名称。但是，实际上并不需要在括号内列出参数变量的名称。只需要变量的数据类型。函数原型可以这样写：

```
void displayValue(int); // Function prototype
```

因为有些教师希望你在函数原型中只列出每个参数的数据类型，而另一些教师希望你同时列出数据类型和名称，因此我们在本书中同时使用这两种版本。你的教师会告诉你使用哪个版本。

> 注意：你的教师还会告诉你如何命名函数参数。在本文中，传递到函数中的值称为参数，接收这些值的变量称为形参。但是，这些术语有几种使用变体。有些人将参数称为实际参数，将形参称为形式参数。其他人使用实际参数和形式参数的术语。无论你使用哪组术语，保持一致性都很重要。

在程序 6-6 中，displayValue 函数在 main 的第 11 行被调用，括号内传入参数 5。数字 5 被传递给 num，即 displayValue 的参数。图 6-6 对此进行了说明。

### 图 6-6

![](img/9245f44394d422ccff065269d9e9978e_362_0.png)

函数调用括号内列出的任何参数都会被复制到函数的参数变量中。本质上，参数变量在函数调用时被初始化为传递给它们的相应参数的值。程序 6-7 显示了多次调用 displayValue 函数，每次传入不同的参数。

### 程序 6-7

```
// This program demonstrates a function with a parameter.
#include <iostream>
using namespace std;

// Function prototype
void displayValue(int num);

int main()
{
   cout << "I am passing several values to displayValue.\n";
   displayValue(5);     // Call displayValue with argument 5
   displayValue(10);    // Call displayValue with argument 10
   displayValue(2);     // Call displayValue with argument 2
   displayValue(16);    // Call displayValue with argument 16
   cout << "Now I am back in main.\n";
   return 0;
}

/**************************************************************
 *                     displayValue                           *
 * This function uses an integer parameter                    *
 * whose value is displayed.                                  *
 **************************************************************/
void displayValue(int num)
{
   cout << "The value is " << num << endl;
}
```

### 程序输出

```
I am passing several values to displayValue.
The value is 5
The value is 10
The value is 2
The value is 16
Now I'm back in main.
```

在程序 6-7 的第 11–14 行中，displayValue 函数被调用了四次，每次 num 都采用不同的值。任何可以正常赋值给 num 的表达式都可以用作参数。例如，以下函数调用将把值 8 传递给 num：

```
displayValue(3 + 5);
```

调用函数时，最好是每个传递给它的参数都与接收它的参数具有相同的数据类型。但是，也可以发送具有不同数据类型的参数。在这种情况下，参数将被提升或降级以匹配接收它的参数的数据类型。如果你这样做，请非常小心，因为你可能会引入难以查找的错误。例如，程序 6-7 中的 displayValue 函数有一个整数参数，这意味着它期望接收一个整数值。如果按如下方式调用该函数，

```
displayValue(4.7);
```

参数将被截断，整数 4 将存储在参数 num 中。

通常，将多个参数传递给函数是很有用的。程序 6-8 包含一个具有三个参数的函数。仔细查看这些参数在第 27 行的函数头中以及在第 6 行的函数原型中是如何定义的。在这种情况下，原型列出了变量名称以及函数参数的数据类型。这使得原型看起来与函数头完全相同，只是原型*必须*以分号结尾，而函数头*不得*以分号结尾。

```
// Prototype
void showSum(int num1, int num2, int num3); // Ends with ;

// Function header
void showSum(int num1, int num2, int num3) // NO ;
```

还要注意，第 18 行中对函数的调用现在必须向函数发送三个参数。

```
showSum(value1, value2, value3);
```

