

效果：为类型 T 的对象分配合适的内存，并通过定位 new 表达式 ::new (pv) T(std::forward<Args>(args)...) 在该内存中构造对象。模板 allocate_shared 使用 a 的副本来分配内存。如果抛出异常，则函数无效。

返回：存储并拥有新构造的类型 T 对象地址的 shared_ptr 实例。

后条件：get() != 0 && use_count() == 1。

抛出：bad_alloc，或来自 A::allocate 或 T 的构造函数的异常。

备注：此函数调用的 shared_ptr 构造函数使用新构造的类型 T 对象的地址启用 shared_from_this。实现不应执行多于一次的内存分配。[注：这提供了与侵入式智能指针等效的效率。——注结束]

[注：这些函数通常会分配比 sizeof(T) 更多的内存，以允许内部簿记结构，例如引用计数。——注结束]

## 20.11.2.2.7 shared_ptr 比较 [util.smartptr.shared.cmp]

```cpp
template<class T, class U> bool operator==(const shared_ptr<T>& a, const shared_ptr<U>& b) noexcept;
```

返回：a.get() == b.get()。

```cpp
template<class T, class U> bool operator<(const shared_ptr<T>& a, const shared_ptr<U>& b) noexcept;
```

返回：less<V*>(a.get(), b.get())，其中 V 是 shared_ptr<T>::element_type* 和 shared_ptr<U>::element_type* 的复合指针类型（第 5 章）。

[注：定义比较函数允许将 shared_ptr 对象用作关联容器的键。——注结束]

```cpp
template <class T> bool operator==(const shared_ptr<T>& a, nullptr_t) noexcept;
template <class T> bool operator==(nullptr_t, const shared_ptr<T>& a) noexcept;
```

返回：!a。

```cpp
template <class T> bool operator!=(const shared_ptr<T>& a, nullptr_t) noexcept;
template <class T> bool operator!=(nullptr_t, const shared_ptr<T>& a) noexcept;
```

返回：(bool)a。

```cpp
template <class T> bool operator<(const shared_ptr<T>& a, nullptr_t) noexcept;
template <class T> bool operator<(nullptr_t, const shared_ptr<T>& a) noexcept;
```

返回：第一个函数模板返回 less<shared_ptr<T>::element_type*>(a.get(), nullptr)。第二个函数模板返回 less<shared_ptr<T>::element_type*>(nullptr, a.get())。

```cpp
template <class T> bool operator>(const shared_ptr<T>& a, nullptr_t) noexcept;
template <class T> bool operator>(nullptr_t, const shared_ptr<T>& a) noexcept;
```

- 7 返回：第一个函数模板返回 nullptr_t < a。第二个函数模板返回 a < nullptr_t。

```cpp
template <class T> bool operator>=(const shared_ptr<T>& a, nullptr_t) noexcept;
template <class T> bool operator>=(nullptr_t, const shared_ptr<T>& a) noexcept;
```

- 8 返回：第一个函数模板返回 !(nullptr_t < a)。第二个函数模板返回 !(a < nullptr_t)。

```cpp
template <class T> bool operator<=(const shared_ptr<T>& a, nullptr_t) noexcept;
template <class T> bool operator<=(nullptr_t, const shared_ptr<T>& a) noexcept;
```

- 9 返回：第一个函数模板返回 !(a < nullptr_t)。第二个函数模板返回 !(nullptr_t < a)。

## 20.11.2.2.8 shared_ptr 专用算法 [util.smartptr.shared.spec]

```cpp
template<class T>
void swap(shared_ptr<T>& a, shared_ptr<T>& b) noexcept;
```

- 1 效果：等效于 a.swap(b)。

## 20.11.2.2.9 shared_ptr 强制转换 [util.smartptr.shared.cast]

```cpp
template<class T, class U>
shared_ptr<T> static_pointer_cast(const shared_ptr<U>& r) noexcept;
```

- 1 要求：表达式 static_cast<T*>((U*)0) 应该格式正确。

- 2 返回：shared_ptr<T>(r, static_cast<typename shared_ptr<T>::element_type*>(r.get()))

- 3 [注：看似等效的表达式 shared_ptr<T>(static_cast<T*>(r.get())) 最终将导致未定义行为，试图删除同一个对象两次。——注结束]

```cpp
template<class T, class U>
shared_ptr<T> dynamic_pointer_cast(const shared_ptr<U>& r) noexcept;
```

- 4 要求：表达式 dynamic_cast<T*>((U*)0) 应该格式正确且具有明确定义的行为。

- 5 返回：
  - (5.1) — 当 dynamic_cast<typename shared_ptr<T>::element_type*>(r.get()) 返回非零值 p 时，shared_ptr<T>(r, p)。
  - (5.2) — 否则，shared_ptr<T>()。

- 6 [注：看似等效的表达式 shared_ptr<T>(dynamic_cast<T*>(r.get())) 最终将导致未定义行为，试图删除同一个对象两次。——注结束]

```cpp
template<class T, class U>
shared_ptr<T> const_pointer_cast(const shared_ptr<U>& r) noexcept;
```

- 7 要求：表达式 const_cast<T*>((U*)0) 应该格式正确。

- 8 返回：shared_ptr<T>(reinterpret_cast<typename shared_ptr<T>::element_type*>(r.get()))

[注：看似等效的表达式 shared_ptr<T>(const_cast<T*>(r.get())) 最终将导致未定义行为，试图删除同一个对象两次。——注结束]

```cpp
template<class T, class U> shared_ptr<T> reinterpret_pointer_cast(const shared_ptr<U>& r) noexcept;
```

- 10 要求：表达式 reinterpret_cast<T*>((U*)0) 应该格式正确。

- 11 返回：shared_ptr<T>(reinterpret_cast<typename shared_ptr<T>::element_type*>(r.get()))

- 12 [注：看似等效的表达式 shared_ptr<T>(reinterpret_cast<T*>(r.get())) 最终将导致未定义行为，试图删除同一个对象两次。——注结束]

## 20.11.2.2.10 get_deleter [util.smartptr.getdeleter]

```cpp
template<class D, class T> D* get_deleter(const shared_ptr<T>& p) noexcept;
```

- 1 返回：如果 p 拥有类型为 cv-未限定 D 的删除器 d，则返回 addressof(d)；否则返回 nullptr。只要存在拥有 d 的 shared_ptr 实例，返回的指针保持有效。[注：未指定指针是否比这更长时间保持有效。如果实现直到所有与 p 共享所有权的 weak_ptr 实例都被销毁后才销毁删除器，则可能发生这种情况。——注结束]

## 20.11.2.2.11 shared_ptr 输入/输出 [util.smartptr.shared.io]

```cpp
template<class E, class T, class Y> basic_ostream<E, T>& operator<< (basic_ostream<E, T>& os, const shared_ptr<Y>& p);
```

- 1 效果：仿佛通过：os << p.get()；

- 2 返回：os。

## 20.11.2.3 类模板 weak_ptr [util.smartptr.weak]

1 weak_ptr 类模板存储对已经由 shared_ptr 管理的对象的弱引用。要访问该对象，weak_ptr 可以使用成员函数 lock 转换为 shared_ptr。

```cpp
namespace std {
template<class T> class weak_ptr {
public:
using element_type = T;

// 20.11.2.3.1, constructors
constexpr weak_ptr() noexcept;
template<class Y> weak_ptr(const shared_ptr<Y>& r) noexcept;
weak_ptr(const weak_ptr& r) noexcept;
template<class Y> weak_ptr(const weak_ptr<Y>& r) noexcept;
weak_ptr(weak_ptr&& r) noexcept;
template<class Y> weak_ptr(weak_ptr<Y>&& r) noexcept;

// 20.11.2.3.2, destructor
~weak_ptr();

// 20.11.2.3.3, assignment
weak_ptr& operator=(const weak_ptr& r) noexcept;
template<class Y> weak_ptr& operator=(const weak_ptr<Y>& r) noexcept;
template<class Y> weak_ptr& operator=(const shared_ptr<Y>& r) noexcept;
weak_ptr& operator=(weak_ptr&& r) noexcept;
template<class Y> weak_ptr& operator=(weak_ptr<Y>&& r) noexcept;
// 20.11.2.3.4, modifiers
void swap(weak_ptr& r) noexcept;
void reset() noexcept;
// 20.11.2.3.5, observers
long use_count() const noexcept;
bool expired() const noexcept;
shared_ptr<T> lock() const noexcept;
template<class U> bool owner_before(const shared_ptr<U>& b) const;
template<class U> bool owner_before(const weak_ptr<U>& b) const;
};
// 20.11.2.3.6, specialized algorithms
template<class T> void swap(weak_ptr<T>& a, weak_ptr<T>& b) noexcept;
}
```

2 weak_ptr 的特化应当是可拷贝构造和可拷贝赋值的，从而允许它们在标准容器中使用。weak_ptr 的模板参数 T 可以是不完全类型。

## 20.11.2.3.1 weak_ptr 构造函数 [util.smartptr.weak.const]

```cpp
constexpr weak_ptr() noexcept;
```

- 1 效果：构造一个空的 weak_ptr 对象。
- 2 后条件：use_count() == 0。

```cpp
weak_ptr(const weak_ptr& r) noexcept;
template<class Y> weak_ptr(const weak_ptr<Y>& r) noexcept;
template<class Y> weak_ptr(const shared_ptr<Y>& r) noexcept;
```

- 3 备注：除非 Y* 与 T* 兼容，否则第二个和第三个构造函数不应参与重载决议。
- 4 效果：如果 r 为空，则构造一个空的 weak_ptr 对象；否则，构造一个与 r 共享所有权并存储 r 中存储的指针副本的 weak_ptr 对象。
- 5 后条件：use_count() == r.use_count()。

```cpp
weak_ptr(weak_ptr&& r) noexcept;
template<class Y> weak_ptr(weak_ptr<Y>&& r) noexcept;
```

- 6 备注：除非 Y* 与 T* 兼容，否则第二个构造函数不应参与重载决议。
- 7 效果：从 r 移动构造一个 weak_ptr 实例。
- 8 后条件：*this 应包含 r 的旧值。r 应为空。r.use_count() == 0。

## 20.11.2.3.2 weak_ptr 析构函数 [util.smartptr.weak.dest]

```cpp
~weak_ptr();
```

- 1 效果：销毁此 weak_ptr 对象，但对其存储的指针所指向的对象没有影响。

## 20.11.2.3.3 weak_ptr 赋值 [util.smartptr.weak.assign]

