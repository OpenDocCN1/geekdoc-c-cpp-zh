

结果。

## 表 41 — 复合类型类别谓词

| 模板 | 条件 | 注释 |
|---|---|---|
| `template <class T> struct is_reference;` | T 是左值引用或右值引用 | |
| `template <class T> struct is_arithmetic;` | T 是算术类型 (3.9.1) | |
| `template <class T> struct is_fundamental;` | T 是基本类型 (3.9.1) | |
| `template <class T> struct is_object;` | T 是对象类型 (3.9) | |
| `template <class T> struct is_scalar;` | T 是标量类型 (3.9) | |
| `template <class T> struct is_compound;` | T 是复合类型 (3.9.2) | |
| `template <class T> struct is_member_pointer;` | T 是指向非静态数据成员或非静态成员函数的指针 | |

## 20.15.4.3 类型属性 [meta.unary.prop]

- 1 这些模板提供对类型的一些更重要属性的访问。

- 2 未指定库是否定义了这些模板的任何全特化或偏特化。

- 3 对于本小节中声明的所有类模板 X，如果且仅当 X 的语义要求该参数必须是完整类型，则用类模板特化作为模板实参实例化该模板可能会导致模板实参的隐式实例化。

- 4 为了定义本小节中的模板，对于任何类型 T，函数调用表达式 declval<T>() 被视为平凡 (3.9, 12) 的函数调用，在相应定义的上下文中不构成对 declval 的 odr-use (3.2)，不受 20.2.7 的限制。

## 表 42 — 类型属性谓词

| 模板 | 条件 | 前置条件 |
|---|---|---|
| `template <class T> struct is_const;` | T 是 const 限定的 (3.9.3) | |
| `template <class T> struct is_volatile;` | T 是 volatile 限定的 (3.9.3) | |
| `template <class T> struct is_trivial;` | T 是平凡类型 (3.9) | `remove_all_extents_t<T>` 应为完整类型或 `cv void`。 |
| `template <class T> struct is_trivially_copyable;` | T 是平凡可复制类型 (3.9) | `remove_all_extents_t<T>` 应为完整类型或 `cv void`。 |
| `template <class T> struct is_standard_layout;` | T 是标准布局类型 (3.9) | `remove_all_extents_t<T>` 应为完整类型或 `cv void`。 |
| `template <class T> struct is_pod;` | T 是 POD 类型 (3.9) | `remove_all_extents_t<T>` 应为完整类型或 cv void。 |
| `template <class T> struct is_empty;` | T 是类类型，但不是联合类型，除长度为 0 的位段外没有非静态数据成员，没有虚成员函数，没有虚基类，也没有使得 `is_empty_v<B>` 为 false 的基类 B。 | 如果 T 是非联合类类型，T 应为完整类型。 |
| `template <class T> struct is_polymorphic;` | T 是多态类 (10.3) | 如果 T 是非联合类类型，T 应为完整类型。 |
| `template <class T> struct is_abstract;` | T 是抽象类 (10.4) | 如果 T 是非联合类类型，T 应为完整类型。 |
| `template <class T> struct is_final;` | T 是标记了类虚拟说明符 final (类 9) 的类类型。[注：联合是可以标记为 final 的类类型。——注结束] | 如果 T 是类类型，T 应为完整类型。 |
| `template <class T> struct is_signed;` | 如果 `is_arithmetic_v<T>` 为 true，则结果与 `T(-1) < T(0)` 相同；否则为 false | |
| `template <class T> struct is_unsigned;` | 如果 `is_arithmetic_v<T>` 为 true，则结果与 `T(0) < T(-1)` 相同；否则为 false | |
| `template <class T, class... Args> struct is_constructible;` | 对于函数类型 T 或 cv void 类型 T，`is_constructible_v<T, Args...>` 为 false，否则参见下文 | T 和参数包 Args 中的所有类型应为完整类型、cv void 或未知边界的数组。 |
| `template <class T> struct is_default_constructible;` | `is_constructible_v<T>` 为 true。 | T 应为完整类型、cv void 或未知边界的数组。 |
| `template <class T> struct is_copy_constructible;` | 对于可引用类型 T (17.3.18)，结果与 `is_constructible_v<T, const T&>` 相同，否则为 false。 | T 应为完整类型、cv void 或未知边界的数组。 |
| `template <class T> struct is_move_constructible;` | 对于可引用类型 T，结果与 `is_constructible_v<T, T&&>` 相同，否则为 false。 | T 应为完整类型、cv void 或未知边界的数组。 |
| `template <class T, class U> struct is_assignable;` | 表达式 `declval<T>() = declval<U>()` 在作为未求值操作数 (第 5 章) 时是格式良好的。访问检查仿佛在与 T 和 U 无关的上下文中进行。仅考虑赋值表达式的直接上下文的有效性。[注：表达式的编译可能导致副作用，例如类模板特化和函数模板特化的实例化，隐式定义函数的生成，等等。此类副作用不在“直接上下文”中，可能导致程序格式错误。——注结束] | T 和 U 应为完整类型、cv void 或未知边界的数组。 |
| `template <class T> struct is_copy_assignable;` | 对于可引用类型 T，结果与 `is_assignable_v<T&, const T&>` 相同，否则为 false。 | T 应为完整类型、cv void 或未知边界的数组。 |
| `template <class T> struct is_move_assignable;` | 对于可引用类型 T，结果与 `is_assignable_v<T&, T&&>` 相同，否则为 false。 | T 应为完整类型、cv void 或未知边界的数组。 |
| `template <class T, class U> struct is_swappable_with;` | 表达式 `swap<declval<T>(), declval<U>()>` 和 `swap<declval<U>(), declval<T>()>` 在作为未求值操作数 (第 5 章) 且在可交换值的重载解析上下文 (17.5.3.2) 中时，各自都是格式良好的。访问检查仿佛在与 T 和 U 无关的上下文中进行。仅考虑 swap 表达式的直接上下文的有效性。[注：表达式的编译可能导致副作用，例如类模板特化和函数模板特化的实例化，隐式定义函数的生成，等等。此类副作用不在“直接上下文”中，可能导致程序格式错误。——注结束] | T 和 U 应为完整类型、cv void 或未知边界的数组。 |
| `template <class T> struct is_swappable;` | 对于可引用类型 T，结果与 `is_swappable_with<T&, T&>` 相同，否则为 false。 | T 应为完整类型、cv void 或未知边界的数组。 |
| `template <class T> struct is_destructible;` | 要么 T 是引用类型，要么 T 是完整对象类型，其中表达式 `declval<U&>().~U()` 在作为未求值操作数 (第 5 章) 时是格式良好的，其中 U 是 `remove_all_extents<T>`。 | T 应为完整类型、cv void 或未知边界的数组。 |
| `template <class T, class... Args> struct is_trivially_constructible;` | `is_constructible_v<T, Args...>` 为 true，且如下定义的 is_constructible 的变量定义已知不调用任何非平凡 (3.9, 12) 操作。 | `T 和参数包 Args 中的所有类型应为完整类型、cv void 或未知边界的数组。` |
| `template <class T> struct is_trivially_default_constructible;` | `is_trivially_constructible_v<T>` 为 true。 | `T 应为完整类型、cv void 或未知边界的数组。` |
| `template <class T> struct is_trivially_copy_constructible;` | 对于可引用类型 T，结果与 `is_trivially_constructible_v<T, const T&>` 相同，否则为 false。 | `T 应为完整类型、cv void 或未知边界的数组。` |
| `template <class T> struct is_trivially_move_constructible;` | 对于可引用类型 T，结果与 `is_trivially_constructible_v<T, T&&>` 相同，否则为 false。 | `T 应为完整类型、cv void 或未知边界的数组。` |
| `template <class T, class U> struct is_trivially_assignable;` | `is_assignable_v<T, U>` 为 true，且如 is_assignable 所定义的赋值已知不调用任何非平凡 (3.9, 12) 操作。 | `T 和 U 应为完整类型、cv void 或未知边界的数组。` |
| `template <class T> struct is_trivially_copy_assignable;` | 对于可引用类型 T，结果与 `is_trivially_assignable_v<T&, const T&>` 相同，否则为 false。 | `T 应为完整类型、cv void 或未知边界的数组。` |
| `template <class T> struct is_trivially_move_assignable;` | 对于可引用类型 T，结果与 `is_trivially_assignable_v<T&, T&&>` 相同，否则为 false。 | `T 应为完整类型、cv void 或未知边界的数组。` |
| `template <class T> struct is_trivially_destructible;` | `is_destructible_v<T>` 为 true，且指示的析构函数已知是平凡的。 | `T 应为完整类型、cv void 或未知边界的数组。` |

