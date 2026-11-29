

```cpp
#endif
#if (defined(cl_khr_int64_base_atomics) &&
     defined(cl_khr_int64_extended_atomics) &&
     __PTRDIFF_WIDTH__ == 64) || \
    __PTRDIFF_WIDTH__ == 32
using atomic_ptrdiff_t = atomic<ptrdiff_t>;
#endif

// Please note that all operations taking memory_order as a parameter have,
// in addition to cpp14 specification, additional parameter for memory_scope
template <class T>
bool atomic_is_lock_free(const volatile atomic<T>*) noexcept;
template <class T>
bool atomic_is_lock_free(const atomic<T>*) noexcept;
template <class T>
void atomic_init(volatile atomic<T>*, T) noexcept;
template <class T>
void atomic_init(atomic<T>*, T) noexcept;
template <class T>
void atomic_store(volatile atomic<T>*, T) noexcept;
template <class T>
void atomic_store(atomic<T>*, T) noexcept;
template <class T>
void atomic_store_explicit(volatile atomic<T>*, T, memory_order,
                           memory_scope) noexcept;
template <class T>
void atomic_store_explicit(atomic<T>*, T, memory_order,
                           memory_scope) noexcept;
template <class T>
T atomic_load(const volatile atomic<T>*) noexcept;
template <class T>
T atomic_load(const atomic<T>*) noexcept;
template <class T>
T atomic_load_explicit(const volatile atomic<T>*, memory_order,
                       memory_scope) noexcept;
template <class T>
T atomic_load_explicit(const atomic<T>*, memory_order, memory_scope) noexcept;
template <class T>
T atomic_exchange(volatile atomic<T>*, T) noexcept;
template <class T>
T atomic_exchange(atomic<T>*, T) noexcept;
template <class T>
T atomic_exchange_explicit(volatile atomic<T>*, T, memory_order,
                           memory_scope) noexcept;
template <class T>
T atomic_exchange_explicit(atomic<T>*, T, memory_order, memory_scope) noexcept;
template <class T>
bool atomic_compare_exchange_weak(volatile atomic<T>*, T*, T) noexcept;
template <class T>
bool atomic_compare_exchange_weak(atomic<T>*, T*, T) noexcept;
template <class T>
bool atomic_compare_exchange_strong(volatile atomic<T>*, T*, T) noexcept;
template <class T>
bool atomic_compare_exchange_strong(atomic<T>*, T*, T) noexcept;
template <class T>
bool atomic_compare_exchange_weak_explicit(volatile atomic<T>*, T*, T,
                                            memory_order, memory_order,
                                            memory_scope) noexcept;
template <class T>
bool atomic_compare_exchange_weak_explicit(atomic<T>*, T*, T, memory_order,
                                           memory_order, memory_scope) noexcept;
template <class T>
bool atomic_compare_exchange_strong_explicit(volatile atomic<T>*, T*, T,
                                             memory_order, memory_order,
                                             memory_scope) noexcept;
template <class T>
bool atomic_compare_exchange_strong_explicit(atomic<T>*, T*, T,
                                             memory_order, memory_order,
                                             memory_scope) noexcept;

// Please note that all operations taking memory_order as a parameter have
// additional overloads, in addition to cpp14 specification, taking both
// memory_order and memory_scope parameters.
template <class T>
T atomic_fetch_add(volatile atomic<T>*, T) noexcept;
template <class T>
T atomic_fetch_add(atomic<T>*, T) noexcept;
template <class T>
T atomic_fetch_add_explicit(volatile atomic<T>*, T, memory_order,
                            memory_scope) noexcept;
template <class T>
T atomic_fetch_add_explicit(atomic<T>*, T, memory_order, memory_scope) noexcept;
template <class T>
T atomic_fetch_sub(volatile atomic<T>*, T) noexcept;
template <class T>
T atomic_fetch_sub(atomic<T>*, T) noexcept;
template <class T>
T atomic_fetch_sub_explicit(volatile atomic<T>*, T, memory_order,
                            memory_scope) noexcept;
template <class T>
T atomic_fetch_sub_explicit(atomic<T>*, T, memory_order, memory_scope) noexcept;
template <class T>
T atomic_fetch_and(volatile atomic<T>*, T) noexcept;
template <class T>
T atomic_fetch_and(atomic<T>*, T) noexcept;
template <class T>
T atomic_fetch_and_explicit(volatile atomic<T>*, T, memory_order,
                            memory_scope) noexcept;
template <class T>
T atomic_fetch_and_explicit(atomic<T>*, T, memory_order, memory_scope) noexcept;
template <class T>
T atomic_fetch_or(volatile atomic<T>*, T) noexcept;
template <class T>
T atomic_fetch_or(atomic<T>*, T) noexcept;
template <class T>
T atomic_fetch_or_explicit(volatile atomic<T>*, T, memory_order,
                           memory_scope) noexcept;
template <class T>
T atomic_fetch_or_explicit(atomic<T>*, T, memory_order, memory_scope) noexcept;
template <class T>
T atomic_fetch_xor(volatile atomic<T>*, T) noexcept;
template <class T>
T atomic_fetch_xor(atomic<T>*, T) noexcept;
template <class T>
T atomic_fetch_xor_explicit(volatile atomic<T>*, T, memory_order,
                            memory_scope) noexcept;
template <class T>
T atomic_fetch_xor_explicit(atomic<T>*, T, memory_order, memory_scope) noexcept;
//OpenCL specific min/max atomics:
T atomic_fetch_min(volatile atomic<T>*, T) noexcept;
template <class T>
T atomic_fetch_min(atomic<T>*, T) noexcept;
template <class T>
T atomic_fetch_min_explicit(volatile atomic<T>*, T, memory_order,
                            memory_scope) noexcept;
template <class T>
T atomic_fetch_min_explicit(atomic<T>*, T, memory_order, memory_scope) noexcept;
T atomic_fetch_max(volatile atomic<T>*, T) noexcept;
template <class T>
T atomic_fetch_max(atomic<T>*, T) noexcept;
template <class T>
T atomic_fetch_max_explicit(volatile atomic<T>*, T, memory_order,
                            memory_scope) noexcept;
template <class T>
T atomic_fetch_max_explicit(atomic<T>*, T, memory_order, memory_scope) noexcept;
template <class T>
void atomic_store(atomic<T>* object, T value) noexcept;
template <class T>
void atomic_store(volatile atomic<T>* object, T value) noexcept;
template <class T>
void atomic_store_explicit(atomic<T>* object, T value, memory_order,
                           memory_scope) noexcept;
template <class T>
void atomic_store_explicit(volatile atomic<T>* object, T value, memory_order,
                           memory_scope) noexcept;
template <class T>
T atomic_load(atomic<T>* object) noexcept;
template <class T>
T atomic_load(volatile atomic<T>* object) noexcept;
template <class T>
T atomic_load_explicit(atomic<T>* object, memory_order, memory_scope) noexcept;
template <class T>
T atomic_load_explicit(volatile atomic<T>* object, memory_order,
                       memory_scope) noexcept;

template <class T>
T atomic_exchange(atomic<T>* object, T value) noexcept;
template <class T>
T atomic_exchange(volatile atomic<T>* object, T value) noexcept;
template <class T>
T atomic_exchange_explicit(atomic<T>* object, T value, memory_order,
                           memory_scope) noexcept;
template <class T>
T atomic_exchange_explicit(volatile atomic<T>* object, T value, memory_order,
                           memory_scope) noexcept;

template <class T>
bool atomic_compare_exchange_strong(atomic<T>* object, T* expected,
                                    T desired) noexcept;
template <class T>
bool atomic_compare_exchange_strong(volatile atomic<T>* object, T* expected,
                                    T desired) noexcept;
template <class T>
bool atomic_compare_exchange_strong_explicit(atomic<T>* object, T* expected,
                                             T desired, memory_order,
                                             memory_scope) noexcept;
template <class T>
bool atomic_compare_exchange_strong_explicit(volatile atomic<T>* object,
                                             T* expected, T desired,
                                             memory_order,
                                             memory_scope) noexcept;
template <class T>
bool atomic_compare_exchange_weak(atomic<T>* object, T* expected,
                                  T desired) noexcept;
template <class T>
bool atomic_compare_exchange_weak(volatile atomic<T>* object, T* expected,
                                  T desired) noexcept;
template <class T>
bool atomic_compare_exchange_weak_explicit(atomic<T>* object, T* expected,
                                           T desired, memory_order,
                                           memory_scope) noexcept;
template <class T>
bool atomic_compare_exchange_weak_explicit(volatile atomic<T>* object,
                                           T* expected, T desired,
                                           memory_order, memory_scope) noexcept;

template <class T>
T atomic_fetch_add(atomic<T>* object, T value) noexcept;
template <class T>
T atomic_fetch_add(volatile atomic<T>* object, T value) noexcept;
template <class T>
T atomic_fetch_add_explicit(atomic<T>* object, T value, memory_order,
```

