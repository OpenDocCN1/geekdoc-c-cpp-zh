

## 注意

不要在块内部声明变量，然后尝试在块外部使用它。以下是一个常见错误的示例：

```cpp
for (int i = 0; i < 10; i++)
{
}
cout << i << endl;
```

最后一条语句会导致语法错误，因为变量 i 在 for 循环外部未定义。

## 6.11.2 静态局部变量

函数执行完毕后，其所有局部变量都会被销毁。这些变量也称为自动变量。有时，希望保留局部变量中存储的值，以便在下次调用时使用。C++ 允许你声明静态局部变量。静态局部变量在程序的整个生命周期内永久分配在内存中。要声明静态变量，请使用关键字 static。清单 6.12 演示了使用静态局部变量。

### LISTING 6.12 StaticVariableDemo.cpp

```cpp
#include <iostream>
using namespace std;

void t1(); // Function prototype

int main()
{
  t1();
  t1();

  return 0;
}

void t1()
{
  static int x = 1;
  int y = 1;
  x++;
  y++;
  cout << "x is " << x << endl;
  cout << "y is " << y << endl;
}
```

```
x is 2
y is 2
x is 3
y is 2
```

在行 16 中声明了一个初始值为 1 的静态局部变量 x。静态变量的初始化仅在第一次调用时发生一次。当在第 8 行第一次调用 t1() 时，静态变量 x 被初始化为 1（第 16 行）。x 递增到 2（第 18 行）。由于 x 是静态局部变量，此次调用后 x 仍保留在内存中。当在第 9 行再次调用 t1() 时，x 为 2 并递增到 3（第 18 行）。
在行 17 中声明了一个初始值为 1 的局部变量 y。当在第 8 行第一次调用 t1() 时，y 递增到 2（第 19 行）。由于 y 是局部变量，此次调用后它会被销毁。当在第 9 行再次调用 t1() 时，y 被初始化为 1 并递增到 2（第 19 行）。

### 6.18 显示以下代码的输出：

```cpp
#include <iostream>
using namespace std;

const double PI = 3.14159;

double getArea(double radius)
{
    return radius * radius * PI;
}

void displayArea(double radius)
{
    cout << getArea(radius) << endl;
}

int main()
{
    double r1 = 1;
    double r2 = 10;
    cout << getArea(r1) << endl;
    displayArea(r2);
}
```

![](img/ee1edca5e149dc7b6a059a942086b278_253_0.png)

### 6.19 识别以下程序中的全局变量和局部变量。全局变量有默认值吗？局部变量有默认值吗？代码的输出是什么？

```cpp
#include <iostream>
using namespace std;

int j;

int main()
{
    int i;
    cout << "i is " << i << endl;
    cout << "j is " << j << endl;
}
```

### 6.20 识别以下程序中的全局变量、局部变量和静态局部变量。代码的输出是什么？

```cpp
#include <iostream>
using namespace std;

int j = 40;

void p()
{
int i = 5;
static int j = 5;
i++;
j++;
cout << "i is " << i << endl;
cout << "j is " << j << endl;
}
int main()
{
p();
p();
}
```

### 6.21 识别并更正以下程序中的错误：

```cpp
void p(int i)
{
int i = 5;
cout << "i is " << i << endl;
}
```

## 6.12 按引用传递参数

参数可以按引用传递，这使得形式参数成为实际参数的别名。因此，对函数内部参数所做的更改也会反映到实参上。

### 按值传递

如前几节所述，当你使用参数调用函数时，实参的值会被传递给形参。这称为按值传递。如果实参是变量而非字面量，则变量的值会被传递给形参。无论函数内部对形参做了什么更改，该变量都不受影响。如清单 6.13 所示，在调用 increment 函数时（第 14 行），x 的值（1）被传递给形参 n。在函数中 n 递增 1（第 6 行），但无论函数做什么，x 都不会改变。

### LISTING 6.13 Increment.cpp

递增 n

```cpp
#include <iostream>
using namespace std;

void increment(int n)
{
n++;
cout << "\tn inside the function is " << n << endl;
}

int main()
{
int x = 1;
cout << "Before the call, x is " << x << endl;
increment(x);
cout << "after the call, x is " << x << endl;

return 0;
}
```

```
Before the call, x is 1
n inside the function is 2
after the call, x is 1
```

按值传递存在严重的局限性。清单 6.14 说明了这一点。该程序创建一个用于交换两个变量的函数。通过传递两个参数来调用 swap 函数。但是，函数调用后，参数的值并未更改。

### LISTING 6.14 SwapByValue.cpp

```cpp
#include <iostream>
using namespace std;

// Attempt to swap two variables does not work!
void swap(int n1, int n2)
{
  cout << "\nInside the swap function" << endl;
  cout << "\nBefore swapping n1 is " << n1 <<
  " n2 is " << n2 << endl;

// Swap n1 with n2
int temp = n1;
n1 = n2;
n2 = temp;

cout << "\nAfter swapping n1 is " << n1 <<
" n2 is " << n2 << endl;
}

int main()
{
// Declare and initialize variables
int num1 = 1;
int num2 = 2;

cout << "Before invoking the swap function, num1 is "
<< num1 << " and num2 is " << num2 << endl;

// Invoke the swap function to attempt to swap two variables
swap(num1, num2);

cout << "After invoking the swap function, num1 is " << num1 <<
" and num2 is " << num2 << endl;

return 0;
}
```

```
Before invoking the swap function, num1 is 1 and num2 is 2
Inside the swap function
Before swapping n1 is 1 n2 is 2
After swapping n1 is 2 n2 is 1
After invoking the swap function, num1 is 1 and num2 is 2
```

在调用 swap 函数之前（第 30 行），num1 为 1，num2 为 2。调用 swap 函数后，num1 仍为 1，num2 仍为 2。它们的值未被交换。

如图 6.6 所示，实参 num1 和 num2 的值被传递给 n1 和 n2，但 n1 和 n2 有自己独立的内存位置，与 num1 和 num2 无关。因此，对 n1 和 n2 的更改不会影响 num1 和 num2 的内容。

![](img/ee1edca5e149dc7b6a059a942086b278_256_0.png)

图 6.6 变量的值被传递给函数的参数。

另一个变体是将 swap 中的参数名 n1 改为 num1。这会有什么影响？没有变化，因为参数和实参是否同名并无区别。参数是函数中拥有自己内存空间的变量。该变量在函数调用时分配，在函数返回给调用者时消失。

swap 函数试图交换两个变量。但是，函数调用后，变量的值并未交换，因为变量的值被传递给了形参。原始变量和形参是独立的。尽管被调用函数中的值发生了变化，但原始变量中的值没有改变。

那么，我们能编写一个函数来交换两个变量吗？可以。该函数可以通过传递变量的引用来实现这一点。C++ 提供了一种特殊的变量类型——引用变量——可以用作函数参数来引用原始变量。你可以通过其引用变量访问和修改该变量中存储的原始数据。引用变量是另一个变量的别名。要声明引用变量，请在变量名前或数据类型后放置和号（&）。例如，以下代码声明了一个引用变量 r，它引用变量 count。

```cpp
int &r = count;
```

或者等价地，

```cpp
int& r = count;
```

注意：声明引用变量的以下表示法是等价的：

```cpp
dataType &refVar;
dataType& refVar;
dataType & refVar;
```

最后一种表示法更直观，它明确指出变量 refVar 的类型是 dataType&。出于这个原因，本书将使用最后一种表示法。

