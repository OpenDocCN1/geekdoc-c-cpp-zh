

```cpp
using OuterTraits = allocator_traits<OuterAlloc>; // exposition only
scoped_allocator_adaptor<InnerAllocs...> inner; // exposition only

public:
using outer_allocator_type = OuterAlloc;
using inner_allocator_type = see below;

using value_type = typename OuterTraits::value_type;
using size_type = typename OuterTraits::size_type;
using difference_type = typename OuterTraits::difference_type;
using pointer = typename OuterTraits::pointer;
using const_pointer = typename OuterTraits::const_pointer;
using void_pointer = typename OuterTraits::void_pointer;
using const_void_pointer = typename OuterTraits::const_void_pointer;

using propagate_on_container_copy_assignment = see below;
using propagate_on_container_move_assignment = see below;
using propagate_on_container_swap = see below;
using is_always_equal = see below;

template <class Tp>
struct rebind {
using other = scoped_allocator_adaptor<OuterTraits::template rebind_alloc<Tp>, InnerAllocs...>;
};

scoped_allocator_adaptor();
template <class OuterA2>
scoped_allocator_adaptor(const OuterA2& outerAlloc,
const InnerAllocs&... innerAllocs) noexcept;
scoped_allocator_adaptor(const scoped_allocator_adaptor& other) noexcept;
scoped_allocator_adaptor(scoped_allocator_adaptor&& other) noexcept;

template <class OuterA2>
scoped_allocator_adaptor(
const scoped_allocator_adaptor<OuterA2, InnerAllocs...>& other) noexcept;
template <class OuterA2>
scoped_allocator_adaptor(
scoped_allocator_adaptor<OuterA2, InnerAllocs...>&& other) noexcept;

scoped_allocator_adaptor& operator=(const scoped_allocator_adaptor&) = default;
scoped_allocator_adaptor& operator=(scoped_allocator_adaptor&&) = default;
~scoped_allocator_adaptor();

inner_allocator_type& inner_allocator() noexcept;
const inner_allocator_type& inner_allocator() const noexcept;
outer_allocator_type& outer_allocator() noexcept;
const outer_allocator_type& outer_allocator() const noexcept;

pointer allocate(size_type n);
pointer allocate(size_type n, const_void_pointer hint);
void deallocate(pointer p, size_type n);
size_type max_size() const;

template <class T, class... Args>
  void construct(T* p, Args&&... args);
template <class T1, class T2, class... Args1, class... Args2>
  void construct(pair<T1, T2>* p, piecewise_construct_t,
                 tuple<Args1&&...> x, tuple<Args2&&...> y);
template <class T1, class T2>
  void construct(pair<T1, T2>* p);
template <class T1, class T2, class U, class V>
  void construct(pair<T1, T2>* p, U&& x, V&& y);
template <class T1, class T2, class U, class V>
  void construct(pair<T1, T2>* p, const U& x, const V& x);
template <class T1, class T2, class U, class V>
  void construct(pair<T1, T2>* p, U&& x, V&& x);
template <class T1, class T2, class U, class V>
  void construct(pair<T1, T2>* p, const U& x, V&& x);

template <class T>
  void destroy(T* p);

scoped_allocator_adaptor select_on_container_copy_construction() const;
};

template<class OuterAlloc, class... InnerAllocs>
  scoped_allocator_adaptor(OuterAlloc, InnerAllocs...)
  -> scoped_allocator_adaptor<OuterAlloc, InnerAllocs...>;

template <class OuterA1, class OuterA2, class... InnerAllocs>
  bool operator==(const scoped_allocator_adaptor<OuterA1, InnerAllocs...>& a,
                  const scoped_allocator_adaptor<OuterA2, InnerAllocs...>& b) noexcept;
template <class OuterA1, class OuterA2, class... InnerAllocs>
  bool operator!=(const scoped_allocator_adaptor<OuterA1, InnerAllocs...>& a,
                  const scoped_allocator_adaptor<OuterA2, InnerAllocs...>& b) noexcept;
```

## 23.13.2 分配器适配器成员类型 [allocator.adaptor.types]

using inner_allocator_type = 如下所示；

- 1 类型：如果 `sizeof...(InnerAllocs)` 为零，则为 `scoped_allocator_adaptor<OuterAlloc>`；否则，为 `scoped_allocator_adaptor<InnerAllocs...>`。

using propagate_on_container_copy_assignment = 如下所示；

- 2 类型：如果对于 OuterAlloc 和 InnerAllocs... 集合中的任意 A，`allocator_traits<A>::propagate_on_container_copy_assignment::value` 为 true，则为 `true_type`；否则，为 `false_type`。

using propagate_on_container_move_assignment = 如下所示；

- 3 类型：如果对于 OuterAlloc 和 InnerAllocs... 集合中的任意 A，`allocator_traits<A>::propagate_on_container_move_assignment::value` 为 true，则为 `true_type`；否则，为 `false_type`。

using propagate_on_container_swap = 如下所示；

- 4 类型：如果对于 OuterAlloc 和 InnerAllocs... 集合中的任意 A，`allocator_traits<A>::propagate_on_container_swap::value` 为 true，则为 `true_type`；否则，为 `false_type`。

using is_always_equal = 如下所示；

- 5 类型：如果对于 OuterAlloc 和 InnerAllocs ... 集合中的每个 A，`allocator_traits<A>::is_always_equal::value` 为 true，则为 `true_type`；否则，为 `false_type`。

## 23.13.3 分配器适配器构造函数 [allocator.adaptor.cnstr]

```
scoped_allocator_adaptor();
```

1 作用：对 OuterAlloc 基类和内部分配器对象进行值初始化。

```
template <class OuterA2> scoped_allocator_adaptor(OuterA2& outerAlloc, const InnerAllocs&... innerAllocs) noexcept;
```

2 作用：使用 `std::forward<OuterA2>(outerAlloc)` 初始化 OuterAlloc 基类，并使用 `innerAllocs...` 初始化 inner（因此使用参数列表中的相应分配器递归地初始化适配器中的每个分配器）。

3 备注：除非 `is_constructible_v<OuterAlloc, OuterA2>` 为 true，否则此构造函数不参与重载决策。

```
scoped_allocator_adaptor(const scoped_allocator_adaptor& other) noexcept;
```

4 作用：使用 other 中的相应分配器初始化适配器中的每个分配器。

```
scoped_allocator_adaptor(scoped_allocator_adaptor&& other) noexcept;
```

5 作用：使用 other 中的相应分配器对适配器中的每个分配器进行移动构造。

```
template <class OuterA2> scoped_allocator_adaptor(const scoped_allocator_adaptor<OuterA2, InnerAllocs...>& other) noexcept;
```

6 作用：使用 other 中的相应分配器初始化适配器中的每个分配器。

7 备注：除非 `is_constructible_v<OuterAlloc, const OuterA2&>` 为 true，否则此构造函数不参与重载决策。

```
template <class OuterA2> scoped_allocator_adaptor(scoped_allocator_adaptor<OuterA2, InnerAllocs...>&& other) noexcept;
```

8 作用：使用 other 中的相应分配器右值初始化适配器中的每个分配器。

9 备注：除非 `is_constructible_v<OuterAlloc, OuterA2>` 为 true，否则此构造函数不参与重载决策。

## 23.13.4 分配器适配器成员 [allocator.adaptor.members]

1 在 construct 成员函数中，如果 x 没有 outer_allocator() 成员函数，则 OUTERMOST(x) 为 x；否则为 OUTERMOST(x.outer_allocator())；OUTERMOST_ALLOC_TRAITS(x) 为 `allocator_traits<decay_t<OUTERMOST(x)>>`。[注：OUTERMOST(x) 和 OUTERMOST_ALLOC_TRAITS(x) 是递归操作。outer_allocator() 的定义有责任确保递归终止。对于 scoped_allocator_adaptor 的所有实例化，递归都会终止。——结束注]

```
inner_allocator_type& inner_allocator() noexcept;
```

```
const inner_allocator_type& inner_allocator() const noexcept;
```

2 返回：如果 `sizeof...(InnerAllocs)` 为零，则返回 `*this`；否则返回 inner。

```
outer_allocator_type& outer_allocator() noexcept;
```

3 返回：`static_cast<OuterAlloc&>(*this)`。

- const outer_allocator_type& outer_allocator() const noexcept;
  返回：`static_cast<const OuterAlloc&>(*this)`。

- pointer allocate(size_type n);
  返回：`allocator_traits<OuterAlloc>::allocate(outer_allocator(), n)`。

- pointer allocate(size_type n, const_void_pointer hint);
  返回：`allocator_traits<OuterAlloc>::allocate(outer_allocator(), n, hint)`。

- void deallocate(pointer p, size_type n) noexcept;
  作用：仿效：`allocator_traits<OuterAlloc>::deallocate(outer_allocator(), p, n)`；

- size_type max_size() const;
  返回：`allocator_traits<OuterAlloc>::max_size(outer_allocator())`。

```
template <class T, class... Args>
void construct(T* p, Args&&... args);
```

- 作用：
  — 如果 `uses_allocator_v<T, inner_allocator_type>` 为 false 且 `is_constructible_v<T, Args...>` 为 true，则调用：
  OUTERMOST_ALLOC_TRAITS(*this)::construct(
  OUTERMOST(*this), p, std::forward<Args>(args)...)
  — 否则，如果 `uses_allocator_v<T, inner_allocator_type>` 为 true 且 `is_constructible_v<T, allocator_arg_t, inner_allocator_type&, Args...>` 为 true，则调用：
  OUTERMOST_ALLOC_TRAITS(*this)::construct(
  OUTERMOST(*this), p, allocator_arg, inner_allocator(), std::forward<Args>(args)...)
  — 否则，如果 `uses_allocator_v<T, inner_allocator_type>` 为 true 且 `is_constructible_v<T, Args..., inner_allocator_type&>` 为 true，则调用：
  OUTERMOST_ALLOC_TRAITS(*this)::construct(
  OUTERMOST(*this), p, std::forward<Args>(args)..., inner_allocator())
  — 否则，程序格式不正确。[注：如果 uses_allocator 计算结果为 true 但特定构造函数不接受分配器，则会出错。此定义防止向包含元素传递内部分配器时静默失败。——结束注]

```
template <class T1, class T2, class... Args1, class... Args2>
void construct(pair<T1, T2>* x, piecewise_construct_t,
tuple<Args1&&...> x, tuple<Args2&&...> y);
```

- 要求：Args1 和 Args2 中的所有类型都应为 CopyConstructible（表 24）。

- 作用：按以下规则从 x 构造 tuple 对象 xprime：
  — 如果 `uses_allocator_v<T1, inner_allocator_type>` 为 false 且 `is_constructible_v<T1, Args1...>` 为 true，则 xprime 为 x。
  — 否则，如果 `uses_allocator_v<T1, inner_allocator_type>` 为 true 且 `is_constructible_v<T1, allocator_arg_t, inner_allocator_type&, Args1...>` 为 true，则 xprime 为：
  tuple_cat(
  tuple<allocator_arg_t, inner_allocator_type&>(allocator_arg, inner_allocator()),
  std::move(x))
  — 否则，如果 `uses_allocator_v<T1, inner_allocator_type>` 为 true 且 `is_constructible_v<T1`,

