

### 表 42 — 类型属性谓词（续）

| 模板 | 条件 | 前置条件 |
| :--- | :--- | :--- |
| `template <class T> struct is_nothrow_destructible;` | `is_destructible_v<T> is true and the indicated destructor is known not to throw any exceptions (8.3.7).` | `T shall be a complete type, cv void, or an array of unknown bound.` |
| `template <class T> struct has_virtual_destructor;` | `T has a virtual destructor (15.4)` | `If T is a non-union class type, T shall be a complete type.` |
| `template <class T> struct has_unique_object_representations;` | `For an array type T, the same result as has_unique_object_representations_v<remove_all_extents_t<T>>, otherwise see below.` | `T shall be a complete type, cv void, or an array of unknown bound.` |

```
is_const_v<const volatile int> // true
is_const_v<const int*> // false
is_const_v<const int&> // false
is_const_v<const int[3]> // false
is_const_v<int const [3]> // false
```

```
remove_const_t<const volatile int> // volatile int
remove_const_t<const int* const> // const int*
remove_const_t<const int&> // const int&
remove_const_t<const int[3]> // int[3]
```

```
// Given:
struct P final { };
union U1 { };
union U2 final { };
// the following assertions hold:
static_assert(is_final_v<int>);
static_assert(is_final_v<P>);
static_assert(is_final_v<U1>);
static_assert(is_final_v<U2>);
```

模板特例化 `is_constructible<T, Args...>` 的谓词条件当且仅当以下针对某个虚构变量 `t` 的变量定义是良构时才满足：
`T t(declval<Args>()...);`
[注意：这些标记永远不会被解释为函数声明。——结束注意] 访问检查仿佛在与 T 及任何 Args 无关的上下文中执行。仅考虑变量初始化的直接上下文的有效性。[注意：初始化的求值可能导致副作用，例如类模板特例化和函数模板特例化的实例化、隐式定义函数的生成等。此类副作用不属于“直接上下文”，并可能导致程序不良构。——结束注意]

- 9 模板特例化 `has_unique_object_representations<T>` 的谓词条件当且仅当以下情况成立时才满足：
  - (9.1) — T 是平凡可复制的，且
  - (9.2) — 任何两个值相同的类型 T 的对象具有相同的对象表示，其中数组或非联合类类型的两个对象若其各自的直接子对象序列具有相同的值，则被视为具有相同的值，联合类型的两个对象若具有相同的活动成员且对应成员具有相同的值，则被视为具有相同的值。

满足此条件的标量类型集合由实现定义。[注意：如果类型具有填充位，则该条件不成立；否则，该条件对无符号整型类型成立。——结束注意]

## 23.15.5 类型属性查询

1 本小节包含可用于在编译时查询类型属性的模板。

| 模板 | 值 |
|---|---|
| `template <class T> struct alignment_of;` | `alignof(T). Requires: alignof(T) shall be a valid expression (8.3.6)` |
| `template <class T> struct rank;` | `If T names an array type, an integer value representing the number of dimensions of T; otherwise, 0.` |
| `template <class T, unsigned I = 0> struct extent;` | `If T is not an array type, or if it has less rank than or equal to I, or if I is 0 and T has type “array of unknown bound of U”, then 0; otherwise, the bound (11.3.4) of the I’th dimension of T, where indexing is zero-based.` |

2 这些模板中的每一个都应是一个 UnaryTypeTrait（23.15.1），其基特性为 integral_constant<size_t, Value>。

3 [示例：// 以下断言成立：assert(rank_v<int> == 0); assert(rank_v<int[2]> == 1); assert(rank_v<int[4][2]> == 2); — 示例结束]

4 [示例：// 以下断言成立：assert(extent_v<int> == 0); assert(extent_v<int[2]> == 2); assert(extent_v<int[2][4]> == 2); assert(extent_v<int[1][4]> == 0); assert(extent_v<int, 1> == 0); assert(extent_v<int[2], 1> == 0); assert(extent_v<int[2][4], 1> == 4); assert(extent_v<int[4], 1> == 4); — 示例结束]

## 23.15.6 类型之间的关系 [meta.rel]

1 本小节包含可用于在编译时查询类型之间关系的模板。

2 这些模板中的每一个都应是一个 BinaryTypeTrait（23.15.1），如果相应条件为真，则其基特性为 true_type，否则为 false_type。

### 表 44 — 类型关系谓词

| 模板 | 条件 | 注释 |
|---|---|---|
| `template <class T, class U> struct is_same;` | T 和 U 指定具有相同 cv 限定符的相同类型 | |
| `template <class Base, class Derived> struct is_base_of;` | Base 是 Derived 的基类（第 13 章），不考虑 cv 限定符，或者 Base 和 Derived 不是联合体且指定不考虑 cv 限定符的相同类类型 | 如果 Base 和 Derived 是非联合类类型且不是同一类型的可能 cv 限定版本，则 Derived 应为完整类型。[注意：即使基类是私有、受保护或歧义的，它们仍然是基类。——结束注意] |
| `template <class From, class To> struct is_convertible;` | 参见下文 | From 和 To 应为完整类型、未知边界的数组或 cv void 类型。 |
| `template <class Fn, class... ArgTypes> struct is_invocable;` | 当作为未求值操作数处理时，表达式 INVOKE(declval<Fn>(), declval<ArgTypes>()...) 是良构的 | Fn 和参数包 ArgTypes 中的所有类型应为完整类型、cv void 或未知边界的数组。 |
| `template <class R, class Fn, class... ArgTypes> struct is_invocable_r;` | 当作为未求值操作数处理时，表达式 INVOKE<R>(declval<Fn>(), declval<ArgTypes>()...) 是良构的 | Fn、R 和参数包 ArgTypes 中的所有类型应为完整类型、cv void 或未知边界的数组。 |
| `template <class Fn, class... ArgTypes> struct is_nothrow_invocable;` | is_invocable_v<Fn, ArgTypes...> 为真，且表达式 INVOKE(declval<Fn>(), declval<ArgTypes>()...) 已知不会抛出任何异常 | Fn 和参数包 ArgTypes 中的所有类型应为完整类型、cv void 或未知边界的数组。 |
| `template <class R, class Fn, class... ArgTypes> struct is_nothrow_invocable_r;` | is_invocable_r_v<R, Fn, ArgTypes...> 为真，且表达式 INVOKE<R>(declval<Fn>(), declval<ArgTypes>()...) 已知不会抛出任何异常 | Fn、R 和参数包 ArgTypes 中的所有类型应为完整类型、cv void 或未知边界的数组。 |

为定义本小节中的模板，对于任何类型 T，函数调用表达式 `declval<T>()` 被视为一个平凡（6.9, 15）函数调用，在相应定义的上下文中不构成对 `declval` 的 odr-use（6.2），不受 23.2.7 限制的影响。

[示例:]
```
struct B { };
struct B1 : B { };
struct B2 : B { };
struct D : private B1, private B2 { };

is_base_of_v<B, D> // true
is_base_of_v<const B, D> // true
is_base_of_v<B, const B> // true
is_base_of_v<volatile B, const B> // true
is_base_of_v<B, D> // false
is_base_of_v<B&, D> // false
is_base_of_v<B[3], B[3]> // false
is_base_of_v<int, int> // false
— 示例结束]
```

模板特例化 `is_convertible<From, To>` 的谓词条件当且仅当以下代码中的返回表达式（包括向函数返回类型的任何隐式转换）是良构时才满足：

```
To test() {
return declval<From>();
}
```

> [注意：此要求对引用类型、void 类型、数组类型和函数类型给出明确定义的结果。——结束注意] 访问检查在与 To 和 From 无关的上下文中执行。仅考虑返回语句表达式的直接上下文（包括返回对象或引用的初始化）的有效性。[注意：初始化可能导致副作用，例如类模板特例化和函数模板特例化的实例化、隐式定义函数的生成等。此类副作用不属于“直接上下文”，并可能导致程序不良构。——结束注意]

## 23.15.7 类型之间的转换

本小节包含可遵循某些预定义规则将一种类型转换为另一种类型的模板。

本小节中的每个模板都应是一个 TransformationTrait（23.15.1）。

### 23.15.7.1 const-volatile 修改

### 表 45 — const-volatile 修改

| 模板 | 注释 |
|---|---|
| `template <class T> struct remove_const;` | 成员 typedef type 指定与 T 相同的类型，但移除了任何顶层 const 限定符。[示例：remove_const_t<const volatile int> 求值为 volatile int，而 remove_const_t<const int*> 求值为 const int*。——示例结束] |

