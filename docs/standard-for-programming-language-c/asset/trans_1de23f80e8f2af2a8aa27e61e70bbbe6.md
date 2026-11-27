

bool do_is_equal(const memory_resource& other) const noexcept override;
};

## 20.12.5.2 pool_options 数据成员 [mem.res.pool.options]

The members of pool_options comprise a set of constructor options for pool resources. The effect of each option on the pool resource behavior is described below:

pool_options 的成员构成一组用于池资源的构造函数选项。每个选项对池资源行为的影响如下所述：

```
size_t max_blocks_per_chunk;
```

The maximum number of blocks that will be allocated at once from the upstream memory resource (20.12.6) to replenish a pool. If the value of max_blocks_per_chunk is zero or is greater than an implementation-defined limit, that limit is used instead. The implementation may choose to use a smaller value than is specified in this field and may use different values for different pools.

从上游内存资源（20.12.6）一次分配以补充池的最大块数。如果 max_blocks_per_chunk 的值为零或大于实现定义的限制，则使用该限制。实现可以选择使用小于此字段中指定的值，并可以为不同的池使用不同的值。

```
size_t largest_required_pool_block;
```

The largest allocation size that is required to be fulfilled using the pooling mechanism. Attempts to allocate a single block larger than this threshold will be allocated directly from the upstream memory resource. If largest_required_pool_block is zero or is greater than an implementation-defined limit, that limit is used instead. The implementation may choose a pass-through threshold larger than specified in this field.

使用池机制必须满足的最大分配大小。尝试分配大于此阈值的单个块将直接从上游内存资源分配。如果 largest_required_pool_block 为零或大于实现定义的限制，则使用该限制。实现可以选择大于此字段中指定的直通阈值。

## 20.12.5.3 池资源构造函数和析构函数 [mem.res.pool.ctor]

```
synchronized_pool_resource(const pool_options& opts, memory_resource* upstream);
unsynchronized_pool_resource(const pool_options& opts, memory_resource* upstream);
```

Requires: upstream is the address of a valid memory resource.

Requires: upstream 必须是有效内存资源的地址。

Effects: Constructs a pool resource object that will obtain memory from upstream whenever the pool resource is unable to satisfy a memory request from its own internal data structures. The resulting object will hold a copy of upstream, but will not own the resource to which upstream points. [Note: The intention is that calls to upstream->allocate() will be substantially fewer than calls to this->allocate() in most cases. — end note] The behavior of the pooling mechanism is tuned according to the value of the opts argument.

Effects: 构造一个池资源对象，当池资源无法从其自身内部数据结构满足内存请求时，将从 upstream 获取内存。生成的对象将保留 upstream 的副本，但不会拥有 upstream 指向的资源。[Note: 意图是大多数情况下对 upstream->allocate() 的调用将远少于对 this->allocate() 的调用。— end note] 池机制的行为根据 opts 参数的值进行调整。

Throws: Nothing unless upstream->allocate() throws. It is unspecified if, or under what conditions, this constructor calls upstream->allocate().

Throws: 除非 upstream->allocate() 抛出异常，否则不抛出。未指定此构造函数是否或在什么条件下会调用 upstream->allocate()。

```
virtual ~synchronized_pool_resource();
virtual ~unsynchronized_pool_resource();
```

Effects: Calls release().

Effects: 调用 release()。

## 20.12.5.4 池资源成员 [mem.res.pool.mem]

```
void release();
```

Effects: Calls upstream_resource()->deallocate() as necessary to release all allocated memory. [Note: The memory is released back to upstream_resource() even if deallocate has not been called for some of the allocated blocks. — end note]

Effects: 根据需要调用 upstream_resource()->deallocate() 以释放所有已分配的内存。[Note: 即使未对某些已分配块调用 deallocate，内存也会释放回 upstream_resource()。— end note]

```
memory_resource* upstream_resource() const;
```

Returns: The value of the upstream argument provided to the constructor of this object.

Returns: 传递给此对象构造函数的 upstream 参数的值。

```
pool_options options() const;
```

Returns: The options that control the pooling behavior of this resource. The values in the returned struct may differ from those supplied to the pool resource constructor in that values of zero will be replaced with implementation-defined defaults, and sizes may be rounded to unspecified granularity.

Returns: 控制此资源池行为的选项。返回的结构体中的值可能与提供给池资源构造函数的值不同，即零值将被替换为实现定义的默认值，且大小可能会被舍入到未指定的粒度。

```
void* do_allocate(size_t bytes, size_t alignment) override;
```

Returns: A pointer to allocated storage (7.7.4.2) with a size of at least bytes. The size and alignment of the allocated memory shall meet the requirements for a class derived from memory_resource (20.12).

Returns: 指向大小至少为 bytes 的已分配存储（7.7.4.2）的指针。已分配内存的大小和对齐应满足派生自 memory_resource（20.12）的类的要求。

Effects: If the pool selected for a block of size bytes is unable to satisfy the memory request from its own internal data structures, it will call upstream_resource()->allocate() to obtain more memory. If bytes is larger than that which the largest pool can handle, then memory will be allocated using upstream_resource()->allocate().

Effects: 如果为大小为 bytes 的块选择的池无法从其自身内部数据结构满足内存请求，它将调用 upstream_resource()->allocate() 以获取更多内存。如果 bytes 大于最大池能够处理的大小，则将使用 upstream_resource()->allocate() 分配内存。

Throws: Nothing unless upstream_resource()->allocate() throws.

Throws: 除非 upstream_resource()->allocate() 抛出异常，否则不抛出。

```
void do_deallocate(void* p, size_t bytes, size_t alignment) override;
```

Effects: Returns the memory at p to the pool. It is unspecified if, or under what circumstances, this operation will result in a call to upstream_resource()->deallocate().

Effects: 将 p 处的内存返回到池中。未指定此操作是否或在什么情况下会导致调用 upstream_resource()->deallocate()。

Throws: Nothing.

Throws: 无。

```
bool synchronized_pool_resource::do_is_equal(const memory_resource& other) const noexcept override;
```

Returns: this == dynamic_cast<const synchronized_pool_resource*>(&other).

Returns: this == dynamic_cast<const synchronized_pool_resource*>(&other).

```
bool unsynchronized_pool_resource::do_is_equal(const memory_resource& other) const noexcept override;
```

Returns: this == dynamic_cast<const unsynchronized_pool_resource*>(&other).

Returns: this == dynamic_cast<const unsynchronized_pool_resource*>(&other).

## 20.12.6 类 monotonic_buffer_resource [mem.res.monotonic.buffer]

A monotonic_buffer_resource is a special-purpose memory resource intended for very fast memory allocations in situations where memory is used to build up a few objects and then is released all at once when the memory resource object is destroyed. It has the following qualities:

monotonic_buffer_resource 是一种特殊用途的内存资源，旨在在内存用于构建少量对象并在内存资源对象销毁时一次性释放的情况下进行非常快速的内存分配。它具有以下特性：

- (1.1) — A call to deallocate has no effect, thus the amount of memory consumed increases monotonically until the resource is destroyed.

- (1.1) — 调用 deallocate 没有效果，因此已消耗的内存量会单调增加，直到资源被销毁。

- (1.2) — The program can supply an initial buffer, which the allocator uses to satisfy memory requests.

- (1.2) — 程序可以提供一个初始缓冲区，分配器使用它来满足内存请求。

- (1.3) — When the initial buffer (if any) is exhausted, it obtains additional buffers from an upstream memory resource supplied at construction. Each additional buffer is larger than the previous one, following a geometric progression.

- (1.3) — 当初始缓冲区（如果有）耗尽时，它从构造时提供的上游内存资源获取额外缓冲区。每个额外缓冲区都比前一个大，遵循等比级数。

- (1.4) — It is intended for access from one thread of control at a time. Specifically, calls to allocate and deallocate do not synchronize with one another.

- (1.4) — 旨在一次由一个控制线程访问。具体而言，对 allocate 和 deallocate 的调用不会相互同步。

- (1.5) — It frees the allocated memory on destruction, even if deallocate has not been called for some of the allocated blocks.

- (1.5) — 在销毁时释放已分配的内存，即使未对某些已分配块调用 deallocate。

```
class monotonic_buffer_resource : public memory_resource {
memory_resource* upstream_rsrc; // exposition only
void* current_buffer; // exposition only
size_t next_buffer_size; // exposition only
public:
explicit monotonic_buffer_resource(memory_resource* upstream);
monotonic_buffer_resource(size_t initial_size, memory_resource* upstream);
monotonic_buffer_resource(void *buffer, size_t buffer_size,
								 memory_resource *upstream);

monotonic_buffer_resource()
	: monotonic_buffer_resource(get_default_resource()) {}
explicit monotonic_buffer_resource(size_t initial_size)
	: monotonic_buffer_resource(initial_size, get_default_resource()) {}
monotonic_buffer_resource(void *buffer, size_t buffer_size)
	: monotonic_buffer_resource(buffer, buffer_size, get_default_resource()) {}

monotonic_buffer_resource(const monotonic_buffer_resource&) = delete;
virtual ~monotonic_buffer_resource();

monotonic_buffer_resource
operator=(const monotonic_buffer_resource&) = delete;

void release();
memory_resource* upstream_resource() const;

protected:
	void* do_allocate(size_t bytes, size_t alignment) override;
	void do_deallocate(void* p, size_t bytes, size_t alignment) override;
	bool do_is_equal(const memory_resource& other) const noexcept override;
};
```

### 20.12.6.1 monotonic_buffer_resource 构造函数和析构函数 [mem.res.monotonic.buffer.ctor]

```
explicit monotonic_buffer_resource(memory_resource* upstream);
monotonic_buffer_resource(size_t initial_size, memory_resource* upstream);
```

- 1 Requires: upstream shall be the address of a valid memory resource. initial_size, if specified, shall be greater than zero.

- 1 Requires: upstream 必须是有效内存资源的地址。如果指定了 initial_size，则其应大于零。

- 2 Effects: Sets upstream_rsrc to upstream and current_buffer to nullptr. If initial_size is specified, sets next_buffer_size to at least initial_size; otherwise sets next_buffer_size to an implementation-defined size.

- 2 Effects: 将 upstream_rsrc 设置为 upstream，current_buffer 设置为 nullptr。如果指定了 initial_size，则将 next_buffer_size 设置为至少 initial_size；否则将 next_buffer_size 设置为实现定义的大小。

```
monotonic_buffer_resource(void* buffer, size_t buffer_size, memory_resource* upstream);
```

- 3 Requires: upstream shall be the address of a valid memory resource. buffer_size shall be no larger than the number of bytes in buffer.

- 3 Requires: upstream 必须是有效内存资源的地址。buffer_size 不得大于 buffer 中的字节数。

- 4 Effects: Sets upstream_rsrc to upstream, current_buffer to buffer, and next_buffer_size to buffer_size (but not less than 1), then increases next_buffer_size by an implementation-defined growth factor (which need not be integral).

- 4 Effects: 将 upstream_rsrc 设置为 upstream，current_buffer 设置为 buffer，next_buffer_size 设置为 buffer_size（但不小于 1），然后按实现定义的增长因子（不必是整数）增加 next_buffer_size。

```
~monotonic_buffer_resource();
```

- 5 Effects: Calls release().

- 5 Effects: 调用 release()。

### 20.12.6.2 monotonic_buffer_resource 成员 [mem.res.monotonic.buffer.mem]

```
void release();
```

- 1 Effects: Calls upstream_rsrc->deallocate() as necessary to release all allocated memory.

- 1 Effects: 根据需要调用 upstream_rsrc->deallocate() 以释放所有已分配的内存。

