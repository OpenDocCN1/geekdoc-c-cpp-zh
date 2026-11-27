
## 20.13.4 作用域分配器适配器成员

```
scoped_allocator_adaptor();
Effects: Value-initializes the OuterAlloc base class and the inner allocator object.
template <class OuterA2>
scoped_allocator_adaptor(OuterA2& outer_alloc,
InnerAllocs&... inner_allocs) noexcept;
Requires: OuterAlloc shall be constructible from OuterA2.
Effects: Initializes the OuterAlloc base class with std::forward<OuterA2>(outer_alloc) and inner
with innerAllocs... (hence recursively initializing each allocator within the adaptor with the
corresponding allocator from the argument list).
scoped_allocator_adaptor(const scoped_allocator_adaptor& other) noexcept;
Effects: Initializes each allocator within the adaptor with the corresponding allocator from other.
scoped_allocator_adaptor(scoped_allocator_adaptor&& other) noexcept;
Effects: Move constructs each allocator within the adaptor with the corresponding allocator from
other.
template <class OuterA2>
scoped_allocator_adaptor(const scoped_allocator_adaptor<OuterA2,
InnerAllocs...>& other) noexcept;
Requires: OuterAlloc shall be constructible from OuterA2.
Effects: Initializes each allocator within the adaptor with the corresponding allocator from other.
template <class OuterA2>
scoped_allocator_adaptor(scoped_allocator_adaptor<OuterA2,
InnerAllocs...>&& other) noexcept;
Requires: OuterAlloc shall be constructible from OuterA2.
Effects: Initializes each allocator within the adaptor with the corresponding allocator rvalue from
other.
```

在 construct 成员函数中，如果 x 没有 outer_allocator() 成员函数，则 OUTERMOST(x) 为 x，否则为 OUTERMOST(x.outer_allocator())；OUTERMOST_ALLOC_TRAITS(x) 为 allocator_traits<decltype(OUTERMOST(x))>。[注：OUTERMOST(x) 和 OUTERMOST_ALLOC_TRAITS(x) 是递归的。outer_allocator() 的定义有责任确保递归终止。对于 scoped_allocator_adaptor 的所有实例化，递归都会终止。——注结束]

```
inner_allocator_type& inner_allocator() noexcept;
const inner_allocator_type& inner_allocator() const noexcept;
```
返回：*this（如果 sizeof...(InnerAllocs) 为零；否则，返回 inner。

```
outer_allocator_type& outer_allocator() noexcept;
```
返回：static_cast<OuterAlloc&>(*this)。

```
const outer_allocator_type& outer_allocator() const noexcept;
```
返回：static_cast<const OuterAlloc&>(*this)。

```
pointer allocate(size_type n);
```
返回：allocator_traits<OuterAlloc>::allocate(outer_allocator(), n)。

```
pointer allocate(size_type n, const_void_pointer hint);
```
返回：allocator_traits<OuterAlloc>::allocate(outer_allocator(), n, hint)。

```
void deallocate(pointer p, size_type n) noexcept;
```
效果：仿如：allocator_traits<OuterAlloc>::deallocate(outer_allocator(), p, n)。

```
size_type max_size() const;
```
返回：allocator_traits<OuterAlloc>::max_size(outer_allocator())。

```
template <class T, class... Args>
void construct(T* p, Args&&... args);
```

效果：

(9.1) — 如果 uses_allocator_v<T, inner_allocator_type> 为 false 且 is_constructible_v<T, Args...> 为 true，则调用：
OUTERMOST_ALLOC_TRAITS(*this).construct(OUTERMOST(*this), p, std::forward<Args>(args)...)

(9.2) — 否则，如果 uses_allocator_v<T, inner_allocator_type> 为 true 且 is_constructible_v<T, allocator_arg_t, inner_allocator_type&, Args...> 为 true，则调用：
OUTERMOST_ALLOC_TRAITS(*this).construct(OUTERMOST(*this), p, allocator_arg, inner_allocator(), std::forward<Args>(args)...)

(9.3) — 否则，如果 uses_allocator_v<T, inner_allocator_type> 为 true 且 is_constructible_v<T, Args..., inner_allocator_type&> 为 true，则调用：
OUTERMOST_ALLOC_TRAITS(*this).construct(OUTERMOST(*this), p, std::forward<Args>(args)..., inner_allocator())

(9.4) — 否则，程序格式不正确。[注：如果 uses_allocator 求值为 true 但特定构造函数不接受分配器，则会出错。此定义防止向包含元素传递内部分配器时静默失败。——注结束]

```
template <class T1, class T2, class... Args1, class... Args2>
void construct(pair<T1, T2>* p, piecewise_construct_t, tuple<Args1...> x, tuple<Args2...> y);
```

要求：Args1 和 Args2 中的所有类型都应为可拷贝构造（表 24）。

效果：按以下规则从 x 构造一个元组对象 xprime：

(11.1) — 如果 uses_allocator_v<T1, inner_allocator_type> 为 false 且 is_constructible_v<T1, Args1...> 为 true，则 xprime 为 x。

(11.2) — 否则，如果 uses_allocator_v<T1, inner_allocator_type> 为 true 且 is_constructible_v<T1, allocator_arg_t, inner_allocator_type&, Args1...> 为 true，则 xprime 为：
tuple_cat(tuple<allocator_arg_t, inner_allocator_type&>(allocator_arg, inner_allocator()), std::move(x))

(11.3) — 否则，如果 uses_allocator_v<T1, inner_allocator_type> 为 true 且 is_constructible_v<T1, Args1..., inner_allocator_type&> 为 true，则 xprime 为：
tuple_cat(std::move(x), tuple<inner_allocator_type&>(inner_allocator()))

(11.4) — 否则，程序格式不正确。

并按以下规则从 y 构造一个元组对象 yprime：

(11.5) — 如果 uses_allocator_v<T2, inner_allocator_type> 为 false 且 is_constructible_v<T2, Args2...> 为 true，则 yprime 为 y。

(11.6) — 否则，如果 uses_allocator_v<T2, inner_allocator_type> 为 true 且 is_constructible_v<T2, allocator_arg_t, inner_allocator_type&, Args2...> 为 true，则 yprime 为：
tuple_cat(tuple<allocator_arg_t, inner_allocator_type&>(allocator_arg, inner_allocator()), std::move(y))

(11.7) — 否则，如果 uses_allocator_v<T2, inner_allocator_type> 为 true 且 is_constructible_v<T2, Args2..., inner_allocator_type&> 为 true，则 yprime 为：
tuple_cat(std::move(y), tuple<inner_allocator_type&>(inner_allocator()))

(11.8) — 否则，程序格式不正确。

然后调用：
OUTERMOST_ALLOC_TRAITS(*this).construct(OUTERMOST(*this), p, piecewise_construct, std::move(xprime), std::move(yprime))

```
template <class T1, class T2>
void construct(pair<T1, T2*> p);
```
效果：等效于：construct(p, piecewise_construct, tuple<>, tuple<>()); 

```
template <class T1, class T2, class U, class V>
void construct(pair<T1, T2*> p, U&& x, V&& y);
```
效果：等效于：construct(p, piecewise_construct, forward_as_tuple(std::forward<U>(x)), forward_as_tuple(std::forward<V>(y)));

```
template <class T1, class T2, class U, class V>
void construct(pair<T1, T2*> p, const U& x, V&& y);
```
效果：等效于：construct(p, piecewise_construct, forward_as_tuple(x.first), forward_as_tuple(x.second));

```
template <class T1, class T2, class U, class V>
void construct(pair<T1, T2*> p, pair<U, V> x);
```
效果：等效于：construct(p, piecewise_construct, forward_as_tuple(std::forward<U>(x.first)), forward_as_tuple(std::forward<V>(x.second)));

```
template <class T>
void destroy(T* p);
```
效果：调用 OUTERMOST_ALLOC_TRAITS(*this).destroy(OUTERMOST(*this), p)。

```
scoped_allocator_adaptor select_on_container_copy_construction() const;
```
返回：一个新的 scoped_allocator_adaptor 对象，其中适配器内的每个分配器 A 都从对 *this 中对应分配器调用 allocator_traits<A>::select_on_container_copy_construction() 的结果进行初始化。

## 20.13.5 作用域分配器运算符 [scoped.adaptor.operators]

```
template <class OuterA1, class OuterA2, class... InnerAllocs>
bool operator==(const scoped_allocator_adaptor<OuterA1, InnerAllocs...>& a,
               const scoped_allocator_adaptor<OuterA2, InnerAllocs...>& b) noexcept;
```
返回：如果 sizeof...(InnerAllocs) 为零，则 a.outer_allocator() == b.outer_allocator()，否则 a.outer_allocator() == b.outer_allocator() && a.inner_allocator() == b.inner_allocator()

```
template <class OuterA1, class OuterA2, class... InnerAllocs>
bool operator!=(const scoped_allocator_adaptor<OuterA1, InnerAllocs...>& a,
                const scoped_allocator_adaptor<OuterA2, InnerAllocs...>& b) noexcept;
```
返回：!(a == b)。

## 20.14 函数对象 [function.objects]

函数对象类型是一种对象类型（3.9），可以作为函数调用（5.2.2, 13.3.1.1）中后缀表达式的类型。222) 函数对象是函数对象类型的一个对象。在通常期望将函数指针传递给算法模板（第 25 章）的地方，接口被指定为接受函数对象。这不仅使算法模板能够与函数指针一起工作，还使它们能够与任意函数对象一起工作。

### 20.14.1 头文件 <functional> 概要 [functional.syn]

```
namespace std {
// 20.14.4, invoke
template <class F, class... Args>
result_of_t<F&&(Args&&...)> invoke(F&& f, Args&&... args);
}
```

```
// 20.14.5, reference_wrapper
template <class T> class reference_wrapper;
template <class T> reference_wrapper<T> ref(T&) noexcept;
template <class T> void ref(const T&&) = delete;
template <class T> void cref(const T&&) = delete;
template <class T> reference_wrapper<T> cref(const T&) noexcept;
template <class T> reference_wrapper<const T> cref(reference_wrapper<T>) noexcept;
template <class T> reference_wrapper<const T> cref(reference_wrapper<const T>) noexcept;
```

```
// 20.14.6, arithmetic operations
template <class T = void> struct plus;
template <class T = void> struct minus;
template <class T = void> struct multiplies;
template <class T = void> struct divides;
template <class T = void> struct modulus;
template <class T = void> struct negate;
template <> struct plus<void>;
template <> struct minus<void>;
template <> struct multiplies<void>;
template <> struct divides<void>;
```
