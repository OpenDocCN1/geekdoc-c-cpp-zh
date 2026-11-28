

但是，我们本可以完全消除结果变量，直接返回表达式 num1 + num2，如以下代码所示：

```
int sum(int num1, int num2)
{
    return num1 + num2;
}
```

返回值函数的原型遵循我们之前介绍的相同约定。以下是 sum 函数的原型：

```
int sum(int num1, int num2);
```

## 调用返回值函数

### 程序 6-11

```
1 // This program uses a function that returns a value.
2 #include <iostream>
3 using namespace std;
4
5 // Function prototype
6 int sum(int num1, int num2);
7
8 int main()
9 {
10     int value1 = 20, // The first value
11         value2 = 40, // The second value
12         total; // Holds the returned total
13
14     // Call the sum function, passing the contents of
15     // value1 and value2 as arguments. Assign the return
16     // value to the total variable.
17     total = sum(value1, value2);
18
19     // Display the sum of the values
20     cout << "The sum of " << value1 << " and "
21         << value2 << " is " << total << endl;
22     return 0;
23 }
24
25 /***************************************************************
26 * sum *
27 * This function returns the sum of its two parameters. *
28 ***************************************************************/
29 int sum(int num1, int num2)
30 {
31     return num1 + num2;
32 }
```

### 程序输出

20 和 40 的和是 60

以下是第 17 行的语句，它调用 sum 函数，将 value1 和 value2 作为参数传递。

```
total = sum(value1, value2);
```

该语句将 sum 函数返回的值赋给 total 变量。在此例中，函数将返回 60。图 6-11 展示了参数如何传入函数，以及值如何从函数返回。

### 图 6-11

![](img/b0fd593dc94af7459b788a558d2ae110_380_0.png)

当你调用返回值函数时，通常希望对其返回的值做一些有意义的处理。程序 6-11 展示了将函数的返回值赋给变量。这是返回值的常见用法，但你还可以用它们做很多其他事情。例如，以下代码展示了一个使用 sum 函数调用的数学表达式：

```
int x = 10, y = 15;
double average;
average = sum(x, y) / 2.0;
```

在最后一条语句中，sum 函数以 x 和 y 作为参数被调用。函数的返回值（即 25）除以 2.0。结果 12.5 被赋给 average。以下是另一个示例：

```
int x = 10, y = 15;
cout << "The sum is " << sum(x, y) << endl;
```

这段代码将 sum 函数的返回值发送到 cout，以便在屏幕上显示。将显示消息“The sum is 25”。

请记住，返回值函数返回特定数据类型的值。你可以在任何可以使用相同数据类型的常规值的地方使用函数的返回值。这意味着，任何可以使用 int 值的地方，都可以使用返回 int 值的函数的调用。同样，任何可以使用 double 值的地方，都可以使用返回 double 值的函数的调用。所有其他数据类型也适用此规则。

让我们看另一个示例。程序 6-12 用于计算圆的面积，除了 main 之外还有两个函数。其中一个函数名为 square，它返回作为参数传递给它的任何数字的平方。square 函数在数学语句中被调用。该程序还有一个名为 getRadius 的函数，它提示用户输入圆的半径。用户输入的值将从函数返回。

### 程序 6-12

```
1 // This program demonstrates two value-returning functions.
2 // The square function is called in a mathematical statement.
3 #include <iostream>
4 #include <iomanip>
5 using namespace std;
6
7 // Function prototypes
8 double getRadius();
9 double square(double number);
10
11 int main()
12 {
13 const double PI = 3.14159; // Constant for pi
14 double radius; // Holds the circle's radius
15 double area; // Holds the circle's area
16
17 // Set the numeric output formatting
18 cout << fixed << showpoint << setprecision(2);
19
20 // Get the radius of the circle
21 cout << "This program calculates the area of a circle.\n";
22 radius = getRadius();
23
24 // Calculate the area of the circle
25 area = PI * square(radius);
26
27 // Display the area
28 cout << "The area is " << area << endl;
29 return 0;
30 }
31
32 /***************************************************************
33 * getRadius *
34 * This function returns the circle radius *
35 * input by the user. *
36 ****************************************************************/
37 double getRadius()
38 {
39 double rad;
40
41 cout << "Enter the radius of the circle: ";
42 cin >> rad;
43 return rad;
44 }
45
46 /***************************************************************
47 * square *
48 * This function returns the square of the *
49 * double argument sent to it *
50 ****************************************************************/
```

### 程序 6-12（续）

```
51 double square(double number)
52 {
53 return number * number;
54 }
```

### 程序输出（示例输入以粗体显示）

本程序计算圆的面积。
请输入圆的半径：10[Enter]
面积是 314.16

首先，查看在第 37 至 44 行定义的 getRadius 函数。注意，第 37 行函数头的括号内没有任何内容。这意味着该函数没有参数，因此在调用时不会向其传递任何参数。此函数的目的是从用户那里获取圆的半径。在第 39 行，函数定义一个局部变量 rad。第 41 行显示提示，第 42 行接受用户输入的圆的半径，并将其存储在 rad 变量中。在第 43 行，返回 rad 变量的值。getRadius 函数在 main 函数的第 22 行被调用。当从 getRadius 函数返回值时，它被赋给 radius 变量。

接下来，查看在第 51 至 54 行定义的 square 函数。当函数被调用时，会向其传递一个 double 参数。函数将参数存储在其 number 参数中。第 53 行的 return 语句返回表达式 number * number 的值，即 number 参数中值的平方。square 函数在 main 函数的第 25 行被调用，将 radius 的值作为参数传递。square 函数将返回 radius 变量的平方，该值将用于计算圆面积的数学表达式中。

假设用户输入 10.0 作为半径，并且该值作为参数传递给 square 函数，则该函数将返回值 100.0。图 6-12 说明了该值如何被传回以在数学表达式中使用。

### 图 6-12

![](img/b0fd593dc94af7459b788a558d2ae110_382_0.png)

函数可以返回任何类型的值。程序 6-12 中的 getRadius 和 square 函数都返回 double。你在程序 6-11 中看到的 sum 函数返回 int。当语句调用返回值函数时，应正确处理返回值。例如，如果将 square 函数的返回值赋给变量，则该变量应为 double。如果函数的返回值带有小数部分，而你将其赋给 int 变量，则该值将被截断。

## 6.8 返回布尔值

### 概念：函数可以返回 true 或 false 值。

经常需要一个函数来测试参数，并返回 true 或 false 值，以指示是否满足某个条件。这样的函数将返回 bool 值。例如，下面所示的 isValid 函数接受一个 int 参数，如果参数在 1 到 100 的范围内，则返回 true，否则返回 false。

```
bool isValid(int number)
{
   bool status;

   if (number >= 1 && number <= 100)
      status = true;
   else
      status = false;
   return status;
}
```

以下代码展示了一个调用该函数的 if/else 语句：

```
int value = 20;
if (isValid(value))
   cout << "The value is within range.\n";
else
   cout << "The value is out of range.\n";
```

因为 value 等于 20，执行此代码时将显示消息“The value is within range.”。

程序 6-13 展示了另一个返回类型为 bool 的函数示例。该程序有一个名为 isEven 的函数，如果其参数是偶数，则返回 true。否则，函数返回 false。

```
// This program uses a function that returns true or false.
#include <iostream>
using namespace std;

// Function prototype
bool isEven(int);

int main()
{
   int val;     // the value to be tested

   // Get a number from the user
   cout << "Enter an integer and I will tell you ";
   cout << "if it is even or odd: ";
   cin >> val;

