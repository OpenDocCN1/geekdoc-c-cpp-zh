

那么 less<CT> 的特化应为函数对象类型（20.14），它在指针值上诱导严格弱序（25.7）。

返回：less<CT>()(x.get(), y.get())。

备注：如果 unique_ptr<T1, D1>::pointer 不能隐式转换为 CT，或者 unique_ptr<T2, D2>::pointer 不能隐式转换为 CT，则程序格式错误。

```
template <class T1, class D1, class T2, class D2>
bool operator==(const unique_ptr<T1, D1>& x, const unique_ptr<T2, D2>& y);
```

返回：!(y < x)。

```
template <class T1, class D1, class T2, class D2>
bool operator>(const unique_ptr<T1, D1>& x, const unique_ptr<T2, D2>& y);
```

返回：y < x。

```
template <class T1, class D1, class T2, class D2>
bool operator>=(const unique_ptr<T1, D1>& x, const unique_ptr<T2, D2>& y);
```

返回：!(x < y)。

```
template <class T, class D>
bool operator==(const unique_ptr<T, D>& x, nullptr_t) noexcept;
template <class T, class D>
bool operator==(nullptr_t, const unique_ptr<T, D>& x) noexcept;
```

返回：!x。

```
template <class T, class D>
bool operator!=(const unique_ptr<T, D>& x, nullptr_t) noexcept;
template <class T, class D>
bool operator!=(nullptr_t, const unique_ptr<T, D>& x) noexcept;
```

返回：(bool)x。

```
template <class T, class D>
bool operator<(const unique_ptr<T, D>& x, nullptr_t);
template <class T, class D>
bool operator<(nullptr_t, const unique_ptr<T, D>& x);
```

要求：less<unique_ptr<T, D>::pointer> 的特化应为函数对象类型（20.14），它在指针值上诱导严格弱序（25.7）。

返回：第一个函数模板返回 less<unique_ptr<T, D>::pointer>()(x.get(), nullptr)。第二个函数模板返回 less<unique_ptr<T, D>::pointer>()(nullptr, x.get())。

```
template <class T, class D>
bool operator<(const unique_ptr<T, D>& x, nullptr_t);
template <class T, class D>
bool operator<(nullptr_t, const unique_ptr<T, D>& x);
```

返回：第一个函数模板返回 nullptr < x。第二个函数模板返回 x < nullptr。

```
template <class T, class D>
bool operator<(const unique_ptr<T, D>& x, nullptr_t);
template <class T, class D>
bool operator<(nullptr_t, const unique_ptr<T, D>& x);
```

返回：第一个函数模板返回 !(nullptr < x)。第二个函数模板返回 !(x < nullptr)。

```
template <class T, class D>
bool operator==(const unique_ptr<T, D>& x, nullptr_t);
template <class T, class D>
bool operator>=(nullptr_t, const unique_ptr<T, D>& x);
```

返回：第一个函数模板返回 !(x < nullptr)。第二个函数模板返回 !(nullptr < x)。

## 20.11.2.2 共享所有权指针

## 20.11.2.1 类 bad_weak_ptr

```
namespace std {
class bad_weak_ptr : public exception {
public:
bad_weak_ptr() noexcept;
};
};
```

- 当 shared_ptr 构造函数接受 weak_ptr 时，会抛出 bad_weak_ptr 类型的异常。

```
bad_weak_ptr() noexcept;
```

- 后置条件：what() 返回实现定义的 NTBS。

## 20.11.2.2 类模板 shared_ptr

- shared_ptr 类模板存储一个指针，该指针通常通过 new 获得。shared_ptr 实现共享所有权语义；指针的最后一个剩余所有者负责销毁对象，或以其他方式释放与存储指针关联的资源。如果 shared_ptr 不拥有指针，则称其为空。

```
namespace std {
template<class T> class shared_ptr {
public:
using element_type = remove_extent_t<T>;
using weak_type = weak_ptr<T>;
// 20.11.2.2.1, constructors
constexpr shared_ptr() noexcept;
template<class Y> explicit shared_ptr(Y* p);
template<class Y, class D> shared_ptr(Y* p, D d);
template<class Y, class D, class A> shared_ptr(Y* p, D d, A a);
template<class D> shared_ptr(nullptr_t p, D d);
template<class D, class A> shared_ptr(nullptr_t p, D d, A a);
template<class Y> shared_ptr(const shared_ptr<Y>& r, element_type* p) noexcept;
shared_ptr(const shared_ptr& r) noexcept;
template<class Y> shared_ptr(const shared_ptr<Y>& r) noexcept;
shared_ptr(shared_ptr&& r) noexcept;
template<class Y> shared_ptr(shared_ptr<Y>&& r) noexcept;
template<class Y> explicit shared_ptr(const weak_ptr<Y>& r);
template<class Y, class D> shared_ptr(unique_ptr<Y, D>&& r);
template<class Y, class A> shared_ptr(const shared_ptr<Y>& r, const A& a);
template<class Y, class A> shared_ptr(shared_ptr<Y>&& r, const A& a);
template<class Y, class A> shared_ptr(const weak_ptr<Y>& r, const A& a);
constexpr shared_ptr(nullptr_t) noexcept : shared_ptr() {}
// 20.11.2.2.2, destructor
~shared_ptr();
};
}
```

```
// 20.11.2.2.3 assignment
shared_ptr& operator=(const shared_ptr& r) noexcept;
template<class Y> shared_ptr& operator=(const shared_ptr<Y>& r) noexcept;
shared_ptr& operator=(shared_ptr&& r) noexcept;
template<class Y> shared_ptr& operator=(shared_ptr<Y>&& r) noexcept;
template<class Y, class D> shared_ptr& operator=(unique_ptr<Y, D>&& r);
```

```
// 20.11.2.2.4 modifiers
void swap(shared_ptr& r) noexcept;
void reset() noexcept;
template<class Y> void reset(Y* p);
template<class Y, class D> void reset(Y* p, D d);
template<class Y, class A> void reset(Y* p, D d, A a);
```

```
// 20.11.2.2.5 observers
element_type* get() const noexcept;
T& operator*() const noexcept;
T* operator->() const noexcept;
element_type& operator[](ptrdiff_t i) const;
long use_count() const noexcept;
explicit operator bool() const noexcept;
template<class U> bool owner_before(const shared_ptr<U>& b) const;
template<class U> bool owner_before(const weak_ptr<U>& b) const;
};
```

```
// 20.11.2.2.6 shared_ptr creation
template<class T, class... Args>
shared_ptr<T> make_shared(Args&&... args);
template<class T, class A, class... Args>
shared_ptr<T> allocate_shared(const A& a, Args&&... args);
```

```
// 20.11.2.2.7 shared_ptr comparisons
template<class T, class U>
bool operator==(const shared_ptr<T>& a, const shared_ptr<U>& b) noexcept;
template<class T, class U>
bool operator!=(const shared_ptr<T>& a, const shared_ptr<U>& b) noexcept;
template<class T, class U>
bool operator<(const shared_ptr<T>& a, const shared_ptr<U>& b) noexcept;
template<class T, class U>
bool operator>(const shared_ptr<T>& a, const shared_ptr<U>& b) noexcept;
template<class T, class U>
bool operator<=(const shared_ptr<T>& a, const shared_ptr<U>& b) noexcept;
template<class T, class U>
bool operator>=(const shared_ptr<T>& a, const shared_ptr<U>& b) noexcept;

template <class T>
bool operator==(const shared_ptr<T>& a, nullptr_t) noexcept;
template <class T>
bool operator==(nullptr_t, const shared_ptr<T>& b) noexcept;
template <class T>
bool operator!=(const shared_ptr<T>& a, nullptr_t) noexcept;
template <class T>
bool operator!=(nullptr_t, const shared_ptr<T>& b) noexcept;
template <class T>
bool operator<(const shared_ptr<T>& a, nullptr_t) noexcept;
template <class T>
bool operator<(nullptr_t, const shared_ptr<T>& b) noexcept;
template <class T>
bool operator>(const shared_ptr<T>& a, nullptr_t) noexcept;
template <class T>
bool operator>(nullptr_t, const shared_ptr<T>& b) noexcept;
```

```
// 20.11.2.2.8, shared_ptr specialized algorithms
template <class T>
void swap(shared_ptr<T>& a, shared_ptr<T>& b) noexcept;
```

// 20.11.2.9, shared_ptr 强制转换

```
template <class T, class U>
shared_ptr<T> static_pointer_cast(const shared_ptr<U>& r) noexcept;
template <class T, class U>
shared_ptr<T> dynamic_pointer_cast(const shared_ptr<U>& r) noexcept;
template <class T, class U>
shared_ptr<T> const_pointer_cast(const shared_ptr<U>& r) noexcept;
template <class T, class U>
shared_ptr<T> reinterpret_pointer_cast(const shared_ptr<U>& r) noexcept;
```

// 20.11.2.10, shared_ptr get_deleter

```
template <class D, class T>
D* get_deleter(const shared_ptr<T>& p) noexcept;
```

// 20.11.2.2.11, shared_ptr I/O

```
template <class E, class T, class Y>
basic_ostream<E, T>& operator<< (basic_ostream<E, T>& os, const shared_ptr<Y>& p);
```

- shared_ptr 的特化应为可拷贝构造、可拷贝赋值和可小于比较，从而允许在标准容器中使用。shared_ptr 的特化应能上下文转换为 bool，从而允许在布尔表达式和条件声明中使用。shared_ptr 的模板参数 T 可以是不完整类型。

- [ 示例：
if (shared_ptr<X> px = dynamic_pointer_cast<X>(py)) {
    // do something with px
}
— 示例结束 ]

- 为确定数据竞争的存在，成员函数只应访问和修改 shared_ptr 和 weak_ptr 对象本身，而不应访问它们所引用的对象。use_count() 的变化不反映可能引入数据竞争的修改。

- 为 20.11.2 小节的目的，当 Y* 可转换为 T* 或 Y 是 U[N] 且 T 是 cv U[] 时，指针类型 Y* 被认为与指针类型 T* 兼容。

