

```
template <class T>
T* atomic_fetch_add_explicit(atomic<T>*, ptrdiff_t, memory_order) noexcept;
template <class T>
T* atomic_fetch_sub(volatile atomic<T>*, ptrdiff_t) noexcept;
template <class T>
T* atomic_fetch_sub(atomic<T>*, ptrdiff_t) noexcept;
template <class T>
T* atomic_fetch_sub_explicit(volatile atomic<T>*, ptrdiff_t, memory_order) noexcept;
template <class T>
T* atomic_fetch_sub_explicit(atomic<T>*, ptrdiff_t, memory_order) noexcept;
// 29.6.5, initialization
#define ATOMIC_VAR_INIT(value) see below
// 29.7, flag type and operations
struct atomic_flag;
bool atomic_flag_test_and_set(volatile atomic_flag*) noexcept;
bool atomic_flag_test_and_set(atomic_flag*) noexcept;
bool atomic_flag_test_and_set_explicit(volatile atomic_flag*, memory_order) noexcept;
bool atomic_flag_test_and_set_explicit(atomic_flag*, memory_order) noexcept;
void atomic_flag_clear(volatile atomic_flag*) noexcept;
void atomic_flag_clear(atomic_flag*) noexcept;
void atomic_flag_clear_explicit(volatile atomic_flag*, memory_order) noexcept;
void atomic_flag_clear_explicit(atomic_flag*, memory_order) noexcept;
#define ATOMIC_FLAG_INIT see below
// 29.8, fences
extern "C" void atomic_thread_fence(memory_order) noexcept;
extern "C" void atomic_signal_fence(memory_order) noexcept;
}
```

## 29.3 顺序与一致性 [atomics.order]

```
namespace std {
typedef enum memory_order {
    memory_order_relaxed, memory_order_consume, memory_order_acquire,
    memory_order_release, memory_order_acq_rel, memory_order_seq_cst
} memory_order;
}
```

1 枚举 memory_order 指定了在 1.10 中定义的详细常规（非原子）内存同步顺序，并可提供操作排序。其枚举值及其含义如下：

- `memory_order_relaxed`: 不对内存进行任何操作排序。
- `memory_order_release`、`memory_order_acq_rel` 和 `memory_order_seq_cst`: 存储操作对受影响的内存位置执行释放操作。
- `memory_order_consume`: 加载操作对受影响的内存位置执行消耗操作。
- `memory_order_acquire`、`memory_order_acq_rel` 和 `memory_order_seq_cst`: 加载操作对受影响的内存位置执行获取操作。

[注意：指定 `memory_order_relaxed` 的原子操作在内存排序方面是宽松的。实现仍必须保证对特定原子对象 _M_ 的任何给定原子访问相对于对该对象的所有其他原子访问都是不可分割的。—— 结束注意]

2 对原子对象 _M_ 执行释放操作的原子操作 _A_ 与对 _M_ 执行获取操作并从 _A_ 所领导的释放序列中的任何副作用获取其值的原子操作 _B_ 进行同步。

3 应存在对所有 `memory_order_seq_cst` 操作的单一全序 _S_，与所有受影响位置的“先行发生”顺序和修改顺序一致，使得每个从原子对象 _M_ 加载值的 `memory_order_seq_cst` 操作 _B_ 观察到以下值之一：
— 如果存在，则为在 _S_ 中早于 _B_ 的 _M_ 的最后一次修改 _A_ 的结果，或
— 如果 _A_ 存在，则为相对于 _B_ 的可见副作用序列中不是 `memory_order_seq_cst` 且不先行发生于 _A_ 的 _M_ 的某次修改的结果，或
— 如果 _A_ 不存在，则为相对于 _B_ 的可见副作用序列中不是 `memory_order_seq_cst` 的 _M_ 的某次修改的结果。

[注意：虽然并未明确要求 _S_ 包含锁，但它始终可以扩展到包含锁定和解锁操作的顺序，因为这些操作之间的排序已经包含在“先行发生”排序中。—— 结束注意]

4 对于读取原子对象 _M_ 值的原子操作 _B_，如果存在在 _B_ 之前排序的 `memory_order_seq_cst` 栅栏 _X_，则 _B_ 观察到 _M_ 在全序 _S_ 中早于 _X_ 的最后一次 `memory_order_seq_cst` 修改，或其修改顺序中较晚的 _M_ 的修改。

5 对于原子对象 _M_ 上的原子操作 _A_ 和 _B_，其中 _A_ 修改 _M_ 且 _B_ 获取其值，如果存在 `memory_order_seq_cst` 栅栏 _X_，使得 _A_ 在 _X_ 之前排序且 _B_ 在 _S_ 中位于 _X_ 之后，则 _B_ 观察到 _A_ 的效果或其修改顺序中较晚的 _M_ 的修改。

6 对于原子对象 _M_ 上的原子操作 _A_ 和 _B_，其中 _A_ 修改 _M_ 且 _B_ 获取其值，如果存在 `memory_order_seq_cst` 栅栏 _X_ 和 _Y_，使得 _A_ 在 _X_ 之前排序，_Y_ 在 _B_ 之前排序，且 _X_ 在 _S_ 中早于 _Y_，则 _B_ 观察到 _A_ 的效果或其修改顺序中较晚的 _M_ 的修改。

7 对于原子对象 _M_ 上的原子操作 _A_ 和 _B_，如果存在 `memory_order_seq_cst` 栅栏 _X_ 和 _Y_，使得 _A_ 在 _X_ 之前排序，_Y_ 在 _B_ 之前排序，且 _X_ 在 _S_ 中早于 _Y_，则 _B_ 在 _M_ 的修改顺序中晚于 _A_ 发生。

8 [注意：`memory_order_seq_cst` 仅对没有数据竞争且专用 `memory_order_seq_cst` 操作的程序确保顺序一致性。除非格外小心，否则任何使用较弱排序的行为都将使此保证失效。特别是，`memory_order_seq_cst` 栅栏仅为栅栏本身确保全序。一般来说，栅栏可用于恢复具有较弱排序规范的原子操作的顺序一致性。—— 结束注意]

9 原子存储只能存储由有限程序求值序列从常量和程序输入值计算得出的值，使得每次求值都观察到序列中最后一次先前赋值计算出的变量值。该序列中求值的排序应满足：
— 如果求值 _B_ 观察到由不同线程中的 _A_ 计算出的值，则 _B_ 不先行发生于 _A_，且
— 如果求值 _A_ 包含在序列中，则每个对同一变量赋值且先行发生于 _A_ 的求值都包含在内。

[注意：当使用宽松原子时，第二项要求禁止对原子进行“凭空”或“投机性”存储。由于涉及无序操作，求值可能在此序列中以非线程顺序出现。例如，当 x 和 y 初始为零时，

// Thread 1:
r1 = y.load(memory_order_relaxed);
x.store(r1, memory_order_relaxed);

// Thread 2:
r2 = y.load(memory_order_relaxed);
y.store(42, memory_order_relaxed);

允许产生 r1 == r2 == 42。证明此结果的求值序列包括：

y.store(42, memory_order_relaxed);
r1 = y.load(memory_order_relaxed);
x.store(r1, memory_order_relaxed);
r2 = x.load(memory_order_relaxed);

另一方面，

// Thread 1:
r1 = y.load(memory_order_relaxed);
x.store(r1, memory_order_relaxed);

// Thread 2:
r2 = x.load(memory_order_relaxed);
y.store(r2, memory_order_relaxed);

可能不会产生 r1 == r2 == 42，因为不存在导致计算出 42 的求值序列。在没有“宽松”操作和比 `memory_order_acq_rel` 排序更弱的读改写操作的情况下，第二项要求没有影响。—— 结束注意]

原子读改写操作应始终读取在读改写操作相关写入之前（在修改顺序中）写入的最后一个值。

实现应在合理时间内使原子存储对原子加载可见。

```
template <class T>
T kill_dependency(T y) noexcept;
```

效果：参数不向返回值传递依赖（1.10）。

返回：y。

