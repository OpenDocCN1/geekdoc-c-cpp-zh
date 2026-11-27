

7.10 给定以下数组定义：

```cpp
int values[] = {2, 6, 10, 14};
```

以下各项分别显示什么？

A) `cout << values[2];`
B) `cout << ++values[0];`
C) `cout << values[1]++;`
D) `x = 2;
   cout << values[x++];`

7.11 给定以下数组定义：

```cpp
int nums[5] = {1, 2, 3};
```

以下语句将显示什么？

```cpp
cout << nums[3];
```

7.12 以下代码的输出是什么？（您可能需要使用计算器。）

```cpp
double balance[5] = {100.0, 250.0, 325.0, 500.0, 1100.0};
const double INTRATE = 0.1;

cout << fixed << showpoint << setprecision(2);
for (int count = 0; count < 5; count++)
    cout << (balance[count] * INTRATE) << endl;
```

7.13 以下代码的输出是什么？（您可能需要使用计算器。）

```cpp
const int SIZE = 5;
int time[SIZE] = {1, 2, 3, 4, 5},
    speed[SIZE] = {18, 4, 27, 52, 100},
    dist[SIZE];

for (int count = 0; count < SIZE; count++)
    dist[count] = time[count] * speed[count];

for (int count = 0; count < SIZE; count++)
{
    cout << time[count] << " ";
    cout << speed[count] << " ";
    cout << dist[count] << endl;
}
```

## 7.7 数组作为函数参数

概念：要将数组作为参数传递给函数，请传递数组名。

您经常需要编写处理数组中数据的函数。例如，可以编写函数将值放入数组、在屏幕上显示数组内容、计算数组所有元素的总和或计算它们的平均值。通常，此类函数接受数组作为参数。

当数组的单个元素传递给函数时，它的处理方式与任何其他变量相同。例如，程序 7-13 显示一个循环，该循环在每次迭代时将数组 numbers 的一个元素传递给函数 showValue。

### 程序 7-13

```cpp
// This program demonstrates that an array element is passed
// to a function like any other variable.
#include <iostream>
using namespace std;

void showValue(int); // Function prototype

int main()
{
   const int SIZE = 8;
   int numbers[SIZE] = {5, 10, 15, 20, 25, 30, 35, 40};

   for (int index = 0; index < SIZE; index++)
      showValue(numbers[index]);

   return 0;
}

//****************************************************************

// Definition of function showValue. *
// This function accepts an integer argument. *
// The value of the argument is displayed. *
//****************************************************************

void showValue(int num)
{
   cout << num << " ";
}
```

### 程序输出

5 10 15 20 25 30 35 40

每次在第 14 行调用 showValue 时，数组元素的副本都会传递给参数变量 num。showValue 函数只是显示 num 的内容，而不直接处理数组元素本身。（换句话说，数组元素是按值传递的。）

但是，如果函数被编写为接受整个数组作为参数，则参数的设置方式会不同。在以下函数定义中，参数 nums 后面跟着一组空括号。这表明参数将是一个数组，而不是单个值。

```cpp
void showValues(int nums[], int size)
{
   for (int index = 0; index < size; index++)
      cout << nums[index] << " ";
   cout << endl;
}
```

nums 括号内没有大小说明符的原因是 nums 实际上并不是一个数组。它是一个特殊变量，可以接受数组的地址。当将整个数组传递给函数时，它不是按值传递，而是按引用传递。想象一下，如果每次将数组传递给函数时都要创建一个 10,000 元素数组的副本，需要多少 CPU 时间和内存！相反，只传递数组的起始内存地址。程序 7-14 展示了 showValues 函数的用法。

> 注意：请注意，在函数 showValues 的原型中，空括号出现在数组参数的数据类型之后。这表明 showValues 接受整数数组的地址。

### 程序 7-14

```cpp
// This program demonstrates an array being passed to a function.
#include <iostream>
using namespace std;

void showValues(int [], int); // Function prototype

int main()
{
   const int ARRAY_SIZE = 8;
   int numbers[ARRAY_SIZE] = {5, 10, 15, 20, 25, 30, 35, 40};

   showValues(numbers, ARRAY_SIZE);
   return 0;
}

//**************************************************************
// Definition of function showValue.                            *
// This function accepts an array of integers and               *
// the array's size as its arguments. The contents              *
// of the array are displayed.                                  *
//**************************************************************
void showValues(int nums[], int size)
{
   for (int index = 0; index < size; index++)
      cout << nums[index] << " ";
   cout << endl;
}
```

### 程序输出

5 10 15 20 25 30 35 40

在程序 7-14 中，函数 showValues 在第 12 行出现的以下语句中被调用：

showValues(numbers, ARRAY_SIZE);

第一个参数是数组名。请记住，在 C++ 中，没有括号和下标的数组名实际上是数组的起始地址。在此函数调用中，numbers 数组的地址作为第一个参数传递给函数。第二个参数是数组的大小。

在 showValues 函数中，numbers 数组的起始地址被复制到参数变量 nums 中。然后使用 nums 变量来引用 numbers 数组。图 7-15 说明了 numbers 数组和 nums 参数变量之间的关系。当显示 nums[0] 的内容时，实际上显示的是 numbers[0] 的内容。

### 图 7-15

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_429_0.png)

> 注意：虽然 nums 不是引用变量，但它的工作方式类似于引用变量。

showValues 函数中的 nums 参数变量可以接受任何整数数组的地址，并可用于引用该数组。因此，我们可以通过传递数组名及其大小作为参数，使用 showValues 函数来显示任何整数数组的内容。程序 7-15 使用该函数显示两个不同数组的内容。

### 程序 7-15

```cpp
1 // This program demonstrates the showValues function being
2 // used to display the contents of two arrays.
3 #include <iostream>
4 using namespace std;
5
6 void showValues(int [], int); // Function prototype
7
8 int main()
9 {
10    const int SIZE1 = 8; // Size of set1 array
11    const int SIZE2 = 5; // Size of set2 array
12    int set1[SIZE1] = {5, 10, 15, 20, 25, 30, 35, 40};
13    int set2[SIZE2] = {2, 4, 6, 8, 10};
14
15    // Pass set1 to showValues.
16    showValues(set1, SIZE1);
17
// Pass set2 to showValues.
showValues(set2, SIZE2);
return 0;
}
//*********************************************************************
// Definition of showValues.
// This function accepts an array of integers and
// the array's size as its arguments. The contents
// of the array are displayed.
//*********************************************************************
void showValues(int nums[], int size)
{
    for (int index = 0; index < size; index++)
        cout << nums[index] << " ";
    cout << endl;
}
```

### 程序输出

5 10 15 20 25 30 35 40
2 4 6 8 10

回顾第 6 章，当引用变量用作参数时，它使函数能够访问原始参数。对引用变量所做的任何更改实际上都是对变量引用的参数进行的。数组参数的工作方式与引用变量非常相似。它们使函数能够直接访问原始数组。使用数组参数所做的任何更改实际上都是对用作参数的原始数组进行的。程序 7-16 中的 doubleArray 函数利用此功能将数组中每个元素的内容加倍。

### 程序 7-16

```cpp
// This program uses a function to double the value of
// each element of an array.
#include <iostream>
using namespace std;
// Function prototypes
void doubleArray(int [], int);
void showValues(int [], int);
int main()
{
    const int ARRAY_SIZE = 7;
    int set[ARRAY_SIZE] = {1, 2, 3, 4, 5, 6, 7};
```

(程序继续)

