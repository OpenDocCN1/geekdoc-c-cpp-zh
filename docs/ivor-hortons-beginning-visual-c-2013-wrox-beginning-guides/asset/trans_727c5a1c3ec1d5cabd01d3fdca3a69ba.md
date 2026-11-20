

这里你可以看到该函数的使用方式。对原始代码唯一必要的更改是，一旦你完成了对 treble() 函数返回的指针的使用，就使用 delete 来释放内存。

```
#include <iostream>

using std::cout;
using std::endl;

double* treble(double);          // Function prototype

int main()
{
   double num {5.0};             // Test value
   double* ptr {};               // Pointer to returned value

   ptr = treble(num);

   cout << endl << "Three times num = " << 3.0*num;
   cout << endl << "Result = " << *ptr;   // Display 3*num
   delete ptr;                   // Don't forget to free the memory
   ptr = nullptr;
   cout << endl;

   return 0;
}
```

```
// Function to treble a value - mark 2
double* treble(double data)
{
   double* result {new double{}};
   *result = 3.0*data;
   return result;
}
```

> 注意 在第10章中，你将学习智能指针，它们消除了使用 delete 释放通过 new 分配的内存的必要性。通过使用智能指针，你也可以消除内存泄漏的风险。

## 返回引用

你也可以从函数中返回一个左值引用。这与返回指针一样充满潜在错误，因此你也需要小心。因为左值引用本身没有独立存在（它始终是其他东西的别名），你必须确保它所引用的对象在函数执行完成后仍然存在。在函数中使用引用时，很容易忘记这一点，因为引用看起来就像普通变量一样。

引用作为返回类型在面向对象编程的语境下具有首要意义。如你在本书后面将看到的，它们使你能够完成没有它们就无法实现的事情。（这尤其适用于“运算符重载”，我将在第8章中介绍。）从函数中返回左值引用意味着你可以将函数的结果用于赋值语句的左侧。

## 试一试：返回引用

让我们来看一个示例，它说明了引用返回类型的用法，并且还演示了当函数返回左值时，如何在赋值操作的左侧使用函数。此示例假设你有一个包含一组混合值的数组。每当你想要向数组中插入一个新值时，你都希望替换掉值最小的元素。

```
// Ex5_13.cpp
// Returning a reference
#include <iostream>
#include <iomanip>
using std::cout;
using std::endl;
using std::setw;

double& lowest(double values[], int length); // Function prototype

int main()
{
   double data[] { 3.0, 10.0, 1.5, 15.0, 2.7, 23.0,
                        4.5, 12.0, 6.8, 13.5, 2.1, 14.0 };
   int len { sizeof(data) / sizeof(data[0]) }; // Number of elements
   for(auto value : data)
      cout << setw(6) << value;
   cout << endl;

   lowest(data, len) = 6.9;     // Change lowest to 6.9
   lowest(data, len) = 7.9;     // Change lowest to 7.9

   cout << endl;
   for(auto value : data)
      cout << setw(6) << value;
   cout << endl;

   return 0;
}

// Function returning a reference
double& lowest(double a[], int len)
{
   int j {};                                     // Index of lowest element
   for(int i {1}; i < len; i++)               // Test for a lower value...
      if(a[j] > a[i])                         // ...if so update j
         j = i;

   return a[j];                                  // Return reference to lowest element
}
```

此示例的输出如下：

```
3   10   1.5   15   2.7   23   4.5   12   6.8   13.5   2.1   14
3   10   6.9   15   2.7   23   4.5   12   6.8   13.5   7.9   14
```

## 工作原理

让我们先来看看该函数是如何实现的。函数 `lowest()` 的原型使用 `double&` 作为返回类型的说明，因此其类型为“指向 double 的引用”。你编写引用类型返回值的方式，与你在变量声明中看到的方式完全相同，即在数据类型后面追加 `&`。该函数有两个参数——一个类型为 `double` 的一维数组，以及一个类型为 `int`、用于指定数组长度的参数。

函数体中有一个简单的 `for` 循环，用于确定传入数组中哪个元素包含最小值。拥有最小值的数组元素的索引 `j`，在开始时被任意设置为 `0`，然后在循环中，如果当前元素 `a[i]` 小于 `a[j]`，则对其进行修改。因此，循环结束时，`j` 包含与值最小的数组元素对应的索引值。返回语句如下：

```
return a[j];      // Return reference to lowest element
```

尽管这看起来与返回值的语句完全相同，但因为返回类型被声明为引用，所以这返回的是数组元素 `a[j]` 的引用，而不是该元素包含的值。`a[j]` 的地址用于初始化要返回的引用。由于返回类型被声明为引用，这个引用由编译器创建。不要混淆返回 `a[j]` 和返回引用。如果你将 `&a[j]` 写为返回值，则你指定的是 `a[j]` 的地址，这是一个 *指针*。如果在指定返回类型为 `reference` 后这样做，你会从编译器得到一条错误消息。具体来说，你会得到这个：

```
error C2440: 'return' : cannot convert from 'double *' to 'double &'
```

使用 `lowest()` 函数的 `main()` 函数非常简单。声明并初始化了一个类型为 `double` 的数组，包含12个任意值，并使用 `_countof()` 宏将 `int` 变量 `len` 初始化为数组的长度。数组中的初始值被输出以供比较。

同样，程序使用流操纵符 `setw()` 来均匀间距数值，需要 `#include` 指令来引入 `iomanip`。

然后，`main()` 函数在赋值语句的左侧调用 `lowest()` 函数，以更改数组中的最小值。这样做两次是为了证明它确实有效，并非偶然。然后，数组的内容再次输出到显示器上，字段宽度与之前相同，以便对应的值对齐。

从对 `lowest()` 的第一次调用的输出中可以看出，数组的第三个元素 `data[2]` 包含了最小值，因此函数返回了对它的引用，并将其值更改为 `6.9`。同样，在第二次调用中，`data[10]` 被更改为 `7.9`。这非常清楚地表明，返回引用允许在赋值语句的左侧使用函数。其效果就好像 `return` 语句中指定的变量出现在了赋值语句的左侧一样。

当然，如果你愿意，也可以在赋值语句的右侧或任何其他合适的表达式中使用它。如果你有两个数组 x 和 y，其数组元素数量分别由 lenx 和 leny 指定，你可以使用以下语句将数组 x 中的最小元素设置为数组 y 中最小元素的两倍：

```
lowest( x, lenx ) = 2.0*lowest( y, leny );
```

该语句将调用 lowest() 两次——一次是在赋值语句右侧表达式中使用参数 y 和 leny，另一次是使用参数 x 和 lenx 以获取右侧表达式结果的存储地址。

## 一条铁律：返回引用

与关于从函数返回指针的规则类似，一条类似的规则也适用于返回引用：

> > 绝对不要，永远不要从函数中返回对局部变量的引用。

我暂时先不谈从函数返回引用的话题，但我还没有讲完。我将在用户定义的类型和面向对象编程的语境下再次回到这个话题，届时你将发现一些可以用引用完成的更多神奇之处。

## 函数中的静态变量

在函数中，有些事情是无法使用自动变量完成的。例如，你无法统计一个函数被调用了多少次，因为你无法在一次调用到下一次调用之间累积一个值。绕过这个问题有不止一种方法。例如，你可以使用引用参数来更新调用程序中的计数，但如果函数在程序中许多不同的地方被调用，这将没有帮助。你可以使用一个在函数内部递增的全局变量，但全局变量是使用起来有风险的东西。因为全局变量可以从程序中的任何地方访问，所以很容易意外地更改它们。

在具有多个执行线程访问它们的应用程序中，全局变量也是有风险的，你必须特别小心地管理全局变量如何从不同线程访问。当多个线程可以访问全局变量时，必须解决的基本问题是：一个线程可以更改全局变量的值，而另一个线程正在使用它。在这种情况下，最好的解决方案是完全避免使用全局变量。

要创建一个在函数调用之间值持续存在的变量，你可以在函数内部将变量声明为 static。你对静态变量使用的声明形式与你在第2章中看到的完全相同。例如，要将变量 count 声明为 static，你可以使用以下语句：

```
static int count {};
```

这也将变量初始化为零。

