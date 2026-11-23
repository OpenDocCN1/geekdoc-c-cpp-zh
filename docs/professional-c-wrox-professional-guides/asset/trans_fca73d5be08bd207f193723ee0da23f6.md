

![](img/54b594caaf7430c479dc1b5dd490a4e6_57_0.png)

现在内存已分配，你可以像使用常规栈分配数组一样使用 `myVariableSizedArray`：

```
myVariableSizedArray[3] = 2;
```

当你的代码不再需要该数组时，应将其从堆中移除，以便其他变量可以使用该内存。在 C++ 中，你使用 `delete` 命令来完成此操作。

```
delete [] myVariableSizedArray;
```

`delete` 后面的方括号表示你正在删除一个数组！

> C++ 命令 `new` 和 `delete` 类似于 C 语言中的 `malloc()` 和 `free()`。`new` 和 `delete` 的语法更简单，因为你不需要知道需要多少字节的内存。

> 在 C++ 中，每次调用 `new` 或 `new[]` 都应该配对调用 `delete` 或 `delete[]` 以防止内存泄漏。同样，每次调用 `malloc()` 都应该配对调用 `free()`。内存泄漏在第 21 章中讨论。

为避免常见的内存问题，你应该使用智能指针而不是普通指针。当智能指针对象超出作用域时，智能指针会自动释放内存。不要编写如下代码：

```
int* myVariableSizedArray = new int[arraySize];
```

你应该使用定义在 `<memory>` 头文件中的 C++11 `unique_ptr`：

```
unique_ptr<int[]> myVariableSizedArray(new int[arraySize]);
```

这个 `unique_ptr` 版本不需要你手动释放内存；当指向该内存的 `unique_ptr` 超出作用域时，内存会自动释放。你可以像使用普通指针一样使用 `myVariableSizedArray` 智能指针。智能指针在第 21 章中有详细讨论，但如前面的示例所示，它们非常易于使用，并强烈推荐作为普通指针的替代品，以避免某些内存问题。

## 使用指针

除了动态分配数组之外，使用堆内存还有其他原因。你可以使用类似的语法将任何变量放在堆上：

```
int* myIntegerPointer = new int;
```

在这种情况下，指针指向单个整数值的地址。要访问此值，你需要解引用指针。可以将解引用理解为沿着指针的箭头找到堆中的实际值。要设置新分配的堆整数的值，可以使用如下代码：

```
*myIntegerPointer = 8;
```

请注意，这与将 `myIntegerPointer` 设置为值 8 不同。你不是在更改指针，而是在更改它所指向的内存。如果你重新赋值给指针，它将指向内存地址 8，这可能是随机垃圾值，最终会导致程序崩溃。

![](img/54b594caaf7430c479dc1b5dd490a4e6_58_0.png)

指针并不总是指向堆内存。你可以声明一个指向栈上变量（甚至另一个指针）的指针。要获取变量的指针，你使用“取地址”运算符：

```
int i = 8;
int* myIntegerPointer = &i; // Points to the variable with the value 8
```

C++ 有处理结构体指针的特殊语法。从技术上讲，如果你有一个指向结构体的指针，可以先用 * 解引用它，然后使用正常的 . 语法来访问其字段，如下面的代码所示，该代码假设存在一个名为 getEmployee() 的函数。

```
Employee* anEmployee = getEmployee();
cout << (*anEmployee).salary << endl;
```

这种语法有点混乱。`->`（箭头）运算符允许你在一步中同时完成解引用和字段访问。下面的代码与前面的代码等价，但更易于阅读。

```
Employee* anEmployee = getEmployee();
cout << anEmployee->salary << endl;
```

通常，当你将变量传递给函数时，是按值传递。如果函数接受一个整数参数，它实际上是你传入的整数的副本。在 C 中，指向栈变量的指针常被用来允许函数修改其他栈帧中的变量，本质上是按引用传递。通过解引用指针，函数可以改变代表该变量的内存，即使该变量不在当前栈帧中。在 C++ 中这种情况较少见，因为 C++ 有一种更好的机制，称为引用，将在本章后面介绍。

## C++ 中的字符串

在 C++ 中处理文本字符串有三种方式。一种是 C 风格，将字符串表示为字符数组；一种是 C++ 风格，将该表示封装在更易于使用的字符串类型中；还有一类是非标准方法。

### C 风格字符串

像 "Hello, World" 这样的文本字符串在内部表示为字符数组，字符 '\0' 表示字符串的结束。如你所见，数组和指针有时是相关的。你可以使用其中任意一种来表示字符串，如下所示：

```
char arrayString[20] = "Hello, World";
char* pointerString = "Hello, World";
```

对于 `arrayString`，编译器在栈上分配 20 个字符的空间。数组中的前 13 个字符填充为 'H'、'e' 等等，以字符 '\0' 结束。位置 13 到 19 的字符包含内存中碰巧存在的任何随机值。'\0' 字符告诉使用字符串的代码字符串内容在哪里结束。尽管数组长度为 20，但处理或输出字符串的函数应忽略 '\0' 字符之后的所有内容。

对于 `pointerString`，编译器在栈上分配仅足以容纳指针的内存。指针指向编译器预留用于存放常量字符串 "Hello, World" 的内存区域。在这个字符串中，'d' 字符后面也有一个 '\0' 字符。

C 语言提供了一些用于处理字符串的标准函数，这些函数在 `<cstring>` 头文件中有描述。标准库的细节在此不作介绍，因为 C++ 提供了一种更清晰、更简单的字符串处理方式。

### C++ 字符串

理解 C 风格字符串很重要，因为 C++ 程序员仍然经常使用它们。然而，C++ 包含一种更灵活的字符串类型。由 `<string>` 头文件描述的 string 类型表现得就像基本类型一样。就像 I/O 流一样，string 类型位于 "std" 命名空间中。下面的示例展示了如何像使用字符数组一样使用字符串。

```cpp
string myString = "Hello, World";
cout << "The value of myString is " << myString << endl;
```
Code snippet from stringtest1/stringtest1.cpp

C++ 字符串的妙处在于你可以使用标准运算符来处理它们。你不需要使用像 C 语言中 strcmp() 这样的函数来连接两个字符串，只需使用 + 即可。如果你曾尝试使用 == 运算符比较两个 C 风格字符串，你会发现它不起作用。在 C 风格字符串上使用 == 实际上是在比较字符数组的地址，而不是它们的内容。使用 C++ 字符串时，== 实际上会比较两个字符串。下面的示例展示了 C++ 字符串中一些标准运算符的用法。

```cpp
string str1 = "Hello";
string str2 = "World";
string str3 = str1 + " " + str2;
cout << "str1 is " << str1 << endl;
cout << "str2 is " << str2 << endl;
cout << "str3 is " << str3 << endl;
if (str3 == "Hello World") {
    cout << "str3 is what it should be." << endl;
} else {
    cout << "Hmmm . . . str3 isn't what it should be." << endl;
}
```
Code snippet from stringtest2/stringtest2.cpp

前面的示例仅展示了 C++ 字符串的众多功能中的一小部分。第 14 章将进一步详细介绍。

### 非标准字符串

许多 C++ 程序员不使用 C++ 风格字符串有几个原因。有些程序员根本不知道 string 类型，因为它并非始终是 C++ 规范的一部分。另一些程序员多年来发现 C++ 字符串不提供他们需要的行为，因此开发了自己的字符串类型。也许最常见的原因是，开发框架和操作系统往往有自己表示字符串的方式，例如 Microsoft MFC 中的 CString 类。这通常是出于向后兼容性或遗留问题。在开始 C++ 项目时，提前决定你的团队将如何表示字符串非常重要。

## 引用

大多数函数的模式是：接收零个或多个参数，进行一些计算，并返回单个结果。然而，有时这种模式会被打破。你可能想返回两个值，或者希望函数能够更改传入的变量之一的值。

