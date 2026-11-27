

## 创建和使用指针变量

指针变量的定义看起来和其他定义差不多。这里是一个示例：

```
int *ptr;
```

变量名前的星号表示 ptr 是一个指针变量。int 数据类型表示 ptr 可用于保存整数变量的地址。上面的定义语句可读作“ptr 是一个指向 int 的指针。”

> 注意：在此定义中，单词 int 并不表示 ptr 是一个整数变量。它表示 ptr 可以保存整数变量的地址。请记住，指针只保存一种值：地址。

有些程序员更喜欢将星号放在类型名旁边，而不是变量名旁边来定义指针。例如，上面显示的先前定义可以写成：

```
int* ptr;
```

这种定义风格可能在视觉上强化这样一个事实：ptr 的数据类型不是 int，而是指向 int 的指针。两种定义风格都是正确的。

程序 9-2 演示了指针的一个非常简单用法：存储并打印另一个变量的地址。

```
// This program stores the address of a variable in a pointer.
#include <iostream>
using namespace std;

int main()
{
   int x = 25;      // int variable
   int *ptr;        // Pointer variable, can point to an int
   ptr = &x;        // Store the address of x in ptr
   cout << "The value in x is " << x << endl;
   cout << "The address of x is " << ptr << endl;
   return 0;
}
```

```
The value in x is 25
The address of x is 0x7fe00
```

在程序 9-2 中，定义了两个变量：x 和 ptr。变量 x 是 int，变量 ptr 是指向 int 的指针。变量 x 初始化为值 25。变量 ptr 被赋予 x 的地址，通过第 10 行的以下语句：

```
ptr = &x;
```

### 图 9-4

![](img/cb50af9c16179642c9b2f83307a76847_524_0.png)

如图 9-4 所示，x 位于内存地址 0x7e00，包含数字 25。ptr 包含地址 0x7e00。本质上，它“指向”变量 x。

指针的真正好处在于，它们允许你间接访问和修改被指向的变量。例如，在程序 9-2 中，ptr 可用于更改变量 x 的内容。这是通过间接运算符完成的，即星号 (*)。当间接运算符放在指针变量名前面时，它会解引用指针。当你使用解引用后的指针时，你实际上是在使用指针所指向的值。这在程序 9-3 中得到演示。

### 程序 9-3

```
// This program demonstrates the use of the indirection operator.
#include <iostream>
using namespace std;

int main()
{
   int x = 25;      // int variable
   int *ptr;        // Pointer variable, can point to an int

   ptr = &x;        // Store the address of x in ptr

   // Use both x and ptr to display the value in x.
   cout << "Here is the value in x, printed twice:\n";
   cout << x << endl;       // Displays the contents of x
   cout << *ptr << endl;    // Displays the contents of x

   // Assign 100 to the location pointed to by ptr. This
   // will actually assign 100 to x.
   *ptr = 100;

   // Use both x and ptr to display the value in x.
   cout << "Once again, here is the value in x:\n";
   cout << x << endl;       // Displays the contents of x
   cout << *ptr << endl;    // Displays the contents of x
   return 0;
}
```

### 程序输出

```
Here is the value in x, printed twice:
25
25
Once again, here is the value in x:
100
100
```

仔细看一下第 10 行的语句：

```
ptr = &x;
```

该语句将 x 变量的地址赋给 ptr 变量。现在看一下第 15 行：

```
cout << *ptr << endl; // Displays the contents of x
```

当你将间接运算符 (*) 应用于指针变量时，你使用的不是指针变量本身，而是它指向的项目。因为此语句将表达式 *ptr 发送到 cout 对象，所以它不显示 ptr 中的值，而是显示 ptr 指向的值。由于 ptr 指向 x 变量，此语句显示 x 变量的内容。

假设该语句未使用间接运算符。假设该语句写成如下形式：

```
cout << ptr << endl; // Displays an address
```

因为此语句未对 ptr 应用间接运算符，所以它直接使用 ptr 变量。此语句将显示存储在 ptr 中的地址。

现在看一下以下语句，它出现在第 19 行：

```
*ptr = 100;
```

注意与 ptr 一起使用的间接运算符。这意味着该语句不影响 ptr，而是影响 ptr 指向的项目。该语句将 100 赋给 ptr 指向的项目，即 x 变量。此语句执行后，100 将存储在 x 变量中。

### 程序 9-4

```
// This program demonstrates a pointer variable referencing
// different variables.
#include <iostream>
using namespace std;

int main()
{
int x = 25, y = 50, z = 75; // Three int variables
int *ptr; // Pointer variable

// Display the contents of x, y, and z.
cout << "Here are the values of x, y, and z: " << x << y << z << '\n';
cout << x << " " << y << " " << z << endl;

// Use the pointer to manipulate x, y, and z.

ptr = &x; // Store the address of x in ptr.
*ptr += 100; // Add 100 to the value in x.

ptr = &y; // Store the address of y in ptr.
*ptr += 100; // Add 100 to the value in y.

ptr = &z; // Store the address of z in ptr.
*ptr += 100; // Add 100 to the value in z.

// Display the contents of x, y, and z.
cout << "Once again, here are the values of x, y, and z: ";
cout << x << " " << y << " " << z << endl;

return 0;
}
```

### 程序输出

这里是 x、y 和 z 的值：
25 50 75
再次，这里是 x、y 和 z 的值：
125 150 175

仔细看一下第 17 行的语句：

```
ptr = &x;
```

该语句将 x 变量的地址赋给 ptr 变量。现在看一下第 18 行：

```
*ptr += 100;
```

在此语句中，请注意间接运算符 (*) 与 ptr 变量一起使用。当我们对 ptr 应用间接运算符时，我们使用的不是 ptr，而是 ptr 指向的项目。当此语句执行时，ptr 指向 x，因此第 18 行的语句将 100 加到 x 的内容中。然后执行以下语句，在第 20 行：

```
ptr = &y;
```

该语句将 y 变量的地址赋给 ptr 变量。此语句执行后，ptr 不再指向 x。相反，它将指向 y。此处显示的第 21 行语句将 100 加到 y 变量。

```
*ptr += 100;
```

这些步骤在第 23 行和第 24 行中对 z 变量重复。

> **注意：** 迄今为止，你已在 C++ 中看到星号的三种不同用法：
> - 作为乘法运算符，在诸如
>   `distance = speed * time;`
> 的语句中
> - 在指针变量的定义中，例如
>   `int *ptr;`
> - 作为间接运算符，在诸如
>   `*ptr = 100;`
> 的语句中

## 9.3 数组与指针的关系

> **概念：** 数组名可用作常量指针，指针可用作数组名。

你在第 7 章中学到，没有方括号和下标的数组名实际上表示数组的起始地址。这意味着数组名实际上是一个指针。程序 9-5 通过显示数组名与间接运算符一起使用来说明这一点。

### 程序 9-5

```cpp
// This program shows an array name being dereferenced with the *
// operator.
#include <iostream>
using namespace std;

int main()
{
   short numbers[] = {10, 20, 30, 40, 50};

   cout << "The first element of the array is ";
   cout << *numbers << endl;
   return 0;
}
```

> **程序输出**
> The first element of the array is 10

因为 numbers 像指向数组起始地址的指针一样工作，所以当 numbers 被解引用时，会检索第一个元素。那么，如何使用间接运算符检索数组的全部内容呢？请记住，数组元素在内存中是一起存储的，如图 9-5 所示。

如果 numbers 是 numbers[0] 的地址，那么向 numbers 添加值可以得到数组中其他元素的地址，这很合理。但是，重要的是要知道，指针在数学语句中使用时不像普通变量那样工作。在 C++ 中，当你向指针添加一个值时，你实际上是在添加该值乘以指针所引用的数据类型的大小。换句话说，如果你添加

