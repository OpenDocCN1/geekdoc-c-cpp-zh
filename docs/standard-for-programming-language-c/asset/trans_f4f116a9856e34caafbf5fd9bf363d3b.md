

## Table 50 — 其他转换（续）

| 模板 | 注释 |
| :--- | :--- |
| `template <class Fn, class... ArgTypes> struct result_of< Fn(ArgTypes...)>;` | 如果表达式 `INVOKE(declval<Fn>(), declval<ArgTypes>()...)` 在作为未求值操作数处理时构造良好（第 5 章），则成员 typedef 类型应命名为类型 `decltype(INVOKE(declval<Fn>(), declval<ArgTypes>()...))`；否则，不应有成员类型。访问检查仿佛在与 Fn 和 ArgTypes 无关的上下文中执行。仅考虑表达式的直接上下文的有效性。[注意：表达式的编译可能导致副作用，例如类模板特化和函数模板特化的实例化、隐式定义函数的生成等。此类副作用不在“直接上下文”中，并可能导致程序构造不良。—— 结束注释] 要求：Fn 和参数包 ArgTypes 中的所有类型应为完整类型、cv void 或未知边界的数组。 |

1 [注意: 典型实现会将 `aligned_storage` 定义为：
```cpp
template <size_t Len, size_t Alignment>
struct aligned_storage {
typedef struct {
alignas(Alignment) unsigned char _data[Len];
} type;
};
```
— 结束注释]

2 是否支持任何扩展对齐由实现定义（3.11）。

3 注释 A：对于应用于类型参数包 T 的 `common_type` 特性，成员 `type` 应按以下方式定义或不存在：

- (3.1) — 如果 `sizeof...(T)` 为零，则不应有成员类型。
- (3.2) — 如果 `sizeof...(T)` 为一，令 T0 表示构成参数包 T 的唯一类型。成员 `typedef-name type` 应表示与 `decay_t<T0>` 相同的类型。
- (3.3) — 如果 `sizeof...(T)` 为二，令构成 T 的第一个和第二个类型分别由 T1 和 T2 表示，并令 D1 和 D2 分别表示与 `decay_t<T1>` 和 `decay_t<T2>` 相同的类型。
  - (3.3.1) — 如果 `is_same_v<T1, D1>` 为 false 或 `is_same_v<T2, D2>` 为 false，令 C 表示（如果有）与 `common_type_t<D1, D2>` 相同的类型。
  - (3.3.2) — 否则，令 C 表示（如果有）与 `decay_t<decltype(false ? declval<D1>() : declval<D2>())>` 相同的类型。[注意：如果存在特化 `common_type<D1, D2>`，则此项不适用。—— 结束注释]
- (3.4) — 如果 `sizeof...(T)` 大于二，令 T1、T2 和 R 分别表示构成 T 的第一个、第二个和（参数包的）其余类型。令 C 表示（如果有）与 `common_type_t<T1, T2>` 相同的类型。如果存在这样的类型 C，则成员 `typedef-name type` 应表示（如果有）与 `common_type_t<C, R...>` 相同的类型。否则，不应有成员类型。

4 注释 B：尽管有第 20.15.2 节的规定，并依据 17.5.4.2.1，程序可以针对不同类型 T1 和 T2 特化 common_type<T1, T2>，使得 is_same_v<T1, decay_t<T1>> 和 is_same_v<T2, decay_t<T2>> 均为 true。[注意：当仅希望在模板参数之间进行显式转换时，需要此类特化。—— 结束注释] 此类特化不必具有名为 type 的成员，但如果有，该成员应为可访问且无歧义的 cv-未限定非引用类型 C 的 typedef-name，类型 T1 和 T2 均可显式转换为 C。此外，common_type_t<T1, T2> 应表示（如果有）与 common_type_t<T2, T1> 相同的类型。违反本注释规则无需诊断。

5 [示例：给定以下定义：

```
using PF1 = bool (&)();
using PF2 = short (*)(long);
struct S {
    operator PF2() const;
    double operator()(char, int&);
    void fn(long) const;
    char data;
};
using PMF = void (S::*)(long) const;
using PMD = char S::*;
```

以下断言将成立：

```
static_assert(is_same_v<result_of_t<&(int), short>, "Error">);
static_assert(is_same_v<result_of_t<&(unsigned char, int&), double>, "Error">);
static_assert(is_same_v<result_of_t<&PF1()>, bool>, "Error">);
static_assert(is_same_v<result_of_t<&PMF(unique_ptr<>&), int>, void>, "Error">);
static_assert(is_same_v<result_of_t<&PMD(3)>, char&>, "Error">);
static_assert(is_same_v<result_of_t<&PMD(const S&)>, const char&>, "Error">);
```

— 结束示例]

## 20.15.8 逻辑运算符特性 [meta.logical]

1 本小节描述了用于对其他类型特性应用逻辑运算符的类型特性。

```
template<class... B> struct conjunction : see below { };
```

2 类模板 conjunction 对其模板类型参数形成逻辑合取。

3 对于特化 conjunction<B1, ..., BN>，如果存在模板类型参数 Bi 使得 bool(Bi::value) 为 false，则实例化 conjunction<B1, ..., BN>::value 不需要为 j > i 实例化 Bj::value。[注意：这类似于内置运算符 && 的短路行为。—— 结束注释]

4 每个实例化 Bi::value 的模板类型参数应可用作基类，并应具有可转换为 bool、未被隐藏且在类型中无歧义可用的成员 value。

5 特化 conjunction<B1, ..., BN> 具有一个公开且无歧义的基类，该基类为

- 列表 true_type, B1, ..., BN 中第一个使得 bool(Bi::value) 为 false 的类型 Bi，或
- 如果不存在这样的 Bi，则为列表中的最后一个类型。

> [ 注意：这意味着 conjunction 的特化不一定继承自 true_type 或 false_type。—— 结束 注意]

基类的成员名称（conjunction 和 operator= 除外）不应被隐藏，并在 conjunction 中无歧义可用。

```
template<class... B> struct disjunction : see below { };
```

类模板 disjunction 对其模板类型参数形成逻辑析取。

对于特化 disjunction<B1, ..., BN>，如果存在模板类型参数 Bi 使得 bool(Bi::value) 为 true，则实例化 disjunction<B1, ..., BN>::value 不需要为 j > i 实例化 Bj::value。[注意：这类似于内置运算符 || 的短路行为。—— 结束注释]

每个实例化 Bi::value 的模板类型参数应可用作基类，并应具有可转换为 bool、未被隐藏且在类型中无歧义可用的成员 value。

特化 disjunction<B1, ..., BN> 具有一个公开且无歧义的基类，该基类为

- 列表 false_type, B1, ..., BN 中第一个使得 bool(Bi::value) 为 true 的类型 Bi，或
- 如果不存在这样的 Bi，则为列表中的最后一个类型。

> [ 注意：这意味着 disjunction 的特化不一定继承自 true_type 或 false_type。—— 结束 注意 ]

基类的成员名称（disjunction 和 operator= 除外）不应被隐藏，并在 disjunction 中无歧义可用。

```
template<class B> struct negation : see below { };
```

类模板 negation 对其模板类型参数形成逻辑否定。类型 negation<B> 是具有一个基特征 bool_constant<!bool(B::value)> 的单目类型特性。

## 20.16 编译时有理数运算

### 20.16.1 总则

本小节描述了 ratio 库。它提供了一个类模板 ratio，用于精确表示任何由类型 intmax_t 的编译时常量表示的分子和分母的有限有理数。

在本小节中，模板参数的名称用于表达类型要求。如果模板参数命名为 R1 或 R2，且模板实参不是 ratio 模板的特化，则程序构造不良。

### 20.16.2 头文件 <ratio> 概要

```
namespace std {
// 20.16.3, class template ratio
template <intmax_t N, intmax_t D = 1> class ratio;

// 20.16.4, ratio arithmetic
template <class R1, class R2> using ratio_add = see below;
template <class R1, class R2> using ratio_subtract = see below;
template <class R1, class R2> using ratio_multiply = see below;
template <class R1, class R2> using ratio_divide = see below;

// 20.16.5, ratio comparison
template <class R1, class R2> struct ratio_equal;
template <class R1, class R2> struct ratio_not_equal;
template <class R1, class R2> struct ratio_less;
```

