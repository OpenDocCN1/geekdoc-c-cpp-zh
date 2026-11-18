

shared_ptr<X> q = p->shared_from_this();
assert(p == q);
assert(!(p < q) && !(q < p)); // p and q share ownership
}

—end example]

```cpp
namespace std {
template<class T> class enable_shared_from_this {
protected:
constexpr enable_shared_from_this() noexcept;
enable_shared_from_this(enable_shared_from_this const&) noexcept;
enable_shared_from_this& operator=(enable_shared_from_this const&) noexcept;
~enable_shared_from_this();
public:
shared_ptr<T> shared_from_this();
shared_ptr<T const> shared_from_this() const;
}; // namespace std
```

3 enable_shared_from_this 的模板参数 T 可以是不完整类型。

```cpp
constexpr enable_shared_from_this() noexcept;
enable_shared_from_this(const enable_shared_from_this<T>&) noexcept;
```

4 效果：构造一个 enable_shared_from_this<T> 对象。

```cpp
enable_shared_from_this<T>& operator=(const enable_shared_from_this<T>&) noexcept;
```

5 返回：*this。

```cpp
~enable_shared_from_this();
```

6 效果：销毁 *this。

```cpp
shared_ptr<T> shared_from_this();
shared_ptr<T const> shared_from_this() const;
```

7 要求：enable_shared_from_this<T> 应当是 T 的可访问基类。*this 应当是类型 T 的对象 t 的子对象。应当至少存在一个拥有 &t 的 shared_ptr 实例 p。

8 返回：一个与 p 共享所有权的 shared_ptr<T> 对象 r。

9 后条件：r.get() == this。

10 [注：下面给出了一种可能的实现：]

```cpp
template<class T> class enable_shared_from_this {
private:
weak_ptr<T> __weak_this;
protected:
constexpr enable_shared_from_this() : __weak_this() {}
enable_shared_from_this(const enable_shared_from_this const&) {}
enable_shared_from_this& operator=(enable_shared_from_this const&) { return *this; }
~enable_shared_from_this() {}
public:
shared_ptr<T> shared_from_this() { return shared_ptr<T>(__weak_this); }
shared_ptr<T const> shared_from_this() const { return shared_ptr<T const>(__weak_this); }
};
```

§ 20.7.2.4

创建 unique 指针的 shared_ptr 构造函数可以检测到 enable_shared_from_this 基类的存在，并将新创建的 shared_ptr 赋值给其 __weak_this 成员。—— 注 结束]

## 20.7.2.5 shared_ptr 原子访问 [util.smartptr.shared.atomic]

如果通过本节中的函数独占访问，并且将实例作为它们的第一个参数传递，那么来自多个线程对 shared_ptr 对象的并发访问不会引入数据竞争。

类型 memory_order 的参数的含义在 29.3 中说明。

```cpp
template<class T>
bool atomic_is_lock_free(const shared_ptr<T>* p);
```

要求：p 不得为空。
返回：如果对 *p 的原子访问是无锁的，则返回 true，否则返回 false。
抛出：无。

```cpp
template<class T>
shared_ptr<T> atomic_load(const shared_ptr<T>* p);
```

要求：p 不得为空。
返回：atomic_load_explicit(p, memory_order_seq_cst)。
抛出：无。

```cpp
template<class T>
shared_ptr<T> atomic_load_explicit(const shared_ptr<T>* p, memory_order mo);
```

要求：p 不得为空。
要求：mo 不得是 memory_order_release 或 memory_order_acq_rel。
返回：*p。
抛出：无。

```cpp
template<class T>
void atomic_store(shared_ptr<T>* p, shared_ptr<T> r);
```

要求：p 不得为空。
效果：atomic_store_explicit(p, r, memory_order_seq_cst)。
抛出：无。

```cpp
template<class T>
void atomic_store_explicit(shared_ptr<T>* p, shared_ptr<T> r, memory_order mo);
```

要求：p 不得为空。
要求：mo 不得是 memory_order_acquire 或 memory_order_acq_rel。
效果：p->swap(r)。
抛出：无。

```cpp
template<class T>
shared_ptr<T> atomic_exchange(shared_ptr<T>* p, shared_ptr<T> r);
```

要求：p 不得为空。
返回：atomic_exchange_explicit(p, r, memory_order_seq_cst)。
抛出：无。

```cpp
template<class T>
shared_ptr<T> atomic_exchange_explicit(shared_ptr<T>* p, shared_ptr<T> r,
                                   memory_order mo);
```

要求：p 不得为空。
效果：p->swap(r)。
返回：*p 的先前值。
抛出：无。

```cpp
template<class T>
bool atomic_compare_exchange_weak(
  shared_ptr<T>* p, shared_ptr<T>* v, shared_ptr<T> w);
```

要求：p 不得为空。
返回：atomic_compare_exchange_weak_explicit(p, v, w, memory_order_seq_cst, memory_order_seq_cst)。
抛出：无。

```cpp
template<class T>
bool atomic_compare_exchange_strong(
  shared_ptr<T>* p, shared_ptr<T>* v, shared_ptr<T> w);
```

返回：atomic_compare_exchange_strong_explicit(p, v, w, memory_order_seq_cst, memory_order_seq_cst)。

```cpp
template<class T>
bool atomic_compare_exchange_weak_explicit(
  shared_ptr<T>* p, shared_ptr<T>* v, shared_ptr<T> w,
  memory_order success, memory_order failure);
template<class T>
bool atomic_compare_exchange_strong_explicit(
  shared_ptr<T>* p, shared_ptr<T>* v, shared_ptr<T> w,
  memory_order success, memory_order failure);
```

要求：p 不得为空。
要求：failure 不得是 memory_order_release、memory_order_acq_rel，或比 success 更强。
效果：如果 *p 与 *v 等价，则将 w 赋值给 *p 并具有与 success 值对应的同步语义，否则将 *p 赋值给 *v 并具有与 failure 值对应的同步语义。
返回：如果 *p 与 *v 等价，则返回 true，否则返回 false。
抛出：无。
备注：如果两个 shared_ptr 对象存储相同的指针值并共享所有权，则它们等价。
备注：弱形式可能会失败。参见 29.6。

§ 20.7.2.5

## 20.7.2.6 智能指针哈希支持

```cpp
template <class T, class D> struct hash<unique_ptr<T, D>>;
```

1 要求：该模板特化应满足类模板 hash（20.8.12）的要求。对于类型 UP 的对象 p，其中 UP 是 unique_ptr<T, D>，hash<UP>()(p) 应求得与 hash<typename UP::pointer>()(p.get()) 相同的值。特化 hash<typename UP::pointer> 应构造良好。

```cpp
template <class T> struct hash<shared_ptr<T>>;
```

2 要求：该模板特化应满足类模板 hash（20.8.12）的要求。对于类型 shared_ptr<T> 的对象 p，hash<shared_ptr<T>>()(p) 应求得与 hash<T*>()(p.get()) 相同的值。

## 20.8 函数对象

1 函数对象类型是一种对象类型（3.9），可以作为函数调用（5.2.2, 13.3.1.1）中后缀表达式的类型。230) 函数对象是函数对象类型的一个对象。在通常期望将函数指针传递给算法模板（第 25 章）的地方，接口被指定为接受函数对象。这不仅使算法模板能够与函数指针一起工作，还使它们能够与任意函数对象一起工作。

2 头文件 <functional> 概要

```cpp
namespace std {
// D.8.1, base (deprecated):
template <class Arg, class Result> struct unary_function;
template <class Arg1, class Arg2, class Result> struct binary_function;
// 20.8.3, reference_wrapper:
template <class T> class reference_wrapper;
template <class T> reference_wrapper<T> ref(T&) noexcept;
template <class T> reference_wrapper<const T> cref(const T&) noexcept;
template <class T> void ref(const T&&) = delete;
template <class T> void cref(const T&&) = delete;
template <class T> reference_wrapper<T> ref(reference_wrapper<T>) noexcept;
template <class T> reference_wrapper<const T> cref(reference_wrapper<const T>) noexcept;
// 20.8.4, arithmetic operations:
template <class T> struct plus;
template <class T> struct minus;
template <class T> struct multiplies;
template <class T> struct divides;
template <class T> struct modulus;
template <class T> struct negate;
// 20.8.5, comparisons:
template <class T> struct equal_to;
template <class T> struct not_equal_to;
template <class T> struct greater;
```

230) 这种类型可以是函数指针，或具有成员 operator() 的类类型，或可转换为函数指针的类类型。

```cpp
template <class T> struct less;
template <class T> struct greater_equal;
template <class T> struct less_equal;
```

```cpp
// 20.8.6, logical operations:
template <class T> struct logical_and;
template <class T> struct logical_or;
template <class T> struct logical_not;
```

```cpp
// 20.8.7, bitwise operations:
template <class T> struct bit_and;
template <class T> struct bit_or;
template <class T> struct bit_xor;
```

```cpp
// 20.8.8, negators:
template <class Predicate> class unary_negate;
template <class Predicate> unary_negate<Predicate> not1(const Predicate&);
template <class Predicate> class binary_negate;
template <class Predicate> binary_negate<Predicate> not2(const Predicate&);
```

```cpp
// 20.8.9, bind:
template<class T> struct is_bind_expression;
template<class T> struct is_placeholder;
```

```cpp
template<class F, class... BoundArgs> unspecified bind(F&&, BoundArgs&&...);
template<class R, class F, class... BoundArgs> unspecified bind(F&&, BoundArgs&&...);
```

```cpp
namespace placeholders {
// M is the implementation-defined number of placeholders
extern unspecified _1;
extern unspecified _2;
...
extern unspecified _M;
}
```

```cpp
// D.9, binders (deprecated):
template <class Fn> class binder1st;
template <class Fn, class T> binder1st<Fn> bind1st(const Fn&, const T&);
template <class Fn> class binder2nd;
template <class Fn, class T> binder2nd<Fn> bind2nd(const Fn&, const T&);
```

```cpp
// D.8.2.1, adaptors (deprecated):
template <class Arg, class Result> class pointer_to_unary_function;
template <class Arg, class Result> pointer_to_unary_function<Arg, Result> ptr_fun(Result (*)(Arg));
template <class Arg1, class Arg2, class Result> class pointer_to_binary_function;
```

§ 20.8

