

typedef bool(*YesNoFcn)(int, int);

C++11 引入了别名特性，你可以用它来代替 `typedef`，并且可能更易读。类型别名在第 9 章中讨论。下面这行基本上与前面的 `typedef` 行相同：

```
using YesNoFcn = bool(*)(int, int);
```

既然这个新类型存在，你可以编写一个接受 `YesNoFcn` 作为参数的函数。例如，下面的函数接受两个 `int` 数组及其大小，以及一个 `YesNoFcn`。它并行遍历数组，并在两个数组的对应元素上调用 `YesNoFcn`，如果 `YesNoFcn` 函数返回 true，则打印一条消息。请注意，尽管 `YesNoFcn` 是作为变量传递的，但它可以像普通函数一样被调用：

```
void findMatches(int values1[], int values2[], size_t numValues, YesNoFcn inFunc)
{
    for (size_t i = 0; i < numValues; i++) {
        if (inFunc(values1[i], values2[i])) {
            cout << "Match found at position " << i <<
                " * (" << values1[i] << " < " << values2[i] << ")*" << endl;
        }
    }
}
```

要调用 `findMatches()` 函数，你只需要任何符合定义的 `YesNoFcn` 类型的函数——也就是说，任何接受两个 `int` 并返回 `bool` 的类型。例如，考虑下面的函数，如果两个参数相等则返回 true：

```
bool intEqual(int inItem1, int inItem2)
{
    return inItem1 == inItem2;
}
```

因为 `intEqual()` 函数与 `YesNoFcn` 类型匹配，它可以作为最终参数传递给 `findMatches()`，如下所示：

```
int arr1[] = { 2, 5, 6, 10, 1, 1};
int arr2[] = { 4, 4, 2, 9, 0, 3, 4};
int arrSize = sizeof(arr1) / sizeof(arr1[0]);
cout << "Calling findMatches() using intEqual():" << endl;
findMatches(arr1, arr2, arrSize, &intEqual);
```

请注意，intEqual() 函数是通过获取其地址传递到 findMatches() 函数中的。从技术上讲，& 字符是可选的——如果你只写函数名，编译器就会知道你是指获取其地址。输出如下：

```
Calling findMatches() using intEqual():
Match found at position 3 (9, 9)
```

函数指针的好处在于，findMatches() 是一个通用函数，用于比较两个数组中的并行值。如上文所示，它基于相等性进行比较。但是，由于它接受函数指针，它可以基于其他标准进行比较。例如，下面的函数也符合 YesNoFcn 的定义：

```
bool bothOdd(int inItem1, int inItem2)
{
    return inItem1 % 2 == 1 && inItem2 % 2 == 1;
}
```

代码片段来自 FunctionPointers/FunctionPointers.cpp

下面的代码使用 bothOdd 调用 findMatches()：

```
cout << "Calling findMatches() using bothOdd():" << endl;
findMatches(arr1, arr2, arrSize, &bothOdd);
```

代码片段来自 FunctionPointers/FunctionPointers.cpp

输出将是：

```
Calling findMatches() using bothOdd():
Match found at position 3 (9, 9)
Match found at position 5 (1, 3)
```

通过使用函数指针，单个函数 findMatches() 根据参数 inFunc 被定制为不同的用途。

> 与使用这些旧式函数指针相比，你也可以使用在第 16 章中解释的 C++11 std::function。

## 指向方法和成员的指针

你可以创建并使用指向变量和函数的指针。现在，考虑指向类成员和方法的指针。在 C++ 中，获取类成员和方法的地址以获得指向它们的指针是完全合法的。但是，没有对象，你无法访问非静态成员或调用非静态方法。类成员和方法的整个要点在于它们按对象存在。因此，当你想要通过指针调用方法或访问成员时，必须在对象上下文中解引用指针。这里是一个示例：

```
SpreadsheetCell myCell(123);
double (SpreadsheetCell::*methodPtr)() const = &SpreadsheetCell::getValue;
cout << (myCell.*methodPtr)() << endl;
```

代码片段来自 PtrsToMethodsAndMembers/SpreadsheetCellTest.cpp

不要对语法感到惊慌。第二行声明了一个名为 methodPtr 的变量，其类型是指向不带参数并返回 double 的非静态 const 方法的指针。同时，它将此变量初始化为指向 SpreadsheetCell 类的 getValue() 方法。这种语法与声明简单函数指针非常相似，只是在 *methodPtr 之前添加了 SpreadsheetCell::。还要注意，在这种情况下 & 是必需的。

第三行（通过 methodPtr 指针）在 myCell 对象上调用 getValue() 方法。请注意 myCell.*methodPtr 周围使用了括号。之所以需要它们，是因为 () 的优先级高于 *。

大多数时候，C++ 程序员通过使用 typedef 来简化第二行：

```
SpreadsheetCell myCell(123);
typedef double (SpreadsheetCell::*PtrToGet)() const;
PtrToGet methodPtr = &SpreadsheetCell::getValue;
cout << (myCell.*methodPtr)() << endl;
```

代码片段来自 PtrsToMethodsAndMembers/SpreadsheetCellTest.cpp

指向方法和成员的指针通常不会在你的程序中出现。但是，重要的是要记住，没有对象，你无法解引用指向非静态方法或成员的指针。不时地，你会发现自己想尝试将指向非静态方法的指针传递给需要函数指针的函数（如 qsort()），但这根本行不通。

> 请注意，C++ 允许你在没有对象的情况下解引用指向静态成员或方法的指针。

## 智能指针

C++ 中的内存管理是错误和缺陷的常见根源。许多此类缺陷源于使用动态内存分配和指针。当你在程序中广泛使用动态内存分配并在对象之间传递许多指针时，很难记住对每个指针恰好调用一次 delete 并且在正确的时间调用。搞错的后果很严重：当你恰好在正确的时间释放一次时。搞错的后果很严重：当你恰好在正确的时间释放一次时。

智能指针帮助你管理动态分配的内存，是避免内存泄漏的推荐技术。智能指针这一概念源于这样一个事实：大多数内存相关问题都可以通过将所有内容放在栈上来避免。栈比堆安全得多，因为栈变量在离开作用域时会自动析构和清理。智能指针结合了栈变量的安全性和堆变量的灵活性。有几种智能指针。最简单的一种智能指针独占内存所有权，当智能指针离开作用域时，它会释放引用的内存，例如 C++11 中的 `unique_ptr`。

但是，管理指针带来的问题不仅仅是记住在离开作用域时删除它们。有时，多个对象或代码片段包含同一指针的副本。这个问题称为别名。为了正确释放所有内存，最后使用内存的代码片段应该对指针调用 delete。但是，通常很难知道哪段代码最后使用内存。甚至在编码时可能无法确定顺序，因为它可能取决于运行时输入。因此，一种更复杂的智能指针实现引用计数来跟踪其所有者。当所有者都完成对指针的使用时，引用数会降至 0，智能指针会对其底层的原始指针调用 delete。后面讨论的标准 C++11 `shared_ptr` 智能指针包含引用计数。熟悉这个概念很重要。

某些语言提供垃圾回收，因此程序员不需要负责释放任何内存。在这些语言中，所有指针都可以被视为智能指针，因为你不需要记住释放它们指向的任何内存。虽然某些语言（如 Java）理所当然地提供垃圾回收，但为 C++ 编写垃圾回收器非常困难。因此，智能指针只是一种技术，用于弥补 C++ 暴露内存管理但没有垃圾回收的事实。

C++ 提供了几种使智能指针具有吸引力的语言特性。首先，你可以使用模板为任何指针类型编写类型安全的智能指针类。其次，你可以使用运算符重载为智能指针对象提供接口，允许代码将智能指针对象当作原始指针来使用。具体来说，你可以重载 * 和 -> 运算符，这样客户端代码就可以像解引用普通指针一样解引用智能指针对象。

## 已弃用的旧版 auto_ptr

旧的、C++11 之前的标准模板库包含一个名为 `auto_ptr` 的基本智能指针实现。不幸的是，`auto_ptr` 有一些严重的缺陷。其中一个缺陷是，当在向量等 STL 容器中使用时，它无法正确工作。C++11 已正式弃用 `auto_ptr`，并用 `shared_ptr` 和 `unique_ptr` 取代了它（将在下一节讨论）。这里提及 `auto_ptr` 是为了确保你了解它，并确保你永远不要使用它。

> 不要再使用旧的 auto_ptr 智能指针了。请改用新的 C++11 shared_ptr 或 unique_ptr！

