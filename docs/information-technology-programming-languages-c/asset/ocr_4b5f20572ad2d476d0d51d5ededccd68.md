```
monotonic_buffer_resource()
 : monotonic_buffer_resource(get_default_resource()) {}
 explicit monotonic_buffer_resource(size_t initial_size)
 : monotonic_buffer_resource(initial_size, get_default_resource()) {}
 monotonic_buffer_resource(void* buffer, size_t buffer_size)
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

# 23.12.6.1 monotonic_buffer_resource constructor and destructor

[mem.res.monotonic.buffer.ctor]

```
explicit monotonic_buffer_resource(memory_resource* upstream);
 monotonic_buffer_resource(size_t initial_size, memory_resource* upstream);
```

+   1 Requires: upstream shall be the address of a valid memory resource. initial_size, if specified, shall be greater than zero.

+   2 Effects: Sets upstream_rsrc to upstream and current_buffer to nullptr. If initial_size is specified, sets next_buffer_size to at least initial_size; otherwise sets next_buffer_size to an implementation-defined size.

```
monotonic_buffer_resource(void* buffer, size_t buffer_size, memory_resource* upstream);
```

+   3 Requires: upstream shall be the address of a valid memory resource. buffer_size shall be no larger than the number of bytes in buffer.

+   4 Effects: Sets upstream_rsrc to upstream, current_buffer to buffer, and next_buffer_size to buffer_size (but not less than 1), then increases next_buffer_size by an implementation-defined growth factor (which need not be integral).

```
~monotonic_buffer_resource();
```

+   5 Effects: Calls release().

# 23.12.6.2 monotonic_buffer_resource members

[mem.res.monotonic.buffer.mem]

```
void release();
```

+   1 Effects: Calls upstream_rsrc->deallocate() as necessary to release all allocated memory.

+   2 [Note: The memory is released back to upstream_rsrc even if some blocks that were allocated from this have not been deallocated from this. — end note]