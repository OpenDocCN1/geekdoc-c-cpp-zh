

### Table 45 — Const-volatile 修改（续）

| Template | Comments |
|---|---|
| `template <class T> struct remove_volatile;` | 成员 typedef 类型与 T 相同，只是移除了任何顶层 volatile 限定符。[示例：`remove_volatile_t<const volatile int>` 求值为 `const int`，而 `remove_volatile_t<volatile int*>` 求值为 `volatile int*`。— 示例结束] |
| `template <class T> struct remove_cv;` | 成员 typedef 类型应与 T 相同，只是移除了任何顶层 cv 限定符。[示例：`remove_cv_t<const volatile int>` 求值为 `int`，而 `remove_cv_t<const volatile int*>` 求值为 `const volatile int*`。— 示例结束] |
| `template <class T> struct add_const;` | 如果 T 是引用、函数或顶层 const 限定类型，则 type 命名与 T 相同的类型，否则为 `T const`。 |
| `template <class T> struct add_volatile;` | 如果 T 是引用、函数或顶层 volatile 限定类型，则 type 命名与 T 相同的类型，否则为 `T volatile`。 |
| `template <class T> struct add_cv;` | 成员 typedef 类型命名与 `add_const_t<add_volatile_t<T>>` 相同的类型。 |

## 23.15.7.2 引用修改

### Table 46 — 引用修改

| Template | Comments |
|---|---|
| `template <class T> struct remove_reference;` | 如果 T 是 T1 的引用，则成员 typedef 类型命名 T1；否则，type 命名 T。 |
| `template <class T> struct add_lvalue_reference;` | 如果 T 命名一个可引用类型（20.3.18），则成员 typedef 类型命名 `T&`；否则，type 命名 T。[注：此规则反映了引用折叠（11.3.2）的语义。— 注结束] |
| `template <class T> struct add_rvalue_reference;` | 如果 T 命名一个可引用类型，则成员 typedef 类型命名 `T&&`；否则，type 命名 T。[注：此规则反映了引用折叠（11.3.2）的语义。例如，当类型 T 命名类型 `T1&` 时，类型 `add_rvalue_reference_t<T>` 不是右值引用。— 注结束] |

## 23.15.7.3 符号修改

### Table 47 — 符号修改

| Template | Comments |
|---|---|
| `template <class T> struct make_signed;` | 如果 T 命名一个（可能带 cv 限定的）有符号整数类型（6.9.1），则成员 typedef `type` 命名类型 T；否则，如果 T 命名一个（可能带 cv 限定的）无符号整数类型，则 `type` 命名相应的有符号整数类型，具有与 T 相同的 cv 限定符；否则，`type` 命名具有最小等级（7.15）且满足 `sizeof(T) == sizeof(type)` 的有符号整数类型，具有与 T 相同的 cv 限定符。<br>_要求：_ T 应为（可能带 cv 限定的）整型或枚举类型，但不能是 bool 类型。 |
| `template <class T> struct make_unsigned;` | 如果 T 命名一个（可能带 cv 限定的）无符号整数类型（6.9.1），则成员 typedef `type` 命名类型 T；否则，如果 T 命名一个（可能带 cv 限定的）有符号整数类型，则 `type` 命名相应的无符号整数类型，具有与 T 相同的 cv 限定符；否则，`type` 命名具有最小等级（7.15）且满足 `sizeof(T) == sizeof(type)` 的无符号整数类型，具有与 T 相同的 cv 限定符。<br>_要求：_ T 应为（可能带 cv 限定的）整型或枚举类型，但不能是 bool 类型。 |

## 23.15.7.4 数组修改

### Table 48 — 数组修改

| Template | Comments |
|---|---|
| `template <class T> struct remove_extent;` | 如果 T 命名类型“U 的数组”，则成员 typedef `type` 应为 U，否则为 T。[_注：_ 对于多维数组，仅移除第一个数组维度。对于类型“const U 的数组”，生成的类型是 const U。— _注结束_] |
| `template <class T> struct remove_all_extents;` | 如果 T 是“U 的多维数组”，则生成的成员 typedef 类型是 U，否则为 T。 |

```cpp
// the following assertions hold:
assert((is_same_v<remove_extent_t<int>, int>));
assert((is_same_v<remove_extent_t<int[2]>, int>));
assert((is_same_v<remove_extent_t<int[2][3]>, int[3]>));
assert((is_same_v<remove_extent_t<int[][3]>, int[3]>));
```

```cpp
// the following assertions hold:
assert((is_same_v<remove_all_extents_t<int>, int>));
assert((is_same_v<remove_all_extents_t<int[2]>, int>));
assert((is_same_v<remove_all_extents_t<int[2][3]>, int>));
assert((is_same_v<remove_all_extents_t<int[][3]>, int>));
```

-- 示例结束]

## 23.15.7.5 指针修改

| Template | Comments |
| :--- | :--- |
| `template <class T> struct remove_pointer;` | 如果 T 的类型为“（可能带 cv 限定的）指向 T1 的指针”，则成员 typedef 类型命名 T1；否则，它命名 T。 |
| `template <class T> struct add_pointer;` | 如果 T 命名一个可引用类型（20.3.18）或 cv void 类型，则成员 typedef 类型命名与 `remove_reference_t<T>*` 相同的类型；否则，type 命名 T。 |

## 23.15.7.6 其他转换

| Template | Comments |
| :--- | :--- |
| `template <size_t Len, size_t Align = default-alignment> struct aligned_storage;` | `default-alignment` 的值应为任何大小不大于 Len（6.9）的 C++ 对象类型的最严格对齐要求。成员 typedef 类型应为一种 POD 类型，适用于作为任何大小不超过 Len 且对齐为 Align 的约数的对象的未初始化存储。<br>**要求：** Len 不得为零。Align 应等于某个类型 T 的 `alignof(T)` 或 `default-alignment`。 |
| `template <size_t Len, class... Types> struct aligned_union;` | 成员 typedef 类型应为一种 POD 类型，适用于作为 Types 中列出的任何类型的对象的未初始化存储；其大小应至少为 Len。静态成员 `aligned_value` 应为 `size_t` 类型的整型常量，其值为 Types 中列出的所有类型的最严格对齐。<br>**要求：** 至少提供一个类型。 |
| `template <class T> struct decay;` | 令 U 为 `remove_reference_t<T>`。如果 `is_array_v<U>` 为 true，则成员 typedef 类型应等于 `remove_extent_t<U>*`。如果 `is_function_v<U>` 为 true，则成员 typedef 类型应等于 `add_pointer_t<U>`。否则，成员 typedef 类型等于 `remove_cv_t<U>`。[_注：_ 此行为类似于在将左值表达式用作值时应用的左值到右值（7.1）、数组到指针（7.2）和函数到指针（7.3）转换，但也会从类类型中剥离 cv 限定符，以更紧密地模拟按值传递参数。— _注结束_] |
| `template <bool B, class T = void> struct enable_if;` | 如果 B 为 true，则成员 typedef 类型应等于 T；否则，不得有成员类型。 |
| `template <bool B, class T, class F> struct conditional;` | 如果 B 为 true，则成员 typedef 类型应等于 T。如果 B 为 false，则成员 typedef 类型应等于 F。 |
| `template <class... T> struct common_type;` | 除非对此特性进行特化（如下文 B 注中指定），否则成员类型应按下文 A 注中指定的方式定义或省略。如果省略，则不得有成员类型。参数包 T 中的每个类型应为完整类型、`cv void` 或未知边界的数组。 |

### Table 50 — 其他转换（续）

| Template | Comments |
|---|---|
| `template <class T> struct underlying_type;` | 成员 typedef 类型命名 T 的底层类型。要求：T 应为完整的枚举类型（10.2） |
| `template <class Fn, class... ArgTypes> struct invoke_result;` | 如果表达式 `INVOKE(declval<Fn>(), declval<ArgTypes>()...)` 在被视为未求值操作数（第 8 章）时格式正确，则成员 typedef 类型命名类型 `decltype(INVOKE(declval<Fn>(), declval<ArgTypes>()...))`；否则，不得有成员类型。访问检查仿佛在与 Fn 和 ArgTypes 无关的上下文中执行。仅考虑表达式直接上下文的有效性。[注：表达式的编译可能导致副作用，例如类模板特化和函数模板特化的实例化、隐式定义函数的生成等。此类副作用不在“直接上下文”中，可能导致程序格式错误。— 注结束] 要求：Fn 和参数包 ArgTypes 中的所有类型应为完整类型、cv void 或未知边界的数组。 |

1 [注：典型实现会将 aligned_storage 定义为：
```
template <size_t Len, size_t Alignment>
struct aligned_storage {
  typedef struct {
    alignas(Alignment) unsigned char _data[Len];
  } type;
};
```
— 注结束]

2 是否支持任何扩展对齐由实现定义（6.11）。

3 A 注：对于应用于类型参数包 T 的 common_type 特性，成员类型应按以下方式定义或不存在：

- (3.1) — 如果 `sizeof... (T)` 为零，则不得有成员类型。
- (3.2) — 如果 `sizeof... (T)` 为一，令 T0 表示构成参数包 T 的唯一类型。成员 typedef 名称 type 应表示与 `common_type_t<T0, T0>` 相同的类型（如果有）；否则不得有成员类型。
- (3.3) — 如果 `sizeof... (T)` 为二，令构成 T 的第一个和第二个类型分别表示为 T1 和 T2，并令 D1 和 D2 分别表示与 `decay_t<T1>` 和 `decay_t<T2>` 相同的类型。
  - (3.3.1) — 如果 `is_same_v<T1, D1>` 为 false 或 `is_same_v<T2, D2>` 为 false，令 C 表示与 `common_type_t<D1, D2>` 相同的类型（如果有）。
  - (3.3.2) — 否则，令 C 表示与 `decay_t<decltype(false ? declval<D1>() : declval<D2>()))` 相同的类型（如果有）。
    [注：如果存在 `common_type<D1, D2>` 的特化，则不适用此规则。— 注结束]
  在任一情况下，成员 typedef 名称 type 应表示与 C 相同的类型（如果有）。否则，不得有成员类型。
- (3.4) — 如果 `sizeof... (T)` 大于二，令 T1、T2 和 R 分别表示第一个、第二个和

