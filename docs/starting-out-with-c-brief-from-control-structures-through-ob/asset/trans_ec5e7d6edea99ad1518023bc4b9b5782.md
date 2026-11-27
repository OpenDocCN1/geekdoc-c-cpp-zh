

### 图 9-2

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_519_0.png)

在 showValues 函数中，对 values 参数所做的任何操作实际上都是对 numbers 数组进行的操作。我们可以说 values 参数引用了 numbers 数组。

还请回顾第 6 章，我们在那里讨论了引用变量。引用变量充当另一个变量的别名。之所以称其为引用变量，是因为它引用了程序中的另一个变量。你对引用变量所做的任何操作，实际上都是对其引用的变量进行的操作。例如，假设我们有变量 jellyDonuts，并将该变量传递给 getOrder 函数，如下所示：

```
int jellyDonuts;
getOrder(jellyDonuts);
```

以下是 getOrder 函数的定义：

```
void getOrder(int &donuts)
{
    cout << "How many doughnuts do you want? ";
    cin >> donuts;
}
```

在该函数中，donuts 参数是一个引用变量，它接收 jellyDonuts 变量的地址。它的工作方式类似于指针，因为它“指向” jellyDonuts 变量，如图 9-3 所示。

在 getOrder 函数内部，donuts 参数引用 jellyDonuts 变量。对 donuts 参数所做的任何操作，实际上都是对 jellyDonuts 变量进行的操作。当用户输入一个值时，cin 语句使用 donuts 引用变量间接地将值存储在 jellyDonuts 变量中。

请注意，当函数被调用时，C++ 会自动建立 donuts 引用变量与 jellyDonuts 实参之间的连接。在编写这段代码时，你不必费心去查找

### 图 9-3

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_520_0.png)

```
void getOrder(int &donuts)
{
    cout << "How many doughnuts do you want? ";
    cin >> donuts;
}
```

jellyDonuts 变量，然后将该地址正确地存储在 donuts 引用变量中。当你在 donuts 变量中存储一个值时，你不必指定该值实际上应该存储在 jellyDonuts 变量中，而不应存储在 donuts 变量本身中。C++ 会自动处理所有这些操作。

在 C++ 中，指针变量是使用内存地址来操作数据的另一种机制。指针变量与引用变量相似，但指针变量在较低级别上操作。我的意思是，C++ 在处理指针变量时，不会像处理引用变量那样自动为你完成那么多工作。要使指针变量引用内存中的另一个项目，你必须编写代码来获取该项目的内存地址，并将该地址赋值给指针变量。此外，当你使用指针变量将值存储在指针所引用的内存位置时，你的代码必须指定该值应存储在指针变量引用的位置，而不是存储在指针变量本身中。

由于引用变量更易于使用，你可能会想为什么还要使用指针。在 C++ 中，指针对于许多操作都很有用，甚至是必不可少的。其中一种操作是动态内存分配。当你编写的程序需要处理未知数量的数据时，动态内存分配允许你在程序运行时在内存中创建变量、数组和更复杂的数据结构。我们将在本章中更详细地讨论动态内存分配。指针在操作数组和 C 字符串的算法中也非常有用。在面向对象编程中（你将在第 13、14 和 15 章学习），指针对于创建和操作对象以及共享对象的访问权限非常有用。

## 创建和使用指针变量

指针变量的定义看起来与其他定义差不多。以下是一个示例：

```
int *ptr;
```

变量名前的星号表示 ptr 是一个指针变量。int 数据类型表示 ptr 可用于保存整数变量的地址。上述定义语句读作“ptr 是指向 int 的指针”。

> 注意：在此定义中，单词 int 并不表示 ptr 是一个整数变量。它表示 ptr 可以保存整数变量的地址。请记住，指针只保存一种值：地址。

有些程序员更喜欢将星号放在类型名旁边，而不是变量名旁边来定义指针。例如，上面显示的先前定义可以写成：

```
int* ptr;
```

这种定义样式可能会在视觉上强化这样一个事实：ptr 的数据类型不是 int，而是指向 int 的指针。两种定义样式都是正确的。

程序 9-2 演示了指针的一个非常简单的用法：存储并打印另一个变量的地址。

### 程序 9-2

```
// This program stores the address of a variable in a pointer.
#include <iostream>
using namespace std;

int main()
{
   int x = 25;     // int variable
   int *ptr;       // Pointer variable, can point to an int

   ptr = &x;       // Store the address of x in ptr
   cout << "The value in x is " << x << endl;
   cout << "The address of x is " << ptr << endl;
   return 0;
}
```

### 程序输出

```
The value in x is 25
The address of x is 0x7fe00
```

在程序 9-2 中，定义了两个变量：x 和 ptr。变量 x 是 int 类型，变量 ptr 是指向 int 的指针。变量 x 被初始化为值 25。变量 ptr 通过第 10 行的以下语句被赋予 x 的地址：

```
ptr = &x;
```

### 图 9-4

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_522_0.png)

如图 9-4 所示，位于内存地址 0x7e00 的 x 包含数字 25。ptr 包含地址 0x7e00。本质上，它“指向”变量 x。

指针的真正好处在于，它们允许你间接访问和修改被指向的变量。例如，在程序 9-2 中，ptr 可以用于更改变量 x 的内容。这是通过间接运算符（即星号 *）完成的。当将间接运算符放在指针变量名前面时，它会解引用该指针。当你使用解引用后的指针时，你实际上是在操作指针所指向的值。程序 9-3 演示了这一点。

### 程序 9-3

```
1 // This program demonstrates the use of the indirection operator.
2 #include <iostream>
3 using namespace std;
4 
5 int main()
6 {
7   int x = 25; // int variable
8   int *ptr; // Pointer variable, can point to an int
9  
10  ptr = &x; // Store the address of x in ptr
11  
12  // Use both x and ptr to display the value in x.
13  cout << "Here is the value in x, printed twice:\n";
14  cout << x << endl; // Displays the contents of x
15  cout << *ptr << endl; // Displays the contents of x
16  
17  // Assign 100 to the location pointed to by ptr. This
18  // will actually assign 100 to x.
19  *ptr = 100;
20  
21  // Use both x and ptr to display the value in x.
22  cout << "Once again, here is the value in x:\n";
23  cout << x << endl; // Displays the contents of x
24  cout << *ptr << endl; // Displays the contents of x
25  return 0;
26 }
```

### 程序 9-3（续）

### 程序输出

```
Here is the value in x, printed twice:
25
25
Once again, here is the value in x:
100
100
```

让我们更仔细地看一下第 10 行的语句：

```
ptr = &x;
```

该语句将 x 变量的地址赋值给 ptr 变量。现在看看第 15 行：

```
cout << *ptr << endl; // Displays the contents of x
```

当你将间接运算符 (*) 应用于指针变量时，你操作的不是指针变量本身，而是它所指向的项目。由于此语句将表达式 *ptr 发送到 cout 对象，因此它显示的不是 ptr 中的值，而是 ptr 所指向的值。由于 ptr 指向 x 变量，此语句显示 x 变量的内容。

假设该语句未使用间接运算符。假设该语句被写成：

```
cout << ptr << endl; // Displays an address
```

由于此语句未对 ptr 应用间接运算符，因此它直接处理 ptr 变量。该语句将显示存储在 ptr 中的地址。

现在看看下面的语句，它出现在第 19 行：

```
*ptr = 100;
```

请注意 ptr 与间接运算符的使用。这意味着该语句影响的不是 ptr，而是 ptr 所指向的项目。该语句将 100 赋值给 ptr 所指向的项目，即 x 变量。该语句执行后，100 将存储在 x 变量中。

程序 9-4 演示了指针可以指向不同的变量。

### 程序 9-4

```
1 // This program demonstrates a pointer variable referencing
2 // different variables.
3
4 #include <iostream>
5 using namespace std;
6
7 int main()
8 {
9   int x = 25, y = 50, z = 75; // Three int variables
10  int *ptr; // Pointer variable
```

