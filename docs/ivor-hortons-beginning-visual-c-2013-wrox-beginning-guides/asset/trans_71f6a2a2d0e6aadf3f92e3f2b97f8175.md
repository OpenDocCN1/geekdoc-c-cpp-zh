

```
<< "3*(4 + 5) + 6 = "
<< pdo_it(product(3, pdo_it(4, 5)), 6); // Call thru a pointer,
cout << endl; // twice
return 0;
}
// Function to multiply two values
long product(long a, long b)
{
return a*b;
}
// Function to add two values
long sum(long a, long b)
{
return a + b;
}
```

本示例产生如下输出：

```
3*5 = 15
3*(4 + 5) + 6 = 33
```

## 工作原理

这并非一个实用程序，但它非常简单地展示了如何声明指向函数的指针、为其赋值，并随后使用它来调用函数。

在通常的前导部分之后，你声明一个指向函数的指针 pdo_it，它可以指向你定义的另外两个函数中的任意一个，即 sum() 或 product()。指针在此赋值语句中被赋予函数 product() 的地址：

```
pdo_it = product;
```

你只需将函数名作为指针的初始值提供，无需括号或其他修饰。函数名会自动转换为地址，并存储在指针中。你可以用此语句替换 main() 中的前两条语句：

```
auto pdo_it = product;
```

这声明并使用 product() 函数的地址初始化了 pdo_it。

在输出语句中，函数 product() 通过指针 pdo_it 间接调用。

```
cout << endl
<< "3*5 = " << pdo_it(3, 5); // Call product thru a pointer
```

你使用指针的名称，就像使用函数名一样，后面跟着括号内的参数，与直接使用原始函数名时完全相同。

为了证明这一点，你将指针改为指向 sum()：

```
pdo_it = sum; // Reassign pointer to sum()
```

然后你再次在一个极其绕弯的表达式中使用它来做一些简单的算术运算：

```
cout << endl
     << "3*(4 + 5) + 6 = "
     << pdo_it(product(3, pdo_it(4, 5)), 6); // Call thru a pointer,
                                                // twice
```

这表明，你可以以与所指向函数完全相同的方式使用指向函数的指针。表达式中的操作序列如图 6-1 所示。

![](img/a15a882028969bf2beb78a417e3d0eec_264_0.png)

## 作为参数的指向函数的指针

由于“指向函数的指针”是一种完全合理的类型，函数也可以拥有指向函数类型的参数。然后该函数可以调用参数所指向的函数。指针在不同情况下可以指向不同的函数，这允许由调用程序确定在函数内部要调用的特定函数。你可以将函数名显式传递给指向函数类型的参数。

## 试一试：传递函数指针

假设你需要一个函数来处理一组值，在某些情况下计算每个元素的平方和，在其他情况下计算立方和。实现这一点的一种方法是使用指向函数的指针作为参数。

```
// Ex6_02.cpp
// A pointer to a function as an argument
#include <iostream>
#include <iomanip>
using std::cout;
using std::endl;

// Function prototypes
double squared(double);
double cubed(double);
double sumarray(const double data[], size_t len, double (*pfun)(double));

int main()
{
   double data[] { 1.5, 2.5, 3.5, 4.5, 5.5, 6.5, 7.5 };
   size_t len {_countof(data)};

   cout << endl << " Sum of squares = " << sumarray(data, len, squared);
   cout << endl << " Sum of cubes = " << sumarray(data, len, cubed);
   cout << endl;
   return 0;
}

// Function for a square of a value
double squared(double x)
{
   return x*x;
}

// Function for a cube of a value
double cubed(double x)
{
   return x*x*x;
}

// Function to sum functions of array elements
double sumarray(const double data[], size_t len, double (*pfun)(double))
{
   double total {};   // Accumulate total in here
   for(size_t i {}; i < len; i++)
      total += pfun(data[i]);
   return total;
}
```

如果你编译并运行此代码，应该会看到以下输出：

```
Sum of squares = 169.75
Sum of cubes = 1015.88
```

## 工作原理

首先值得关注的是函数 sumarray() 的原型。它的第三个参数是指向函数的指针，该函数有一个 double 类型的参数，并返回 double 类型的值。

```
double sumarray(double array[], int len, double (*pfun)(double));
```

函数 sumarray() 使用其第三个参数所指向的任何函数来处理作为第一个参数传递的数组中的每个元素。然后该函数返回处理后的数组元素之和。第三个参数必须是一个返回 double 值并接受 double 类型参数的函数。

你在 main() 中两次调用 sumarray()，第一次将函数名 squared 作为第三个参数，第二次使用 cubed。在每种情况下，你用作参数的函数名对应的地址都会替换 sumarray() 函数体中的函数指针，因此在 for 循环中会调用相应的函数。

显然，实现此示例功能有更简单的方法，但使用指向函数的指针提供了大量的通用性。你可以将任何你愿意定义的函数传递给 sumarray()，只要它接受一个 double 参数并返回 double 类型的值即可。

## 指向函数的指针数组

与普通指针一样，你可以声明指向函数的指针数组。你也可以在声明时对其进行初始化。下面是一个示例：

```
double sum(const double, const double); // Function prototype
double product(const double, const double); // Function prototype
double difference(const double, const double); // Function prototype
double (*pfun[])(const double, const double) = { sum, product, difference }; // Array of function pointers
```

数组中的每个元素都由初始化列表中的相应函数地址初始化。数组长度由列表中的值的数量决定。你不能使用 auto 来推断数组类型，因此必须在此处指定具体类型。

要使用指针数组的第二个元素调用 product()，你可以这样写：

```
pfun[1](2.5, 3.5);
```

用于选择函数指针数组元素的方括号紧跟在数组名称之后，出现在被调用函数的参数之前。当然，你可以将通过函数指针数组元素的函数调用放置在原始函数可能合法出现的任何适当表达式中，而选择指针的索引值可以是产生有效索引的任何表达式。

## 初始化函数参数

迄今为止你使用过的所有函数，都需要小心地在函数调用中为每个参数提供相应的实参。能够在函数调用中省略一个或多个实参，并为省略的实参自动提供一些默认值，这非常方便。你可以通过在函数原型中为参数提供初始值来实现这一点。

假设你编写一个显示消息的函数，消息作为实参传递。下面是此类函数的定义：

```
void showit(const char message[])
{
    cout << endl
         << message;
    return;
}
```

你可以通过在函数原型中指定初始化字符串，为此函数的参数指定默认值，如下所示：

```
void showit(const char message[] = "Something is wrong.");
```

message 参数的默认值是所示的字符串字面量。如果你在调用函数时省略实参，则使用默认值。

## 试一试：省略函数实参

在调用函数时省略函数实参将使用默认值执行它。如果你提供实参，则它会替换默认值。你可以使用 showit() 函数输出各种消息。

```
// Ex 03 app
// omitting function arguments
#include <iostream>
using std::cout;
using std::endl;

void showit(const char message[] = "Something is wrong.");

int main()
{
    const char mymess[] = "The end of the world is nigh.";
    showit(); // Display the basic message
    showit("Something is terribly wrong!"); // Display an alternative
}
```

