

## 指针变量

与其他数据值一样，内存地址或指针值可以存储在适当类型的变量中。存储地址的变量称为指针变量，但通常简称为指针。指针变量（例如 `ptr`）的定义必须指定 `ptr` 将指向的数据类型。示例如下：

```
int *ptr;
```

变量名前的星号表示 `ptr` 是一个指针变量，而 `int` 数据类型表示 `ptr` 只能用于指向或保存整型变量的地址。这也被称为 `ptr` 的“类型”。它使我们可以将 `ptr` 视为 `ptr` 所指向的“变量”。从这个角度看，刚才给出的 `ptr` 定义可以读作“`ptr` 所指向的变量的类型为 `int`”。因为星号（*）允许你从指针访问被指向的变量，所以它被称为间接运算符。

有些程序员更喜欢将星号放在类型名旁边而不是变量名旁边来声明指针。例如，上面所示的声明可以写成：

```
int *ptr;
```

这种声明风格在视觉上可能强调 `ptr` 的数据类型不是 `int`，而是指向 int 的指针。两种声明风格都是正确的。

程序 10-2 演示了指针的一个非常简单的用法：存储并打印另一个变量的地址。

## 程序 10-2

```
// This program stores the address of a variable in a pointer.
#include <iostream>
using namespace std;

int main()
{
   int x = 25;      // int variable
   int *ptr;        // Pointer variable, can point to an int
   ptr = &x;        // Store the address of x in ptr
   cout << "The value of x is " << x << endl;
   cout << "The address of x is " << ptr << endl;
   return 0;
}
```

程序输出
x 的值是 25
x 的地址是 006afdd0

在程序 10-2 中，定义了两个变量：x 和 ptr。变量 x 是 int 类型，而 ptr 是指向 int 的指针。变量 x 初始化为 25，而 ptr 通过以下语句被赋予 x 的地址：
ptr = &x;

## 图 10-2

![](img/c9f24889fd2f47832bbfd58a740f2229_1008_0.png)

如图 10-2 所示，变量 x 位于内存地址 0x7fab 并包含数字 21，而指针 ptr 包含地址 0x7fab。本质上，ptr“指向”变量 x。

你可以使用指针间接访问和修改被指向的变量。例如，在程序 10-2 中，ptr 可用于更改变量 x 的内容。当间接运算符放在指针变量名前面时，它会解引用该指针。当你使用解引用后的指针时，实际上是在操作指针所指向的值。程序 10-3 演示了这一点。

## 程序 10-3

```
// This program demonstrates the use of the indirection
// operator.
#include <iostream>
using namespace std;

int main()
{
   int x = 25;      // int variable
   int *ptr;        // Pointer variable, can point to an int

   ptr = &x;        // Store the address of x in ptr

   // Use both x and ptr to display the value in x.
   cout << "Here is the value in x, printed twice:\n";
   cout << x << endl;
   cout << *ptr << endl;

   // Assign 100 to the location pointed to by ptr.
   // This will actually assign 100 to x.
   *ptr = 100;

   // Use both x and ptr to display the value in x.
   cout << "Here is the value in x,\n";
   cout << "printed again.\n";
   cout << x << " " << *ptr << endl;
   return 0;
}
```

```
Program Output
Here is the value in x:
25
Here is the value in x,
printed again.
Once again, here is the value in x:
100 100
```

每次在程序 10-3 中出现表达式 *ptr 时，程序都会间接使用 x 中的值。以下 cout 语句两次显示 x 中的值：

```
cout << x << " " << *ptr << endl;
```

以下语句将 100 存储在 x 中：

```
*ptr = 100;
```

使用间接运算符，*ptr 可用于间接访问它所指向的变量。程序 10-4 演示了指针可以指向不同的变量。

## 程序 10-4

```
// This program demonstrates the ability of a pointer to
// point to different variables.
// Include iostream
#include <iostream>
using namespace std;

int main()
{
    int x = 25, y = 50, z = 75; // Three int variables
    int *ptr; // Pointer variable

    // Display the contents of x, y, and z.
    cout << "Here are the values of x, y, and z:\n";
    cout << x << " " << y << " " << z << endl;

    // Use the pointer to manipulate x, y, and z.
    ptr = &x; // Use the address of x
    *ptr += 30; // Increment value at x by 30
    ptr = &y; // Use the address of y
    *ptr += 100; // Increment value at y by 100
    ptr = &z; // Use the address of z
    *ptr += 75; // Increment value at z by 75

    // Display the contents of x, y, and z.
    cout << "Once again, here are the values of\n";
    cout << x << " " << y << " " << z << endl;
    return 0;
}
```

## 程序输出

x、y 和 z 的值如下：
25 50 75
再次，x、y 和 z 的值如下
55 150 150

NOTE: 至此，你已在 C++ 中见过星号的三种不同用途：

- 作为乘法运算符，例如在以下语句中

```
distance = speed * time;
```

- 作为指针变量的定义，例如

```
int *ptr;
```

- 作为间接运算符，例如在以下语句中

```
*ptr = 100;
```

## 10.3 数组与指针的关系

CONCEPT: 数组名可用作指针常量，指针可用作数组名。

你之前学过，没有方括号和下标的数组名实际上表示数组的起始地址。这意味着数组名实际上是一个指针。程序 10-5 利用这一点，将数组名与间接运算符一起使用。

## 程序 10-5

```
// This program shows an array name being dereferenced
// with the *
#include <iostream>
using namespace std;

int main()
{
    short numbers[] = { 10, 20, 30, 40, 50 };
    cout << "The first element of the array is ";
    cout << *numbers << endl;
    return 0;
}
```

## 程序输出

数组的第一个元素是 10

因为在程序 10-5 中，numbers 的行为类似于指向数组起始地址的指针，所以解引用 numbers 时会检索第一个元素。那么，如何使用间接运算符检索数组的全部内容呢？请记住，数组元素在内存中是连续存储的，如图 10-3 所示。

## 图 10-3

![](img/c9f24889fd2f47832bbfd58a740f2229_1013_0.png)

如果 numbers 是 numbers[0] 的地址，那么向 numbers 添加值以获取数组中其他元素的地址是合理的。但是，需要知道的是，指针在数学语句中的使用方式不同于普通变量。在 C++ 中，当你向指针添加一个值时，实际上是在添加该值乘以指针所指向的数据类型的大小。换句话说，如果向 numbers 添加 1，实际上是在向 numbers 添加 1 * sizeof(short)。如果向 numbers 添加 2，结果是 numbers + 2 * sizeof(short)，以此类推。在 PC 上，这意味着以下内容为真，因为 short 整数通常使用 2 字节：

- `*(numbers + 1)` 是地址 `numbers + 1 * 2` 处的值
- `*(numbers + 2)` 是地址 `numbers + 2 * 2` 处的值
- `*(numbers + 3)` 是地址 `numbers + 3 * 2` 处的值

以此类推。

这种自动转换意味着，可以通过使用下标或将下标添加到指向数组的指针来检索数组中的元素。如果表达式 numbers（与 *numbers + 0 相同）检索数组中的第一个元素，那么 *(numbers + 1) 检索第二个元素。同样，*(numbers + 2) 检索第三个元素，以此类推。图 10-4 显示了下标表示法和指针表示法的等价性。

## 图 10-4

![](img/c9f24889fd2f47832bbfd58a740f2229_1014_0.png)

NOTE. 向指针添加值时，括号至关重要。* 运算符的优先级高于 + 运算符，因此表达式 numbers + 1 不等于 *(numbers + 1)。表达式 numbers + 1 将 1 加到数组第一个元素的内容上，而 *(numbers + 1) 将 1 加到 numbers 中的地址上，然后对其进行解引用。

程序 10-6 演示了如何使用指针表示法访问数组的全部内容。

## 程序 10-6

