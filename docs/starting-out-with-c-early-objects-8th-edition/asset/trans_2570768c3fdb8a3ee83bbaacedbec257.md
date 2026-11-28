
程序 6-23 中的参数 refVar “指向”函数 main 中的 value 变量。当程序使用引用变量时，它实际上是在操作它所引用（或指向）的变量。图 6-14 对此进行了说明。

## 图 6-14

![](img/34e6087a6b084e502c9233c5b61bc3ee_397_0.png)

将引用变量用作函数参数尤其有用，当函数的目的是接受输入值并将其存储在调用函数的变量中时。引用参数的另一种用途是当需要从函数中返回多个值时。如果函数正在计算并返回单个值，则通常认为使用值返回函数并通过 return 语句返回值更为合适。

程序 6-24 是程序 6-23 的修改版。它添加了一个名为 getNum 的函数，用于接受用户输入并将其存储在 userNum 中。但是，参数 userNum 是 main 中变量 value 的引用，因此输入数据实际上存储在那里。程序 6-24 还将函数 doubleNum 重写为值返回函数。请注意第 19 行，当 doubleNum 返回值时，main 必须存储该值。

## 程序 6-24

```
// This program uses 2 functions: a void function with a reference
// variable as a parameter, and a value-returning function.
#include <iostream>
using namespace std;

// Function prototypes
void getNum(int &);
int doubleNum(int);

int main()
{
   int value;

   // Call getNum to get a number and store it in value
   getNum(value);

   // Call doubleNum, passing it the number stored in value
   // Assign value the number returned by the function
   value = doubleNum(value);

   // Display the resulting number
   cout << "That value doubled is " << value << endl;
   return 0;
}
```

## 程序 6-24（续）

```
26 /**********************************************************************
27 * getNum *
28 * This function stores user input data in main's value *
29 * variable by using a reference variable as a parameter. *
30 ***********************************************************************/
31 void getNum(int &userNum)
32 {
33 cout << "Enter a number: ";
34 cin >> userNum;
35 }
36
37 /**********************************************************************
38 * doubleNum *
39 * This function doubles the number it receives as an *
40 * argument and returns it to main thru a return statement.*
41 ***********************************************************************/
42 int doubleNum (int number)
43 {
44 return number * 2;
45 }
```

## 程序输出（示例输入以粗体显示）

Enter a number: 12[Enter]
That value doubled is 24

> 注意：只有变量可以按引用传递。如果尝试将非变量参数（如文字、常量或表达式）传递给引用参数，将会出错。

如果函数有多个引用变量参数，则必须在原型和函数头中为每个参数使用一个 & 符号。以下是使用四个引用变量参数的函数的原型：

```
void addThree(int& num1, int& num2, int& num3, int& sum);
```

以下是函数定义：

```
void addThree(int& num1, int& num2, int& num3, int& sum)
{
    cout << "Enter three integer values: ";
    cin >> num1 >> num2 >> num3;
    sum = num1 + num2 + num3;
}
```

然而，请注意，addThree 函数实际上只需要一个引用参数 sum。其他三个参数可以按值接收它们的参数，因为函数并未更改它们。

> 警告！不要滥用将引用变量作为函数参数。仅在绝对必要时才使用它们。每当允许函数修改函数外部的变量时，您都在制造潜在的调试问题。

## 何时按引用传递参数，何时按值传递参数

新程序员通常难以确定何时应按引用将参数传递给函数，何时应按值传递。问题在于，如果某个值必须“发送回”调用函数，则有两种方法：使用引用参数或使用 return 语句。以下是一些一般准则。

- 当参数是常量时，必须按值传递。只有变量可以按引用传递。
- 当作为参数传递的变量不应更改其值时，应按值传递。这可以防止其被修改。
- 当需要从函数向调用例程“发送回”恰好一个值时，通常应使用 return 语句返回，而不是通过引用参数。
- 当作为参数传递给函数的两个或多个变量需要由该函数更改其值时，应按引用传递。
- 当无法合理或正确地复制参数时（例如，参数是文件流对象），必须按引用传递。

以下是使用引用参数的三种常见情况。

- 当函数中输入的数据值需要被调用函数知晓时。
- 当函数必须更改调用函数中现有值时。
- 当将文件流对象传递给函数时。

程序 6-25 说明了上述前两种用法。getNums 函数使用引用变量作为参数，以便将其输入的值存储到 main 函数的 small 和 big 变量中。orderNums 函数使用引用变量作为参数，以便在交换传递给它的两个项目时，main 函数中的值实际上会被交换。

## 程序 6-25

```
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
(program continues)
```

## 程序 6-25（续）

```
13
14 int main()
15 {
16     int small, big;
17
18     // Call getNums to input the two numbers
19     getNums(small, big);
20
21     // Call orderNums to put the numbers in order
22     orderNums(small, big);
23
24     // Display the new values
25     cout << "The two input numbers ordered smallest to biggest are "
26         << small << " and " << big << endl;
27     return 0;
28 }
29
30 /********************************************************************
31 *                     getNums
32 * The arguments passed into input1 and input2 are passed
33 * by reference so that the values entered into them will
34 * actually be stored in the memory space of main's small
35 * and big variables.
36 ********************************************************************/
37 void getNums(int &input1, int &input2)
38 {
39     cout << "Enter an integer: ";
40     cin >> input1;
41     cout << "Enter a second integer: ";
42     cin >> input2;
43 }
44
45 /********************************************************************
46 *                     orderNums
47 * The arguments passed into num1 and num2 are passed by
48 * reference so that if they are out of order main's
49 * variables small and big can be swapped. Just swapping
50 * num1 and num2 in orderNum's local memory would not
51 * accomplish the desired result.
52 ********************************************************************/
53 void orderNums (int &num1, int &num2)
54 {
55     int temp;
56
57     if (num1 > num2) // If the numbers are out of order, swap them
58     {
59         temp = num1;
60         num1 = num2;
61         num2 = temp;
62 }
```

## 程序 6-25（续）

```
Program Output With Example Input Shown in Bold
Enter an integer: 10[Enter]
Enter a second integer: 5[Enter]
The two input numbers ordered smallest to biggest are 5 and 10
```

## 将文件传递给函数

如前所述，当将文件流对象传递给函数时，应始终使用引用参数。程序 6-26 说明了如何将文件传递给函数。程序使用的 weather.dat 文件包含以下七个值：72 83 71 69 75 77 70。

## 程序 6-26

```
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
   {  readFile(dataIn);
      dataIn.close();
   }

   return 0;
}
/***************************************************************
 *                     readFile                                *
 * This function reads and displays the contents of the        *
 * input file whose file stream object is passed to it.        *
 ***************************************************************/
