

注意：只有变量可以按引用传递。如果你尝试将非变量参数（如文字、常量或表达式）传入引用参数，将会产生错误。

如果函数有多个参数是引用变量，则必须在原型和函数头中为每个参数使用一个 & 符号。以下是使用四个引用变量参数的函数原型：

```
void addtwice(int &num1, int &num2, int num3, int num4);
```

以下是函数定义：

```
void addtwice(int &num1, int &num2, int num3, int num4)
{
    num1 = num1 * 2; // double image value
    num2 = num2 * 2; // double image value
    num3 = num3 + num3 + num4;
}
```

警告：不要滥用将引用变量作为函数参数。任何时候，如果你允许函数修改函数外部的变量，你就可能创建调试问题。引用变量仅应在函数需要修改输入数据并将其存储在调用函数的变量中，或者程序员的意图是让函数修改传递给它的值时，才作为参数使用。

## 何时按引用传递参数，何时按值传递参数

新程序员通常难以确定何时应该按引用将参数传递给函数，何时应该按值传递。问题更加复杂的是，如果一个值必须“发送回”调用函数，有两种方法可以实现：使用引用参数或使用 return 语句。以下是一些一般准则：

- 当参数是常量时，必须按值传递。只有变量可以按引用传递。
- 当变量作为参数传递且函数不应更改其值时，应按值传递。这可以防止其被修改。
- 当需要从函数向调用例程“发送回”恰好一个值时，通常应使用 return 语句返回，而不是通过引用参数。
- 当作为参数传递给函数的两个或多个变量需要由该函数更改其值时，应按引用传递。
- 当无法合理或正确地复制参数时（例如，参数是文件流对象），必须按引用传递。

以下是使用引用参数的三种常见情况。

- 当函数中输入的数据值需要被调用函数知晓时
- 当调用函数中的值必须更改调用函数中现有的值时
- 当将文件流对象传递给函数时

程序 6-25 说明了上述用途中的前两种。getNums 函数使用引用变量作为参数，以便将其输入的值存储到 main 函数的 small 和 big 变量中。order 函数使用引用变量作为参数，以便在交换传递给它的两个项目时，main 函数中的值实际上会被交换。

## 程序 6-25

```
// This program illustrates two appropriate uses of passing arguments
// by reference.
// Include iostream
using namespace std;

// Function prototypes
void getNums(int&, int&); // Use reference parameters to input
// values in the function, but to actually
// store them in variables defined in main
void orderNums(int&, int&); // Use reference variables to change the
// values of existing values stored in main

int main()
{
   int small, big;

   // Call getNums to input the two numbers
   getNums(small, big);

   // Call orderNums to put the numbers in order
   orderNums(small, big);

   // Display the new values
   cout << "The two input numbers ordered smallest to biggest are: "
        << small << " < " << small << " < " << big << endl;

   return 0;
}
/*----------------------------------------------------------*/
/* The arguments passed into input and input2 are passed
 * by reference so that the values entered into them will
 * actually be stored in the memory space of main's small
 * and big variables.
 */
```

```
/* 
void getNums(int &int1, int &int2)
{
    cout << "Enter an integer: ";
    cin >> int1;          // Input a number
    cout << "Enter a second integer: ";
    cin >> int2;          // Input another number
}
/**
 * The arguments passed to orderSwap and num2 are passed by
 * reference so that if they are used to order num1's
 * variable small and big can be swapped, just swapping
 * copies of the original values in num1 and num2 would not
 * accomplish the desired result.
 */
void orderSwap(int &num1, int &num2)
{
    int temp;
    if (num1 > num2)    // If the numbers are out of order, swap them
    {
        temp = num1;
        num1 = num2;
        num2 = temp;
    }
}
```

```
Program Output With Example Input Shown in Bold
Enter two integers: 10 [Enter]
Enter a second integer: [Enter]
The two input numbers ordered smallest to biggest are 6 and 10
```

## 将文件传递给函数

如前所述，当将文件流对象传递给函数时，应始终使用引用参数。程序 6-28 说明了如何将文件作为函数传递。下一节展示了如何将对象传递给函数。以下部分显示：722 63 71 69 15 77 70。

```
// This program reads ... daily high temperatures from a file
// and displays them. It demonstrates how to pass a file to a
// function. The function argument, which is a file stream object,
// is passed by reference.
// Floyd, Gaddis, ... 
#include <iostream>
#include <fstream>
using namespace std;

void readData(ifstream&); // Function prototype

int main()
{
    ifstream dataIn; // ...
    dataIn.open("Weather.dat");
    if (dataIn.fail()) {
        cout << "Error opening data file.\n";
        exit(1);
    }
    readData(dataIn);
    dataIn.close();
    return 0;
}
/***************************************************************
 * Definition of function readData. *
 * This function reads ... *
 * Input file whose file stream object is passed to it. *
 ***************************************************************/
void readData(ifstream& e)
{
    int temperature;
    while (e >> temperature)
        cout << temperature << " ";
    cout << endl;
}
Program Output
72 83 91 115 129 151 171 191
```

## 检查点

- 6.19 可以指定哪些类型的值作为默认参数？
- 6.20 为名为 compute 的函数编写原型和函数头。该函数应有三个参数：一个 int、一个 double 和一个 long（顺序不限）。int 参数应有默认参数 5，long 参数应有默认参数 55536。double 参数不应有默认参数。

- 6.21 为名为 calculate 的函数编写原型和函数头。该函数应有三个参数：一个 int、一个 double 的引用和一个 long（顺序不一定）。只有 int 参数应有默认参数，即 47。

- 6.22 以下程序的输出是什么？

```
// Exercise 6.22
using namespace std;
void test(int = 2, int = 4, int = 0);
int main()
{
   test();
   test(1);
   test(1, 2);
   test(1, 2, 3);
}
void test(int first, int second, int third)
{
   cout << "first = " << first << " second = " << second << " third = " << third << endl;
}
```

- 6.23 以下程序要求用户输入两个数字。如果用户输入 12 和 14，程序的输出是什么？

```
// Exercise 6.23
using namespace std;
void function(int &, int &);
int main()
{
   int x = 0, y = 0, z = 0;
   void function(int &a, int &b)
   {
```

```
void func(int a, int b)
{
    cout << "takes two numbers";
}
void func(int a, int b, int c)
{
    ...
}
```

## 6.14 重载函数

概念：两个或多个函数可以具有相同的名称，只要它们的参数列表不同即可。

有时你会创建两个或多个执行相同操作的函数，但使用不同的参数集，或不同类型的参数。例如，图 6-12 显示了一个使用 `double` 参数的 `square` 函数。但假设你还想要一个专门用于整数的 `square` 函数，并接受 `int` 作为其参数。两个函数将执行相同的操作：返回其参数的平方。唯一的区别是操作中使用的数据类型。如果你要在同一个程序中使用这两个函数，可以为每个函数分配一个唯一的名称。例如，对 `int` 求平方的函数可能命名为 `squareInt`，而对 `double` 求平方的函数可能命名为 `squareDouble`。但是，C++ 允许你重载函数名。这意味着你可以为

