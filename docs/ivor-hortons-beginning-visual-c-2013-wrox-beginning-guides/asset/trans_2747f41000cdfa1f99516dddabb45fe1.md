

```cpp
switch(dice)
{
    case 1: cout << ptr << ptr1;
    break;
    case 2: cout << ptr << ptr2;
    break;
    case 3: cout << ptr << ptr3;
    break;
    case 4: cout << ptr << ptr4;
    break;
    case 5: cout << ptr << ptr5;
    break;
    case 6: cout << ptr << ptr6;
    break;
    default: cout << "Sorry, you haven't got a lucky star.";
}
cout << endl;
return 0;
}
```

## 工作原理

Ex4_05.cpp 中的数组已被六个指针 ptr1 到 ptr6 取代，每个指针都初始化为一颗星的名称。你还定义了 ptrx，用于在普通输出行开头使用的短语进行初始化。由于你拥有离散指针，使用 switch 语句选择适当的输出消息比使用 if 语句（如你在原始版本中所做的）更容易。输入的错误值由 switch 的 default 选项处理。

输出所指向的字符串再简单不过了。如你所见，你只需写出指针名称即可。此时你可能会想到，在 Ex4_06.cpp 中，你在输出语句中写了一个指针名称，显示的是它包含的地址。这里为什么不同呢？答案在于流输出操作对 '指向 char 的指针' 类型指针的看待方式。它以一种特殊的方式处理此类型的指针，即将其视为字符串（一个 char 数组），因此输出的是字符串，而不是其地址。

使用指针消除了该程序数组版本中出现的内存浪费，但程序现在似乎有点冗长。一定有更好的方法。确实有——使用指针数组。

## 试一试：指针数组

使用 char 类型的指针数组时，每个元素可以指向一个独立的字符串，且每个字符串的长度可以不同。你可以像定义普通数组一样定义指针数组。让我们直接使用指针数组重写前面的示例：

```
// Ex4_08.cpp
// Initializing pointers with strings
#include <iostream>
```

```cpp
using std::cin;
using std::cout;
using std::endl;

int main()
{
    const char* ptr[] { "Robert Redford", // Initializing a pointer array
                        "Hopalong Cassidy",
                        "Lassie",
                        "Slim Pickens",
                        "Boris Karloff",
                        "Oliver Hardy" };

    const char* patstart { "Your lucky star is" };

    int dice {};

    cout << endl
         << "Pick a lucky star!"
         << "Enter a number between 1 and " << _countof(ptr) << ": ";
    cin >> dice;

    cout << endl;
    if (dice >= 1 && dice <= _countof(ptr)) // Check input validity
        cout << patstart << ptr[dice - 1]; // Output star name
    else
        cout << "Sorry, you haven't got a lucky star. "; // Invalid input

    cout << endl;
    return 0;
}
```

## 工作原理

在这种情况下，你几乎得到了两全其美的结果。你定义了一个指向 char 类型的一维指针数组，编译器会根据初始化字符串的数量来确定数组的维度。由此产生的内存用法如图 4-6 所示。

与使用“普通”数组相比，指针数组在空间开销方面通常更小。使用数组时，你需要让每一行的长度等于最长字符串的长度，六行每行十七字节共计 102 字节，因此使用指针数组你竟然节省了整整 1 字节！哪里出了问题？简单的事实是，对于这种数量较少、相对较短的字符串，额外指针数组的大小是显著的。如果你处理的字符串更多、更长且长度更可变，你就会节省空间。

节省空间并非使用指针的唯一优势。在许多情况下，你还能节省时间。想想如果你想把“Oliver Hardy”移到第一个位置，把“Robert Redford”移到最后一个位置会发生什么。使用 Ex4_08.cpp 中的指针数组，你只需交换指针——字符串本身保持原位。如果你只是将这些作为字符串存储，则需要大量复制操作——你需要将字符串“Robert Redford”复制到临时位置，同时将“Oliver Hardy”复制到它的位置。然后，你需要将“Robert Redford”复制到末尾位置。这需要花费明显更多的计算机时间。

因为你使用 ptr 作为数组名，保存输出消息开头的变量需要不同，它被称为 patstart。你通过 if 语句选择要输出的字符串，类似于示例原始版本中的做法。你要么显示所选的幸运星，要么在用户输入无效值时显示合适的消息。

![](img/a15a882028969bf2beb78a417e3d0eec_193_0.png)

图 4-6

## sizeof 运算符

sizeof 运算符生成一个 size_t 类型的整数值，用于给出其操作数占用的字节数，其中 size_t 是标准库定义的一种类型。许多标准库函数返回 size_t 类型的值，size_t 通过 typedef 语句定义为与某个基本类型（通常是 unsigned int）等效。使用 size_t 而非直接使用基本类型的原因是，它允许在不同 C++ 实现中对实际类型具有灵活性。C++ 标准允许伴随基本类型的值范围有所变化，以充分利用给定的硬件架构，而 size_t 可以定义为当前机器环境中最合适的基本类型的等效类型。

查看前面示例中引用 dice 的这条语句：

```
cout << sizeof dice;
```

表达式 sizeof dice 的值为 4，因为 dice 是 int 类型，因此占用 4 字节。因此，这条语句输出值 4。

sizeof 运算符可以应用于数组中的元素或整个数组。当你将运算符应用于单独的数组名时，它生成整个数组占用的字节数；而当你将其应用于单个元素时，它生成该元素占用的字节数。在上一个示例中，你可以使用以下表达式输出 ptr 中的元素个数：

```
cout << (sizeof ptr) / sizeof ptr[0];
```

表达式 (sizeof ptr) / (sizeof ptr[0]) 用整个数组占用的字节数除以第一个元素占用的字节数。由于每个数组元素占用相同的内存量，结果即为数组中的元素个数。你之前看到的用于计算温度数组平均值的代码片段可以写成如下形式：

```
double temperatures[] = {65.5, 68.0, 75.0, 75.5, 76.4, 73.8, 80.1};
double sum {};
for (auto t : temperatures)
    sum += t;
double average = sum / (sizeof temperatures / sizeof temperatures[0]);
```

当然，如前所述，你可以使用 _countof() 获取数组元素个数，这更加清晰，并且如果你传递的是指针而不是数组名，会导致编译时错误消息。

你可以将 sizeof 运算符应用于类型名，在这种情况下，结果是该类型变量占用的字节数。在这种情况下，类型名应括在括号中。例如：

```
size_t long_size {sizeof(long)};
```

变量 long_size 将初始化为值 4。变量 long_size 的类型为 size_t，以匹配 sizeof 运算符生成的值的类型。为 long_size 使用不同的整数类型可能会导致编译器发出警告消息。

## 常量指针和指向常量的指针

你在 Ex4_08.cpp 中这样定义了 ptr：

```
const char* ptr[] {
    "Robert Redford",          // Initializing a pointer array
    "Hopalong Cassidy",
    "Lassie",
    "Slim Pickens",
    "Boris Karloff",
    "Oliver Hardy"
};
```

数组中的每个指针都用字符串字面量的地址进行初始化，例如 "Robert Redford"、"Hopalong Cassidy" 等等。字符串字面量的类型是 "const char 数组"，因此你将 const 数组的地址存储在 const 指针中。这防止了修改用作初始化器的字面量，这确实是个好主意。ptr 数组元素所指向字符串的 const 属性没有歧义。如果你现在尝试更改这些字符串，编译器会在编译时将其标记为错误。

然而，你仍然可以合法地编写以下内容：

```
ptr[0] = ptr[1];
```

