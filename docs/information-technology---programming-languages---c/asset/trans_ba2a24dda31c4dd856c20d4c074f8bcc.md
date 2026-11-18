

满足如下要求：表达式 h(k) 不得抛出异常，除非 hash<Key> 是依赖于至少一个用户定义类型的用户定义特化。其中 h 是类型 hash<Key> 的对象，k 是类型 Key 的对象。

```
template <> struct hash<bool>;
template <> struct hash<char>;
template <> struct hash<signed char>;
template <> struct hash<unsigned char>;
template <> struct hash<char16_t>;
template <> struct hash<char32_t>;
template <> struct hash<wchar_t>;
template <> struct hash<short>;
template <> struct hash<int>;
template <> struct hash<signed short>;
template <> struct hash<unsigned short>;
template <> struct hash<signed int>;
template <> struct hash<unsigned int>;
template <> struct hash<signed long>;
template <> struct hash<long>;
template <> struct hash<signed long long>;
template <> struct hash<long long>;
template <> struct hash<float>;
template <> struct hash<double>;
template <> struct hash<long double>;
template <class T> struct hash<T*>;
```

2 要求：模板特化应满足类模板 hash（20.8.12）的要求。

## 20.9 元编程与类型特性 [meta]

1 本小节描述了 C++ 程序（尤其是在模板中）使用的组件，用于支持尽可能广泛的类型范围、优化模板代码用法、检测与类型相关的用户错误，并在编译时执行类型推断和转换。它包括类型分类特性、类型属性检查特性和类型转换。类型分类特性描述了所有可能的 C++ 类型的完整分类体系，并说明给定类型属于该分类体系中的哪个位置。类型属性检查特性允许检查类型或类型组合的重要特征。类型转换允许操纵类型的某些属性。

### 20.9.1 要求 [meta.rqmts]

1 UnaryTypeTrait 描述类型的一个属性。它应是一个类模板，接受一个模板类型参数，并可选地接受有助于定义所描述属性的其他参数。它应是 DefaultConstructible、CopyConstructible，并且公开且无歧义地（直接或间接）派生自其 BaseCharacteristic，后者是模板 integral_constant（20.9.3）的一个特化，传递给模板 integral_constant 的参数由所描述特定属性的要求确定。BaseCharacteristic 的成员名称不得被隐藏，并且应在 UnaryTypeTrait 中无歧义地可用。

2 BinaryTypeTrait 描述两种类型之间的关系。它应是一个类模板，接受两个模板类型参数，并可选地接受有助于定义所描述关系的其他参数。它应是 DefaultConstructible、CopyConstructible，并且公开且无歧义地（直接或间接）派生自其 BaseCharacteristic，后者是模板 integral_constant（20.9.3）的一个特化，传递给模板 integral_constant 的参数由所描述特定关系的要求确定。BaseCharacteristic 的成员名称不得被隐藏，并且应在 BinaryTypeTrait 中无歧义地可用。

3 TransformationTrait 修改类型的一个属性。它应是一个类模板，接受一个模板类型参数，并可选地接受有助于定义修改的其他参数。它应定义一个嵌套的具名类型，该类型为修改后类型的同义词。

### 20.9.2 头文件 <type_traits> 概要 [meta.type.synop]

```
namespace std {
// 20.9.3, helper class:
template <class T, T v> struct integral_constant;
typedef integral_constant<bool, true> true_type;
typedef integral_constant<bool, false> false_type;
```

```
// 20.9.4.1, primary type categories:
template <class T> struct is_void;
template <class T> struct is_integral;
template <class T> struct is_floating_point;
template <class T> struct is_array;
template <class T> struct is_pointer;
template <class T> struct is_lvalue_reference;
template <class T> struct is_rvalue_reference;
template <class T> struct is_member_object_pointer;
template <class T> struct is_member_function_pointer;
template <class T> struct is_enum;
template <class T> struct is_union;
template <class T> struct is_class;
template <class T> struct is_function;
```

```
// 20.9.4.2, composite type categories:
template <class T> struct is_reference;
template <class T> struct is_arithmetic;
template <class T> struct is_fundamental;
template <class T> struct is_object;
template <class T> struct is_scalar;
template <class T> struct is_compound;
template <class T> struct is_member_pointer;
```

```
// 20.9.4.3, type properties:
template <class T> struct is_const;
template <class T> struct is_volatile;
template <class T> struct is_trivial;
template <class T> struct is_trivially_copyable;
template <class T> struct is_standard_layout;
template <class T> struct is_pod;
template <class T> struct is_literal_type;
template <class T> struct is_empty;
template <class T> struct is_polymorphic;
template <class T> struct is_abstract;
template <class T> struct is_signed;
template <class T> struct is_unsigned;
template <class T, class... Args> struct is_constructible;
template <class T> struct is_default_constructible;
template <class T> struct is_copy_constructible;
template <class T> struct is_move_constructible;
```

```
template <class T, class U> struct is_assignable;
template <class T> struct is_copy_assignable;
template <class T> struct is_move_assignable;
```

```
template <class T> struct is_destructible;
template <class T, class... Args> struct is_trivially_constructible;
template <class T> struct is_trivially_default_constructible;
template <class T> struct is_trivially_copy_constructible;
template <class T> struct is_trivially_move_constructible;

template <class T, class U> struct is_trivially_assignable;
template <class T> struct is_trivially_copy_assignable;
template <class T> struct is_trivially_move_assignable;
template <class T> struct is_trivially_destructible;
```

```
template <class T, class... Args> struct is_nothrow_constructible;
template <class T> struct is_nothrow_default_constructible;
template <class T> struct is_nothrow_copy_constructible;
template <class T> struct is_nothrow_move_constructible;

template <class T, class U> struct is_nothrow_assignable;
template <class T> struct is_nothrow_copy_assignable;
template <class T> struct is_nothrow_move_assignable;

template <class T> struct is_nothrow_destructible;
template <class T> struct has_virtual_destructor;
```

```
// 20.9.5, type property queries:
template <class T> struct alignment_of;
template <class T> struct rank;
template <class T, unsigned I = 0> struct extent;
```

```
// 20.9.6, type relations:
template <class T, class U> struct is_same;
template <class Base, class Derived> struct is_base_of;
template <class From, class To> struct is_convertible;
```

```
// 20.9.7.1, const-volatile modifications:
template <class T> struct remove_const;
template <class T> struct remove_volatile;
template <class T> struct remove_cv;
template <class T> struct add_const;
template <class T> struct add_volatile;
template <class T> struct add_cv;
```

```
// 20.9.7.2, reference modifications:
template <class T> struct remove_reference;
template <class T> struct add_lvalue_reference;
template <class T> struct add_rvalue_reference;
```

```
// 20.9.7.3, sign modifications:
template <class T> struct make_signed;
template <class T> struct make_unsigned;
```

```
// 20.9.7.4, array modifications:
template <class T> struct remove_extent;
template <class T> struct remove_all_extents;

// 20.9.7.5, pointer modifications:
template <class T> struct remove_pointer;
template <class T> struct add_pointer;

// 20.9.7.6, other transformations:
template <std::size_t Len, std::size_t Align> struct aligned_storage;
template <class T> struct decay;
template <bool, class T = void> struct enable_if;
template <bool, class T, class T> struct conditional;
template <class T> struct common_type;
template <class T> struct underlying_type;
template <class> class result_of; // not defined
template <class F, class... ArgTypes> class result_of<F(ArgTypes...)>;
} // namespace std
```

1 除非另有说明，向本小节定义的任何类模板添加特化的程序行为是未定义的。

### 20.9.3 辅助类 [meta.help]

```
namespace std {
template <class T, T v>
struct integral_constant {
static constexpr T value = v;
typedef T value_type;
typedef integral_constant<T, v> type;
constexpr operator value_type() const { return value; }
};
typedef integral_constant<bool, true> true_type;
typedef integral_constant<bool, false> false_type;
}
```

1 类模板 integral_constant 及其关联的 typedef true_type 和 false_type 用作基类，以定义各种类型特性的接口。

### 20.9.4 一元类型特性 [meta.unary]

- 1 本小节包含可用于在编译时查询类型属性的模板。

- 2 这些模板中的每一个都应是一个 UnaryTypeTrait（20.9.1），如果相应条件为真，则其 BaseCharacteristic 为 true_type，否则为 false_type。

### 20.9.4.1 基本类型类别 [meta.unary.cat]

- 1 基本类型类别对应 C++ 标准第 3.9 节中给出的描述。

- 2 对于任何给定类型 T，将这些模板中的一个应用于 T 和 cv 限定的 T 所得结果应相同。

- 3 [注：对于任何给定类型 T，基本类型类别中恰好有一个的 value 成员求值为 true。——注结束]

