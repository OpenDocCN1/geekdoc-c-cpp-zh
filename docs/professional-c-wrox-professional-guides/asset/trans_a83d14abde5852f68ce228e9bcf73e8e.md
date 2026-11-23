

## 动态字符串

在将字符串作为一等对象支持的语言中，字符串往往具有许多吸引人的特性，例如可以扩展到任意大小，或者可以提取或替换子字符串。在其他语言（如 C）中，字符串几乎是事后才考虑的；没有真正优秀的“字符串”数据类型，只有固定的字节数组。“字符串库”只不过是一组相当原始的函数集合，甚至没有边界检查。C++ 将字符串类型作为一等数据类型提供，字符串通过模板和运算符重载实现。

## C 风格字符串

在 C 语言中，字符串表示为字符数组。字符串的最后一个字符是空字符 ('\0')，以便操作字符串的代码可以确定其结束位置。这个空字符官方称为 NUL，拼写为一个 L，而不是两个。NULL 与 NULL 指针不同。尽管 C++ 提供了更好的字符串抽象，但理解 C 语言的字符串技术仍然很重要，因为它们在 C++ 编程中仍然会出现。最常见的情况之一是 C++ 程序需要调用某些第三方库中的基于 C 的接口，或作为与操作系统交互的一部分。

![](img/54b594caaf7430c479dc1b5dd490a4e6_541_0.png)

图 14-1

程序员在使用 C 字符串时最常见的错误莫过于忘记为 '\0' 字符分配空间。例如，字符串 "hello" 看起来长度为五个字符，但在内存中存储该值需要六个字符的空间，如图 14-1 所示。

C++ 包含多个来自 C 语言的用于操作字符串的函数。作为一般经验法则，这些函数不处理内存分配。例如，strcpy() 函数接受两个字符串作为参数。它将第二个字符串复制到第一个字符串上，无论是否有足够空间。以下代码试图在 strcpy() 之上构建一个包装器，该包装器分配正确数量的内存并返回结果，而不是接收一个已分配的字符串。它使用 strlen() 函数来获取字符串的长度。

![](img/54b594caaf7430c479dc1b5dd490a4e6_541_1.png)

```cpp
char* copyString(const char* inString)
{
    char* result = new char[strlen(inString)]; // BUG: Off by one!
    strcpy(result, inString);
    return result;
}
```

如上编写的 copyString() 函数是不正确的。strlen() 函数返回字符串的长度，而不是存储它所需的内存量。对于字符串 "hello"，strlen() 将返回 5，而不是 6。为字符串分配内存的正确方法是在实际字符所需空间的基础上加一。起初到处都是 +1 似乎有点奇怪，但它很快就会变得自然，当没有它时，你（希望）会想念它。

![](img/54b594caaf7430c479dc1b5dd490a4e6_542_0.png)

```cpp
char * copyString(const char * inString)
{
    char * result = new char[strlen(inString) + 1];
    strcpy(result, inString);
    return result;
}
```

代码片段来自 CStrings/strcpy.cpp

记住 strlen() 只返回字符串中实际字符数量的一种方法是，考虑如果要为由多个字符串组成的字符串分配空间会发生什么。例如，如果你的函数接收三个字符串并返回一个由这三个字符串拼接而成的字符串，它应该有多大？为了恰好分配足够的空间，它应该是三个字符串长度之和，再加上一个用于尾部 '\0' 字符的空间。如果 strlen() 在字符串长度中包含了 '\0'，那么分配的内存就会太大。以下代码使用 strcpy() 和 strcat() 函数来执行此操作。

![](img/54b594caaf7430c479dc1b5dd490a4e6_542_1.png)

```cpp
char * appendStrings(const char * inStr1, const char * inStr2, const char * inStr3)
{
    char * result = new char[strlen(inStr1) + strlen(inStr2) + strlen(inStr3) + 1];
    strcpy(result, inStr1);
    strcat(result, inStr2);
    strcat(result, inStr3);
    return result;
}
```

代码片段来自 CStrings/strcpy.cpp

请注意，sizeof() 与 strlen() 不同。你绝不应该使用 sizeof() 来尝试获取字符串的大小。例如：

![](img/54b594caaf7430c479dc1b5dd490a4e6_542_2.png)

```cpp
char text1[] = "abcdef";
size_t s1 = sizeof(text1); // is 7
size_t s2 = strlen(text1); // is 6
char * text2 = "abcdef";
size_t s3 = sizeof(text2); // is 4
size_t s4 = strlen(text2); // is 6
```

代码片段来自 CStrings/strlen.cpp

在 32 位模式下编译时，s3 将为 4；在 64 位模式下编译时，s3 将为 8，因为它返回的是 char*（即指针）的大小。

可对字符串进行操作的 C 函数完整列表可在 <cstring> 头文件中找到。

在 Microsoft Visual Studio 中使用 C 风格字符串函数时，编译器可能会就这些函数已弃用发出安全相关的警告。你可以通过使用新的 C 标准库函数（如 strcpy_s() 或 strcat_s()）来消除这些警告，这些函数属于新的“安全 C 库”标准（ISO/IEC TR 24731）的一部分。然而，最好的解决方案是切换到 C++ string 类，本章后面将讨论该类。

### 字符串字面量

你可能在 C++ 程序中见过带引号的字符串。例如，以下代码通过包含字符串本身（而不是包含该字符串的变量）来输出字符串 hello：

```cpp
cout << "hello" << endl;
```

在上一行中，"hello" 是一个字符串字面量，因为它作为值而不是变量编写。字符串字面量可以赋值给变量，但这样做可能有风险。与字符串字面量关联的实际内存位于内存的只读部分。这允许编译器通过重用等效字符串字面量的引用来优化内存使用。也就是说，即使你的程序使用了 500 次字符串字面量 "hello"，编译器也可以在内存中仅创建一个 hello 实例。这称为字面量池。

C++ 标准官方规定字符串字面量的类型为“n 个 const char 组成的数组”，但出于与旧版非 const 感知代码的向后兼容性，大多数编译器并不强制要求你的程序仅将字符串字面量赋值给类型为 const char* 或 const char[] 的变量。它们允许你将字符串赋值给不带 const 的 char*，除非你尝试修改该字符串，否则程序将正常工作。通常，尝试修改字符串会立即导致程序崩溃，如以下代码所示：

```cpp
char* ptr = "hello"; // Assign the string literal to a variable.
ptr[1] = 'a'; // CRASH! Attempts to write to read-only memory
```

一种更安全的编码方式是在引用字符串字面量时使用指向 const 字符的指针。以下代码包含相同的错误，但因为它将字面量赋值给了 const 字符数组，编译器会捕获尝试写入只读内存的行为。

```cpp
const char* ptr = "hello"; // Assign the string literal to a variable.
ptr[1] = 'a'; // BUG! Attempts to write to read-only memory
```

你也可以将字符串字面量用作字符数组（char[]）的初始值。在这种情况下，编译器会创建足够大的数组来容纳字符串，并将字符串复制到该数组中。因此，编译器不会将字面量放入只读内存，也不会执行任何字面量池操作。

```cpp
char arr[] = "hello"; // Compiler takes care of creating appropriate sized
arr[1] = 'a'; // character array arr.
// The contents can be modified.
```

## C++ string 类

如前所述，C++ 作为标准库的一部分，提供了对字符串概念的大幅改进的实现。在 C++ 中，string 是一个类（实际上是 basic_string 模板类的一个实例化），它支持与 <cstring> 函数许多相同的功能，但如果你正确使用它，它会为你处理内存分配。string 类在本书前面已经多次使用。现在是时候更深入地了解它了。

### C 风格字符串有什么问题？

为了理解 C++ string 类的必要性，请考虑 C 风格字符串的优缺点。

### 优点：

- 它们很简单，利用底层基本字符类型和数组结构。
- 它们很轻量，如果使用得当，只占用所需的内存。
- 它们是低级的，因此你可以轻松地将它们作为原始内存进行操作和复制。
- C 程序员很了解它们——为什么要学习新东西？

### 缺点：

- 它们需要付出巨大努力来模拟一等字符串数据类型。
- 它们不容错，且容易出现难以查找的内存错误。
- 它们没有利用 C++ 的面向对象特性。
- 它们要求程序员了解其底层表示。

前面的列表经过精心构建，旨在让你认为也许存在更好的方法。正如你将学到的，C++ 字符串解决了 C 字符串的所有问题，并使关于 C 字符串相对于一等数据类型的优势的大多数论点变得无关紧要。

### 使用 string 类

尽管 string 是一个类，但你几乎可以始终将其视为内置类型。事实上，你越把它当作简单类型，就越好。程序员在使用 string 时通常遇到的麻烦最少，就是当他们忘记字符串是对象的时候。

通过运算符重载的魔力，C++ 字符串比 C 字符串易用得多。例如，可以使用 + 运算符连接两个字符串：

```cpp
string A("abc");
string B("def");
string C;
C = A + B; // C will become "abcdef"
```

