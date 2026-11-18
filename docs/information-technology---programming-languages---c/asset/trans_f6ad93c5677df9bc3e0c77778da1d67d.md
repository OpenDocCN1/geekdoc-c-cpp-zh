

2 标记为“注：”或“示例：”的段落为说明性段落，其他段落为规范性段落。

3 摘要和详细规范的内容包括：

- 宏
- 值
- 类型
- 类和类模板
- 函数和函数模板
- 对象

## 17.5.1.3 要求 [structure.requirements]

1 要求描述了扩展标准库的 C++ 程序应满足的约束。此类扩展通常为以下之一：

- 模板实参
- 派生类
- 符合接口约定的容器、迭代器和算法

2 string 和 iostream 组件使用对模板实参所需操作的显式表示。它们使用类模板 char_traits 来定义这些约束。

3 接口约定要求尽可能概括地表述。与其说“类 X 必须定义成员函数 operator++()”，不如说接口要求“对于类 X 的任何对象 x，++x 已定义。”也就是说，运算符是否为成员未指定。

4 要求以定义满足要求的类型的有效项的良好定义表达式的术语来表述。对于每组良好定义表达式要求，都有一个表格指定有效表达式及其语义的初始集合。任何使用良好定义表达式要求的通用算法（第 25 章）都以其形式类型参数的有效表达式为术语来描述。

5 模板实参要求有时按名称引用。参见 17.5.2.1。

6 在某些情况下，语义要求以 C++ 代码的形式呈现。此类代码旨在指定构造与另一构造的等效性，而不一定是构造必须实现的方式。161)

## 17.5.1.4 详细规范 [structure.specifications]

1 每个详细规范包含以下元素：

- 名称和简要描述
- 概要（类定义或函数原型，视情况而定）
- 模板实参限制（如有）
- 类不变量描述
- 函数语义描述

161) 尽管在某些情况下给出的代码明确是最优实现。

2 类成员函数的描述按以下顺序（视情况而定）：162

- 构造函数和析构函数
- 复制、移动和赋值函数
- 比较函数
- 修改函数
- 观察函数
- 运算符和其他非成员函数

3 函数语义描述包含以下元素（视情况而定）：163

- Requires：调用函数的前置条件
- Effects：函数执行的操作
- Synchronization：适用于该函数的同步操作（1.10）
- Postconditions：函数建立的可观察结果
- Returns：函数返回的值的描述
- Throws：函数抛出的任何异常以及导致异常的条件
- Complexity：函数的时间和/或空间复杂度
- Remarks：对函数的附加语义约束
- Error conditions：函数报告的错误代码的错误条件。
- Notes：关于函数的非规范性注释

4 只要 Effects: 元素指定某个函数 F 的语义等效于某个代码序列，则按以下方式解释各元素。如果 F 的语义指定了 Requires: 元素，则该要求在逻辑上等效于语义之前强制施加。接下来，代码序列的语义由代码序列中包含的函数调用所指定的 Requires:, Effects:, Postconditions:, Returns:, Throws:, Complexity:, Remarks:, Error conditions:, 和 Notes: 决定。从 F 返回的值由 F 的 Returns: 元素指定；如果 F 没有 Returns: 元素，则 F 的非 void 返回由代码序列中的 Returns: 元素指定。如果 F 的语义包含 Throws:, Postconditions:, 或 Complexity: 元素，则该元素替代代码序列中该元素的任何出现。

5 对于非保留的替换函数和处理程序函数，第 18 章为相关函数指定两种行为：其要求行为和默认行为。默认行为描述实现中提供的函数定义。要求行为描述由实现或 C++ 程序提供的函数定义的语义。在描述中未明确区分的情况，所描述的行为为要求行为。

6 如果复杂度要求的表述要求负数次操作，则实际要求为零次操作。164

162) 为节省空间，不适用于某个类的项目将被省略。例如，如果类未指定任何比较函数，则不会有“比较函数”小节。163) 为节省空间，不适用于某个函数的项目将被省略。例如，如果函数未指定任何其他前置条件，则不会有“Requires”段落。164) 这在某些情况下简化了复杂度要求的表述。

7 库章节中指定的复杂度要求是上界，提供更好复杂度保证的实现满足要求。

8 错误条件指定函数可能失败的情况。这些条件连同适当的说明，作为 enum class errc 常量（19.5）列出。

## 17.5.1.5 C 库

1 标记为“另请参阅。”的段落包含对本国际标准相关部分和 ISO C 标准的交叉引用，该 ISO C 标准通过引用纳入本国际标准。

## 17.5.2 其他约定

1 本小节描述了用于描述 C++ 标准库内容的若干编辑约定。这些约定用于描述实现定义的类型（17.5.2.1）和成员函数（17.5.2.2）。

## 17.5.2.1 类型描述

### 17.5.2.1.1 一般

1 要求小节可能描述用于指定模板实参约束的名称。165) 这些名称在库章节中用于描述 C++ 程序在实例化库中的模板组件时可作为实参提供的类型。

2 第 27 章中定义的某些类型用于描述实现定义的类型。它们基于其他类型，但添加了约束。

### 17.5.2.1.2 枚举类型

1 第 27 章中定义的若干类型是枚举类型。每个枚举类型可以实现为枚举，也可以实现为枚举的同义词。166

2 枚举类型 enumerated 可以写成：

```cpp
enum enumerated { v0 , v1 , v2 , ... };
static const enumerated C0 ( v0 );
static const enumerated C1 ( v1 );
static const enumerated C2 ( v2 );
static const enumerated C3 ( v3 );
....
```

3 在这里，C0、C1 等名称代表此特定枚举类型的枚举元素。所有此类元素都具有不同的值。

### 17.5.2.1.3 掩码类型

1 第 18 章至第 30 章和附录 D 中定义的若干类型是掩码类型。每个掩码类型可以实现为重载某些运算符的枚举类型、整数类型或位集（20.5）。

2 掩码类型 bitmask 可以写成：

165) 第 17.6.3 节的示例包括：EqualityComparable、LessThanComparable、CopyConstructible。第 24.2 节的示例包括：InputIterator、ForwardIterator、Function、Predicate。
166) 例如整数类型，带有常量整数值（3.9.1）。

```cpp
// For exposition only.
// int_type is an integral type capable of
// representing all values of the bitmask type.
enum bitmask : int_type {
    V0 = 1 << 0, V1 = 1 << 1, V2 = 1 << 2, V3 = 1 << 3, ....
};
```

```cpp
constexpr bitmask C0 (V0);
constexpr bitmask C1 (V1);
constexpr bitmask C2 (V2);
constexpr bitmask C3 (V3);
.....
```

```cpp
constexpr bitmask operator&(bitmask X, bitmask Y) {
    return static_cast<bitmask>(
        static_cast<int_type>(X) & static_cast<int_type>(Y));
}
constexpr bitmask operator|(bitmask X, bitmask Y) {
    return static_cast<bitmask>(
        static_cast<int_type>(X) | static_cast<int_type>(Y));
}
constexpr bitmask operator^(bitmask X, bitmask Y) {
    return static_cast<bitmask>(
        static_cast<int_type>(X) ^ static_cast<int_type>(Y));
}
constexpr bitmask operator~(bitmask X) {
    return static_cast<bitmask>(~static_cast<int_type>(X));
}
bitmask& operator&=(bitmask& X, bitmask Y) {
    X = X & Y; return X;
}
bitmask& operator|=(bitmask& X, bitmask Y) {
    X = X | Y; return X;
}
bitmask& operator^=(bitmask& X, bitmask Y) {
    X = X ^ Y; return X;
}
```

在这里，C0、C1 等名称代表此特定掩码类型的掩码元素。所有此类元素都具有不同的值，使得对于任意 Ci 和 Cj 的配对，Ci & Cj 非零且 Ci & Cj 为零。

以下术语适用于掩码类型的对象和值：

- 在对象 X 中设置值 Y 是指求值表达式 X |= Y。
- 在对象 X 中清除值 Y 是指求值表达式 X &= ~Y。
- 如果表达式 X & Y 非零，则值 Y 在对象 X 中被设置。

### 17.5.2.1.4 字符序列 [character.seq]

C 标准库广泛使用遵循若干统一约定的字符和字符序列：

- 字母是基本执行字符集中的 26 个小写或 26 个大写字母之一。167)

167) 请注意，此定义与 ISO C 7.1.1 中的定义不同。

