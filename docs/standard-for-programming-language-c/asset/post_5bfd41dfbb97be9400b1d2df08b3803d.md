
Effects: Construct a T object in the storage whose address is represented by p by uses-allocator construction with allocator resource() and constructor arguments std::forward<Args>(args)... Throws: Nothing unless the constructor for T throws.

```
template <class T1, class T2, class... Args1, class... Args2>
void construct(pair<T1,T2>* p, piecewise_construct_t,
 tuple<Args1...> x, tuple<Args2...> y);
```

[Note: This method and the construct methods that follow are overloads for piecewise construction of pairs (20.4.2). — end note]

Effects: Let xprime be a tuple constructed from x according to the appropriate rule from the following list. [Note: The following description can be summarized as constructing a pair<T1, T2> object in the storage whose address is represented by p as if by separate uses-allocator construction with allocator resource() (20.10.7.2) of p->first using the elements of x and p->second using the elements of y. — end note]

- (9.1) — If uses_allocator_v<T1, memory_resource*> is false
  and is_constructible_v<T1, Args1...> is true,
  then xprime is x.
- (9.2) — Otherwise, if uses_allocator_v<T1, memory_resource*> is true
  and is_constructible_v<T1, allocator_arg_t, memory_resource*, Args1...> is true,
  then xprime is tuple_cat(make_tuple(allocator_arg), resource(), std::move(x)).
- (9.3) — Otherwise, if uses_allocator_v<T1, memory_resource*> is true
  and is_constructible_v<T1, Args1..., memory_resource*> is true,
  then xprime is tuple_cat(std::move(x), make_tuple(resource())).
- (9.4) — Otherwise the program is ill-formed.
- (9.5) — If uses_allocator_v<T2, memory_resource*> is false
  and is_constructible_v<T2, Args2...> is true,
  then yprime is y.
- (9.6) — Otherwise, if uses_allocator_v<T2, memory_resource*> is true
  and is_constructible_v<T2, allocator_arg_t, memory_resource*, Args2...> is true,
  then yprime is tuple_cat(make_tuple(allocator_arg), resource(), std::move(y)).
- (9.7) — Otherwise, if uses_allocator_v<T2, memory_resource*> is true
  and is_constructible_v<T2, Args2..., memory_resource*> is true,
  then yprime is tuple_cat(std::move(y), make_tuple(resource())).
- (9.8) — Otherwise the program is ill-formed.

Then, using piecewise_construct, xprime, and yprime as the constructor arguments, this function constructs a pair<T1, T2> object in the storage whose address is represented by p.

```
template <class T1, class T2>
void construct(pair<T1,T2>* p);
```

Effects: Equivalent to:
construct(p, piecewise_construct, tuple<>() , tuple<>());

```
template <class T1, class T2, class U, class V>
void construct(pair<T1,T2>* p, U&& x, V&& y);
```

Effects: Equivalent to:

```
construct(p, piecewise_construct,
 forward_as_tuple(std::forward<U>(x)),
 forward_as_tuple(std::forward<V>(y)));
```

```
template <class T1, class T2, class U, class V>
void construct(pair<T1,T2>* p, const pair<U,V>& pr);
```

12 Effects: Equivalent to:
construct(p, piecewise_construct,
 forward_as_tuple(pr.first),
 forward_as_tuple(pr.second));

```
template <class T1, class T2, class U, class V>
void construct(pair<T1,T2>* p, pair<U,V>&& pr);
```

13 Effects: Equivalent to:
construct(p, piecewise_construct,
 forward_as_tuple(std::forward<U>(pr.first)),
 forward_as_tuple(std::forward<V>(pr.second)));

```
template <class T>
void destroy(T* p);
```

14 Effects: As if by p->~T().

```
polymorphic_allocator select_on_container_copy_construction() const;
```

15 Returns: polymorphic_allocator().

16 [ Note: The memory resource is not propagated. — end note ]

```
memory_resource* resource() const;
```

17 Returns: memory_resource.

## 20.12.3.3 polymorphic_allocator equality

```
template <class T1, class T2>
bool operator==(const polymorphic_allocator<T1>& a,
 const polymorphic_allocator<T2>& b) noexcept;
```

1 Returns: *a.resource() == *b.resource().

```
template <class T1, class T2>
bool operator!=(const polymorphic_allocator<T1>& a,
 const polymorphic_allocator<T2>& b) noexcept;
```

2 Returns: !(a == b).

## 20.12.4 Access to program-wide memory_resource objects

```
memory_resource* new_delete_resource() noexcept;
```

1 Returns: A pointer to a static-duration object of a type derived from memory_resource that can
serve as a resource for allocating memory using ::operator new and ::operator delete. The same
value is returned every time this function is called. For a return value p and a memory resource r,
p->is_equal(r) returns &r == p.

```
memory_resource* null_memory_resource() noexcept;
```

2 Returns: A pointer to a static-duration object of a type derived from memory_resource for which allocate() always throws bad_alloc and for which deallocate() has no effect. The same value is returned every time this function is called. For a return value p and a memory resource r, p->is_equal(r) returns r == p.

- 3 The default memory resource pointer is a pointer to a memory resource that is used by certain facilities when an explicit memory resource is not supplied through the interface. Its initial value is the return value of new_delete_resource().

```
memory_resource* set_default_resource(memory_resource* r) noexcept;
```

- 4 Effects: If r is non-null, sets the value of the default memory resource pointer to r, otherwise sets the default memory resource pointer to new_delete_resource().

- 5 Postconditions: get_default_resource() == r.

- 6 Returns: The previous value of the default memory resource pointer.

- 7 Remarks: Calling the set_default_resource and get_default_resource functions shall not incur a data race. A call to the set_default_resource function shall synchronize with subsequent calls to the set_default_resource and get_default_resource functions.

```
memory_resource* get_default_resource() noexcept;
```

- 8 Returns: The current value of the default memory resource pointer.

## 20.12.5 Pool resource classes [mem.res.pool]

### 20.12.5.1 Classes synchronized_pool_resource and unsynchronized_pool_resource [mem.res.pool.overview]

- 1 The synchronized_pool_resource and unsynchronized_pool_resource classes (collectively called pool resource classes) are general-purpose memory resources having the following qualities:

- (1.1) — Each resource frees its allocated memory on destruction, even if deallocate has not been called for some of the allocated blocks.

- (1.2) — A pool resource consists of a collection of pools, serving requests for different block sizes. Each individual pool manages a collection of chunks that are in turn divided into blocks of uniform size, returned via calls to do_allocate(size, alignment) is dispatched to the pool serving the smallest blocks accommodating at least size bytes.

- (1.3) — When a particular pool is exhausted, allocating a block from that pool results in the allocation of an additional chunk of memory from the upstream allocator (supplied at construction), thus replenishing the pool. With each successive replenishment, the chunk size obtained increases geometrically. [Note: By allocating memory in chunks, the pooling strategy increases the chance that consecutive allocations will be close together in memory. — end note]

- (1.4) — Allocation requests that exceed the largest block size of any pool are fulfilled directly from the upstream allocator.

- (1.5) — A pool_options struct may be passed to the pool resource constructors to tune the largest block size and the maximum chunk size.

- 2 A synchronized_pool_resource may be accessed from multiple threads without external synchronization and may have thread-specific pools to reduce synchronization costs. An unsynchronized_pool_resource class may not be accessed from multiple threads simultaneously and thus avoids the cost of synchronization entirely in single-threaded applications.

```
struct pool_options {
size_t max_blocks_per_chunk = 0;
size_t largest_required_pool_block = 0;
};
```

```
cpp
class synchronized_pool_resource : public memory_resource {
public:
    synchronized_pool_resource(const pool_options& opts,
                               memory_resource* upstream);

    synchronized_pool_resource()
        : synchronized_pool_resource(pool_options(), get_default_resource()) {}
    explicit synchronized_pool_resource(memory_resource* upstream)
        : synchronized_pool_resource(pool_options(), upstream) {}
    explicit synchronized_pool_resource(const pool_options& opts)
        : synchronized_pool_resource(opts, get_default_resource()) {}

    synchronized_pool_resource(const synchronized_pool_resource&) = delete;
    virtual ~synchronized_pool_resource();

    synchronized_pool_resource&
    operator=(const synchronized_pool_resource&) = delete;

    void release();
    memory_resource* upstream_resource() const;
    pool_options options() const;

protected:
    void* do_allocate(size_t bytes, size_t alignment) override;
    void do_deallocate(void* p, size_t bytes, size_t alignment) override;

    bool do_is_equal(const memory_resource& other) const noexcept override;
};
```

```
cpp
class unsynchronized_pool_resource : public memory_resource {
public:
    unsynchronized_pool_resource(const pool_options& opts,
                                 memory_resource* upstream);

    unsynchronized_pool_resource()
        : unsynchronized_pool_resource(pool_options(), get_default_resource()) {}
    explicit unsynchronized_pool_resource(memory_resource* upstream)
        : unsynchronized_pool_resource(pool_options(), upstream) {}
    explicit unsynchronized_pool_resource(const pool_options& opts)
        : unsynchronized_pool_resource(opts, get_default_resource()) {}

    unsynchronized_pool_resource(const unsynchronized_pool_resource&) = delete;
    virtual ~unsynchronized_pool_resource();

    unsynchronized_pool_resource&
    operator=(const unsynchronized_pool_resource&) = delete;

    void release();
    memory_resource* upstream_resource() const;
    pool_options options() const;

protected:
    void* do_allocate(size_t bytes, size_t alignment) override;
    void do_deallocate(void* p, size_t bytes, size_t alignment) override;
```
