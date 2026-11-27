```
pointer allocate(size_type n, const_void_pointer hint);

6 Returns: allocator_traits<OuterAlloc>::allocate(outer_allocator(), n, hint).

void deallocate(pointer p, size_type n) noexcept;

7 Effects: As if by: allocator_traits<OuterAlloc>::deallocate(outer_allocator(), p, n);

size_type max_size() const;

8 Returns: allocator_traits<OuterAlloc>::max_size(outer_allocator()).

template <class T, class... Args>
void construct(T* p, Args&&... args);
```

```
9 Effects:

(9.1) — If uses_allocator_v<T, inner_allocator_type> is false and is_constructible_v<T,
Args...> is true, calls:
OUTERMOST_ALLOC_TRAITS(*this).construct(
OUTERMOST(*this), p, std::forward<Args>(args)...)

(9.2) — Otherwise, if uses_allocator_v<T, inner_allocator_type> is true and is_constructible_v<T,
allocator_arg_t, inner_allocator_type&, Args...> is true, calls:
OUTERMOST_ALLOC_TRAITS(*this).construct(
OUTERMOST(*this), p, allocator_arg, inner_allocator(), std::forward<Args>(args)...)

(9.3) — Otherwise, if uses_allocator_v<T, inner_allocator_type> is true and is_constructible_v<T,
Args..., inner_allocator_type&> is true, calls:
OUTERMOST_ALLOC_TRAITS(*this).construct(
OUTERMOST(*this), p, std::forward<Args>(args)..., inner_allocator())

(9.4) — Otherwise, the program is ill-formed. [Note: An error will result if uses_allocator evaluates
to true but the specific constructor does not take an allocator. This definition prevents a silent
failure to pass an inner allocator to a contained element. — end note]
```

```
template <class T1, class T2, class... Args1, class... Args2>
void construct(pair<T1, T2>* p, piecewise_construct_t,
tuple<Args1...> x, tuple<Args2...> y);
```

```
10 Requires: All of the types in Args1 and Args2 shall be CopyConstructible (Table 24).
```

```
11 Effects: Constructs a tuple object xprime from x by the following rules:

(11.1) — If uses_allocator_v<T1, inner_allocator_type> is false and is_constructible_v<T1,
Args1...> is true, then xprime is x.

(11.2) — Otherwise, if uses_allocator_v<T1, inner_allocator_type> is true and is_constructible_v<T1,
allocator_arg_t, inner_allocator_type&, Args1...> is true, then xprime is:
tuple_cat(
tuple<allocator_arg_t, inner_allocator_type&>(allocator_arg, inner_allocator()),
std::move(x))

(11.3) — Otherwise, if uses_allocator_v<T1, inner_allocator_type> is true and is_constructible_v<T1,
Args1..., inner_allocator_type&> is true, then xprime is:
tuple_cat(std::move(x), tuple<inner_allocator_type&>(inner_allocator()))

(11.4) — Otherwise, the program is ill-formed.

and constructs a tuple object yprime from y by the following rules:

(11.5) — If uses_allocator_v<T2, inner_allocator_type> is false and is_constructible_v<T2,
```