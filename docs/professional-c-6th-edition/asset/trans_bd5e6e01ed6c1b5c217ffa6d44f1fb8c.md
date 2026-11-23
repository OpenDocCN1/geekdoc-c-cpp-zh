

The `const` 决定也很简单：除非你实际修改参数，否则将每个参数标记为 `const`。“可重载运算符摘要”部分中的表格显示了每个运算符的示例原型，参数根据需要标记为 `const` 和引用。

## 选择返回类型

C++ 不根据返回类型确定重载决议。因此，在编写重载运算符时，你可以指定任何想要的返回类型。但是，仅因为你 *能* 做某事，并不意味着你 *应该* 做它。这种灵活性意味着你可能会编写令人困惑的代码，其中比较运算符返回指针，算术运算符返回 `bool`。但是，你不应该这样做。相反，你应该编写重载运算符，使其返回与内置类型运算符相同的类型。如果你编写比较运算符，返回 `bool`。如果你编写算术运算符，返回表示结果的对象。有时返回类型一开始并不明显。例如，如第 8 章所述，`operator=` 应返回对其调用对象的引用，以支持链式赋值。其他运算符也有同样棘手的返回类型，所有这些都在“可重载运算符摘要”部分的表格中总结。

引用和 `const` 的相同选择也适用于返回类型。但是，对于返回值，选择更加困难。值或引用的一般规则是：如果可以，返回引用；否则，返回值。你如何知道何时可以返回引用？此选择仅适用于返回对象的运算符：对于返回 `bool` 的比较运算符、没有返回类型的转换运算符以及可能返回任何你想要类型的函数调用运算符，此选择无关紧要。如果你的运算符构造一个新对象，则必须按值返回该新对象。如果它不构造新对象，则可以返回对运算符调用对象或其参数之一的引用。“可重载运算符摘要”部分的表格显示了示例。

可作为 *左值* 修改的返回值（例如，赋值表达式的左侧）必须是非 `const` 的。否则，它应该是 `const`。比你预期的更多情况要求你返回左值，包括所有赋值运算符（`operator=`、`operator+=` 等等）。

## 选择行为

你可以在重载运算符中提供任何想要的实现。例如，你可以编写一个启动拼字游戏的 `operator+`。但是，如第 6 章所述，你通常应该限制实现以提供客户端期望的行为。编写 `operator+` 使其执行加法或类似加法的操作，例如字符串连接。本章解释了你应该如何实现重载运算符。在特殊情况下，你可能希望偏离这些建议；但是，通常你应该遵循标准模式。

## 不应重载的运算符

有些运算符不应重载，即使允许重载。具体来说，取地址运算符（`operator&`）重载并不特别有用，如果重载会导致混淆，因为你以潜在的意外方式更改了基本语言行为（获取变量的地址）。整个标准库广泛使用运算符重载，但从不重载取地址运算符。

此外，你应避免重载二元布尔运算符 operator&& 和 ||，因为这样会失去 C++ 的短路求值规则。在这种情况下不可能短路，因为所有操作数都需要在传递给重载运算符函数之前求值。如果你的类需要逻辑运算符，请提供 operator&& 和 ||。

最后，你不应重载逗号运算符（operator,）。是的，你没看错；C++ 中确实有逗号运算符。它也称为排序运算符，用于在单个语句中分隔两个表达式，同时保证它们从左到右求值。以下代码片段演示了逗号运算符：

```
int x { 1 };
println("{}", (++x, 2 * x)); // Increments x to 2, doubles it, and prints 4.
```

重载逗号运算符很少有充分的理由。

## 可重载运算符摘要

下表列出了你可以重载的运算符，指定它们应该是类的成员函数还是全局函数，总结了你应该（或不应该）何时重载它们，并提供了显示正确参数和返回值类型的示例原型。无法重载的运算符，例如 .、.*、:: 和 ?:，不在此列表中。

当你想要编写重载运算符时，此表是未来有用的参考。你肯定会忘记应该使用哪种返回类型以及函数是否应该是成员函数。

在此表中，T 是编写重载运算符的类的名称，E 是另一种类型。给出的示例原型并非详尽无遗；对于给定的运算符，通常还有其他 T 和 E 的组合：

| OPERATOR | NAME OR CATEGORY | MEMBER FUNCTION OR GLOBAL FUNCTION | WHEN TO OVERLOAD | SAMPLE PROTOTYPES |
|---|---|---|---|---|
| operator+ operator- operator* operator/ operator% | 二元算术 | 推荐全局函数 | 只要你想为类提供这些操作 | T operator+(const T&, const T&); T operator-(const T&, const T&); T operator*(const T&, const E&); T operator/(const T&, const E&); |
| operator- operator+ operator- | 一元算术和按位运算符 | 推荐成员函数 | 只要你想为类提供这些操作 | T operator-() const; |
| operator++<br>operator-- | 前递增和前递减 | 推荐成员函数 | 只要你重载 += 和 -- 并接受算术参数（int、long 等） | T& operator++(); |
| operator++<br>operator-- | 后递增和后递减 | 推荐成员函数 | 只要你重载 += 和 -- 并接受算术参数（int、long 等） | T operator++(int); |
| operator= | 赋值运算符 | 要求成员函数 | 当类具有动态分配的资源或引用成员时 | T& operator=(const T&); |
| operator+=<br>operator-=<br>operator*=<br>operator/=<br>operator%= | 简写/复合算术赋值运算符 | 推荐成员函数 | 当你重载二元算术运算符且类不是设计为不可变时 | T& operator+=(const T&);<br>T& operator-=(const T&); |
| operator<<<br>operator>>><br>operator&<br>operator|<br>operator^ | 二元按位运算符 | 推荐全局函数 | 只要你想提供这些操作 | T operator<<(const T&, const T&);<br>T operator>>(const T&, const T&);<br>T operator&(const T&, const T&); |
| operator<<=<br>operator>>=<br>operator&=<br>operator|=<br>operator^= | 简写/复合按位赋值运算符 | 推荐成员函数 | 当你重载二元按位运算符且类不是设计为不可变时 | T& operator<<=(const T&);<br>T& operator>>=(const T&); |
| `operator<=>` | 三路比较运算符 | 推荐成员函数 | 只要你想为类提供比较支持，如果可能，应使用 `= default` 默认化 | `auto operator<=>(const T&) const = default; partial_ordering operator<=>(const E&) const;` |
| `operator==` | 二元相等运算符 | C++20 后：推荐成员函数 C++20 前：推荐全局函数 | 只要你想为类提供比较支持，且无法默认化三路比较运算符 | `bool operator==(const T&) const; bool operator==(const E&) const; bool operator==(const T&, const T&); bool operator==(const T&, const E&);` |
| `operator!=` | 二元不等运算符 | C++20 后：推荐成员函数 C++20 前：推荐全局函数 | C++20 后：不需要，当支持 `==` 时编译器自动提供 `!=` C++20 前：只要你想为类提供比较支持 | `bool operator!=(const T&) const; bool operator!=(const E&) const; bool operator!=(const T&, const T&); bool operator!=(const T&, const E&);` |
| `operator<` `operator>` `operator<=` `operator>=` | 二元比较运算符 | 推荐全局函数 | 只要你想提供这些操作，当提供 `<=>` 时不需要 | `bool operator<(const T&, const T&); bool operator<(const T&, const E&);` |

