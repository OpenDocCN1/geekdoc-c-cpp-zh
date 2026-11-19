
```cpp
void printPrimeNumbers(int numberOfPrimes)
{
   const int NUMBER_OF_PRIMES = 50; // Number of primes to display
   const int NUMBER_OF_PRIMES_PER_LINE = 10; // Display 10 per line
   int count = 0; // Count the number of prime numbers
   int number = 2; // A number to be tested for primeness

   // Repeatedly find prime numbers
   while (count < numberOfPrimes)
   {
      // Print the prime number and increase the count
      if (isPrime(number))
      {
         count++; // Increase the count

         if (count % NUMBER_OF_PRIMES_PER_LINE == 0)
         {
            // Print the number and advance to the new line
            cout << setw(4) << number << endl;
         }
         else
            cout << setw(4) << number;
      }

      // Check if the next number is prime
      number++;
   }
}

int main()
{
   cout << "The first 50 prime numbers are \n";
   printPrimeNumbers(50);

   return 0;
}
```

| 2 | 3 | 5 | 7 | 11 | 13 | 17 | 19 | 23 | 29 |
|---|---|---|---|---|---|---|---|---|---|
| 31 | 37 | 41 | 43 | 47 | 53 | 59 | 61 | 67 | 71 |
| 73 | 79 | 83 | 89 | 97 | 101 | 103 | 107 | 109 | 113 |
| 127 | 131 | 137 | 139 | 149 | 151 | 157 | 163 | 167 | 173 |
| 179 | 181 | 191 | 193 | 197 | 199 | 211 | 223 | 227 | 229 |

我们将一个大问题分解为两个子问题。结果，新程序更易于阅读，也更易于调试。此外，函数 printPrimeNumbers 和 isPrime 可被其他程序复用。

## 6.7 重载函数

> 函数重载允许你定义同名函数，只要它们的签名不同即可。

之前使用的 max 函数仅适用于 int 数据类型。但如果你需要判断两个浮点数中哪个值更大，该怎么办？解决方案是创建另一个同名函数，但参数不同，如下面的代码所示：

```
double max(double num1, double num2)
{
    if (num1 > num2)
        return num1;
    else
        return num2;
}
```

如果使用 int 参数调用 max，将调用期望 int 参数的 max 函数；如果使用 double 参数调用 max，将调用期望 double 参数的 max 函数。这被称为函数重载；也就是说，在一个文件中，两个函数具有相同的名称但不同的参数列表。C++ 编译器根据函数签名确定使用哪个函数。

清单 6.6 中的程序创建了三个函数。第一个查找最大整数，第二个查找最大 double 值，第三个查找三个 double 值中的最大值。这三个函数都命名为 max。

### 清单 6.6 TestFunctionOverloading.cpp

```
#include <iostream>
using namespace std;
// Return the max between two int values
int max(int num1, int num2)
{
    if (num1 > num2)
        return num1;
    else
        return num2;
}
// Find the max between two double values
double max(double num1, double num2)
{
    if (num1 > num2)
        return num1;
    else
        return num2;
}
// Return the max among three double values
double max(double num1, double num2, double num3)
{
    return max(max(num1, num2), num3);
}
int main()
{
    // Invoke the max function with int parameters
    cout << "The maximum between 3 and 4 is " << max(3, 4) << endl;
    // Invoke the max function with the double parameters
    cout << "The maximum between 3.0 and 5.4 is "
        << max(3.0, 5.4) << endl;
    // Invoke the max function with three double parameters
    cout << "The maximum between 3.0, 5.4, and 10.14 is "
        << max(3.0, 5.4, 10.14) << endl;

    return 0;
}
```

调用 `max(3, 4)`（第 31 行）时，将调用用于查找两个整数最大值的 `max` 函数。调用 `max(3.0, 5.4)`（第 35 行）时，将调用用于查找两个 double 值最大值的 `max` 函数。调用 `max(3.0, 5.4, 10.14)`（第 39 行）时，将调用用于查找三个 double 值最大值的 `max` 函数。你可以使用一个 `int` 值和一个 `double` 值调用 `max` 函数，例如 `max(2, 2.5)`。如果可以，将调用哪个 `max` 函数？第一个问题的答案是肯定的。第二个问题的答案是，将调用用于查找两个 `double` 值最大值的 `max` 函数。参数值 2 会自动转换为 `double` 值并传递给该函数。你可能会想，为什么对 `max(3, 4)` 的调用不会调用函数 `max(double, double)`。`max(double, double)` 和 `max(int, int)` 都是 `max(3, 4)` 的可能匹配项。C++ 编译器为函数调用找到最具体的函数。由于函数 `max(int, int)` 比 `max(double, double)` 更具体，因此使用 `max(int, int)` 来调用 `max(3, 4)`。

**提示**
函数重载可以使程序更清晰、更易读。执行相同任务但参数类型不同的函数应赋予相同的名称。

**注意**
重载函数必须具有不同的参数列表。不能根据不同的返回类型重载函数。

歧义调用
有时，对函数的调用可能有两个或多个可能的匹配项，编译器无法确定最具体的匹配项。这称为 *歧义调用*。歧义调用会导致编译错误。请考虑以下代码：

```
#include <iostream>
using namespace std;

int maxNumber(int num1, double num2)
{
    if (num1 > num2)
        return num1;
    else
        return num2;
}

double maxNumber(double num1, int num2)
{
    if (num1 > num2)
        return num1;
    else
        return num2;
}

int main()
{
    cout << maxNumber(1, 2) << endl;
    return 0;
}
```

maxNumber(int, double) 和 maxNumber(double, int) 都是匹配 maxNumber(1, 2) 的可能候选项。由于两者都不更具体，因此调用存在歧义，导致编译错误。

如果将 maxNumber(1, 2) 更改为 maxNumber(1, 2.0)，它将匹配第一个 maxNumber 函数。因此，不会出现编译错误。

### 警告

<cmath> 头文件中的数学函数是重载的。例如，sin 有三个重载函数：

```
float sin(float)
double sin(double)
long double sin(long double)
```

## 6.12

什么是函数重载？我们可以定义两个同名但参数类型不同的函数吗？我们可以在一个程序中定义两个函数名和参数列表相同但返回值类型不同的函数吗？

## 6.13

以下程序有什么问题？

```
void p(int i)
{
    cout << i << endl;
}

int p(int j)
{
    cout << j << endl;
}
```

## 6.14

给定两个函数定义，

```
double m(double x, double y)
double m(int x, double y)
```

回答以下问题：

- a. 对于 double z = m(4, 5)；将调用哪个函数？
- b. 对于 double z = m(4, 5.4)；将调用哪个函数？
- c. 对于 double z = m(4.5, 5.4)；将调用哪个函数？

## 6.8 函数原型

函数原型描述一个函数，而无需实现它。

在调用函数之前，必须声明其函数头。确保这一点的一种方法是将定义放在所有函数调用之前。另一种方法是在调用函数之前定义函数原型。函数原型（也称为函数声明）是没有实现的函数头。实现会在程序中后面给出。

### 关键点

函数原型
函数声明

清单 6.7 使用函数原型重写了清单 6.6 TestFunctionOverloading.cpp。在第 5–7 行定义了三个 max 函数原型。这些函数在 main 函数中稍后被调用。这些函数在第 27、36 和 45 行实现。

### 清单 6.7 TestFunctionPrototype.cpp

```cpp
#include <iostream>
using namespace std;

// Function prototype
int max(int num1, int num2);
double max(double num1, double num2);
double max(double num1, double num2, double num3);

int main()
{
// Invoke the max function with int parameters
cout << "The maximum between 3 and 4 is " <<
max(3, 4) << endl;

// Invoke the max function with the double parameters
cout << "The maximum between 3.0 and 5.4 is "
<< max(3.0, 5.4) << endl;

// Invoke the max function with three double parameters
cout << "The maximum between 3.0, 5.4, and 10.14 is "
<< max(3.0, 5.4, 10.14) << endl;

return 0;
}

// Return the max between two int values
int max(int num1, int num2)
{
if (num1 > num2)
return num1;
else
return num2;
}

// Find the max between two double values
double max(double num1, double num2)
{
if (num1 > num2)
return num1;
else
return num2;
}

// Return the max among three double values
double max(double num1, double num2, double num3)
{
return max(max(num1, num2), num3);
}
```

![](img/a3e51f581794c1a71fc8822a36605679_246_0.png)

在原型中，无需列出参数名称，只需列出参数类型。C++ 编译器会忽略参数名称。原型告诉编译器函数的名称、返回类型、参数个数以及每个参数的类型。因此，第 5–7 行可以替换为
