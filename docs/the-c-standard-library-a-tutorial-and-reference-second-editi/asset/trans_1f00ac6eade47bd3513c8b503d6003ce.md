

| Trait | Effect |
|---|---|
| `is_void<T>` | `void` 类型 |
| `is_integral<T>` | 整型（包括 `bool`、`char`、`char16_t`、`char32_t`、`wchar_t`） |
| `is_floating_point<T>` | 浮点类型（`float`、`double`、`long double`） |
| `is_arithmetic<T>` | 算术类型（整型（包括 `bool` 和字符）或浮点类型） |
| `is_signed<T>` | 有符号算术类型 |
| `is_unsigned<T>` | 无符号算术类型 |
| `is_const<T>` | `const` 限定 |
| `is_volatile<T>` | `volatile` 限定 |
| `is_array<T>` | 普通数组类型（不是 `std::array` 类型） |
| `is_enum<T>` | 枚举类型 |
| `is_union<T>` | 联合体类型 |
| `is_class<T>` | 类/结构体类型，但不是联合体类型 |
| `is_function<T>` | 函数类型 |
| `is_reference<T>` | 左值或右值引用 |
| `is_lvalue_reference<T>` | 左值引用 |
| `is_rvalue_reference<T>` | 右值引用 |
| `is_pointer<T>` | 指针类型（包括函数指针，但不包括指向非静态成员的指针） |
| `is_member_pointer<T>` | 指向非静态成员的指针 |
| `is_member_object_pointer<T>` | 指向非静态数据成员的指针 |
| `is_member_function_pointer<T>` | 指向非静态成员函数的指针 |
| `is_fundamental<T>` | `void`、算术类型（包括 `bool` 和字符）、浮点类型或 `std::nullptr_t` |
| `is_scalar<T>` | 算术类型（包括 `bool` 和字符）、浮点类型、枚举、指针、成员指针、`std::nullptr_t` |
| `is_object<T>` | 除 `void`、函数或引用之外的任何类型 |
| `is_compound<T>` | 数组、枚举、联合体、类、函数、引用或指针 |
| `is_trivial<T>` | 标量、平凡类或这些类型的数组 |
| `is_trivially_copyable<T>` | 标量、可平凡拷贝的类或这些类型的数组 |
| `is_standard_layout<T>` | 标量、标准布局类或这些类型的数组 |
| `is_pod<T>` | 老式平凡数据类型（`memcpy()` 可用于拷贝对象的类型） |
| `is_literal_type<T>` | 标量、引用、类或这些类型的数组 |

表 5.13. 用于检查类型属性的特性

表 5.13 列出了适用于所有类型的类型断言。表 5.14 列出了用于澄清类类型细节的类型特性。

| Trait | Effect |
| :--- | :--- |
| `is_empty<T>` | 没有成员、虚成员函数或虚基类的类 |
| `is_polymorphic<T>` | 带有（派生的）虚成员函数的类 |
| `is_abstract<T>` | 抽象类（至少有一个纯虚函数） |
| `has_virtual_destructor<T>` | 带有虚析构函数的类 |
| `is_default_constructible<T>` | 类支持默认构造 |
| `is_copy_constructible<T>` | 类支持拷贝构造 |
| `is_move_constructible<T>` | 类支持移动构造 |
| `is_copy_assignable<T>` | 类支持拷贝赋值 |
| `is_move_assignable<T>` | 类支持移动赋值 |
| `is_destructible<T>` | 带有可调用析构函数的类（未删除、受保护或私有） |
| `is_trivially_default_constructible<T>` | 类支持平凡默认构造 |
| `is_trivially_copy_constructible<T>` | 类支持平凡拷贝构造 |
| `is_trivially_move_constructible<T>` | 类支持平凡移动构造 |
| `is_trivially_copy_assignable<T>` | 类支持平凡拷贝赋值 |
| `is_trivially_move_assignable<T>` | 类支持平凡移动赋值 |
| `is_trivially_destructible<T>` | 类带有平凡可调用析构函数 |
| `is_nothrow_default_constructible<T>` | 类支持不抛出异常的默认构造 |
| `is_nothrow_copy_constructible<T>` | 类支持不抛出异常的拷贝构造 |
| `is_nothrow_move_constructible<T>` | 类支持不抛出异常的移动构造 |
| `is_nothrow_copy_assignable<T>` | 类支持不抛出异常的拷贝赋值 |
| `is_nothrow_move_assignable<T>` | 类支持不抛出异常的移动赋值 |
| `is_nothrow_destructible<T>` | 类带有不抛出异常的可调用析构函数 |

表 5.14. 用于检查类类型属性的特性

请注意，bool 和所有字符类型（char、char16_t、char32_t 和 wchar_t）都被视为整型，且类型 std::nullptr_t（参见第 3.1.1 节，第 14 页）被视为基本数据类型。

这些特性中大部分但并非全部都是一元的。也就是说，它们使用一个模板参数。例如，`is_const<T>` 检查传递的类型是否为 const：

```
is_const<const int>::value // false
is_const<const volatile int>::value // true
is_const<const int* const>::value // true
is_const<const int*>::value       // false
is_const<const int&>::value       // true
is_const<int[3]>::value           // false
is_const<const int[3]>::value     // true
is_const<int[]>::value            // false
is_const<const int[]>::value      // true
```

请注意，指向常量类型的非常量指针或引用不是常量，而常量元素的普通数组则是。22

请注意，检查拷贝和移动语义的特性仅检查相应表达式是否可能。例如，带有常量参数的拷贝构造函数但没有移动构造函数的类型仍然是可移动构造的。

`is_nothrow…` 类型特性尤其用于制定 noexcept 规范（参见第 3.1.7 节，第 24 页）。

## 用于类型关系的特性

表 5.15 列出了允许检查类型之间关系的类型特性。这包括检查类类型提供了哪些构造函数和赋值运算符。

| Trait | Effect |
| :--- | :--- |
| `is_same<T1,T2>` | T1 和 T2 是相同的类型（包括 `const`/`volatile` 限定符） |
| `is_base_of<T, D>` | 类型 T 是类型 D 的基类 |
| `is_convertible<T, T2>` | 类型 T 可转换为类型 T2 |
| `is_constructible<T, Args...>` | 可以使用类型 Args 初始化类型 T |
| `is_trivially_constructible<T, Args...>` | 可以平凡地使用类型 Args 初始化类型 T |
| `is_nothrow_constructible<T, Args...>` | 使用类型 Args 初始化类型 T 不会抛出异常 |
| `is_assignable<T, T2>` | 可以将类型 T2 赋值给类型 T |
| `is_trivially_assignable<T, T2>` | 可以平凡地将类型 T2 赋值给类型 T |
| `is_nothrow_assignable<T, T2>` | 将类型 T2 赋值给类型 T 不会抛出异常 |
| `uses_allocator<T, Alloc>` | Alloc 可转换为 T::allocator_type |

表 5.15. 用于检查类型关系的特性

22 这是否正确目前是核心语言组需要决定的问题。

请注意，像 int 这样的类型表示左值或右值。因为你不能执行 42 = 77；

当第一个类型为非类类型时，is_assignable<> 始终产生 false_type。然而，对于类类型，将其普通类型作为第一个类型传递是可以的，因为有一条古老的规则允许你调用类类型值的成员函数。3 例如：

```
is_assignable<int,int>::value             // false
is_assignable<int&,int>::value            // true
is_assignable<int&&,int>::value           // false
is_assignable<long&,int>::value           // true
is_assignable<int&,void*>::value          // false
is_assignable<void*,int*>::value          // false
is_assignable<const char*,std::string>::value // false
is_assignable<std::string,const char*>::value // true
```

特性 is_constructible<> 例如产生以下结果：

```
is_constructible<int>::value              // true
is_constructible<int,int>::value          // true
is_constructible<long,int>::value         // true
is_constructible<int,void*>::value        // false
is_constructible<void*,int>::value        // false
is_constructible<const char*,std::string>::value // false
is_constructible<std::string,const char*>::value // true
is_constructible<std::string,const char*,int>::value // true
```

std::uses_allocator<> 定义在 <memory> 中（参见第 19.1 节，第 1024 页）。

## 类型修饰符

表 5.16 中列出的特性允许你修改类型。

所有修饰特性都会添加一个类型属性（前提是该属性尚不存在），或者删除一个属性（前提是该属性已存在）。例如，类型 int 可能仅被扩展：

| Trait | Result |
| :--- | :--- |
| `typedef int T;` | |
| `add_const<T>::type` | `// const int` |
| `add_lvalue_reference<T>::type` | `// int&` |
| `add_rvalue_reference<T>::type` | `// int&&` |
| `add_pointer<T>::type` | `// int*` |
| `make_signed<T>::type` | `// int` |
| `make_unsigned<T>::type` | `// unsigned int` |
| `remove_const<T>::type` | `// int` |
| `remove_reference<T>::type` | `// int` |
| `remove_pointer<T>::type` | `// int` |

