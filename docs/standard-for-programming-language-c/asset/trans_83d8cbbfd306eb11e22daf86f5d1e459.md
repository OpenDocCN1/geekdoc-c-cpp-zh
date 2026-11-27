

## 2.13.7 指针字面量

pointer-literal:

```
nullptr
```

1 指针字面量是关键字 nullptr。它是类型 std::nullptr_t 的 prvalue。[注：std::nullptr_t 是一种不同的类型，既不是指针类型也不是指向成员的类型；相反，这种类型的 prvalue 是空指针常量，可以转换为空指针值或空成员指针值。参见 4.11 和 4.12。—— 结束注]

## 2.13.8 用户定义的字面量

user-defined-literal:
  user-defined-integer-literal
  user-defined-floating-literal
  user-defined-string-literal
  user-defined-character-literal

user-defined-integer-literal:
  decimal-literal ud-suffix
  octal-literal ud-suffix
  hexadecimal-literal ud-suffix
  binary-literal ud-suffix

user-defined-floating-literal:
  fractional-constant exponent-partopt ud-suffix
  digit-sequence exponent-part ud-suffix
  hexadecimal-prefix hexadecimal-fractional-constant binary-exponent-part ud-suffix
  hexadecimal-prefix hexadecimal-digit-sequence binary-exponent-part ud-suffix

user-defined-string-literal:
  string-literal ud-suffix

user-defined-character-literal:
  character-literal ud-suffix

ud-suffix:
  identifier

1 如果一个标记同时匹配用户定义的字面量和另一种字面量类型，则将其视为后者。[ 示例：123_km 是一个用户定义的字面量，但 12LL 是一个整数字面量。—— 结束示例 ] 用户定义的字面量中 ud-suffix 之前的语法非终结符被视为可能匹配该非终结符的最长字符序列。

2 用户定义的字面量被视为对字面运算符或字面运算符模板（13.5.8）的调用。要确定给定的用户定义的字面量 L（带有 ud-suffix X）的调用形式，需在 L 的上下文中使用非限定名称查找规则（3.4.1）查找字面后缀标识符为 X 的 literal-operator-id。令 S 为此查找找到的声明集合。S 不得为空。

3 如果 L 是用户定义的整数字面量，令 n 为去掉其 ud-suffix 后的字面量。如果 S 包含参数类型为 unsigned long long 的字面运算符，则字面量 L 被视为形式

operator "" X(nULL)

的调用。

否则，S 应包含原始字面运算符或字面运算符模板（13.5.8），但不能同时包含。如果 S 包含原始字面运算符，则字面量 L 被视为形式

operator "" X("n")

的调用。

否则（S 包含字面运算符模板），L 被视为形式

operator "" X<'c1', 'c2', ... 'ck'>()

的调用，其中 n 是源字符序列 c1 c2 ... ck。[注：序列 c1 c2 ... ck 只能包含基本源字符集中的字符。—— 结束注]

4 如果 L 是用户定义的浮点数字面量，令 f 为去掉其 ud-suffix 后的字面量。如果 S 包含参数类型为 long double 的字面运算符，则字面量 L 被视为形式 operator "" X(fL) 的调用。否则，S 应包含原始字面运算符或字面运算符模板（13.5.8），但不能同时包含。如果 S 包含原始字面运算符，则字面量 L 被视为形式 operator "" X("f") 的调用。否则（S 包含字面运算符模板），L 被视为形式 operator "" X<'c1', 'c2', ... 'ck'>() 的调用，其中 f 是源字符序列 c1 c2 ... ck。[注：序列 c1 c2 ... ck 只能包含基本源字符集中的字符。—— 结束注]

5 如果 L 是用户定义的字符串字面量，令 str 为去掉其 ud-suffix 后的字面量，并令 len 为 str 中的代码单元数量（即不包括终止空字符的长度）。字面量 L 被视为形式 operator "" X(str, len) 的调用。

6 如果 L 是用户定义的字符字面量，令 ch 为去掉其 ud-suffix 后的字面量。S 应包含一个字面运算符（13.5.8），其唯一参数的类型为 ch 的类型，且字面量 L 被视为形式 operator "" X(ch) 的调用。

7 [示例：
long double operator "" _w(long double);
std::string operator "" _w(const char16_t*, std::size_t);
unsigned operator "" _w(const char*);
int main() {
1.2_w; // 调用 operator "" _w(1.2L)
u"one"_w; // 调用 operator "" _w(u"one", 3)
12_w; // 调用 operator "" _w("12")
"two"_w; // 错误：没有适用的字面运算符
}
—— 结束示例]

8 在翻译阶段 6（2.2）中，相邻的字符串字面量会被连接，且用户定义的字符串字面量为此目的被视为字符串字面量。在连接过程中，ud-suffix 会被移除并忽略，连接过程按 2.13.5 中所述进行。在阶段 6 结束时，如果字符串字面量是涉及至少一个用户定义的字符串字面量的连接结果，则所有参与的用户定义的字符串字面量应具有相同的 ud-suffix，并且该后缀会应用于连接结果。

9 [示例：
int main() {
L"A" "B" "C"_x; // 可以：与 L"ABC"_x 相同
"P"_x "Q" "R"_y; // 错误：两个不同的 ud-suffix
}
—— 结束示例]

## 3 基本概念 [basic]

1 [注：本章介绍 C++ 语言的基本概念。它解释了对象与名称之间的区别以及它们与表达式的值类别之间的关系。它介绍了声明和定义的概念，并介绍了 C++ 的类型、作用域、链接和存储持续时间的概念。讨论了启动和终止程序的机制。最后，本章介绍了语言的基本类型，并列出了从这些类型构造复合类型的方法。—— 结束注]

2 [注：本章不涵盖仅影响语言单一部分的概念。此类概念在相关章节中讨论。—— 结束注]

3 实体是值、对象、引用、函数、枚举值、类型、类成员、位字段、模板、模板特化、命名空间或参数包。

4 名称是标识符（2.10）、运算符函数标识符（13.5）、字面运算符标识符（13.5.8）、转换函数标识符（12.3.2）或模板标识符（14.2）的使用，用于表示实体或标签（6.6.4, 6.1）。

5 每个表示实体的名称都是由声明引入的。每个表示标签的名称要么由 goto 语句（6.6.4）引入，要么由标记语句（6.1）引入。

6 变量是通过引用的声明（除了非静态数据成员）或对象的声明引入的。变量的名称（如果有）表示该引用或对象。

7 某些名称表示类型或模板。一般来说，每当遇到名称时，都需要在继续解析包含它的程序之前确定该名称是否表示这些实体之一。确定这一点的过程称为名称查找（3.4）。

8 如果满足以下条件，则两个名称相同：

- (8.1) — 它们是由相同字符序列组成的标识符，或
- (8.2) — 它们是由相同运算符形成的运算符函数标识符，或
- (8.3) — 它们是由相同类型形成的转换函数标识符，或
- (8.4) — 它们是引用相同类、函数或变量（14.4）的模板标识符，或
- (8.5) — 它们是由相同字面后缀标识符形成的字面运算符的名称（13.5.8）。

9 在多个翻译单元中使用的名称，可能根据每个翻译单元中指定的名称的链接（3.5），在多个翻译单元中指向同一实体。

## 3.1 声明和定义 [basic.def]

1 声明（第 7 章）可以将一个或多个名称引入翻译单元，或重新声明由先前声明引入的名称。如果是如此，该声明指定了这些名称的解释和属性。声明还可能具有以下效果：

- (1.1) — 静态断言（第 7 章），
- (1.2) — 控制模板实例化（14.7.2），
- (1.3) — 为构造函数的模板参数推导提供引导（14.9），
- (1.4) — 使用属性（第 7 章），以及
- (1.5) — 无（在空声明的情况下）。

2 声明是定义，除非

