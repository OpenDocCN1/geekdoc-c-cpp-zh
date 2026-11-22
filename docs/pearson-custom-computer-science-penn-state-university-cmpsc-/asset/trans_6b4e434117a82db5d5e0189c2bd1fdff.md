

## 程序 8（续）

```cpp
13 // Use the pointer to display the values in the array.
14 cout << "Here are the values in the coins array:\n";
15 for (count = 0; count < NUM_COINS; count++)
16 {
17 // Get the address of an array element.
18 doublePtr = &coins[count];
19
20 // Display the contents of the element.
21 cout << *doublePtr << " ";
22 }
23 cout << endl;
24 return 0;
25 }
```

## 程序输出

```
Here are the values in the coins array:
0.05 0.1 0.25 0.5 1
```

数组名与指针变量的唯一区别在于，你不能更改数组名所指向的地址。例如，请考虑以下定义：

```cpp
double readings[20], totals[20];
double *dptr = nullptr;
```

这些语句是合法的：

```cpp
dptr = readings; // Make dptr point to readings.
dptr = totals; // Make dptr point to totals.
```

但这些是非法的：

```cpp
readings = totals; // ILLEGAL! Cannot change readings.
totals = dptr; // ILLEGAL! Cannot change totals.
```

数组名是指针常量。你不能让它们指向除了它们所代表的数组之外的任何东西。

## 指针运算

**概念：** 可以对指针执行某些数学运算。

指针变量的内容可以通过执行加法或减法的数学语句来更改。程序 9 演示了这一点。第一个循环递增指针变量，逐个遍历数组的每个元素。第二个循环递减指针，逆向遍历数组。

## 程序 9

```cpp
// This program uses a pointer to display the contents of an array.
#include <iostream>
using namespace std;

int main()
{
   const int SIZE = 8;
   int set[SIZE] = {5, 10, 15, 20, 25, 30, 35, 40};
   int *numPtr = nullptr; // Pointer
   int count; // Counter variable for loops

   // Make numPtr point to the set array.
   numPtr = set;

   // Use the pointer to display the array contents.
   cout << "The numbers in set are:\n";
   for (count = 0; count < SIZE; count++)
   {
      cout << *numPtr << " ";
      numPtr++;
   }

   // Display the array contents in reverse order.
   cout << "\nThe numbers in set backward are:\n";
   for (count = 0; count < SIZE; count++)
   {
      numPtr--;
      cout << *numPtr << " ";
   }
   return 0;
}
```

## 程序输出

The numbers in set are:
5 10 15 20 25 30 35 40
The numbers in set backward are:
40 35 30 25 20 15 10 5

![](img/ea048bc65e8ee21d98a0fbb890f80641_512_0.png)

> 注意：因为 numPtr 是指向整数的指针，递增运算符会将一个整数的大小加到 numPtr 上，因此它指向数组中的下一个元素。同样，递减运算符会从指针中减去一个整数的大小。

并非所有算术运算都可以在指针上执行。例如，你不能对指针进行乘法或除法。以下运算是允许的：

- The `++` 和 `--` 运算符可用于递增或递减指针变量。
- 可将整数加到指针变量上或从中减去整数。这可以使用 `+` 和 `-` 运算符，或 `+=` 和 `-=` 运算符来执行。
- 可用一个指针减去另一个指针。

## 初始化指针

**概念：** 指针可以用现有对象的地址进行初始化。

请记住，指针设计用于指向特定数据类型的对象。当用地址初始化指针时，该地址必须是指针可以指向的对象的地址。例如，以下对 `ptr` 的定义是合法的，因为 `myValue` 是整数：

```cpp
int myValue;
int *ptr = &myValue;
```

以下也是合法的，因为 `ages` 是整数数组：

```cpp
int ages[20];
int *ptr = ages;
```

但以下对 `ptr` 的定义是非法的，因为 `myFloat` 不是 `int`：

```cpp
float myFloat;
int *ptr = &myFloat; // Illegal
```

指针可以与同类型的其他变量在同一语句中定义。以下语句定义了一个整数变量 `myValue`，然后定义了一个指针 `ptr`，该指针用 `myValue` 的地址进行初始化：

```cpp
int myValue, *ptr = &myValue;
```

以下语句定义了一个数组 `readings` 和一个指针 `marker`，该指针用数组中第一个元素的地址进行初始化：

```cpp
double readings[50], *marker = readings;
```

当然，指针只能用已定义对象的地址进行初始化。以下是非法的，因为 `ptr` 正在用一个尚不存在的对象的地址进行初始化：

```cpp
int *ptr = &myValue; // Illegal!
int myValue;
```

## 检查点

- 1. 编写一条语句，显示变量 `count` 的地址。
- 2. 编写变量 `fitPtr` 的定义语句。该变量应为指向 float 的指针。
- 3. 列出 C++ 中 `*` 符号的三种用途。
- 4. 以下代码的输出是什么？
  ```cpp
  int x = 50, y = 60, z = 70;
  int *ptr = nullptr;
  cout << x << " " << y << " " << z << endl;
  ptr = &x;
  *ptr = 10;
  ptr = &y;
  *ptr = 5;
  ptr = &z;
  *ptr = 2;
  cout << x << " " << y << " " << z << endl;
  ```

- 5 重写以下循环，使其使用指针表示法（带间接运算符）而不是下标表示法。
  
  for (int x = 0; x < 100; x++)
      cout << arr[x] << endl;

- 6 假设 `ptr` 是指向 int 的指针，保存地址 12000。在整数为 4 字节的系统上，执行以下语句后，`ptr` 中将是什么地址？
  
  ptr += 10;

- 7 假设 `pint` 是一个指针变量。以下每条语句是有效还是无效？如果有任何无效，为什么？
  - A) pint++;
  - B) --pint;
  - C) pint /= 2;
  - D) pint *= 4;
  - E) pint += x; // Assume x is an int.

- 8 以下每个定义是有效还是无效？如果有任何无效，为什么？
  - A) int ivar;
     int *iptr = ivar;
  - B) int ivar, *iptr = &ivar;
  - C) float fvar;
     int *fptr = &fvar;
  - D) int nums[50], *iptr = nums;
  - E) int *iptr = &ivar;
     int ivar;

## 比较指针

**概念：** 如果一个地址在内存中位于另一个地址之前，则第一个地址被视为“小于”第二个地址。C++ 的关系运算符可用于比较指针值。

可使用 C++ 的任何关系运算符来比较指针：

```
> < == >= <=
```

在数组中，所有元素都存储在连续的内存位置，因此元素 1 的地址大于元素 0 的地址。图 7 对此进行了说明。

| arr[0] | arr[1] | arr[2] | arr[3] | arr[4] |
|---|---|---|---|---|
| 0x5A00 | 0x5A04 | 0x5A08 | 0x5A0C | 0x5A10 |
|（地址） | | | | |

由于数组中每个后续元素的地址都会增大，因此以下 if 语句均为真：

```cpp
if (arr[1] > arr[0])
if (arr < &arr[4])
if (arr == &arr[0])
if (&arr[2] != &arr[3])
```

> 注意：比较两个指针与比较两个指针所指向的值不同。例如，以下 if 语句比较指针变量 `ptr1` 和 `ptr2` 中存储的地址：
>
> if (ptr1 < ptr2)
>
> 然而，以下语句比较 `ptr1` 和 `ptr2` 所指向的值：
>
> if (*ptr1 < *ptr2)

比较地址的能力为你提供了另一种方法，以确保指针不会超出数组的边界。程序 10 将指针 `nums` 初始化为数组 `set` 的起始地址。然后，`nums` 指针遍历数组 `set`，直到其包含的地址等于数组最后一个元素的地址。接着，指针逆向遍历数组，直到指向第一个元素。

## 程序 10

```cpp
// This program uses a pointer to display the contents
// of an integer array.
#include <iostream>
using namespace std;

int main()
{
   int set[8] = {5, 10, 15, 20, 25, 30, 35, 40};
   int *nums = set; // Make nums point to set

   // Display the numbers in the array.
   cout << "The numbers in set are:\n";
   cout << *nums << " "; // Display first element
```

