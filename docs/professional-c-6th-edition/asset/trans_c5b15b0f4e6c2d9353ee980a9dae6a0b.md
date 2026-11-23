

## 练习 18-2：使用你在练习 15-4 中实现的 `Person` 类。添加一个名为 `phone_book` 的新模块，定义一个 `PhoneBook` 类，为某人存储一个或多个作为字符串的电话号码。提供成员函数，用于向电话簿中添加和删除某人的电话号码。还提供一个成员函数，返回一个包含给定人所有电话号码的 `vector`。在你的 `main()` 函数中测试你的实现。在所有测试中，使用在练习 15-4 中开发的用户定义人字面量。

## 练习 18-3：在练习 15-1 中，你开发了自己的 `AssociativeArray`。修改该练习中 `main()` 的测试代码，改用标准库容器之一。

## 练习 18-4：编写一个 `average()` 函数（不是函数模板），用于计算一系列 `double` 值的平均值。确保它适用于 `vector` 或数组中的序列或子序列。在 `main()` 函数中分别使用 `vector` 和数组测试你的代码。

## 附加练习：你能将 `average()` 函数转换为函数模板吗？该函数模板只能用于整型或浮点类型实例化。它对 `main()` 函数中的测试代码有什么影响？

## 函数指针、函数对象和 Lambda 表达式

### 本章内容

- 如何使用函数指针
- 如何使用类成员函数指针
- 什么是函数对象
- 哪些标准函数对象可用以及如何编写自己的函数对象
- 如何使用多态函数包装器
- 什么是 Lambda 表达式

### 本章的 Wiley.com 下载

请注意，本章的所有代码示例均可在本书网站 www.wiley.com/go/proc++16e 的本章代码下载部分中获取，位于“下载代码”选项卡上。

在 C++ 中，函数是头等公民，因为函数可以像普通变量一样使用，例如将它们作为参数传递给其他函数、从其他函数返回，并将其赋值给变量。在此语境下经常出现的一个术语是回调，表示可被调用的东西。它可以是函数指针，也可以是表现得像函数指针的东西，例如重载了 operator() 的对象，或是内联 Lambda 表达式。重载 operator() 的类称为函数对象，简称仿函数。幸运的是，标准库提供了一组类，可用于创建回调对象并调整现有回调对象。Lambda 表达式允许你在需要的位置直接创建小型内联回调，从而提高代码的可读性和可维护性。是时候更深入地了解回调的概念了，因为下一章中解释的许多算法都接受此类回调以自定义其行为。

### 函数指针

你通常不会去考虑函数在内存中的位置，但每个函数实际上都驻留在特定地址。在 C++ 中，你可以将函数用作数据；也就是说，C++ 具有头等函数。换句话说，你可以获取函数的地址，并像使用变量一样使用它。

```
bool (*fun)(int, int);
```

不要忘记 *fun 两边的括号；否则，这条语句就不是一个变量，而是一个名为 fun 的函数原型，该函数接受两个 int 并返回指向 bool 的指针。fun 函数指针未初始化。如你所知，应避免未初始化的数据。你可以如下将 fun 初始化为 nullptr：

```
bool (*fun)(int, int) = nullptr;
```

### 使用函数指针的 findMatches()

使用函数指针的另一种方式是使用类型别名。类型别名允许你为具有给定特征的函数家族分配一个类型名称。例如，以下定义了一个名为 Matcher 的类型，表示指向任何具有两个 int 参数并返回 bool 的函数的指针：

```
using Matcher = bool (*)(int, int);
```

以下类型别名定义了一个名为 MatchHandler 的类型，用于接受一个 size_t 和两个 int 且不返回任何内容的函数：

```
using MatchHandler = void(*)(size_t, int, int);
```

定义这些类型后，你可以编写一个接受两个回调作为参数的函数：一个 Matcher 和一个 MatchHandler。接受其他函数作为参数或返回函数的函数称为高阶函数。例如，以下函数接受两个整数跨度，以及一个 Matcher 和 MatchHandler。它并行遍历这些跨度，并在两个跨度的对应元素上调用 Matcher。如果 Matcher 返回 true，则 MatchHandler 会被调用，其第一个参数为匹配位置，第二个和第三个参数为导致 Matcher 返回 true 的值。请注意，尽管 Matcher 和 MatchHandler 是作为变量传入的，但它们可以像普通函数一样被调用：

```
void findMatches(span<const int> values1, span<const int> values2,
Matcher matcher, MatchHandler handler)
{
if (values1.size() != values2.size()) { return; } // Must be same size.
for (size_t i { 0 }; i < values1.size(); ++i) {
    if (matcher(values1[i], values2[i])) {
        handler(i, values1[i], values2[i]);
    }
}
}
```

请注意，此实现要求两个跨度具有相同数量的元素。要调用 `findMatches()` 函数，你只需要任何符合定义的 `Matcher` 类型的函数——即任何接受两个 int 并返回 `bool` 的函数——以及任何符合 `MatchHandler` 类型的函数。以下是一个可能的 `matcher` 示例，如果两个参数相等则返回 true：

```
bool intEqual(int value1, int value2) { return value1 == value2; }
```

以下是一个 `MatchHandler` 示例，它只打印匹配项：

```
void printMatch(size_t position, int value1, int value2)
{
    println("Match found at position {} ({}, {})", position, value1, value2);
}
```

`intEqual()` 和 `printMatch()` 函数可以作为参数传递给 `findMatches()`，如下所示：

```
vector values1 { 2, 5, 6, 9, 10, 1, 1 };
vector values2 { 4, 4, 2, 9, 0, 3, 1 };
println("Calling findMatches() using intEqual()");
findMatches(values1, values2, &intEqual, &printMatch);
```

回调函数通过获取其地址传递给 `findMatches()`。从技术上讲，`&` 是可选的——如果你省略它且只传递函数名，编译器会知道你意图获取其地址。输出如下：

```
Calling findMatches() using intEqual():
Match found at position 3 (9, 9)
Match found at position 6 (1, 1)
```

函数指针的优势在于，`findMatches()` 是一个通用函数，用于比较两个向量中并行的值。如前示例所示，它基于相等性比较值。但是，由于它接受函数指针，因此可以基于其他标准比较值。例如，以下函数也符合 `Matcher` 的定义：

```
bool bothOdd(int value1, int value2) { return value1 % 2 == 1 && value2 % 2 == 1; }
```

以下代码片段显示，`bothOdd()` 也可以用于调用 `findMatches()`：

```
println("Calling findMatches() using bothOdd()");
findMatches(values1, values2, bothOdd, printMatch);
```

输出如下：

```
Calling findMatches() using bothOdd():
Match found at position 3 (9, 9)
Match found at position 5 (1, 3)
Match found at position 6 (1, 1)
```

通过使用函数指针，单个函数 `findMatches()` 可以根据作为参数传入的函数/回调自定义为不同的用途。

### 作为函数模板的 findMatches()

你不需要为 `findMatches()` 使用显式函数指针参数来接受回调参数。相反，你可以将 `findMatches()` 转换为函数模板。所需的唯一更改是删除 `Matcher` 和 `MatchHandler` 类型别名，并将 `findMatches()` 设为函数模板。更改已高亮显示：

```cpp
template <typename Matcher, typename MatchHandler>
void findMatches(span<const int> values1, span<const int> values2,
                 Matcher matcher, MatchHandler handler)
{ /* ... */ }
```

更好的做法是以下受约束的函数模板。`Matcher` 模板类型参数通过 `predicate<int, int>` 进行约束（参见第 12 章“使用模板编写泛型代码”），以确保用户提供的可调用对象可以接受两个 `int` 参数并返回布尔值。同样，`MatchHandler` 模板类型参数受约束为可接受一个 `size_t` 参数和两个 `int` 参数且不返回任何内容的回调。

```cpp
template <predicate<int, int> Matcher, invocable<size_t, int, int> MatchHandler>
void findMatches(span<const int> values1, span<const int> values2,
                 Matcher matcher, MatchHandler handler)
{ /* ... */ }
```

这两种 `findMatches()` 实现都需要两个模板类型参数，即 `Matcher` 和 `MatchHandler` 回调的类型，但得益于函数模板参数推导，调用它们与调用早期版本相同。

使用简略函数模板语法，`findMatches()` 函数模板可以写得更加优雅，如下所示。请注意，不再有显式的模板头 `template<...>`。

```cpp
void findMatches(span<const int> values1, span<const int> values2,
                 auto matcher, auto handler)
{ /* ... */ }
```

matcher 和 handler 参数也可以再次受约束：

```cpp
void findMatches(span<const int> values1, span<const int> values2,
                 predicate<int, int> auto matcher, invocable<size_t, int, int> auto handler)
{ /* ... */ }
```

> 注意 `findMatches()` 函数模板或简略函数模板实际上是实现该函数的推荐方式，而不是使用显式函数指针参数。

到现在应该已经清楚，回调允许你编写非常通用和可配置的代码。正是这种回调的使用，使得许多标准库算法（在第 20 章“掌握标准库算法”中讨论）如此强大。

