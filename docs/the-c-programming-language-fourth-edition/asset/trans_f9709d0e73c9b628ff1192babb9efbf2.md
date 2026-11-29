

```cpp
using kilo = ratio<1000, 1>;
using mega = ratio<1000000, 1>;
using giga = ratio<1000000000, 1>;
using tera = ratio<1000000000000, 1>;
using peta = ratio<1000000000000000, 1>;
using exa = ratio<1000000000000000000, 1>;
using zetta = ratio<1000000000000000000000, 1>;
// conditionally supported
using yotta = ratio<1000000000000000000000000, 1>;
// conditionally supported
```

使用示例参见 §35.2.1。

## 35.4 类型函数

在 `<type_traits>` 中，标准库提供了类型函数（§28.2），用于确定类型的属性（类型特征；§35.4.1），以及从已有类型生成新类型（类型生成器；§35.4.2）。

这些类型函数主要在编译期使用，以支持简单以及不那么简单的元编程。

### 35.4.1 类型特征

在 `<type_traits>` 中，标准库提供了大量类型函数，使程序员能够确定某个类型或一对类型的属性。它们的名称大多不言自明。主要类型谓词用于测试类型的基本属性：

### 主要类型谓词（§iso.20.9.4.1）

- `is_void<X>`：X 是 void 吗？
- `is_integral<X>`：X 是整型吗？
- `is_floating_point<X>`：X 是浮点类型吗？
- `is_array<X>`：X 是内置数组吗？
- `is_pointer<X>`：X 是指针吗？
- `is_lvalue_reference<X>`：X 是左值引用吗？
- `is_rvalue_reference<X>`：X 是右值引用吗？
- `is_member_object_pointer<X>`：X 是指向非静态数据成员的指针吗？
- `is_member_function_pointer<X>`：X 是指向非静态成员函数的指针吗？
- `is_enum<X>`：X 是枚举（普通枚举或类枚举）吗？
- `is_union<X>`：X 是联合体吗？
- `is_class<X>`：X 是类（包括结构体，但不包括枚举）吗？
- `is_function<X>`：X 是函数吗？

类型特征返回一个用作布尔值的值。要访问该值，请使用后缀 `::value`。

例如：

```cpp
template<typename T>
void f(T& a)
{
    static_assert(std::is_floating_point<T>::value, "FP type expected");
    // ...
}
```

如果你厌倦了 `::value` 这种写法，可以定义一个 `constexpr` 函数（§28.2.2）：

```cpp
template<typename T>
constexpr bool Is_floating_point()
{
    return std::is_floating_point<T>::value;
}
```

```cpp
template<typename T>
void f(T& a)
{
    static_assert(Is_floating_point<T>(), "FP type expected");
    // ...
}
```

理想情况下，应使用一个为所有标准库类型特征提供此类函数的库。

有些类型函数查询的是基本属性的组合：

### 复合类型谓词（§iso.20.9.4.2）

- `is_reference<X>`：X 是引用（左值引用或右值引用）吗？
- `is_arithmetic<X>`：X 是算术类型（整型或浮点类型；§6.2.1）吗？
- `is_fundamental<X>`：X 是基本类型（§6.2.1）吗？
- `is_object<X>`：X 是对象类型（不是函数）吗？
- `is_scalar<X>`：X 是标量类型（不是类或函数）吗？
- `is_compound<X>`：X 是复合类型（`!is_fundamental<X>`）吗？
- `is_member_pointer<X>`：X 是指向非静态数据成员或函数成员的指针吗？

这些复合类型谓词只是提供了记法上的便利。例如，只要 X 是左值引用或右值引用，`is_reference<X>` 就为真。

与主要类型谓词类似，类型属性谓词提供对类型基本方面的测试：

### 类型属性谓词（§iso.20.9.4.3）

- `is_const<X>`：X 是 const 吗？
- `is_volatile<X>`：X 是 volatile（§41.4）吗？
- `is_trivial<X>`：X 是平凡类型（§8.2.6）吗？
- `is_trivially_copyable<X>`：X 能否作为简单的一堆位来复制、移动和销毁（§8.2.6）？
- `is_standard_layout<X>`：X 是标准布局类型（§8.2.6）吗？
- `is_pod<X>`：X 是 POD（§8.2.6）吗？
- `is_literal_type<X>`：X 有 `constexpr` 构造函数（§10.4.3）吗？
- `is_empty<X>`：X 没有任何需要在对象中占用空间的成员吗？
- `is_polymorphic<X>`：X 有虚函数吗？
- `is_abstract<X>`：X 有纯虚函数吗？
- `is_signed<X>`：X 是算术类型且为有符号的吗？
- `is_unsigned<X>`：X 是算术类型且为无符号的吗？
- `is_constructible<X, args>`：能否从 args 构造出一个 X？
- `is_default_constructible<X>`：能否从 `{}` 构造出一个 X？
- `is_copy_constructible<X>`：能否从 `X&` 构造出一个 X？
- `is_move_constructible<X>`：能否从 `X&&` 构造出一个 X？
- `is_assignable<X, Y>`：能否把一个 Y 赋值给 X？
- `is_copy_assignable<X>`：能否把一个 `X&` 赋值给 X？
- `is_move_assignable<X>`：能否把一个 `X&&` 赋值给 X？
- `is_destructible<X>`：X 能否被销毁（即 `"X() has not been deleted"`）？

例如：

```cpp
template<typename T>
class Cont {
    T* elem; // store elements in an array pointed to by elem
    int sz;  // sz elements
    // ...
    Cont(const Cont& a) // copy constructor
        : sz(a.sz), elem(new T[a.sz])
    {
        static_assert(Is_copy_constructible<T>(), "Cont::Cont(): no copy");
        if (Is_trivially_copyable<T>())
            memcpy(elem, a.elem, sz * sizeof(T)); // memcpy optimization
        else
            uninitialized_copy(a.begin(), a.end(), elem); // use copy constructors
    }
    // ...
};
```

不过，这种优化可能没有必要，因为 `uninitialized_copy()` 很可能已经以这种方式优化过了。

要使一个类为空，它不能有虚函数、不能有虚基类，也不能有满足 `!is_empty<Base>::value` 的基类。

类型属性谓词不会根据它们的使用位置进行访问检查。

相反，它们始终给出你在成员和友元之外使用时所期望的结果。

例如：

```cpp
class X {
public:
    void inside();
private:
    X& operator=(const X&);
    ~X();
};
```

```cpp
void X::inside()
{
    cout << "inside = " << is_copy_assignable<X>::value << '\n';
    cout << "inside ~: " << is_destructible<X>::value << '\n';
}
```

```cpp
void outside()
{
    cout << "outside = " << is_copy_assignable<X>::value << '\n';
    cout << "outside ~: " << is_destructible<X>::value << '\n';
}
```

`inside()` 和 `outside()` 都会输出 `00`，以表明 X 既不可销毁也不可复制赋值。此外，如果你想禁用某个操作，应使用 `=delete`（§17.6.4），而不是依赖 private。

### 类型属性谓词（续）（§iso.20.9.4.3）

- `is_trivially_constructible<X, args>`：能否仅使用平凡操作从 args 构造 X？
- `is_trivially_default_constructible<X>`
- `is_trivially_copy_constructible<X>`
- `is_trivially_move_constructible<X>`
- `is_trivially_assignable<X, Y>`
- `is_trivially_copy_assignable<X>`
- `is_trivially_move_assignable<X>`
- `is_trivially_destructible<X>`

例如，考虑我们如何优化容器类型的析构函数：

```cpp
template<class T>
Cont::~Cont() // destructor for a container Cont
{
    if (!Is_trivially_destructible<T>())
        for (T* p = elem; p != p + sz; ++p)
            p->~T();
}
```

- `is_nothrow_constructible<X, args>`：能否仅使用 `noexcept` 操作从 args 构造 X？
- `is_nothrow_default_constructible<X>`
- `is_nothrow_copy_constructible<X>`
- `is_nothrow_move_constructible<X>`
- `is_nothrow_assignable<X, Y>`
- `is_nothrow_copy_assignable<X>`
- `is_nothrow_move_assignable<X>`
- `is_nothrow_destructible<X>`
- `has_virtual_destructor<X>`：X 有虚析构函数吗？

与 `sizeof(T)` 类似，属性查询返回一个与类型实参相关的数值：

### 类型属性查询（§iso.20.9.5）

- `n = alignment_of<X>`
- `n = alignof(X)`
- `n = rank<X>`：如果 X 是数组，n 是维数；否则 n == 0。
- `n = extent<X, N>`：如果 X 是数组，n 是第 N 维中的元素个数；否则 n == 0。
- `n = extent<X>`
- `n = extent<X, 0>`

例如：

```cpp
template<typename T>
void f(T a)
{
    static_assert(Is_array<T>(), "f(): not an array");
    constexpr int dn {Extent<T, 2>()}; // the number of elements in the 2nd dimension (zero based)
    // ...
}
```

这里，我再次使用了返回数值的类型函数的 `constexpr` 版本（§28.2.2）。

类型关系以两个类型为判断依据：

### 类型关系（§iso.20.9.6）

- `is_same<X, Y>`：X 与 Y 是同一类型吗？
- `is_base_of<X, Y>`：X 是 Y 的基类吗？
- `is_convertible<X, Y>`：X 能否隐式转换为 Y？

例如：

```cpp
template<typename T>
```

