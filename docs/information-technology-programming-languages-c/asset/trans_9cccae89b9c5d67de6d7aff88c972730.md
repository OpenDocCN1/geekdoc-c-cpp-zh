
template<class T, class U>
shared_ptr<T> const_pointer_cast(const shared_ptr<U>& r) noexcept;
template<class T, class U>
shared_ptr<T> reinterpret_pointer_cast(const shared_ptr<U>& r) noexcept;

// 23.11.2.2.10, shared_ptr get_deleter

template<class D, class T>
D* get_deleter(const shared_ptr<T>& p) noexcept;

// 23.11.2.2.11, shared_ptr I/O

template<class E, class T, class Y>
basic_ostream<E, T>& operator<<(basic_ostream<E, T>& os, const shared_ptr<T>& p);

// 23.11.2.3. class template weak_ptr
// 23.11.2.3.6, weak_ptr specialized algorithms
template<class T> void swap(weak_ptr<T>& a, weak_ptr<T>& b) noexcept;

// 23.11.2.4, class template owner_less
template<class T = void> struct owner_less;

// 23.11.2.5, class template enable_shared_from_this
template<class T> class enable_shared_from_this;

// 23.11.2.6, shared_ptr atomic access
template<class T>
bool atomic_is_lock_free(const shared_ptr<T>* p);

template<class T>
shared_ptr<T> atomic_load(const shared_ptr<T>* p);
template<class T>
shared_ptr<T> atomic_load_explicit(const shared_ptr<T>* p, memory_order mo);

template<class T>
void atomic_store(shared_ptr<T>* p, shared_ptr<T> r);
template<class T>
void atomic_store_explicit(shared_ptr<T>* p, shared_ptr<T> r, memory_order mo);

template<class T>
shared_ptr<T> atomic_exchange(shared_ptr<T>* p, shared_ptr<T> r);
template<class T>
shared_ptr<T> atomic_exchange_explicit(shared_ptr<T>* p, shared_ptr<T>* r, memory_order mo);

template<class T>
bool atomic_compare_exchange_weak(
    shared_ptr<T>* p, shared_ptr<T>* v, shared_ptr<T> w);
template<class T>
bool atomic_compare_exchange_strong(
    shared_ptr<T>* p, shared_ptr<T>* v, shared_ptr<T> w);
template<class T>
bool atomic_compare_exchange_weak_explicit(
    shared_ptr<T>* p, shared_ptr<T>* v, shared_ptr<T> w,
    memory_order success, memory_order failure);

template<class T>
bool atomic_compare_exchange_strong_explicit(
    shared_ptr<T>* p, shared_ptr<T>* v, shared_ptr<T> w,
    memory_order success, memory_order failure);
// 23.11.2.7, hash support
template <class T> struct hash;
template <class T, class D> struct hash<unique_ptr<T, D>>;
template <class T> struct hash<shared_ptr<T>>;
// 23.10.7.1, uses_allocator
template <class T, class Alloc>
inline constexpr bool uses_allocator_v = uses_allocator<T, Alloc>::value;
}

## 23.10.3 指针特性 [pointer.traits]

1 类模板 pointer_traits 为指针类型的某些属性提供统一接口。

```
namespace std {
template <class Ptr> struct pointer_traits {
    using pointer = Ptr;
    using element_type = see below;
    using difference_type = see below;

    template <class U> using rebind = see below;

    static pointer pointer_to(see below r);
};
```

```
template <class T> struct pointer_traits<T*> {
    using pointer = T*;
    using element_type = T;
    using difference_type = ptrdiff_t;

    template <class U> using rebind = U*;

    static pointer pointer_to(see below r) noexcept;
};
```

### 23.10.3.1 指针特性成员类型 [pointer.traits.types]

- 1 类型：如果限定 ID Ptr::element_type 有效且表示一种类型（17.8.2），则为 Ptr::element_type；否则，如果 Ptr 是形式为 SomePointer<T, Args> 的类模板实例化（其中 Args 是零个或多个类型参数），则为 T；否则，该特例化形式不正确。

```
using difference_type = see below;
```

- 2 类型：如果限定 ID Ptr::difference_type 有效且表示一种类型（17.8.2），则为 Ptr::difference_type；否则，为 ptrdiff_t。

```
template <class U> using rebind = see below;
```

- 3 别名模板：如果限定 ID Ptr::rebind<U> 有效且表示一种类型（17.8.2），则为 Ptr::rebind<U>；否则，如果 Ptr 是形式为 SomePointer<T, Args> 的类模板实例化（其中 Args 是零个或多个类型参数），则为 SomePointer<U, Args>；否则，rebind 的实例化形式不正确。

### 23.10.3.2 指针特性成员函数 [pointer.traits.functions]

```
static pointer pointer_traits::pointer_to(see below);
static pointer pointer_traits<T*>::pointer_to(see below r) noexcept;
```

- 1 备注：如果 element_type 是 cv void，则 r 的类型未指定；否则，它是 element_type&。
- 2 返回：第一个成员函数通过调用 Ptr::pointer_to(r) 返回指向 r 的指针，通过该指针间接访问是有效的；如果 Ptr 没有匹配的 pointer_to 静态成员函数，则该函数的实例化形式不正确。第二个成员函数返回 addressof(r)。

## 23.10.4 指针安全 [util.dynamic.safety]

- 1 当对引用该对象的参数调用 declare_reachable 的次数超过对引用该对象的参数调用 undeclare_reachable 的次数时，完整对象被声明为可达。

```
void declare_reachable(void* p);
```

- 2 要求：p 应为安全派生指针（6.7.4.3）或空指针值。
- 3 影响：如果 p 不为空，则 p 引用的完整对象随后被声明为可达（6.7.4.3）。
- 4 抛出：如果系统无法分配跟踪已声明可达对象所需的额外内存，则可能抛出 bad_alloc。

```
template <class T> T* undeclare_reachable(T* p);
```

- 5 要求：如果 p 不为空，则 p 引用的完整对象应之前已被声明为可达，并且从调用时起直到对该对象的最后一次 undeclare_reachable(p) 调用为止应保持存活（6.8）。
- 6 返回：p 的安全派生副本，该副本应与 p 相等。
- 7 抛出：不抛出。
- 8 [注：预计对 declare_reachable(p) 的调用将在遇到匹配的 undeclare_reachable(p) 调用之前，除了被引用对象所占用的内存外，还会消耗少量内存。长期运行的程序应确保调用匹配。—— 注 结束]

```
void declare_no_pointers(char* p, size_t n);
```

- 9 要求：指定范围内的字节当前未通过 declare_no_pointers() 注册。如果指定范围位于已分配对象中，则它应完全位于单个已分配对象内。该对象应保持存活直到相应的 undeclare_no_pointers() 调用。[注：在垃圾回收实现中，对象中某个区域通过 declare_no_pointers() 注册这一事实不应阻止该对象被回收。—— 注 结束]
- 10 影响：从 p 开始的 n 个字节不再包含可追踪的指针位置，与其类型无关。因此，通过位于该处的指针进行间接访问是未定义的，如果它指向的对象是由全局 operator new 创建且之前未被声明为可达。[注：这可用于通知垃圾回收器或泄漏检测器，该内存区域无需被追踪。—— 注 结束]
- 11 抛出：不抛出。
- 12 [注：在某些条件下，实现可能需要分配内存。但是，如果内存分配失败，可以忽略该请求。—— 注 结束]

```
void undeclare_no_pointers(char* p, size_t n);
```

- 13 要求：相同范围之前应已传递给 declare_no_pointers()。
- 14 影响：注销通过 declare_no_pointers() 注册的范围以进行销毁。它应在对象生命周期结束之前调用。
- 15 抛出：不抛出。

```
pointer_safety get_pointer_safety() noexcept;
```

- 16 返回：如果实现具有严格指针安全（6.7.4.3），则返回 pointer_safety::strict。如果实现具有宽松指针安全，则 get_pointer_safety 返回 pointer_safety::relaxed 还是 pointer_safety::preferred 由实现定义。

## 23.10.5 对齐 [ptr.align]

```
void* align(size_t alignment, size_t size, void*& ptr, size_t& space);
```

- 1 影响：如果可以将对齐为 alignment 的 size 字节存储放入由 ptr 指向且长度为 space 的缓冲区中，则该函数将 ptr 更新为表示此类存储的第一个可能地址，并减少用于对齐的字节数对应的 space。否则，该函数不执行任何操作。
- 2 要求：
  - alignment 应为 2 的幂
  - ptr 应表示至少为 space 字节的连续存储的地址
- 3 返回：如果请求的对齐缓冲区无法放入可用空间，则返回空指针；否则返回调整后的 ptr 值。
- 4 [注：该函数更新其 ptr 和 space 参数，以便可以对同一缓冲区重复调用，可能使用不同的 alignment 和 size 参数。—— 注 结束]

## 23.10.6 分配器参数标记 [allocator.tag]

```
namespace std {
 struct allocator_arg_t { explicit allocator_arg_t() = default; };
 inline constexpr allocator_arg_t allocator_arg{};
}
```

1 结构体 allocator_arg_t 是一种空结构体类型，用作唯一类型以消除构造函数和函数重载的歧义。具体而言，多种类型（参见 tuple 23.5）具有以 allocator_arg_t 作为第一个参数、紧随其后的参数为满足分配器要求（20.5.3.5）的类型的构造函数。

## 23.10.7 uses_allocator [allocator.uses]

## 23.10.7.1 uses_allocator 特性 [allocator.uses.trait]

```
template <class T, class Alloc> struct uses_allocator;
```

1 备注：自动检测 T 是否具有可从 Alloc 转换的嵌套 allocator_type。满足 BinaryTypeTrait 要求（23.15.1）。实现应提供一个定义，如果限定 ID T::allocator_type 有效且表示一种类型（17.8.2）且 is_convertible_v<Alloc, T::allocator_type> != false，则该定义派生自 true_type；否则，它应派生自 false_type。程序可以特例化此模板，以便为用户定义类型 T 派生自 true_type，该类型没有嵌套 allocator_type 但仍可使用分配器构造，其中：

221) pointer_safety::preferred 可能被返回以指示正在运行泄漏检测器，以便程序可以避免虚假泄漏报告。
