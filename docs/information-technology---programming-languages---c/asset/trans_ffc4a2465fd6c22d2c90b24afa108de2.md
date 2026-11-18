

```cpp
scoped_allocator_adaptor();
template <class OuterA2>
  scoped_allocator_adaptor(OuterA2& outerAlloc,
                           const InnerAllocs&... innerAllocs) noexcept;
scoped_allocator_adaptor(const scoped_allocator_adaptor& other) noexcept;
  scoped_allocator_adaptor(scoped_allocator_adaptor&& other) noexcept;
template <class OuterA2>
  scoped_allocator_adaptor(
    const scoped_allocator_adaptor<OuterA2, InnerAllocs...>& other) noexcept;
template <class OuterA2>
  scoped_allocator_adaptor(
    const scoped_allocator_adaptor<OuterA2, InnerAllocs...>&& other) noexcept;
~scoped_allocator_adaptor();
inner_allocator_type& inner_allocator() noexcept;
  const inner_allocator_type& inner_allocator() const noexcept;
outer_allocator_type& outer_allocator() noexcept;
  const outer_allocator_type& outer_allocator() const noexcept;
pointer allocate(size_type n);
pointer allocate(size_type n, const_void_pointer hint);
void deallocate(pointer p, size_type n) noexcept;
size_type max_size() const;
template <class T, class... Args>
  void construct(T* p, Args&&... args);
template <class T1, class T2, class... Args1, class... Args2>
  void construct(pair<T1, T2>* p, piecewise_construct_t,
                 tuple<Args1...> x, tuple<Args2...> y);
template <class T1, class T2>
  void construct(pair<T1, T2>* p);
template <class T1, class T2, class U, class V>
  void construct(pair<T1, T2>* p, U&& x, V&& y);
template <class T1, class T2, class U, class V>
  void construct(pair<T1, T2>* p, const U&& x, V&& y);
template <class T1, class T2, class U, class V>
  void construct(pair<T1, T2>* p, U&& x, const V&& y);
template <class T1, class T2, class U, class V>
  void construct(pair<T1, T2>* p, const U&& x, const V&& y);
template <class T>
  void destroy(T* p);
scoped_allocator_adaptor select_on_container_copy_construction() const;
};
template <class OuterA1, class OuterA2, class... InnerAllocs>
  bool operator==(const scoped_allocator_adaptor<OuterA1, InnerAllocs...>& a,
                  const scoped_allocator_adaptor<OuterA2, InnerAllocs...>& b) noexcept;
template <class OuterA1, class OuterA2, class... InnerAllocs>
  bool operator!=(const scoped_allocator_adaptor<OuterA1, InnerAllocs...>& a,
                  const scoped_allocator_adaptor<OuterA2, InnerAllocs...>& b) noexcept;
}
```

## § 20.12.1

## 20.12.2 分配器适配器成员类型 [allocator.adaptor.types]

```
typedef see below inner_allocator_type;
```

- 1 类型：如果 sizeof...(InnerAllocs) 为零，则为 scoped_allocator_adaptor<OuterAlloc>；否则，为 scoped_allocator_adaptor<InnerAllocs...>

```
typedef see below propagate_on_container_copy_assignment;
```

- 2 类型：如果对于 OuterAlloc 和 InnerAllocs... 集合中的任意 A，allocator_traits<A>::propagate_on_container_copy_assignment::value 为 true，则为 true_type；否则，为 false_type。

```
typedef see below propagate_on_container_move_assignment;
```

- 3 类型：如果对于 OuterAlloc 和 InnerAllocs... 集合中的任意 A，allocator_traits<A>::propagate_on_container_move_assignment::value 为 true，则为 true_type；否则，为 false_type。

```
typedef see below propagate_on_container_swap;
```

- 4 类型：如果对于 OuterAlloc 和 InnerAllocs... 集合中的任意 A，allocator_traits<A>::propagate_on_container_swap::value 为 true，则为 true_type；否则，为 false_type。

## 20.12.3 分配器适配器构造函数 [allocator.adaptor.cnstr]

```
scoped_allocator_adaptor();
```

- 1 作用：对 OuterAlloc 基类和内部分配器对象进行值初始化。

```
template <class OuterA2>
scoped_allocator_adaptor(OuterA2& outerAlloc,
const InnerAllocs&... innerAllocs) noexcept;
```

- 2 要求：OuterAlloc 必须可从 OuterA2 构造。

- 3 作用：使用 std::forward<OuterA2>(outerAlloc) 初始化 OuterAlloc 基类，并使用 innerAllocs... 初始化 inner（因此使用参数列表中的相应分配器递归初始化适配器中的每个分配器）。

```
scoped_allocator_adaptor(const scoped_allocator_adaptor& other) noexcept;
```

- 4 作用：使用 other 中的相应分配器初始化适配器中的每个分配器。

```
scoped_allocator_adaptor(scoped_allocator_adaptor&& other) noexcept;
```

- 5 作用：使用 other 中的相应分配器对适配器中的每个分配器进行移动构造。

```
template <class OuterA2>
scoped_allocator_adaptor(const scoped_allocator_adaptor<OuterA2, InnerAllocs...>& other) noexcept;
```

- 6 要求：OuterAlloc 必须可从 OuterA2 构造。

- 7 作用：使用 other 中的相应分配器初始化适配器中的每个分配器。

```
template <class OuterA2>
scoped_allocator_adaptor(scoped_allocator_adaptor<OuterA2, InnerAllocs...>&& other) noexcept;
```

- 要求：OuterAlloc 必须可从 OuterA2 构造。

- 作用：使用 other 中的相应分配器右值对适配器中的每个分配器进行初始化。

## 20.12.4 分配器适配器成员 [allocator.adaptor.members]

在 construct 成员函数中，如果 x 没有 outer_allocator() 成员函数，则 OUTERMOST(x) 为 x，否则为 outer_allocator()；OUTERMOST_ALLOC_TRAITS(x) 为 allocator_traits<decltype(OUTERMOST(x))>。[注：OUTERMOST(x) 和 OUTERMOST_ALLOC_TRAITS(x) 是递归操作。outer_allocator() 的定义有责任确保递归终止。对于 scoped_allocator_adaptor 的所有实例化，递归都会终止。——注结束]

```
inner_allocator_type& inner_allocator() noexcept;
const inner_allocator_type& inner_allocator() const noexcept;
```

- 返回：如果 sizeof...(InnerAllocs) 为零，则为 *this；否则，为 inner。

```
outer_allocator_type& outer_allocator() noexcept;
```

- 返回：static_cast<Outer&>(*this)。

```
const outer_allocator_type& outer_allocator() const noexcept;
```

- 返回：static_cast<const Outer&>(*this)。

```
pointer allocate(size_type n);
```

- 返回：allocator_traits<OuterAlloc>::allocate(outer_allocator(), n)。

```
pointer allocate(size_type n, const_void_pointer hint);
```

- 返回：allocator_traits<OuterAlloc>::allocate(outer_allocator(), n, hint)。

```
void deallocate(pointer p, size_type n) noexcept;
```

- 作用：allocator_traits<OuterAlloc>::deallocate(outer_allocator(), p, n);

```
size_type max_size() const;
```

- 返回：allocator_traits<OuterAlloc>::max_size(outer_allocator())。

```
template <class T, class... Args>
void construct(T* p, Args&&... args);
```

- 作用：
  - 如果 uses_allocator<T, inner_allocator_type>::value 为 false 且 is_constructible<T, Args...>::value 为 true，则调用 OUTERMOST_ALLOC_TRAITS(*this)::construct(OUTERMOST(*this), p, std::forward<Args>(args)...)。
  - 否则，如果 uses_allocator<T, inner_allocator_type>::value 为 true 且 is_constructible<T, allocator_arg_t, inner_allocator_type, Args...>::value 为 true，则调用 OUTERMOST_ALLOC_TRAITS(*this)::construct(OUTERMOST(*this), p, allocator_arg, inner_allocator(), std::forward<Args>(args)...)。
  - 否则，如果 uses_allocator<T, inner_allocator_type>::value 为 true 且 is_constructible<T, Args..., inner_allocator_type>::value 为 true，则调用 OUTERMOST_ALLOC_TRAITS(*this)::construct(OUTERMOST(*this), p, std::forward<Args>(args)..., inner_allocator())。
  - 否则，程序格式不正确。[注：如果 uses_allocator 求值为 true 但特定构造函数不接受分配器，则会出错。此定义防止向包含元素传递内部分配器时静默失败。——注结束]

```
template <class T1, class T2, class... Args1, class... Args2>
void construct(pair<T1, T2>* p, piecewise_construct_t,
tuple<Args1...> x, tuple<Args2...> y);
```

- 10 要求：Args1 和 Args2 中的所有类型都必须是可拷贝构造的（表 21）。

- 11 作用：按以下规则从 x 构造元组对象 xprime：
  - 如果 uses_allocator<T1, inner_allocator_type>::value 为 false 且 is_constructible<T1, Args1...>::value 为 true，则 xprime 为 x。
  - 否则，如果 uses_allocator<T1, inner_allocator_type>::value 为 true 且 is_constructible<T1, allocator_arg_t, inner_allocator_type, Args1...>::value 为 true，则 xprime 为 tuple_cat(tuple<allocator_arg_t, inner_allocator_type&>(allocator_arg, inner_allocator_type()), x)。
  - 否则，如果 uses_allocator<T1, inner_allocator_type>::value 为 true 且 is_constructible<T1, Args1...>::value 为 true，则 xprime 为 tuple_cat(x, tuple<inner_allocator_type&>(inner_allocator_type()))。
  - 否则，程序格式不正确。
  并按以下规则从 y 构造元组对象 yprime：
  - 如果 uses_allocator<T2, inner_allocator_type>::value 为 false 且 is_constructible<T2, Args2...>::value 为 true，则 yprime 为 y。
  - 否则，如果 uses_allocator<T2, inner_allocator_type>::value 为 true 且 is_constructible<T2, allocator_arg_t, inner_allocator_type, Args2...>::value 为 true，则 yprime 为 tuple_cat(tuple<allocator_arg_t, inner_allocator_type&>(allocator_arg, inner_allocator_type()), y)。
  - 否则，如果 uses_allocator<T2, inner_allocator_type>::value 为 true 且 is_constructible<T2, Args2...>::value 为 true，则 yprime 为 tuple_cat(y, tuple<inner_allocator_type&>(inner_allocator_type()))。
  - 否则，程序格式不正确。
  然后调用 OUTERMOST_ALLOC_TRAITS(*this)::construct(OUTERMOST(*this), p, piecewise_construct, xprime, yprime)。

```
template <class T1, class T2>
void construct(pair<T1, T2>* p);
```

- 12 作用：等效于 this->construct(p, piecewise_construct, tuple<>(), tuple<()])。

```
template <class T1, class T2, class U, class V>
void construct(pair<T1, T2>* p, U&& x, V&& y);
```

