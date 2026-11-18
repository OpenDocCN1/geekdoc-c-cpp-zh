

```cpp
template <class T, class D>
bool operator=(nullptr_t, const unique_ptr<T, D>&& y) noexcept;
template <class T, class D>
bool operator=(const unique_ptr<T>&& x, nullptr_t);
template <class T, class D>
bool operator=(nullptr_t, const unique_ptr<T, D>&& y);
template <class T, class D>
bool operator=(const unique_ptr<T>&& x, nullptr_t);
template <class T, class D>
bool operator=(nullptr_t, const unique_ptr<T, D>& y);
template <class T, class D>
bool operator=(const unique_ptr<T>&& x, nullptr_t);
template <class T, class D>
bool operator=(nullptr_t, const unique_ptr<T, D>&& y);
template <class T, class D>
bool operator=(const unique_ptr<T>&& x, nullptr_t);
template <class T, class D>
bool operator=(nullptr_t, const unique_ptr<T, D>& y);
template <class T, class D>
bool operator=(const unique_ptr<T>&& x, nullptr_t);
template <class T, class D>
bool operator=(nullptr_t, const unique_ptr<T, D>&& y);
template <class T, class D>
bool operator=(const unique_ptr<T>&& x, nullptr_t);
template <class T, class D>
bool operator=(nullptr_t, const unique_ptr<T, D>&& y);
template <class T, class D>
bool operator=(const unique_ptr<T>&& x, nullptr_t);
bool operator=(nullptr_t, const unique_ptr<T, D>&& y);
```

## 23.11.1.1 默认删除器

### 23.11.1.1.1 总则

1 类模板 default_delete 作为类模板 unique_ptr 的默认删除器（销毁策略）。

2 default_delete 的模板参数 T 可以是不完整类型。

### 23.11.1.1.2 default_delete

```cpp
namespace std {
template <class T> struct default_delete {
constexpr default_delete() noexcept = default;
template <class U> default_delete(const default_delete<U>&) noexcept;
void operator()(T* ptr) const;
};
}
```

```cpp
template <class D> default_delete(const default_delete<D>& other) noexcept;
```

1 效果：从另一个 default_delete<U> 对象构造一个 default_delete 对象。

2 备注：除非 U* 可以隐式转换为 T*，否则此构造函数不参与重载决议。

```cpp
void operator()(T* ptr) const;
```

3 效果：对 ptr 调用 delete。

4 备注：如果 T 是不完整类型，则程序格式不正确。

### 23.11.1.1.3 default_delete<T[]>

```cpp
namespace std {
template <class T> struct default_delete<T[]> {
constexpr default_delete() noexcept = default;
template <class U> default_delete(const default_delete<U[]>&) noexcept;
template <class U> void operator()(U* ptr) const;
};
}
```

```cpp
template <class U> default_delete(const default_delete<U[]>& other) noexcept;
```

1 效果：从另一个 default_delete<U[]> 对象构造一个 default_delete 对象。

2 备注：除非 U(*)[] 可转换为 T(*[])，否则此构造函数不参与重载决议。

```cpp
template <class U> void operator()(U* ptr) const;
```

3 效果：对 ptr 调用 delete[]。

4 备注：如果 U 是不完整类型，则程序格式不正确。除非 U(*)[] 可转换为 T(*)[]，否则此函数不参与重载决议。

## 23.11.1.2 单对象的 unique_ptr

```cpp
namespace std {
template <class T, class D = default_delete<T>> class unique_ptr {
public:
using pointer = see below;
using element_type = T;
using deleter_type = D;
// 23.11.1.2.1, constructors
constexpr unique_ptr() noexcept;
explicit unique_ptr(pointer p) noexcept;
unique_ptr(pointer p, see below d1) noexcept;
unique_ptr(pointer p, see below d2) noexcept;
unique_ptr(unique_ptr&& u) noexcept;
constexpr unique_ptr(nullptr_t) noexcept;
template <class U, class E> unique_ptr(unique_ptr<U, E>&& u) noexcept;
// 23.11.1.2.2, destructor
~unique_ptr();
// 23.11.1.2.3, assignment
unique_ptr& operator=(unique_ptr&& u) noexcept;
template <class U, class E> unique_ptr& operator=(unique_ptr<U, E>&& u) noexcept;
unique_ptr& operator=(nullptr_t) noexcept;
// 23.11.1.2.4, observers
add_lvalue_reference_t<T> operator*() const;
pointer operator->() const noexcept;
pointer get() const noexcept;
deleter_type& get_deleter() noexcept;
const deleter_type& get_deleter() const noexcept;
explicit operator bool() const noexcept;
// 23.11.1.2.5, modifiers
pointer release() noexcept;
void reset(pointer p = pointer()) noexcept;
void swap(unique_ptr& u) noexcept;
// disable copy from lvalue
unique_ptr(const unique_ptr&) = delete;
unique_ptr& operator=(const unique_ptr&) = delete;
};
```

模板参数 D 的默认类型为 default_delete。客户端提供的模板参数 D 应为函数对象类型（23.14）、函数的左值引用，或函数对象类型的左值引用；对于类型 D 的值 d 和类型 unique_ptr<T, D>::pointer 的值 ptr，表达式 d(ptr) 应有效，并具有按照该删除器适当方式处置指针的效果。

如果删除器的类型 D 不是引用类型，则 D 应满足 Destructible（表 27）的要求。

如果限定 ID remove_reference_t<D>::pointer 有效且表示一种类型（17.8.2），则 unique_ptr<T, D>::pointer 应为 remove_reference_t<D>::pointer 的同义词。否则，unique_ptr<T, D>::pointer 应为 element_type* 的同义词。类型 unique_ptr<T, D>::pointer 应满足 NullablePointer（20.5.3.3）的要求。

[示例：给定分配器类型 X（20.5.3.5）并令 A 为 allocator_traits<X> 的同义词，类型 A::pointer、A::const_pointer、A::void_pointer 和 A::const_void_pointer 可用作 unique_ptr<T, D>::pointer。——示例结束]

### 23.11.1.2.1 unique_ptr 构造函数 [unique.ptr.single.ctor]

```cpp
constexpr unique_ptr() noexcept;
constexpr unique_ptr(nullptr_t) noexcept;
```

要求：D 应满足 DefaultConstructible（表 22）的要求，且构造不应抛出异常。

效果：构造一个不拥有任何对象的 unique_ptr 对象，对存储的指针和存储的删除器进行值初始化。

后条件：get() == nullptr，get_deleter() 返回对存储删除器的引用。

备注：如果 is_pointer_v<deleter_type> 为真或 is_default_constructible_v<deleter_type> 为假，则此构造函数不参与重载决议。

```cpp
explicit unique_ptr(pointer p) noexcept;
```

要求：D 应满足 DefaultConstructible（表 22）的要求，且构造不应抛出异常。

效果：构造一个拥有 p 的 unique_ptr，用 p 初始化存储的指针，并对存储的删除器进行值初始化。

后条件：get() == p，get_deleter() 返回对存储删除器的引用。

备注：如果 is_pointer_v<deleter_type> 为真或 is_default_constructible_v<deleter_type> 为假，则此构造函数不参与重载决议。如果类模板参数推导（16.3.1.8）将选择与此构造函数对应的函数模板，则程序格式不正确。

```cpp
unique_ptr(pointer p, see below d1) noexcept;
unique_ptr(pointer p, see below d2) noexcept;
```

这些构造函数的签名取决于 D 是否为引用类型。如果 D 是非引用类型 A，则签名为：
unique_ptr(pointer p, const A& d) noexcept;
unique_ptr(pointer p, A&& d) noexcept;

如果 D 是左值引用类型 A&，则签名为：
unique_ptr(pointer p, A& d) noexcept;
unique_ptr(pointer p, A&& d) = delete;

如果 D 是左值引用类型 const A&，则签名为：

```cpp
unique_ptr(pointer p, const A& d) noexcept;
unique_ptr(pointer p, const A& d) = delete;
```

效果：构造一个拥有 p 的 unique_ptr 对象，用 p 初始化存储的指针，并从 std::forward<decltype(d)>(d) 初始化删除器。

备注：除非 is_constructible_v<D, decltype(d)> 为真，否则这些构造函数不参与重载决议。

后条件：get() == p。get_deleter() 返回对存储删除器的引用。如果 D 是引用类型，则 get_deleter() 返回对左值 d 的引用。

备注：如果类模板参数推导（16.3.1.8）将选择与此构造函数之一对应的函数模板，则程序格式不正确。

[示例：

```cpp
D d;
unique_ptr<int, D> p1(new int, D()); // D must be MoveConstructible
unique_ptr<int, D> p2(new int, D()); // D must be CopyConstructible
unique_ptr<int, int&> p3(new int, d); // p3 holds a reference to d
unique_ptr<int, const D&> p4(new int, D()); // error: rvalue deleter object combined
// with reference deleter type
```

—示例结束—

```cpp
unique_ptr(unique_ptr&& u) noexcept;
```

要求：如果 D 不是引用类型，则 D 应满足 MoveConstructible（表 23）的要求。从类型 D 的右值构造删除器不应抛出异常。

效果：通过从 u 向 *this 转移所有权来构造一个 unique_ptr。如果 D 是引用类型，则此删除器从 u 的删除器复制构造；否则，此删除器从 u 的删除器移动构造。[注：删除器构造函数可以使用 std::forward<D> 实现。——注结束]

后条件：get() 返回构造前 u.get() 所返回的值。get_deleter() 返回对从 u.get_deleter() 构造的存储删除器的引用。如果 D 是引用类型，则 get_deleter() 和 u.get_deleter() 都引用同一个左值删除器。

```cpp
template <class U, class E> unique_ptr(unique_ptr<U, E>&& u) noexcept;
```

要求：如果 E 不是引用类型，则从类型 E 的右值构造删除器应格式正确且不应抛出异常。否则，E 是引用类型，且从类型 E 的左值构造删除器应格式正确且不应抛出异常。

备注：除非满足以下条件，否则此构造函数不参与重载决议：

- unique_ptr<U, E>::pointer 可以隐式转换为 pointer，
- U 不是数组类型，且
- 要么 D 是引用类型且 E 与 D 为同一类型，要么 D 不是引用类型且 E 可以隐式转换为 D。

效果：通过从 u 向 *this 转移所有权来构造一个 unique_ptr。如果 E 是引用类型，则此删除器从 u 的删除器复制构造；否则，此删除器从 u 的删除器移动构造。[注：删除器构造函数可以使用 std::forward<E> 实现。——注结束]

后条件：get() 返回构造前 u.get() 所返回的值。get_deleter() 返回对从 u.get_deleter() 构造的存储删除器的引用。

