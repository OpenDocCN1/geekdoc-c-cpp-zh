

```
is_base_of_v<const B, D> // true
is_base_of_v<B, const D> // true
is_base_of_v<B, const B> // true
is_base_of_v<D, B> // false
is_base_of_v<B&, D&> // false
is_base_of_v<const B[3], D[3]> // false
is_base_of_v<int, int> // false
— end example
```

5 如果且仅当以下代码中的返回表达式（包括向函数返回类型的任何隐式转换）是格式正确的，则模板特化 `is_convertible<From, To>` 的谓词条件应得到满足：

```
To test() {
  return declval<From>();
}
```

[注：此要求对引用类型、void 类型、数组类型和函数类型给出明确定义的结果。——注结束] 访问检查在与 `To` 和 `From` 无关的上下文中执行。仅考虑返回语句中 *表达式* 的直接上下文的有效性（包括返回对象或引用的初始化）。[注：初始化可能导致副作用，例如类模板特化和函数模板特化的实例化、隐式定义函数的生成等。此类副作用不在“直接上下文”中，并可能导致程序格式不正确。——注结束]

## 20.15.7 类型之间的转换

1 本小节包含可用于遵循某些预定义规则将一种类型转换为另一种类型的模板。

2 本小节中的每个模板都应是一个 `TransformationTrait`（20.15.1）。

### 20.15.7.1 const-易失性修改

表 45 — const-易失性修改

| 模板 | 注释 |
|---|---|
| `template <class T><br>struct remove_const;` | 成员 typedef 类型应与 `T` 相同，但已移除任何顶层 const 限定符。[示例：`remove_const_t<const volatile int>` 求值为 `volatile int`，而 `remove_const_t<const int*>` 求值为 `const int*`。——示例结束] |
| `template <class T><br>struct remove_volatile;` | 成员 typedef 类型应与 `T` 相同，但已移除任何顶层 volatile 限定符。[示例：`remove_volatile_t<const volatile int>` 求值为 `const int`，而 `remove_volatile_t<volatile int*>` 求值为 `volatile int*`。——示例结束] |
| `template <class T><br>struct remove_cv;` | 成员 typedef 类型应与 `T` 相同，但已移除任何顶层 cv 限定符。[示例：`remove_cv_t<const volatile int>` 求值为 `int`，而 `remove_cv_t<const volatile int*>` 求值为 `const volatile int*`。——示例结束] |
| `template <class T><br>struct add_const;` | 如果 `T` 是引用、函数或顶层 const 限定类型，则 type 应与 `T` 相同；否则为 `T const`。 |
| `template <class T><br>struct add_volatile;` | 如果 `T` 是引用、函数或顶层 volatile 限定类型，则 type 应与 `T` 相同；否则为 `T volatile`。 |
| `template <class T><br>struct add_cv;` | 成员 typedef 类型应与 add_const_t<add_volatile_t<T>> 相同。 |

### 20.15.7.2 引用修改

表 46 — 引用修改

| 模板 | 注释 |
|---|---|
| `template <class T><br>struct remove_reference;` | 如果 T 的类型为“指向 T1 的引用”，则成员 typedef 类型应命名为 T1；否则，type 应命名为 T。 |
| `template <class T><br>struct add_lvalue_reference;` | 如果 T 命名一个可引用类型（17.3.18），则成员 typedef 类型应命名为 T&；否则，type 应命名为 T。[注：此规则反映了引用折叠（8.3.2）的语义。——注结束] |
| `template <class T><br>struct add_rvalue_reference;` | 如果 T 命名一个可引用类型，则成员 typedef 类型应命名为 T&&；否则，type 应命名为 T。[注：此规则反映了引用折叠（8.3.2）的语义。例如，当类型 T 命名类型 T1& 时，类型 add_rvalue_reference_t<T> 不是右值引用。——注结束] |

### 20.15.7.3 符号修改

表 47 — 符号修改

| 模板 | 注释 |
|---|---|
| `template <class T><br>struct make_signed;` | 如果 T 命名一个（可能带 cv 限定的）有符号整数类型（3.9.1），则成员 typedef 类型应命名为类型 T；否则，如果 T 命名一个（可能带 cv 限定的）无符号整数类型，则 type 应命名相应的有符号整数类型，并与 T 具有相同的 cv 限定符；否则，type 应命名与 T 具有相同等级（4.15）且 sizeof(T) == sizeof(type) 的有符号整数类型，并与 T 具有相同的 cv 限定符。要求：T 应为（可能带 cv 限定的）整型或枚举类型，但不能是 bool 类型。 |
| `template <class T><br>struct make_unsigned;` | 如果 T 命名一个（可能带 cv 限定的）无符号整数类型（3.9.1），则成员 typedef 类型应命名为类型 T；否则，如果 T 命名一个（可能带 cv 限定的）有符号整数类型，则 type 应命名相应的无符号整数类型，并与 T 具有相同的 cv 限定符；否则，type 应命名具有最小等级（4.15）且 sizeof(T) == sizeof(type) 的无符号整数类型，并与 T 具有相同的 cv 限定符。要求：T 应为（可能带 cv 限定的）整型或枚举类型，但不能是 bool 类型。 |

### 20.15.7.4 数组修改 [meta.trans.arr]

表 48 — 数组修改

| 模板 | 注释 |
| :--- | :--- |
| `template <class T> struct remove_extent;` | 如果 T 命名类型“U 的数组”，则成员 typedef `type` 应为 U；否则为 T。[注：对于多维数组，仅移除第一个数组维度。对于类型“const U 的数组”，结果类型为 const U。——注结束] |
| `template <class T> struct remove_all_extents;` | 如果 T 是“U 的多维数组”，则结果成员 typedef 类型为 U；否则为 T。 |

1 [示例：
// 以下断言成立：
assert((is_same<remove_extent_t<int>, int>));
assert((is_same<remove_extent_t<int[2]>, int>));
assert((is_same<remove_extent_t<int[2][3]>, int[3]>));
assert((is_same<remove_extent_t<int[1][3]>, int[3]>));
— 示例结束]

2 [示例：
// 以下断言成立：
assert((is_same<remove_all_extents_t<int>, int>));
assert((is_same<remove_all_extents_t<int[2]>, int>));
assert((is_same<remove_all_extents_t<int[2][3]>, int>));
assert((is_same<remove_all_extents_t<int[1][3]>, int>));
— 示例结束]

### 20.15.7.5 指针修改 [meta.trans.ptr]

表 49 — 指针修改

| 模板 | 注释 |
| :--- | :--- |
| `template <class T> struct remove_pointer;` | 如果 T 的类型为“（可能带 cv 限定的）指向 T1 的指针”，则成员 typedef 类型应命名为 T1；否则，它应命名为 T。 |
| `template <class T> struct add_pointer;` | 如果 T 命名一个可引用类型（17.3.18）或 cv void 类型，则成员 typedef 类型应与 `remove_reference_t<T>*` 相同；否则，type 应命名为 T。 |

### 20.15.7.6 其他转换

| 模板 | 注释 |
| :--- | :--- |
| `template <size_t Len, size_t Align = default-alignment> struct aligned_storage;` | `default-alignment` 的值应为大小不大于 `Len`（3.9）的任何 C++ 对象类型的最严格对齐要求。成员 typedef 类型应为一种 POD 类型，适用于作为大小最多为 `Len` 且对齐是 `Align` 的约数的任何对象的未初始化存储。要求：Len 不得为零。Align 应等于某个类型 T 的 alignof(T) 或 default-alignment。 |
| `template <size_t Len, class... Types> struct aligned_union;` | 成员 typedef 类型应为一种 POD 类型，适用于作为 Types 中列出的任何类型的对象的未初始化存储；其大小应至少为 Len。静态成员 alignment_value 应为 integral constant 类型 size_t，其值为 Types 中列出的所有类型的最严格对齐。要求：至少提供一个类型。 |
| `template <class T> struct decay;` | 令 U 为 remove_reference<T>。如果 is_array_v<U> 为 true，则成员 typedef 类型应等于 remove_extent_t<U>。如果 is_function_v<U> 为 true，则成员 typedef 类型应等于 add_pointer_t<U>。否则，成员 typedef 类型等于 remove_cv_t<U>。[注：此行为类似于当左值表达式用作右值时应用的值到值（4.1）、数组到指针（4.2）和函数到指针（4.3）转换，但也会从类类型中剥离 cv 限定符，以更紧密地模拟按值传递参数。——注结束] |
| `template <bool B, class T = void> struct enable_if;` | 如果 B 为 true，则成员 typedef 类型应等于 T；否则，不应有成员类型。 |
| `template <bool B, class T, class F> struct conditional;` | 如果 B 为 true，则成员 typedef 类型应等于 T。如果 B 为 false，则成员 typedef 类型应等于 F。 |
| `template <class... T> struct common_type;` | 除非对此特性进行特化（如下文 B 注所述），否则成员类型应按下文 A 注所述定义或省略。如果省略，则不应有成员类型。参数包 T 中的每个类型应为完整类型、cv void 或未知边界的数组。 |
| `template <class T> struct underlying_type;` | 成员 typedef 类型应命名 T 的底层类型。要求：T 应为完整枚举类型（7.2）。

