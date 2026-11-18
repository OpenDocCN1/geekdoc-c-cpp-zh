

[注意：看似等价的表达式 shared_ptr<T>(const_cast<T*>(r.get())) 最终会导致未定义行为，试图删除同一个对象两次。—— 注释结束]

```
template<class T, class U>
shared_ptr<T>& reinterpret_pointer_cast(const shared_ptr<U>& r) noexcept;
```

前置条件：表达式 reinterpret_cast<T*>((U*)nullptr) 应当格式正确。
返回：shared_ptr<T>(r, reinterpret_cast<typename shared_ptr<T>::element_type*>(r.get()))

[注意：看似等价的表达式 shared_ptr<T>(reinterpret_cast<T*>(r.get())) 最终会导致未定义行为，试图删除同一个对象两次。—— 注释结束]

## 23.11.2.2.10 get_deleter [util.smartptr.getdeleter]

```
template<class D, class T>
D* get_deleter(const shared_ptr<T>& p) noexcept;
```

返回：如果 p 拥有类型为 cv-unqualified D 的删除器 d，则返回 addressof(d)；否则返回 nullptr。只要存在拥有 d 的 shared_ptr 实例，返回的指针即保持有效。[注意：未指定该指针是否在更长时间内保持有效。如果实现直到所有与 p 共享所有权的 weak_ptr 实例都被销毁后才销毁删除器，则可能发生这种情况。—— 注释结束]

## 23.11.2.2.11 shared_ptr I/O [util.smartptr.shared.io]

```
template<class E, class T, class Y>
basic_ostream<E, T>& operator<< (basic_ostream<E, T>& os, const shared_ptr<Y>& p);
```

效果：仿佛为：os << p.get();
返回：os.

## 23.11.2.3 Class template weak_ptr [util.smartptr.weak]

weak_ptr 类模板存储对已经由 shared_ptr 管理的对象的弱引用。要访问该对象，weak_ptr 可以使用成员函数 lock 转换为 shared_ptr。

```
namespace std {
template<class T> class weak_ptr {
public:
using element_type = T;
// 23.11.2.3.1, constructors:
constexpr weak_ptr() noexcept;
template<class Y> weak_ptr(const shared_ptr<Y>& r) noexcept;
weak_ptr(const weak_ptr& r) noexcept;
template<class Y> weak_ptr(const weak_ptr<Y>& r) noexcept;
weak_ptr(weak_ptr&& r) noexcept;
template<class Y> weak_ptr(weak_ptr<Y>&& r) noexcept;
// 23.11.2.3.2, destructor
~weak_ptr();
// 23.11.2.3.3, assignment
weak_ptr& operator=(const weak_ptr& r) noexcept;
template<class Y> weak_ptr& operator=(const weak_ptr<Y>& r) noexcept;
template<class Y> weak_ptr& operator=(const shared_ptr<Y>& r) noexcept;
weak_ptr& operator=(weak_ptr&& r) noexcept;
};
```

template<class Y> weak_ptr& operator=(weak_ptr<T>&& r) noexcept;

// 23.11.2.3.4, modifiers
void swap(weak_ptr& r) noexcept;
void reset() noexcept;

// 23.11.2.3.5, observers
long use_count() const noexcept;
bool expired() const noexcept;
shared_ptr<T> lock() const noexcept;
template<class U> bool owner_before(const shared_ptr<U>& b) const;
template<class U> bool owner_before(const weak_ptr<U>& b) const;
};
```

```
template<class T> weak_ptr(shared_ptr<T>) -> weak_ptr<T>;
```

```
// 23.11.2.3.6, specialized algorithms
template<class T> void swap(weak_ptr<T>& a, weak_ptr<T>& b) noexcept;
}
```

2 weak_ptr 的特化版本应当是可拷贝构造和可拷贝赋值的，从而允许它们在标准容器中使用。weak_ptr 的模板参数 T 可以是不完全类型。

## 23.11.2.3.1 weak_ptr constructors

```
constexpr weak_ptr() noexcept;
```

- 1 效果：构造一个空的 weak_ptr 对象。

- 2 后条件：use_count() == 0。

```
weak_ptr(const weak_ptr& r) noexcept;
template<class Y> weak_ptr(const weak_ptr<Y>& r) noexcept;
template<class Y> weak_ptr(const shared_ptr<Y>& r) noexcept;
```

- 3 备注：除非 Y* 与 T* 兼容，否则第二个和第三个构造函数不参与重载决议。

- 4 效果：如果 r 为空，则构造一个空的 weak_ptr 对象；否则，构造一个与 r 共享所有权并存储 r 中指针副本的 weak_ptr 对象。

- 5 后条件：use_count() == r.use_count()。

```
weak_ptr(weak_ptr&& r) noexcept;
template<class Y> weak_ptr(weak_ptr<Y>&& r) noexcept;
```

- 6 备注：除非 Y* 与 T* 兼容，否则第二个构造函数不参与重载决议。

- 7 效果：从 r 移动构造一个 weak_ptr 实例。

- 8 后条件：*this 应包含 r 的旧值。r 应为空。r.use_count() == 0。

## 23.11.2.3.2 weak_ptr destructor

```
~weak_ptr();
```

- 1 效果：销毁此 weak_ptr 对象，但对其存储指针所指向的对象没有影响。

## 23.11.2.3.3 weak_ptr assignment

```
weak_ptr& operator=(const weak_ptr& r) noexcept;
template<class Y> weak_ptr& operator=(const weak_ptr<Y>& r) noexcept;
template<class Y> weak_ptr& operator=(const shared_ptr<Y>& r) noexcept;
```

- 1 效果：等价于 weak_ptr(r).swap(*this)。
- 2 备注：实现可以通过不同方式满足效果（及隐含的保证），而无需创建临时对象。
- 3 返回：*this。

```
weak_ptr& operator=(weak_ptr&& r) noexcept;
template<class Y> weak_ptr& operator=(weak_ptr<Y>&& r) noexcept;
```

- 4 效果：等价于 weak_ptr(std::move(r)).swap(*this)。
- 5 返回：*this。

## 23.11.2.3.4 weak_ptr modifiers

```
void swap(weak_ptr& r) noexcept;
```

- 1 效果：交换 *this 和 r 的内容。

```
void reset() noexcept;
```

- 2 效果：等价于 weak_ptr().swap(*this)。

## 23.11.2.3.5 weak_ptr observers

```
long use_count() const noexcept;
```

- 1 返回：如果 *this 为空，则返回 0；否则，返回与 *this 共享所有权的 shared_ptr 实例的数量。

```
bool expired() const noexcept;
```

- 2 返回：use_count() == 0。

```
shared_ptr<T> lock() const noexcept;
```

- 3 返回：expired() ? shared_ptr<T>() : shared_ptr<T>(*this)，以原子方式执行。

```
template<class U> bool owner_before(const shared_ptr<U>& b) const;
template<class U> bool owner_before(const weak_ptr<U>& b) const;
```

- 4 返回：一个未指定的值，使得
- (4.1) — x.owner_before(y) 按照 28.7 中定义的方式定义严格弱序；
- (4.2) — 在 owner_before 定义的等价关系下，!a.owner_before(b) && !b.owner_before(a)，两个 shared_ptr 或 weak_ptr 实例当且仅当它们共享所有权或都为空时等价。

## 23.11.2.3.6 weak_ptr specialized algorithms

```
template<class T> void swap(weak_ptr<T>& a, weak_ptr<T>& b) noexcept;
```

- 1 效果：等价于 a.swap(b)。

## 23.11.2.4 Class template owner_less

类模板 owner_less 允许对 shared 和 weak 指针进行基于所有权的混合比较。

```
namespace std {
template<class T = void> struct owner_less;
}
```

```
template<class T> struct owner_less<shared_ptr<T>> {
    bool operator()(const shared_ptr<T>&, const shared_ptr<T>&) const noexcept;
    bool operator()(const shared_ptr<T>&, const weak_ptr<T>&) const noexcept;
    bool operator()(const weak_ptr<T>&, const shared_ptr<T>&) const noexcept;
};
```

```
template<class T> struct owner_less<weak_ptr<T>> {
    bool operator()(const weak_ptr<T>&, const weak_ptr<T>&) const noexcept;
    bool operator()(const shared_ptr<T>&, const weak_ptr<T>&) const noexcept;
    bool operator()(const weak_ptr<T>&, const shared_ptr<T>&) const noexcept;
};
```

```
template<> struct owner_less<void> {
    template<class T, class U>
    bool operator()(const shared_ptr<T>&, const shared_ptr<U>&) const noexcept;
    template<class T, class U>
    bool operator()(const shared_ptr<T>&, const weak_ptr<U>&) const noexcept;
    template<class T, class U>
    bool operator()(const weak_ptr<T>&, const shared_ptr<U>&) const noexcept;
    template<class T, class U>
    bool operator()(const weak_ptr<T>&, const weak_ptr<U>&) const noexcept;
    using is_transparent = unspecified;
};
```

- 2) operator()(x, y) 应返回 x.owner_before(y)。[注意：请注意
- (2.1) — operator() 按照 28.7 中定义的方式定义严格弱序；
- (2.2) — 在 operator() 定义的等价关系下，!operator()(a, b) && !operator()(b, a)，两个 shared_ptr 或 weak_ptr 实例当且仅当它们共享所有权或都为空时等价。
- —— 注释结束]

## 23.11.2.5 Class template enable_shared_from_this [util.smartptr.enab]

- 1) 类 T 可以从 enable_shared_from_this<T> 继承，以继承 shared_from_this 成员函数，这些函数用于获取指向 *this 的 shared_ptr 实例。

- 2) [示例：

```
struct X: public enable_shared_from_this<X> {};

int main() {
    shared_ptr<X> p(new X);
    shared_ptr<X> q = p->shared_from_this();
    assert(p == q);
    assert(!p.owner_before(q) && !q.owner_before(p)); // p and q share ownership
}
```

— 示例结束]

```
namespace std {
    template<class T> class enable_shared_from_this {
        protected:
        constexpr enable_shared_from_this() noexcept;
        enable_shared_from_this(const enable_shared_from_this&) noexcept;
        enable_shared_from_this& operator=(const enable_shared_from_this&) noexcept;
        enable_shared_from_this& operator=(const enable_shared_from_this&) noexcept;
    };
}
```

