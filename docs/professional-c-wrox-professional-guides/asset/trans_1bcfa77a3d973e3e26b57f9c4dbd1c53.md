

| OPERATOR | NAME OR CATEGORY | METHOD OR GLOBAL FRIEND FUNCTION | WHEN TO OVERLOAD | SAMPLE PROTOTYPE |
| :--- | :--- | :--- | :--- | :--- |
| operator= <br> operator+= <br> operator-= <br> operator*= <br> operator/= <br> operator%= | 简写算术运算符赋值 | 推荐使用成员函数 | 当你重载二元算术运算符时 | T& operator*=(const T&); |
| operator<< <br> operator>> <br> operator& <br> operator| <br> operator^ | 二元按位运算符 | 推荐使用全局友元函数 | 当你想要提供这些操作时 | friend const T operator<<(const T&, const T&); |
| operator<<= <br> operator>>= <br> operator&= <br> operator|= <br> operator^= | 简写按位运算符赋值 | 推荐使用成员函数 | 当你重载二元按位运算符时 | T& operator<<=(const T&); |
| operator< <br> operator> <br> operator<= <br> operator>= <br> operator== <br> operator!= | 二元比较运算符 | 推荐使用全局友元函数 | 当你想要提供这些操作时 | friend bool operator<(const T&, const T&); |
| operator<< <br> operator>> | I/O 流运算符（插入和提取） | 推荐使用全局友元函数 | 当你想要提供这些操作时 | friend ostream& operator<<(ostream&, const T&); <br> friend istream& operator>>(istream&, T&); |
| operator! | 布尔否定运算符 | 推荐使用成员函数 | 很少；改用 bool 或 void* 转换 | bool operator!() const; |
| operator&& operator|| | 二元布尔运算符 | 推荐使用全局友元函数 | 很少 | friend bool operator&&(const T& lhs, const T& rhs); |
| operator[] | 下标（数组索引）运算符 | 必须使用成员函数 | 当你想要支持下标访问时 | E& operator[](int); const E& operator[](int) const; |
| operator() | 函数调用运算符 | 必须使用成员函数 | 当你希望对象表现得像函数指针时 | 返回类型和参数可变；参见本章中的示例 |
| operator type() | 转换（或强制转换）运算符（每种类型一个单独的运算符） | 必须使用成员函数 | 当你想要提供从你的类到其他类型的转换时 | operator type() const; |
| operator new operator new[] | 内存分配例程 | 推荐使用成员函数 | 当你想要控制类的内存分配时（很少） | void* operator new(size_t size); void* operator new[](size_t size); |
| operator delete operator delete[] | 内存释放例程 | 推荐使用成员函数 | 当你重载内存分配例程时 | void operator delete(void* ptr) noexcept; void operator delete[](void* ptr) noexcept; |
| operator* operator-> | 解引用运算符 | operator* 推荐使用成员函数；operator-> 必须使用成员函数 | 对智能指针有用 | E& operator*() const; E* operator->() const; |
| operator& | 取地址运算符 | N/A | 绝不 | N/A |
| operator->* | 成员指针解引用 | N/A | 绝不 | N/A |
| operator, | 逗号运算符 | N/A | 绝不 | N/A |

## C++11 右值引用

第 9 章讨论了名为 _右值引用_ 的新 C++11 概念，写作 `&&` 而非普通的左值引用 `&`。第 9 章通过定义 _移动赋值运算符_ 来演示它们，编译器在第二个对象是临时对象且将在赋值后销毁的上下文中使用它们。前一表格中的普通赋值运算符具有以下原型：

```
T& operator=(const T&);
```

移动赋值运算符的原型几乎相同，但使用右值引用。它会修改参数，因此不能作为 `const` 传递。详情在第 9 章中解释：

```
T& operator=(T&&);
```

前一表格未包含带有右值引用语义的示例原型。但是，对于大多数运算符，编写一个使用普通左值引用的版本和一个使用右值引用的版本是有意义的，但这是否有意义取决于你的类的实现细节。`operator=` 是第 9 章中的一个示例。另一个示例是 `operator+`，用于防止不必要的内存分配。例如，`std::string` 类使用右值引用实现了一个 `operator+`，如下所示（简化）：

```
string operator+(string& lhs, string& rhs);
```

此运算符的实现会复用其中一个参数的内存，因为它们作为右值引用传递，这意味着两者都是临时对象，将在 `operator+` 完成时销毁。前一 `operator+` 的实现具有以下效果：

```
return std::move(lhs.append(rhs));
```

or

```
return std::move(rhs.insert(0, lhs));
```

实际上，std::string 定义了多个带有不同值引用和右值引用组合的重载 operator+ 运算符。以下是所有接受两个字符串作为参数的 std::string operator+ 运算符列表（简化）：

```
string operator+(const string& lhs, const string& rhs);
string operator+(string&& lhs, const string& rhs);
string operator+(const string& lhs, string&& rhs);
string operator+(string&& lhs, string&& rhs);
```

复用其中一个右值引用参数的内存，其实现方式与第 9 章中为移动赋值运算符解释的相同。

## 重载算术运算符

第 7 章展示了如何编写二元算术运算符和简写算术赋值运算符，但未涵盖如何重载其他算术运算符。

## 重载一元负号和一元正号

C++ 有几个一元算术运算符。其中两个是一元负号和一元正号。以下是使用 int 的这些运算符示例：

![](img/54b594caaf7430c479dc1b5dd490a4e6_685_0.png)

```
int i, j = 4;
i = -j; // Unary minus
i = +i; // Unary plus
j = -(+i); // Apply unary plus to the result of applying unary minus to i.
j = -(-i); // Apply unary minus to the result of applying unary minus to i.
```

代码片段来自 ArithmeticOperators\SpreadsheetCellTest.cpp

一元负号对操作数取负，而一元正号直接返回操作数。一元正号或负号的结果不是左值；你不能对其赋值。这意味着重载它们时应返回 const 对象。但是，请注意，你可以对一元正号或一元负号的结果应用一元正号或一元负号。因为你是在 const 临时对象上应用这些操作，所以必须使一元 operator- 和 operator+ 本身成为 const；否则，编译器不允许你在 const 临时对象上调用它们。

以下是带有重载一元 operator- 的 SpreadsheetCell 类定义示例。一元正号通常是恒等操作，因此此类不重载它：

![](img/54b594caaf7430c479dc1b5dd490a4e6_685_1.png)

```
class SpreadsheetCell
{
public:
// Omitted for brevity. Consult Chapter 7 for details.
const SpreadsheetCell operator-() const;
// Omitted for brevity. Consult Chapter 7 for details.
};
```

代码片段来自 ArithmeticOperators\SpreadsheetCell.h

以下是一元 operator- 的定义：

```cpp
const SpreadsheetCell SpreadsheetCell::operator-() const
{
    SpreadsheetCell newCell(*this);
    newCell.set(-mValue); // call set to update mValue and mStr
    return newCell;
}
```

代码片段来自 ArithmeticOperators/SpreadsheetCell.cpp

operator- 不会更改操作数，因此该方法必须构造一个带有取反值的新 SpreadsheetCell，并返回其副本。因此，它不能返回引用。

## 重载递增和递减

给变量加 1 有四种方式：

```
i = i + 1;
i += 1;
++i;
i++;
```

代码片段来自 ArithmeticOperators/SpreadsheetCellTest.cpp

最后两种称为递增运算符。第一种形式是前置递增，它先给变量加 1，然后返回新递增后的值供表达式其余部分使用。第二种形式是后置递增，它返回旧的（未递增）值供表达式其余部分使用。递减运算符的工作方式类似。

operator++ 和 operator-- 的两种可能含义（前置和后置）在你想要重载它们时会带来问题。例如，当你编写重载的 operator++ 时，如何指定你重载的是前置版本还是后置版本？C++ 引入了一种技巧来允许你做出此区分：operator++ 和 operator-- 的前置版本不接受参数，而后置版本接受一个类型为 int 的未使用参数。

如果你想为你的 SpreadsheetCell 类重载这些运算符，原型如下所示：

```cpp
class SpreadsheetCell
{
    public:
    // Omitted for brevity. Consult Chapter 7 for details.
    SpreadsheetCell operator++(); // Prefix
    SpreadsheetCell operator++(int); // Postfix
    SpreadsheetCell operator--(); // Prefix
    SpreadsheetCell operator--(int); // Postfix
    // Omitted for brevity. Consult Chapter 7 for details.
};
```

代码片段来自 ArithmeticOperators/SpreadsheetCell.h

