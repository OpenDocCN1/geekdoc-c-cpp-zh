
显然，这不是一种表示数字和算术的便捷方式。在 <chrono> 中，我们找到了用于时间有理数运算的常规记法（例如 * +）（§35.2）。类似地，为了帮助表示单位值，标准库提供了常见的 SI 量级名称：

```cpp
using yocto  = ratio<1,100000000000000000000000000000>;  // conditionally supported
using zepto  = ratio<1,10000000000000000000000000000>;  // conditionally supported
using atto   = ratio<1,1000000000000000000000>;
using femto  = ratio<1,1000000000000000>;
using pico   = ratio<1,1000000000000>;
using nano   = ratio<1,1000000000>;
using micro  = ratio<1,1000000>;
using milli  = ratio<1,1000>;
using centi  = ratio<1,100>;
using deci   = ratio<1,10>;
using deca   = ratio<10,1>;
using hecto  = ratio<100,1>;
using kilo   = ratio<1000,1>;
using mega   = ratio<1000000,1>;
using giga   = ratio<1000000000,1>;
using tera   = ratio<1000000000000,1>;
using peta   = ratio<1000000000000000,1>;
using exa    = ratio<1000000000000000000,1>;
using zetta  = ratio<1000000000000000000000,1>;  // conditionally supported
using yotta  = ratio<10000000000000000000000,1>; // conditionally supported
```

使用示例见 §35.2.1。

### 35.4 类型函数

在 <type_traits> 中，标准库提供了类型函数（§28.2），用于确定类型的属性（类型特征；§35.4.1），以及从现有类型生成新类型（类型生成器；§35.4.2）。这些类型函数主要在编译时使用，以支持简单以及不那么简单的元编程。

#### 35.4.1 类型特征

在 <type_traits> 中，标准库提供了大量类型函数，允许程序员确定一个类型或一对类型的属性。它们的名称大多不言自明。*主要类型谓词*测试类型的基本属性：

| 主要类型谓词（§10.20.9.4.1） | |
|---|---|
| `is_void<X>` | X 是 void 吗？ |
| `is_integral<X>` | X 是整型吗？ |
| `is_floating_point<X>` | X 是浮点类型吗？ |
| `is_array<X>` | X 是内置数组吗？ |
| `is_pointer<X>` | X 是指针（不包括成员指针）吗？ |
| `is_lvalue_reference<X>` | X 是左值引用吗？ |
| `is_rvalue_reference<X>` | X 是右值引用吗？ |
| `is_member_object_pointer<X>` | X 是指向非静态数据成员的指针吗？ |
| `is_member_function_pointer<X>` | X 是指向非静态成员函数的指针吗？ |
| `is_enum<X>` | X 是枚举（普通枚举或类枚举）吗？ |
| `is_union<X>` | X 是联合体吗？ |
| `is_class<X>` | X 是类（包括结构体，但不包括枚举）吗？ |
| `is_function<X>` | X 是函数吗？ |

类型特征返回一个用作布尔值的值。要访问该值，请使用后缀 `::value`。

例如：

```cpp
template<typename T>
void f(T& a)
{
    static_assert(std::is_floating_point<T>::value,"FP type expected");
    // ...
}
```

如果你厌倦了 `::value` 记法，可以定义一个 constexpr 函数（§28.2.2）：

```cpp
template<typename T>
constexpr bool is_floating_point<T>()
{
    return std::is_floating_point<T>::value;
}
```

```cpp
template<typename T>
void f(T& a)
{
    static_assert(is_floating_point<T>(),"FP type expected");
    // ...
}
```

理想情况下，使用一个为所有标准库类型特征提供此类函数的库。
一些类型函数查询基本属性的组合：

| 复合类型谓词（§10.20.9.4.2） | |
|---|---|
| `is_reference<X>` | X 是引用（左值引用或右值引用）吗？ |
| `is_arithmetic<X>` | X 是算术类型（整型或浮点类型；§6.2.1）吗？ |
| `is_fundamental<X>` | X 是基本类型（§6.2.1）吗？ |
| `is_object<X>` | X 是对象类型（不是函数）吗？ |
| `is_scalar<X>` | X 是标量类型（不是类或函数）吗？ |
| `is_compound<X>` | X 是复合类型（不是 `is_fundamental<X>`）吗？ |
| `is_member_pointer<X>` | X 是指向非静态数据成员或函数成员的指针吗？ |

*这些复合类型谓词只是提供了记法上的便利。例如，如果 X 是左值引用或右值引用，`is_reference<X>` 就为真。*

与主要类型谓词一样，*类型属性谓词*提供对类型基本方面的测试：

| 类型属性谓词（§10.20.9.4.3） | |
|---|---|
| `is_const<X>` | X 是 const 吗？ |
| `is_volatile<X>` | X 是 volatile（§41.4）吗？ |
| `is_trivial<X>` | X 是平凡类型（§8.2.6）吗？ |
| `is_trivially_copyable<X>` | X 能否作为简单的位集合被复制、移动和销毁（§8.2.6）？ |
| `is_standard_layout<X>` | X 是标准布局类型（§8.2.6）吗？ |
| `is_pod<X>` | X 是 POD（§8.2.6）吗？ |
| `is_literal_type<X>` | X 有 `constexpr` 构造函数（§10.4.3）吗？ |
| `is_empty<X>` | X 没有需要对象空间存储的成员吗？ |
| `is_polymorphic<X>` | X 有虚函数吗？ |
| `is_abstract<X>` | X 有纯虚函数吗？ |
| `is_signed<X>` | X 是算术类型且有符号吗？ |
| `is_unsigned<X>` | X 是算术类型且无符号吗？ |
| `is_constructible<X,args>` | 可以从 `args` 构造 X 吗？ |
| `is_default_constructible<X>` | 可以从 `{}` 构造 X 吗？ |
| `is_copy_constructible<X>` | 可以从 `X&` 构造 X 吗？ |
| `is_move_constructible<X>` | 可以从 `X&&` 构造 X 吗？ |
| `is_assignable<X,Y>` | 可以将 `Y` 赋值给 `X` 吗？ |
| `is_copy_assignable<X>` | 可以将 `X&` 赋值给 `X` 吗？ |
| `is_move_assignable<X>` | 可以将 `X&&` 赋值给 `X` 吗？ |
| `is_destructible<X>` | 可以销毁 X 吗（即 `~X()` 未被删除）？ |

例如：

```cpp
template<typename T>
class Cont {
    T* elem;   // store elements in an array pointed to by elem
    int sz;    // sz elements
    // ...
    Cont(const Cont& a)    // copy constructor
        :sz(a.sz), elem(new T[a.sz])
    {
        static_assert(is_copy_constructible<T>(),"Cont::Cont(): no copy");
        if (is_trivially_copyable<T>())
            memcpy(elem,a.elem,sz*sizeof(T));    // memcpy optimization
        else
            uninitialized_copy(a.begin(),a.end(),elem);    // use copy constructors
    }
    // ...
}
```

不过，这种优化可能没有必要，因为 `uninitialized_copy()` 很可能已经以这种方式优化过了。

要使一个类为空，它不能有虚函数、不能有虚基类，也不能有使 `is_empty<Base>::value` 为真的基类。

类型属性谓词不会根据它们的使用位置进行访问检查。相反，它们始终给出你在成员和友元之外使用时所期望的结果。例如：

```cpp
class X {
 public:
  void inside();
 private:
  X& operator=(const X&);
  ~X();
};

void X::inside()
{
  cout << "inside = " << is_copy_assignable<X>::value << "\n";
  cout << "inside =" << is_destructible<X>::value << "\n";
}

void outside()
{
  cout << "outside = " << is_copy_assignable<X>::value << "\n";
  cout << "outside =" << is_destructible<X>::value << "\n";
}
```

`inside()` 和 `outside()` 都会写入 `00`，以报告 `X` 既不可析构也不可复制赋值。此外，如果你想消除某个操作，请使用 `delete`（§17.6.4），而不是依赖 `private`。

| 类型属性谓词（续）（§10.20.9.4.3） | |
| :---- | :---- |
| `is_trivially_constructible<X,args>` | 能否仅使用平凡操作从 `args` 构造 `X`？ |
| `is_trivially_default_constructible<X>`, `is_trivially_copy_constructible<X>`, `is_trivially_move_constructible<X>`, `is_trivially_assignable<X,Y>`, `is_trivially_copy_assignable<X>`, `is_trivially_move_assignable<X>`, `is_trivially_destructible<X>` | 见 §8.2.6 |

例如，考虑我们如何优化容器类型的析构函数：

```cpp
template<class T>
Cont::~Cont()    // destructor for a container Cont
{
  if (!is_trivially_destructible<T>())
    for (T* p = elem; p!=p+sz; ++p)
      p->~T();
}
```
