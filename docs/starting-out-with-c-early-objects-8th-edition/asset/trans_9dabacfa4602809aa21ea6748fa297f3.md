
数组名与指针变量的唯一区别在于，你不能更改数组名所指向的地址。例如，给定以下定义：

```
double readings[20], totals[20];
double *dptr;
```

以下语句是合法的：

```
dptr = readings; // Make dptr point to readings
dptr = totals; // Make dptr point to totals
```

但以下语句是非法的：

```
readings = totals; // ILLEGAL! Cannot change readings
totals = dptr; // ILLEGAL! Cannot change totals
```

数组名是指针常量。你不能让它们指向除其所代表的数组以外的任何内容。

## 10.4 指针运算

> **概念：** 指针上可以执行某些数学运算。

可以通过执行加法或减法的数学语句来更改指针变量的内容。程序 10-9 演示了这一点。第一个循环递增指针变量，使其遍历数组中的每个元素。第二个循环递减指针，使其逆向遍历数组。

```
// This program uses a pointer to display
// the contents of an array.
#include <iostream>
using namespace std;

int main()
{
   const int SIZE = 8;
   int set[] = {5, 10, 15, 20, 25, 30, 35, 40};
   int *numPtr; // Pointer

   // Make numPtr point to the set array
   numPtr = set;

   // Use the pointer to display the array elements
   cout << "The numbers in set are:\n";
   for (int index = 0; index < SIZE; index++)
   {
      cout << *numPtr << " ";
      numPtr++;
   }
}
```

### 程序 10-9（续）

```
// Display the array elements in reverse order
cout << "\nThe numbers in set backwards are:\n";
for (int index = 0; index < SIZE; index++)
{
    numPtr--;
    cout << *numPtr << " ";
}
return 0;
}
```

### 程序输出

The numbers in set are:
5 10 15 20 25 30 35 40
The numbers in set backwards are:
40 35 30 25 20 15 10 5

> **注意：** 因为 `numPtr` 是指针，递增运算符会向 `numPtr` 添加一个整数的大小，因此它指向数组中的下一个元素。同样，递减运算符会从指针中减去一个整数的大小。

并非所有算术运算都可以在指针上执行。例如，不能对指针使用乘法或除法。允许的操作如下：

- ++ 和 -- 运算符可用于递增或递减指针变量。
- 可以将整数加到指针变量上或从中减去。这可以使用 + 和 - 运算符，或 += 和 -= 运算符来执行。
- 可以用一个指针减去另一个指针。

## 10.5 初始化指针

**概念：** 指针可以用现有对象的地址进行初始化。

请记住，指针旨在指向特定数据类型的对象。当用地址初始化指针时，该地址必须是指针可以指向的对象的地址。例如，以下对 `pint` 的定义是合法的，因为 `myValue` 是整数：

```
int myValue;
int *pint = &myValue;
```

以下也是合法的，因为 `ages` 是整数数组：

```
int ages[20];
int *pint = ages;
```

但以下对 `pint` 的定义是非法的，因为 `myFloat` 不是 `int`：

```
float myFloat;
int *pint = &myFloat;    // Illegal!
```

指针可以与同类型的其他变量在同一语句中定义。以下声明定义了一个整数变量 myValue，然后定义了一个指针 pint，并用 myValue 的地址对其进行初始化：

```
int myValue, *pint = &myValue;
```

以下定义定义了一个数组 readings 和一个指针 marker，并用数组中第一个元素的地址对其进行初始化：

```
double readings[50], *marker = readings;
```

当然，指针只能用已定义对象的地址进行初始化。以下是非法的，因为 pint 正在用一个尚不存在的对象的地址进行初始化：

```
int *pint = &myValue; // Illegal!
int myValue;
```

在大多数计算机中，地址 0 处的内存对用户程序不可访问，因为它被操作系统数据结构占用。这一事实允许程序员通过将指针初始化为 0 来表示指针变量不指向程序可访问的内存位置。例如，如果 ptrToint 是指向 int 的指针，ptrTofloat 是指向 float 的指针，我们可以通过向两者都赋值 0 来指示它们都不指向合法地址：

```
int *ptrToint = 0;
float *ptrTofloat = 0;
```

许多头文件（包括 iostream、fstream 和 cstdlib）都定义了一个名为 NULL 的常量，其值为零。因此，假设已包含其中一个头文件，代码可以写成：

```
int *ptrToint = NULL;
float *ptrTofloat = NULL;
```

值为地址 0 的指针通常称为空指针。

## 检查点

- 10.1 编写一条语句，显示变量 count 的地址。

- 10.2 编写一条语句定义变量 dPtr。该变量应为指向 double 的指针。

- 10.3 列出 C++ 中 * 符号的三种用途。

- 10.4 以下程序的输出是什么？

```
#include <iostream>
using namespace std;
int main()
{
   int x = 50, y = 60, z = 70;
   int *ptr;
   cout << x << " " << y << " " << z << endl;
   ptr = &x;
```

```
*ptr *= 10;
ptr = &y;
*ptr *= 5;
ptr = &z;
*ptr *= 2;
cout << x << " " << y << " " << z << endl;
return 0;
}
```

- 10.5 重写以下循环，使其使用指针表示法（带间接运算符）而不是下标表示法。

```
for (int x = 0; x < 100; x++)
    cout << array[x] << endl;
```

- 10.6 假设 ptr 是指向 int 的指针，且保存地址 12000。在整数为 4 字节的系统上，执行以下语句后 ptr 中将是什么地址？

```
ptr += 10;
```

- 10.7 假设 pint 是指针变量。对于以下每条语句，判断该语句是否有效。对于无效的语句，说明原因。

  - A) pint++;
  - B) --pint;
  - C) pint /= 2;
  - D) pint *= 4;
  - E) pint += x; // 假设 x 是 int。

- 10.8 对于以下每个变量定义，判断该语句是否有效。对于无效的语句，说明原因。

  - A) int ivar;
     int *iptr = &ivar;
  - B) int ivar, *iptr = &ivar;
  - C) float fvar;
     int *iptr = &fvar;
  - D) int nums[50], *iptr = nums;
  - E) int *iptr = &ivar;
     int ivar;

## 10.6 比较指针

**概念：** C++ 的关系运算符可用于比较指针值。

可以使用 C++ 的任何关系运算符来比较指针：

- > < == != >= <=

如果一个地址在内存中位于另一个地址之前，则第一个地址被视为“小于”第二个地址。在数组中，所有元素都存储在连续的内存位置中，

### 图 10-5

| array[0] | array[1] | array[2] | array[3] | array[4] |
|---|---|---|---|---|
| 0x5A00 | 0x5A04 | 0x5A08 | 0x5A0C | 0x5A10 |
| (地址) | | | | |

由于数组中每个后续元素的地址都变大，因此以下布尔表达式均为真：

```
&array[1] > &array[0]
array < &array[4]
array == &array[0]
&array[2] != &array[3]
```

> 注意：比较两个指针与比较两个指针所指向的值不同。例如，以下 if 语句比较指针变量 ptr1 和 ptr2 中存储的地址：
> 
> if (ptr1 < ptr2)
> 
> 然而，以下语句比较 ptr1 和 ptr2 所指向的值：
> 
> if (*ptr1 < *ptr2)

比较地址的能力为您提供了另一种方法，以确保指针不会超出数组的边界。程序 10-10 用数组 set 的起始地址初始化指针 numPtr。然后，指针 numPtr 遍历数组 set，直到其包含的地址等于数组最后一个元素的地址。接着，指针逆向遍历数组，直到指向第一个元素。

### 程序 10-10

```
// This program uses a pointer to display the contents
// of an integer array. It illustrates the comparison of
// pointers.
#include <iostream>
using namespace std;
int main()
{
    const int SIZE = 8;
    int set[ ] = {5, 10, 15, 20, 25, 30, 35, 40};
    int *numPtr = set;       // Make numPtr point to set

    cout << "The numbers in set are:\n";
    cout << *numPtr << " ";   // Display first element
```
