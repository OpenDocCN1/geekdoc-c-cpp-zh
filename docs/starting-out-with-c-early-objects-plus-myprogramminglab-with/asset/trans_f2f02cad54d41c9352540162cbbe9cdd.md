

## 程序 6-24（续）

```cpp
/**********************************************************************
* getNum *
* This function stores user input data in main's value *
* variable by using a reference variable as a parameter. *
***********************************************************************/
void getNum(int &userNum)
{
    cout << "Enter a number: ";
    cin >> userNum;
}

/**********************************************************************
* doubleNum *
* This function doubles the number it receives as an *
* argument and returns it to main through a return statement. *
***********************************************************************/
int doubleNum(int number)
{
    return number * 2;
}
```

### 程序输出，示例输入以粗体显示

Enter a number: 12[Enter]
That value doubled is 24

![](img/9245f44394d422ccff065269d9e9978e_398_0.png)

> 注意：只有变量可以按引用传递。如果您尝试将非变量参数（如字面量、常量或表达式）传递给引用参数，将会出错。

如果函数有多个引用变量参数，则在原型和函数头中都必须对每个参数使用 & 符号。以下是使用四个引用变量参数的函数原型：

```cpp
void addThree(int& num1, int& num2, int& num3, int& sum);
```

以下是函数定义：

```cpp
void addThree(int& num1, int& num2, int& num3, int& sum)
{
   cout << "Enter three integer values: ";
   cin >> num1 >> num2 >> num3;
   sum = num1 + num2 + num3;
}
```

但是请注意，addThree 函数实际上只需要一个引用参数 sum。其他三个参数可以按值传递，因为函数没有更改它们。

## 何时按引用传递参数，何时按值传递参数

新程序员在确定何时应将参数按引用传递给函数、何时应按值传递时常常遇到问题。如果值必须“发送回”调用函数，问题会因有两种方法（使用引用参数或使用 return 语句）而进一步复杂化。以下是一些一般准则。

- 当参数为常量时，必须按值传递。只有变量可以按引用传递。
- 当作为参数传递的变量不应更改其值时，应按值传递。这可以防止其被更改。
- 当需要从函数向调用例程“发送回”恰好一个值时，通常应使用 return 语句而不是通过引用参数返回。
- 当作为参数传递给函数的两个或多个变量需要由该函数更改其值时，应按引用传递。
- 当无法合理或正确地复制参数时（例如，当参数是文件流对象时），必须按引用传递。

以下是使用引用参数的三种常见情况。

- 当函数中输入的数据值需要被调用函数知晓时。
- 当函数必须更改调用函数中的现有值时。
- 当将文件流对象传递给函数时。

程序 6-25 说明了前两种用途。getNums 函数使用引用变量作为参数，以便它可以将输入的值存储到 main 函数的 small 和 big 变量中。orderNums 函数使用引用变量作为参数，以便当它交换传递给它的两个项目时，main 函数中的值会实际交换。

## 程序 6-25

```cpp
// This program illustrates two appropriate uses
// of passing arguments by reference.
#include <iostream>
using namespace std;

// Function prototypes
void getNums (int&, int&); // Uses reference parameters to input
// values in the function, but to actually
// store them in variables defined in main

void orderNums(int&, int&); // Uses reference parameters to change the
// values of existing values stored in main
```

## 程序 6-25（续）

```cpp
int main()
{
    int small, big;

    // Call getNums to input the two numbers
    getNums(small, big);

    // Call orderNums to put the numbers in order
    orderNums(small, big);

    // Display the new values
    cout << "The two input numbers ordered smallest to biggest are "
        << small << " and " << big << endl;

    return 0;
}

/********************************************************************
*                         getNums                                   *
* The arguments passed into input1 and input2 are passed            *
* by reference so that the values entered into them will            *
* actually be stored in the memory space of main's small            *
* and big variables.                                                *
********************************************************************/
void getNums(int &input1, int &input2)
{
    cout << "Enter an integer: ";
    cin >> input1;
    cout << "Enter a second integer: ";
    cin >> input2;
}

/********************************************************************
*                         orderNums                                 *
* The arguments passed into num1 and num2 are passed by             *
* reference so that if they are out of order main's                 *
* variables small and big can be swapped. Just swapping             *
* num1 and num2 in orderNum's local memory would not                *
* accomplish the desired result.                                    *
********************************************************************/
void orderNums(int &num1, int &num2)
{
    int temp;

    if (num1 > num2)      // If the numbers are out of order, swap them
    {
        temp = num1;
        num1 = num2;
        num2 = temp;
    }
}
```

### 程序输出，示例输入以粗体显示

Enter an integer: 10[Enter]
Enter a second integer: 5[Enter]
The two input numbers ordered smallest to biggest are 5 and 10

## 将文件传递给函数

如前所述，当将文件流对象传递给函数时，应始终使用引用参数。程序 6-26 说明了如何将文件传递给函数。程序使用的 weather.dat 文件包含以下七个值：72 83 71 69 75 77 70。

## 程序 6-26

```cpp
// This program reads a set of daily high temperatures from a file
// and displays them. It demonstrates how to pass a file to a
// function. The function argument, which is a file stream object,
// must be passed by reference.
#include <iostream>
#include <fstream>
using namespace std;

void readFile(ifstream&); // Function prototype

int main()
{
    ifstream dataIn;

    dataIn.open("weather.dat");
    if (dataIn.fail())
        cout << "Error opening data file.\n";
    else
    {
        readFile(dataIn);
        dataIn.close();
    }
    return 0;
}

/*************************************************************
* readFile *
* This function reads and displays the contents of the *
* input file whose file stream object is passed to it. *
*************************************************************/
```

## 程序 6-26（续）

```cpp
void readFile(ifstream &someFile)
{
    int temperature;
    while (someFile >> temperature)
        cout << temperature << " ";
    cout << endl;
}
```

### 程序输出

72 83 71 69 75 77 70

## 检查点

- 6.19 可以指定哪些类型的值作为默认参数？
- 6.20 为名为 compute 的函数编写原型和函数头。该函数应有三个参数：一个 int、一个 double 和一个 long（顺序不一定）。int 参数应有默认参数 5，long 参数应有默认参数 65536。double 参数不应有默认参数。
- 6.21 为名为 calculate 的函数编写原型和函数头。该函数应有三个参数：一个 int、一个 double 的引用和一个 long（顺序不一定）。只有 int 参数应有默认参数，即 47。
- 6.22 以下程序的输出是什么？

```cpp
#include <iostream>
using namespace std;
void test(int = 2, int = 4, int = 6);
int main()
{
    test();
    test(6, 9);
    test(1, 5, 7);
    return 0;
}
void test(int first, int second, int third)
{
    first += 3;
    second += 6;
    third += 9;
    cout << first << " " << second << " " << third << endl;
}
```

