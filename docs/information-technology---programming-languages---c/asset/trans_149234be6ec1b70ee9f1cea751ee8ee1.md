

```
const char*
unsigned long long int
long double
char
wchar_t
char16_t
char32_t
const char*, std::size_t
const wchar_t*, std::size_t
const char16_t*, std::size_t
const char32_t*, std::size_t
```

4 原始字面量运算符是具有一个参数且参数类型为 const char* 的字面量运算符。

5 字面量运算符模板的声明应具有空的参数声明子句，且其模板参数列表应只包含一个模板参数，该参数是带有元素类型 char 的非类型模板参数包（14.5.3）。

6 字面量运算符和字面量运算符模板不得具有 C 语言链接。

7 [Note: 字面量运算符和字面量运算符模板通常通过用户定义字面量（2.14.8）隐式调用。但是，除上述描述的约束外，它们是普通的命名空间作用域函数和函数模板。特别是，它们的查找方式与普通函数和函数模板相同，并遵循相同的重载解析规则。此外，它们可以被声明为 inline 或 constexpr，可以具有内部或外部链接，可以被显式调用，可以取其地址，等等。— end note]

```
[Example:
void operator "" _km(long double); // OK
string operator "" _i18n(const char*, std::size_t); // OK
template <char... > int operator "" \0u00C0(); // OK: UCN for lowercase pi
float operator "" _i(const char*); // error: "E" (with no intervening space)
// is a single token
float operator "" "B(const char*); // error: non-adjacent quotes
string operator "" S(const char*, std::size_t); // error: invalid literal suffix identifier
double operator "" miles(double); // error: invalid parameter-declaration-clause
template <char... > int operator "" j(const char*); // error: invalid parameter-declaration-clause
— end example]
```

## 13.6 内置运算符 [over.built]

1 本小节规定了表示第 5 章中定义的内置运算符的候选运算符函数。这些候选函数按 13.3.1.2 中描述的方式参与运算符重载解析过程，且不用于其他目的。[Note: 由于内置运算符仅接受非类类型的操作数，且运算符重载解析仅在操作数表达式原本具有类类型或枚举类型时发生，因此运算符重载解析只能解析为内置运算符，前提是某个操作数具有类类型且该类类型有针对该运算符的适用非类类型的用户定义转换，或者某个操作数具有可以转换为适用于该运算符的类型的枚举类型。另请注意，本小节中给出的某些候选运算符函数比内置运算符本身更宽松。如 13.3.1.2 中所述，在重载解析选定内置运算符后，该表达式需遵循第 5 章中给出的内置运算符要求，因而也需遵循该处给出的任何额外语义约束。如果存在与内置候选运算符函数具有相同名称和参数类型的用户编写候选，则内置运算符函数被隐藏，且不包含在候选函数集合中。— end note]

2 在本小节中，术语 *提升的整数类型* 是指那些通过整型提升保留的整数类型（例如包括 `int` 和 `long`，但不包括 `char`）。同样，术语 *提升的算术类型* 是指浮点类型加上提升的整数类型。[Note: 在所有需要提升的整数类型或提升的算术类型的情况下，枚举类型的操作数都可以通过整型提升被接受。— *注释结束*]

3 对于每一对 (T, VQ)，其中 T 是算术类型，VQ 是 volatile 或空，都存在形式为以下的候选运算符函数：
`VQ T& operator++(VQ T&);`
`T operator++(VQ T&, int);`

4 对于每一对 (T, VQ)，其中 T 是除 bool 以外的算术类型，VQ 是 volatile 或空，都存在形式为以下的候选运算符函数：
`VQ T& operator--(VQ T&);`
`T operator--(VQ T&, int);`

5 对于每一对 (T, VQ)，其中 T 是 cv 限定或非 cv 限定的对象类型，VQ 是 volatile 或空，都存在形式为以下的候选运算符函数：
`T*VQ& operator++(T*VQ&);`
`T*VQ& operator--(T*VQ&);`
`T* operator++(T*VQ&, int);`
`T* operator--(T*VQ&, int);`

6 对于每个 cv 限定或非 cv 限定的对象类型 T，都存在形式为以下的候选运算符函数：
`T& operator*(T*);`

7 对于每个不带 cv 限定符或 ref 限定符的函数类型 T，都存在形式为以下的候选运算符函数：
`T& operator*(T*);`

8 对于每个类型 T，都存在形式为以下的候选运算符函数：
`T* operator*(T*);`

9 对于每个提升的算术类型 T，都存在形式为以下的候选运算符函数：
`T operator+(T);`
`T operator-(T);`

10 对于每个提升的整数类型 T，都存在形式为以下的候选运算符函数：
`T operator~(T);`

11 对于每个五元组 (C1, C2, T, CV1, CV2)，其中 C2 是类类型，C1 与 C2 相同或是 C2 的派生类，T 是对象类型或函数类型，且 CV1 和 CV2 是 cv 限定符序列，都存在形式为以下的候选运算符函数：
`CV12 T& operator->*(CV1 CV1*, CV2 T2::*);`
其中 CV12 是 CV1 和 CV2 的并集。

12 对于每对提升的算术类型 L 和 R，都存在形式为以下的候选运算符函数：

```
LR operator*(L, R);
LR operator/(L, R);
LR operator+(L, R);
LR operator-(L, R);
bool operator<(L, R);
bool operator>(L, R);
bool operator<=(L, R);
bool operator>=(L, R);
bool operator==(L, R);
bool operator!=(L, R);
```

其中 LR 是类型 L 和 R 之间通常算术转换的结果。

13 对于每个 cv 限定或非 cv 限定的对象类型 T，都存在形式为以下的候选运算符函数：

```
T* operator*(T*, std::ptrdiff_t);
T& operator[](T*, std::ptrdiff_t);
T* operator*(T*, std::ptrdiff_t);
T* operator*(std::ptrdiff_t, T*);
T& operator[](std::ptrdiff_t, T*);
```

14 对于每个 T，其中 T 是指向对象类型的指针，都存在形式为以下的候选运算符函数：

```
std::ptrdiff_t operator-(T, T);
```

15 对于每个 T，其中 T 是枚举类型、指针类型或 std::nullptr_t，都存在形式为以下的候选运算符函数：

```
bool operator<(T, T);
bool operator>(T, T);
bool operator<=(T, T);
bool operator>=(T, T);
bool operator==(T, T);
bool operator!=(T, T);
```

16 对于每个指向成员类型 T，都存在形式为以下的候选运算符函数：

```
bool operator==(T, T);
bool operator!=(T, T);
```

17 对于每对提升的整数类型 L 和 R，都存在形式为以下的候选运算符函数：

```
LR operator&(L, R);
LR operator|(L, R);
LR operator^(L, R);
LR operator<<(L, R);
LR operator>>(L, R);
```

其中 LR 是类型 L 和 R 之间通常算术转换的结果。

18 对于每个三元组 (L, VQ, R)，其中 L 是算术类型，VQ 是 volatile 或空，R 是提升的算术类型，都存在形式为以下的候选运算符函数：

```
VQ L & operator<(VQ L &, R);
VQ L & operator*=(VQ L &, R);
VQ L & operator/=(VQ L &, R);
VQ L & operator+=(VQ L &, R);
VQ L & operator-=(VQ L &, R);
VQ L & operator&=(VQ L &, R);
```

19 对于每一对 (T, VQ)，其中 T 是任意类型，VQ 是 volatile 或空，都存在形式为以下的候选运算符函数：
```
T * VQ operator==(T * VQ &, T *);
```

20 对于每一对 (T, VQ)，其中 T 是枚举类型或指向成员类型，VQ 是 volatile 或空，都存在形式为以下的候选运算符函数：
```
VQ T & operator=(VQ T &, T );
```

21 对于每一对 (T, VQ)，其中 T 是 cv 限定或非 cv 限定的对象类型，VQ 是 volatile 或空，都存在形式为以下的候选运算符函数：
```
T * VQ & operator+=(T * VQ &, std::ptrdiff_t);
T * VQ & operator-=(T * VQ &, std::ptrdiff_t);
```

22 对于每个三元组 (L, VQ, R)，其中 L 是整数类型，VQ 是 volatile 或空，R 是提升的整数类型，都存在形式为以下的候选运算符函数：
```
VQ L & operator=(VQ L &, R );
VQ L & operator<<=(VQ L &, R );
VQ L & operator>>=(VQ L &, R );
VQ L & operator&=(VQ L &, R );
VQ L & operator|=(VQ L &, R );
VQ L & operator^=(VQ L &, R );
VQ L & operator%=(VQ L &, R );
```

23 还存在形式为以下的候选运算符函数：
```
bool operator!(bool);
bool operator&(bool, bool);
bool operator|(bool, bool);
```

24 对于每对提升的算术类型 L 和 R，都存在形式为以下的候选运算符函数：
```
LR operator?:(bool, L , R );
```
其中 LR 是类型 L 和 R 之间通常算术转换的结果。[Note: 与所有这些候选函数描述一样，此声明仅用于重载解析目的来描述内置运算符。运算符 "?:" 不可被重载。— end note]

25 对于每个类型 T，其中 T 是指针、指向成员或作用域枚举类型，都存在形式为以下的候选运算符函数：
```
T operator?:(bool, T , T );
```

