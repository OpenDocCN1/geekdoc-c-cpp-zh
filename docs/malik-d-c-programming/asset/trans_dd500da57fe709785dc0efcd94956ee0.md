

## 头文件的多重包含

上一节讨论了如何创建派生类的头文件。在程序中包含头文件时，使用预处理器命令。请记住，在程序编译之前，预处理器首先处理程序。请考虑以下头文件：

```
//Header file test.h
```

```
const int ONE = 1;
const int TWO = 2;
```

假设头文件 testA.h 包含文件 test.h 以便使用标识符 ONE 和 TWO，其内容如下：

```
//Header file testA.h
```

```
#include "test.h"
```

现在，请考虑以下程序代码：

```
//Program headerTest.cpp

#include "test.h"
#include "testA.h"
.
.
.
```

当编译此程序代码时，它首先由预处理器处理。预处理器首先包含头文件 test.h，然后包含头文件 testA.h。当包含头文件 testA.h 时，因为它包含预处理指令 #include "test.h"，所以头文件 test.h 在程序中被包含了两次。头文件 test.h 的第二次包含会导致编译时错误，例如标识符 ONE 已经被声明。此问题的原因是头文件 test.h 的第一次包含已经定义了变量 ONE 和 TWO。为了避免程序中多次包含文件，我们在头文件中使用某些预处理器命令。让我们首先使用这些预处理器命令重写头文件 test.h，然后解释它们的含义。

```
//Header file test.h

#ifndef H_test
#define H_test
const int ONE = 1;
const int TWO = 2;
#endif
```

- a. #ifndef H_test 表示 "如果未定义 H_test"
- b. #define H_test 表示 "定义 H_test"
- c. #endif 表示 "结束 if"

在这里，H_test 是一个预处理器标识符。

这些命令的效果如下：如果标识符 H_test 未定义，则必须定义标识符 H_test，并允许 #define 和 #endif 之间的其余语句通过编译器。如果头文件 test.h 在程序中被第二次包含，语句 #ifndef 失败，并且直到 #endif 之前的所有语句都将被跳过。事实上，所有头文件都是使用类似的预处理器命令编写的。

## 示例 11-4

在第 10 章中，我们定义了类 integerManipulation 来执行各种操作，例如反转数字以及计算整数中的偶数位、奇数位和零的数量。在本示例中，我们扩展了该类，以便可以确定并打印 2 到 27 * 10^13 之间整数的质因数分解。为了找到整数的质因数分解，我们创建了前 125,000 个质数的数组，然后使用这些质数来查找因数分解（参见第 8 章中的相关编程练习 19）。

以下类使用公有继承扩展了类 integerManipulation 的定义。

```
#ifndef primeFactorization_H
#define primeFactorization_H
#include "integerManipulation.h"
class primeFactorization: public integerManipulation
{
public:
    void factorization();
    //Function to output the prime factorization of num
    //Postcondition: Prime factorization of num is printed;

    primeFactorization(long long n = 0);
    //Constructor with a default parameter.
    //The instance variables of the base class are set according
    //to the parameters and the array first125000Primes is
    //created.
    //Postcondition: num = n; revNum = 0; evenscount = 0;
    //               oddsCount = 0; zerosCount = 0;
    //               first125000Primes = first 125000 prime numbers.

private:
    long long first125000Primes[125000];
    void first125000PrimeNum(long long list[], int length);
    //Function to determine and store the first 125000 prime
    //integers.
    //Postcondition: The first 125000 prime numbers are
    //             determined and stored in the array first125000Primes;

}; //Add additional functions as needed.
#endif
```

在类 primeFactorization 的定义中，根据需要添加其他成员函数作为私有成员。接下来我们只给出构造函数的定义，并将其他函数的定义作为练习（参见本章末尾的编程练习 14）。

```
primeFactorization::primeFactorization(long long n)
    : integerManipulation(n)
{
    first125000PrimeNum(first125000Primes, 125000);
}
void primeFactorization::factorization()
{
    //See Programming Exercise 14 at the end of this chapter.
}
```

以下程序使用类 primeFactorization 来查找数字的质因数分解。请注意，此程序不检查用户是否输入了有效数字。您将在编程练习 14 中编写的程序必须确保用户输入有效数字。

```
#include <iostream>
#include "primeFactorization.h"
using namespace std;

int main()
{
   primeFactorization number;
   long long num;
   cout << "Enter an integer between 2 and "
        << "270,000,000,000,000: ";
   cin >> num;
   cout << endl;
   number.setNum(num);
   number.factorization();
   return 0;
} //end main
```

示例运行：在这些示例运行中，用户输入被高亮显示。

### 示例运行 1
输入 2 到 270,000,000,000,000 之间的整数：898329840343
898329840343 不是质数。它的因数分解是：
898329840343 = 13 * 237701 * 290711

### 示例运行 2
输入 2 到 270,000,000,000,000 之间的整数：24578290120000
24578290120000 不是质数。它的因数分解是：
24578290120000 = 2 * 2 * 2 * 2 * 2 * 2 * 5 * 5 * 5 * 5 * 5 * 614457253

### 示例运行 3
输入 2 到 270,000,000,000,000 之间的整数：54149933
54149933 是质数。它的因数分解是：
54149933 = 54149933

## C++ 流类

第 3 章详细描述了如何使用标准 I/O 设备和文件 I/O 执行输入/输出（I/O）。特别是，您使用对象 cin、提取运算符 >> 以及 get 和 ignore 等函数从标准输入设备读取数据。您还使用对象 cout 和插入运算符 << 将输出发送到标准输出设备。要使用 cin 和 cout，程序包含了头文件 iostream，它包含了类 istream 和 ostream 的定义。此外，对于文件 I/O，程序包含了头文件 fstream，并使用 ifstream 类型的对象进行文件输入，使用 ofstream 类型的对象进行文件输出。本节简要描述了流类在 C++ 中的关系和实现方式。

在 C++ 中，流类使用继承机制实现，如图 11-6 所示。

![](img/aa84ba351d82a9d82a66bc1df372151c_812_0.png)

图 11-6 C++ 流类层次结构

图 11-6 显示了我们在前几章中遇到的流类。从该图可以看出，类 ios 是所有流类的基类。类 istream 和 ostream 直接派生自类 ios。类 ifstream 派生自类 istream，类 ofstream 派生自类 ostream。此外，使用多重继承机制，类 iostream（不要与头文件 iostream 混淆——这些是分开的东西）和类 fstream 派生自类 iostream。（本书不讨论类 iostream 和 fstream。）

类 ios 包含格式标志和成员函数，用于访问和/或修改这些标志的设置。为了识别 I/O 状态，类 ios 包含一个整数状态字。这个整数状态字提供持续更新，报告流的状态。

类 istream 和 ostream 负责提供内存与设备之间数据传输的操作。类 istream 定义提取运算符 >> 以及 get 和 ignore 等函数。类 ostream 定义插入运算符 <<，该运算符由对象 cout 使用。

