

```
strcpy(result, str);
return result;
}
```

一种记住 `strlen()` 仅返回字符串中实际字符数量的方法是，考虑如果你要为由多个字符串组成的字符串分配空间会发生什么。例如，如果你的函数接收三个字符串并返回一个由这三个字符串拼接而成的字符串，它应该有多大？为了恰好分配足够的空间，它应该是三个字符串长度之和，再加上一个用于结尾 `\0` 字符的空间。如果 `strlen()` 在字符串长度中包含了 `\0`，那么分配的内存就会太大。以下代码使用 `strcpy()` 和 `strcat()` 函数执行此操作。`strcat()` 中的 `cat` 代表拼接。

```
char* appendStrings(const char* str1, const char* str2, const char* str3)
{
    char* result = new char[strlen(str1) + strlen(str2) + strlen(str3) + 1];
    strcpy(result, str1);
    strcat(result, str2);
    strcat(result, str3);
    return result;
}
```

C 和 C++ 中的 `sizeof()` 运算符可用于获取某个数据类型或变量的大小。例如，`sizeof(char)` 返回 1，因为 `char` 的大小为 1 字节。但是，在 C 风格字符串的上下文中，`sizeof()` 与 `strlen()` 不同。你绝不应该使用 `sizeof()` 来尝试获取字符串的大小。它返回的大小取决于 C 风格字符串的存储方式。如果它作为 `char[]` 存储，那么 `sizeof()` 返回字符串实际使用的内存，包括 `\0` 字符，如本示例所示：

```
char text1[] = "abcdef";
size_t s1 = sizeof(text1); // is 7
size_t s2 = strlen(text1); // is 6
```

但是，如果 C 风格字符串作为 `char*` 存储，那么 `sizeof()` 返回的是指针的大小！

```
const char* text2 = "abcdef";
size_t s3 = sizeof(text2); // is platform-dependent
size_t s4 = strlen(text2); // is 6
```

在这里，在 32 位模式下编译时 `s3` 将为 4，在 64 位模式下编译时将为 8，因为它返回的是 `const char*` 的大小，而 `const char*` 是一个指针。

可对字符串进行操作的 C 函数完整列表可在 `<cstring>` 头文件中找到。

> **警告** 当你在 Microsoft Visual Studio 中使用 C 风格字符串函数时，编译器很可能会就这些函数已弃用给出与安全相关的警告，甚至报错。你可以通过使用其他 C 标准库函数（例如 `strcpy_s()` 或 `strcat_s()`）来消除这些警告，这些函数属于“安全 C 库”标准（ISO/IEC TR 24731）。但是，最好的解决方案是切换到 C++ 标准库 `std::string` 类，我们将在“C++ std::string 类”一节中讨论该类。

## 字符串字面量

你可能在 C++ 程序中见过带引号的字符串。例如，以下代码通过包含字符串本身（而不是包含该字符串的变量）来输出字符串 hello：

```cpp
cout << "hello" << endl;
```

在上一行中，"hello" 是一个字符串字面量，因为它是作为值而不是变量写入的。字符串字面量实际上存储在内存的只读部分。这允许编译器通过重用等效字符串字面量的引用来优化内存使用。也就是说，即使你的程序使用了 500 次字符串字面量 "hello"，编译器也可以在内存中仅创建一个 hello 实例。这称为字面量池。

字符串字面量可以赋值给变量，但由于字符串字面量位于内存的只读部分，并且存在字面量池的可能性，因此将它们赋值给变量可能存在风险。C++ 标准官方规定字符串字面量的类型为“n 个 const char 组成的数组”；但是，为了与旧版非 const 感知代码保持向后兼容，大多数编译器不会强制你的程序将字符串字面量赋值给类型为 const char* 的变量。它们允许你将字符串字面量赋值给不带 const 的 char*，除非你尝试修改字符串，否则程序运行正常。一般来说，修改字符串字面量的行为是未定义的。例如，它可能导致崩溃，或者可能带有看似无法解释的副作用而继续工作，或者修改可能被静默忽略，或者可能只是正常工作；这全取决于你的编译器。例如，以下代码表现出未定义行为：

```cpp
char* ptr = "hello";    // Assign the string literal to a variable.
ptr[1] = 'a';           // Undefined behavior!
```

更安全的编码方式是在引用字符串字面量时使用指向 const 字符的指针。以下代码包含相同的错误，但由于将字面量赋值给了 const char*，编译器会捕获向只读内存写入的尝试：

```cpp
const char* ptr = "hello";    // Assign the string literal to a variable.
ptr[1] = 'a';                 // Error! Attempts to write to read-only memory
```

你也可以将字符串字面量用作字符数组（char []）的初始值。在这种情况下，编译器会创建足够大的数组来容纳字符串，并将字符串复制到该数组中。编译器不会将字面量放入只读内存，也不会进行任何字面量池操作。

```cpp
char arr[] = "hello";    // Compiler takes care of creating appropriate sized
                         // character array.
arr[1] = 'a';            // The contents can be modified.
```

## 原始字符串字面量

原始字符串字面量是可以跨多行代码的字符串字面量，不需要转义嵌入的双引号，并且其中的转义序列（如 \t 和 \n）会被视为普通文本而不是转义序列。转义序列在第 1 章中讨论。例如，如果你使用普通字符串字面量编写以下内容，会得到编译错误，因为字符串包含未转义的双引号：

```cpp
const char* str = "Hello "World"!";    // Error!
```

通常你需要按如下方式转义双引号：

```
const char* str = "Hello \"World\"!";
```

使用原始字符串字面量，可以避免转义引号的需要。原始字符串字面量以 `R"(` 开头，以 `)"` 结尾。

```
const char* str = R"(Hello "World"!)";
```

如果你需要一个由多行组成的字符串，在没有原始字符串字面量的情况下，你需要在想要换行的地方在字符串中嵌入 `\n` 转义序列。例如：

```
const char* str = "Line 1\nLine 2";
```

如果将此字符串输出到控制台，你会得到以下内容：

```
Line 1
Line 2
```

使用原始字符串字面量时，你不需要使用 `\n` 转义序列来开始新行，而可以直接按回车键在源代码中开始真正的物理新行，如下所示。输出与使用嵌入 `\n` 的前面代码片段相同。

```
const char* str = R"(Line 1
Line 2)";
```

在原始字符串字面量中，转义序列会被忽略。例如，在以下原始字符串字面量中，`\t` 转义序列不会被替换为制表符，而是保留为反斜杠后跟字母 `t` 的序列：

```
const char* str = R"(Is the following a tab character? \t)";
```

因此，如果将此字符串输出到控制台，你会得到：

```
Is the following a tab character? \t
```

因为原始字符串字面量以 `)"` 结尾，所以你无法使用此语法在字符串中嵌入 `)"`。例如，以下字符串无效，因为它在字符串中间包含了 `)"` 序列：

```
const char* str = R"(Embedded )" characters)"; // Error!
```

如果你需要嵌入 `)"` 字符，则需要使用扩展原始字符串字面量语法，如下所示：

```
R"d-char-sequence(r-char-sequence)d-char-sequence"
```

`r-char-sequence` 是实际的原始字符串。`d-char-sequence` 是一个可选的分隔符序列，应在原始字符串字面量的开头和结尾处相同。此分隔符序列最多可包含 16 个字符。你应该选择一个不会出现在原始字符串字面量中间的序列作为分隔符序列。

前面的示例可以使用唯一的分隔符序列重写，如下所示：

```
const char* str = R"-(Embedded )" characters)-";
```

