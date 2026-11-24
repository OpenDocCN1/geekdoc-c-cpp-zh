

在第8章中，我们说过，如果将变量传递给函数，且该变量不应由函数更改，则应按值传递而非按引用传递。我们特别将流变量（如表示数据文件的变量）排除在此规则之外，并指出本书稍后将讨论另一个例外。现在我们可以澄清这一点：数组就是该例外。

默认情况下，C++ 简单变量始终按值传递。要按引用传递简单变量，必须在函数参数列表的数据类型名称后附加一个和号（&）：

```
int SomeFunc(float param1, char& param2) // Pass-by-value // Pass-by-reference { }
```

C++ 不允许按值传递数组；数组始终按引用传递。因此，在将数组声明为参数时，您绝不应使用 &。当数组作为参数传递时，其基址——即数组第一个元素的内存地址——会被发送到函数。然后函数知道调用者的实际数组位于何处，并可以访问数组的任何元素。

> 基址 数组第一个元素的内存地址。

下面是一个 C++ 函数，它可以将任意大小的一维 int 数组清零：

```
void ZeroOut(int intArray[], int numElements) { int i; for (i = 0; i < numElements; i++) intArray[i] = 0; }
```

在参数列表中，intArray 的声明不包括方括号内的大小。如果包含大小，编译器会忽略它。编译器只需要知道它是 int 数组，而不是任何特定大小的 int 数组。因此，在 ZeroOut 函数中，您必须包含第二个参数——数组元素的数量——如果 for 循环要正确工作的话。

调用代码可以对任意大小的 int 数组调用 ZeroOut 函数。以下代码片段对两个不同大小的数组进行清零的函数调用。请注意函数原型中如何声明数组参数。

```
void ZeroOut(int intArray[], int numElements) // Function prototype
// This function sets the first numElements in intArray to zero.

int main()
{
    int counters[26];
    int someOtherArray[9000];
    ZeroOut(counters, 26);
    ZeroOut(someOtherArray, 9000);
    ;
}
```

请记住，在函数内部，数组参数只是一个变量，它接收实参数组第一个元素的地址。如前所述，C++ 不支持将一个数组整体赋值给另一个数组。但是，您可以为数组参数赋予一个新地址，使其引用不同的数组。在这种情况下，赋值并不是复制数组的元素值，因此不是整体赋值。忘记这一区别是一个常见的错误。

对于简单变量，按值传递可防止函数修改调用者的实参。虽然在 C++ 中数组不是按值传递的，但您仍然可以防止函数修改调用者的数组。为此，您在参数声明中使用保留字 **const**。下面是一个将一个 **int** 数组复制到另一个数组的函数。第一个参数——目标数组——预计会被修改；第二个数组不会被修改。

```
void Copy(int destination[], const int source[], int size)
{
    int i;
    for (i = 0; i < size; i++)
        destination[i] = source[i];
}
```

单词 **const** 保证在 Copy 函数内尝试修改 **source** 数组的任何操作都会导致编译时错误。

下表总结了简单变量和一维数组的参数传递方式：

| 实参 | 按值传递的参数声明 | 按引用传递的参数声明 |
|---|---|---|
| 简单变量 | int cost | int& price |
| 数组 | 不允许* | int table[] |

* 在数组声明前加上 const 关键字可防止函数修改该参数。

关于参数传递的最后一点说明：当您实际上打算传递整个数组时，将数组元素传递给函数是一个常见的错误。例如，我们的 ZeroOut 函数期望将 int 数组的基址作为第一个参数发送。在以下代码片段中，函数调用是不正确的：

```
int counters[26];
ZeroOut(counters[26], 25); // Error
```

错误之处在于 counters[26] 表示一个单独的数组元素——一个 int 数字——而不是整个数组。此外，不存在索引为 26 的数组元素。counters 数组的索引范围是 0 到 25。

## 背景信息

### C、C++ 以及作为参数的数组

![](img/bd41361c8cd4e736eeb035c1237fbe0f_721_0.png)

某些编程语言允许按值或按引用传递数组。请记住，按值传递时，实参的副本会被发送到函数。当按值传递数组时，整个数组都会被复制。不仅函数中需要额外空间来存放副本，复制本身也需要时间。按引用传递只需将实参的地址传递给函数；因此，当按引用传递数组时，只传递第一个数组元素的地址。显然，按引用传递大型数组可以节省内存和时间。

C 语言——C++ 的直接前身——被设计为一种系统编程语言。系统程序，如编译器、汇编器、链接器和操作系统，必须既快速又节省内存空间。在 C 语言的设计中，按值传递数组被判定为不必要的语言特性设计。系统程序员在处理数组时从不使用按值传递。因此，C 和 C++ 都按引用传递数组。

当然，使用引用参数可能会导致无意的错误，如果函数内部更改了值。在早期版本的 C 语言中，无法保护调用者的数组不被函数修改。

C++（以及较新版本的 C）增加了将数组参数声明为 const 的功能。当数组声明为 const 时，如果函数尝试修改数组，将发生编译时错误。因此，C++ 支持按引用传递数组的效率，同时又通过 const 提供了按值传递的保护。

每当您的函数接口设计将数组参数标识为仅传入（由函数检查但不修改），请将数组声明为 const 以获得与按值传递相同的保护。

## 注释数组

在注释中，我们经常需要引用一组数组元素：

```
// alpha[1] through alpha[j] have been printed
```

要指定这样的范围，使用由两个点组成的缩写表示法更方便：

```
// alpha[1]..alpha[j] have been printed
```

或者更简洁：

```
// alpha[1]..] have been printed
```

请注意，这种点-点表示法在 C++ 语言语句中*不是*有效语法。我们只能在程序的注释中使用它。

作为使用此表示法的示例，下面是我们为 **ZeroOut** 函数编写前置条件和后置条件的方式：

```
void ZeroOut(int intArray[], int numElements)
```

```
// Pre: numElements is assigned
```

```
// Post: intArray[0..numElements-1] are zero
```

## 软件维护案例研究：模块化程序

维护任务：本章前面提到的字符计数程序由直线代码组成。这里的任务是使用函数对其进行模块化。让我们来看看代码的动作部分。

```
// Zero out the array of counters
for (int counter = 0; counter < 26; counter++)
    counters[counter] = 0;
```

注释说明了一切：我们需要一个函数来清零计数器。事实上，我们在上一节刚刚讨论过这样的函数作为示例。

```
getline(inFile, line); // Read a line
while (inFile)
{
    limit = line.length();
    for (int counter = 0; counter < limit; counter++)
    // Access each character in the line
    if (isalpha(line[counter]))
    // Increment the character's counter
    ...
    }
    getline(inFile, line); // Read a line
}
```

同样，注释告诉我们循环体的作用：它访问每个字符，如果是字母，则递增其计数器。文本处理应通过一个函数来执行，该函数以计数器数组和文件名作为参数。以下代码部分打印输出：

```
for (int counter = 0; counter < 26; counter++)
    cout << (char) (counter + 'A') << ": " << counters[counter]
    << endl;
```

我们可以将此代码转换为一个以计数器数组作为参数的函数。下面是使用函数和适当文档重新组织的字符计数程序：

![](img/bd41361c8cd4e736eeb035c1237fbe0f_723_0.png)

