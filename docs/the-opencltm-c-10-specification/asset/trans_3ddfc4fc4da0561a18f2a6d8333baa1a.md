
```cpp
template <class T>
T* atomic_fetch_add(atomic<T>* object, ptrdiff_t value) noexcept;
template <class T>
T* atomic_fetch_add(volatile atomic<T>* object, ptrdiff_t value) noexcept;
template <class T>
T* atomic_fetch_add_explicit(atomic<T>* object, ptrdiff_t value, memory_order,
                            memory_scope) noexcept;
template <class T>
T* atomic_fetch_add_explicit(volatile atomic<T>* object, ptrdiff_t value,
                            memory_order, memory_scope) noexcept;
template <class T>
T* atomic_fetch_and(atomic<T>* object, ptrdiff_t value) noexcept;
template <class T>
T* atomic_fetch_and(volatile atomic<T>* object, ptrdiff_t value) noexcept;
template <class T>
T* atomic_fetch_and_explicit(atomic<T>* object, ptrdiff_t value, memory_order,
                            memory_scope) noexcept;
template <class T>
T* atomic_fetch_and_explicit(volatile atomic<T>* object, ptrdiff_t value,
                            memory_order, memory_scope) noexcept;
template <class T>
T* atomic_fetch_or(atomic<T>* object, ptrdiff_t value) noexcept;
template <class T>
T* atomic_fetch_or(volatile atomic<T>* object, ptrdiff_t value) noexcept;
template <class T>
T* atomic_fetch_or_explicit(atomic<T>* object, ptrdiff_t value, memory_order,
                            memory_scope) noexcept;
template <class T>
T* atomic_fetch_or_explicit(volatile atomic<T>* object, ptrdiff_t value,
                            memory_order, memory_scope) noexcept;
template <class T>
T* atomic_fetch_sub(atomic<T>* object, ptrdiff_t value) noexcept;
template <class T>
T* atomic_fetch_sub(volatile atomic<T>* object, ptrdiff_t value) noexcept;
template <class T>
T* atomic_fetch_sub_explicit(atomic<T>* object, ptrdiff_t value, memory_order,
                            memory_scope) noexcept;
template <class T>
T* atomic_fetch_sub_explicit(volatile atomic<T>* object, ptrdiff_t value,
                            memory_order, memory_scope) noexcept;
template <class T>
T* atomic_fetch_xor(atomic<T>* object, ptrdiff_t value) noexcept;
template <class T>
T* atomic_fetch_xor(volatile atomic<T>* object, ptrdiff_t value) noexcept;
template <class T>
T* atomic_fetch_xor_explicit(atomic<T>* object, ptrdiff_t value, memory_order,
                            memory_scope) noexcept;
template <class T>
T* atomic_fetch_xor_explicit(volatile atomic<T>* object, ptrdiff_t value,
                            memory_order, memory_scope) noexcept;
#endif

void atomic_fence(mem_fence flags, memory_order order,
memory_scope scope) noexcept;

#define ATOMIC_VAR_INIT(value) as described in cpp14 specification
[atomics.types.operations]

}
```

## 3.24.2. 顺序与作用域

```cpp
namespace cl
{
enum memory_order
{
 memory_order_relaxed,
 memory_order_acquire,
 memory_order_release,
 memory_order_acq_rel,
 memory_order_seq_cst
};

enum memory_scope
{
 memory_scope_all_svm_devices,
 memory_scope_device,
 memory_scope_work_group,
 memory_scope_sub_group,
 memory_scope_work_item
};
}
```

枚举 `memory_order` 在 C++14 规范的章节 [atomics.order] 中有描述。[7]

枚举类型 `memory_scope` 指定了由 `memory_order` 给出的内存排序约束是否适用于工作组中的工作项，或者是正在设备上执行的一个或多个内核的工作项，或者是跨设备（在共享虚拟内存的情况下）。其枚举常量如下：

- `memory_scope_work_item` [8]
- `memory_scope_sub_group`
- `memory_scope_work_group`
- `memory_scope_device`
- `memory_scope_all_svm_devices`

内存作用域仅应在对全局内存执行原子操作时使用。对本地内存的原子操作仅保证工作组内的内存排序，而不保证跨工作组的排序，因此会忽略 `memory_scope` 值。

对于细粒度系统 SVM，共享发生在主机内存中任意位置单个加载和存储的粒度上。内存一致性始终在同步点得到保证，但为了获得对一致性的更细粒度控制，可以使用 OpenCL 原子函数来确保一个执行单元对单个数据值的更新对其他执行单元可见。特别是，当主机线程需要对其与一个或多个 OpenCL 设备共享的内存的一致性进行细粒度控制时，它必须使用与 C++14 原子操作兼容的原子操作和栅栏操作 [9]。

## 3.24.3. 原子无锁属性

OpenCL C++ 要求所有原子类型都必须是无锁的。

## 3.24.4. 原子类型

```cpp
namespace cl
{

template <class T>
struct atomic
{
    bool is_lock_free() const volatile noexcept;
    bool is_lock_free() const noexcept;
    void store(T, memory_order = memory_order_seq_cst,
                memory_scope = memory_scope_device) volatile noexcept;
    void store(T, memory_order = memory_order_seq_cst,
                memory_scope = memory_scope_device) noexcept;
    T load(memory_order = memory_order_seq_cst,
                memory_scope = memory_scope_device) const volatile noexcept;
    T load(memory_order = memory_order_seq_cst,
                memory_scope = memory_scope_device) const noexcept;
    operator T() const volatile noexcept;
    operator T() const noexcept;
    T exchange(T, memory_order = memory_order_seq_cst,
                memory_scope = memory_scope_device) volatile noexcept;
    T exchange(T, memory_order = memory_order_seq_cst,
                memory_scope = memory_scope_device) noexcept;
    bool compare_exchange_weak(T&, T, memory_order,
                memory_scope = memory_scope_device) volatile noexcept;
    bool compare_exchange_weak(T&, T, memory_order,
                memory_scope = memory_scope_device) noexcept;
    bool compare_exchange_strong(T&, T, memory_order,
                memory_scope = memory_scope_device) volatile noexcept;
    bool compare_exchange_strong(T&, T, memory_order,
                memory_scope = memory_scope_device) noexcept;
    bool compare_exchange_weak(T&, T, memory_order = memory_order_seq_cst,
                memory_scope = memory_scope_device) volatile noexcept;
    bool compare_exchange_weak(T&, T, memory_order = memory_order_seq_cst,
                memory_scope = memory_scope_device) noexcept;
```

