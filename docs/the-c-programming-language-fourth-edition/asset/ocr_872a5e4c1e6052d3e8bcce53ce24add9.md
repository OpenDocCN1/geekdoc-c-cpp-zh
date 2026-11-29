```
template<typename T>
pair<T*,ptrdiff_t> get_temporary_y_buffer(ptrdiff_t); // allocate, don't
initialize template<typename T>
```

```
void return_temporary_buffer(T*); // deallocate, don't destroy A
```

get_temporary_y_buffer<X>(n) operation tries to allocate space for n or more objects of type X. If it succeeds in allocating some memory, it returns a pointer to the first uninitialized space and the number of objects of type X that will fit into that space; otherwise, the second value of the pair is zero. The idea is that a system may keep space ready for fast allocation so that requesting space for n objects of a given size may yield space for more than n. It may also yield less, however, so one way of using get_temporary_y_buffer() is to optimistically ask for a lot and then use what happens to ptg10564057

be available.

A buffer obtained by get_temporary_y_buffer() must be freed for other use by a call of return_temporary_buffer(). Just as get_temporary_y_buffer() allocates without constructing, return_temporary_buffer() frees without destroying. Because get_temporary_y_buffer() is low-level and likely to be optimized for managing temporary buffers, it should not be used as an alternative to new or allocator::allocate() for obtaining longer-term storage.

# 34.6.2 raw_storage_iterator

The standard algorithms that write into a sequence assume that the elements of that sequence have been previously initialized. That is, the algorithms use assignment rather than copy construction for writing. Consequently, we cannot use uninitialized memory as the immediate target of an algorithm. This can be unfortunate because assignment can be significantly more expensive than initialization, and to initialize immediately before overwriting is a waste. The solution is to use a raw_storage_iterator from <memory> that initializes instead of assigns: