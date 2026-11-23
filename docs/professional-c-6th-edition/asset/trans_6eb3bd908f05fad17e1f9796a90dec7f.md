

| 运算符 | 名称或类别 | 成员函数或全局函数 | 何时重载 | 示例原型 |
|---|---|---|---|---|
| `operator<<` `operator>>` | I/O 流运算符（插入和提取） | 必须是全局函数 | 只要你想提供这些操作 | `ostream& operator<<(ostream&, const T&);` `istream& operator>>(istream&, T&);` |
| `operator!` | 布尔取反运算符 | 推荐使用成员函数 | 很少，改用 bool 或 void* 转换代替 | `bool operator!() const;` |
| `operator&&` `operator||` | 二元布尔运算符 | 推荐使用全局函数 | 极少，甚至从不，因为你会失去短路特性；最好重载 & 和 \| 代替，因为这些永远不会短路 | `bool operator&&(const T&, const T&);` |
| `operator[]` | 下标（数组索引）运算符 | 必须是成员函数 | 当你想要支持下标时 | `T& operator[] (size_t);` `const T& operator[] (size_t) const;` |
| `operator()` | 函数调用运算符 | 必须是成员函数 | 当你希望对象表现得像函数指针时 | 返回类型和参数可以变化；参见本章后面的示例 |
| `operator type()` | 转换或强制转换运算符（每种类型一个单独的运算符） | 必须是成员函数 | 当你想要提供从你的类到其他类型的转换时 | `operator double() const;` |
| `operator ""_x` | 用户自定义字面量运算符 | 必须是全局函数 | 当你想要支持用户自定义字面量时 | `T operator""_x(long double d);` |
| operator new<br>operator new[] | 内存分配例程 | 推荐使用成员函数 | 当你想要控制类的内存分配时（很少） | void* operator new(size_t size);<br>void* operator new[](size_t size); |
| operator delete<br>operator delete[] | 内存释放例程 | 推荐使用成员函数 | 只要你重载了内存分配例程（很少） | void operator delete(void* ptr) noexcept;<br>void operator delete[](void* ptr) noexcept; |
| operator*<br>operator-> | 解引用运算符 | operator* 推荐使用成员函数<br>operator-> 必须使用成员函数 | 对智能指针有用 | E& operator*() const;<br>E* operator->() const; |
| operator& | 取地址运算符 | 不适用 | 从不 | 不适用 |
| operator->* | 解引用指向成员的指针 | 不适用 | 从不 | 不适用 |
| operator, | 逗号运算符 | 不适用 | 从不 | 不适用 |

## 右值引用

第 9 章讨论移动语义和右值引用。它通过定义移动赋值运算符来演示这些内容，编译器会在以下情况使用这些运算符：源对象是临时对象（将在赋值后被销毁），或者是使用 std::move() 显式移动的对象。前一表格中的普通赋值运算符具有以下原型：

```
T& operator=(const T&);
```

移动赋值运算符的原型几乎相同，但使用右值引用。它会修改参数，因此不能以 const 形式传递。详情请参见第 9 章。

```
T& operator=(T&&) noexcept;
```

## 优先级和结合性

在包含多个运算符的语句中，运算符的 *优先级* 用于决定哪些运算符需要在其他运算符之前执行。例如，`*` 和 `/` 始终在 `+` 和 `-` 之前执行。

*结合性* 可以是从左到右或从右到左，用于指定相同优先级的运算符的执行顺序。

下表列出了所有可用 C++ 运算符的优先级和结合性，包括那些无法重载的运算符以及本书中尚未提及的运算符。优先级数字较低的运算符在优先级数字较高的运算符之前执行。在表中，`T` 表示类型，而 `x`、`y` 和 `z` 表示对象：

| PRECEDENCE | OPERATOR | ASSOCIATIVITY |
| :--- | :--- | :--- |
| 1 | :: | 从左到右 |
| 2 | x++ x-- x() x[] T() T{} . ->* | 从左到右 |
| 3 | ++x --x +x -x ! ~ *x &x (T) sizeof co_await new delete new[] delete[] | 从右到左 |
| 4 | .* ->* | 从左到右 |
| 5 | x*y x/y x%y | 从左到右 |
| 6 | x+y x-y | 从左到右 |
| 7 | << >> | 从左到右 |
| 8 | <=> | 从左到右 |
| 9 | < <= > >= | 从左到右 |
| 10 | == != | 从左到右 |
| 11 | x&y | 从左到右 |
| 12 | ^ | 从左到右 |
| 13 | \| | 从左到右 |
| 14 | && | 从左到右 |
| 15 | \|\| | 从左到右 |
| 16 | x?y:z throw co_yield = += -= *= /= %= <<= >>= &= ^= \|= | 从右到左 |
| 17 | , | 从左到右 |

## 关系运算符

下面一组关系运算符的函数模板定义在 <utility> 的 std::rel_ops 命名空间中：

```
template<class T> bool operator!=(const T& a, const T& b); // Needs operator==
template<class T> bool operator>(const T& a, const T& b); // Needs operator<
template<class T> bool operator<=(const T& a, const T& b); // Needs operator<
template<class T> bool operator>=(const T& a, const T& b); // Needs operator<
```

这些函数模板针对任何类，以 == 和 < 运算符为基础定义了 !=、>、<= 和 >= 运算符。因此，如果你为自己的类实现了 operator== 和 <，就可以通过这些模板免费获得其他关系运算符。

然而，这种技术存在很多问题。第一个问题是，这些运算符可能会为你在关系运算中使用的所有类创建，而不仅仅是你自己的类。

这种技术的第二个问题是，像 std::greater<T>（在第 19 章“函数指针、函数对象和 Lambda 表达式”中讨论）这样的实用模板无法与这些自动生成的关系运算符一起使用。

还有另一个问题是，隐式转换无法工作。

最后，随着 C++20 的三向比较运算符的出现，以及 C++20 已弃用 std::rel_ops 命名空间这一事实，再使用 rel_ops 已没有任何理由。

WARNING 永远不要使用 std::rel_ops；它自 C++20 起已被弃用！相反，要为类添加对所有六个比较运算符的支持，只需为该类显式默认或实现 operator<=>，并可能实现 operator==。详情请参见第 9 章。

## 替代表示法

C++ 支持以下一组运算符的替代表示法。这些表示法主要用于过去使用不包含某些字符（如 \、| 和 ^）的字符集的时代。

| 运算符 | 替代表示法 | 运算符 | 替代表示法 |
| :--- | :--- | :--- | :--- |
| && | 和 | ! | 不等于 |
| &= | 和等于 | \|\| | 或 |
| & | 按位与 | \|= | 或等于 |
| \| | 按位或 | ^ | 异或 |
| ~ | 取反 | ^= | 异或等于 |
| ! | 非 | | |

## 重载算术运算符

第 9 章展示了如何编写二元算术运算符和简写算术赋值运算符，但未介绍如何重载其他算术运算符。

## 重载一元负号和一元正号

C++ 有几个一元算术运算符。其中两个是一元负号和一元正号。以下是使用 int 的这些运算符示例：

```
```cpp
int i, j { 4 };
i = -j;   // Unary minus
i = +i;   // Unary plus
j = +(-i); // Apply unary plus to the result of applying unary minus to i.
j = -(-i); // Apply unary minus to the result of applying unary minus to i.
```
```

一元负号对操作数取负，而一元正号直接返回操作数。请注意，你可以将一元正号或一元负号应用于一元正号或一元负号的结果。这些运算符不会更改它们作用的对象，因此你应该将它们声明为 const。

