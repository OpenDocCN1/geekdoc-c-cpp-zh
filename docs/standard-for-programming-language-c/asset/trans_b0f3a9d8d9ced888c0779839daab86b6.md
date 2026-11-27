

- (3.1) 在 S 中位于 B 之前的 M 的最后一次修改 A 的结果（如果存在），或
- (3.2) 如果 A 存在，M 的某次非 memory_order_seq_cst 修改且该修改不发生在 A 之前的结果，或
- (3.3) 如果 A 不存在，M 的某次非 memory_order_seq_cst 修改的结果。

[注：虽然并未明确要求 S 包含锁，但它始终可以扩展为包含 lock 和 unlock 操作的顺序，因为这些操作之间的顺序已经包含在“先行发生”顺序中。—— 结束注]

4 对于读取原子对象 M 值的原子操作 B，如果存在在 B 之前排序的 memory_order_seq_cst 栅栏 X，则 B 观察到的是在全序 S 中位于 X 之前的 M 的最后一次 memory_order_seq_cst 修改，或其修改顺序中 M 的后续修改。

5 对原子对象 M 的原子操作 A 和 B，其中 A 修改 M 且 B 读取其值，如果存在 memory_order_seq_cst 栅栏 X，使得 A 在 X 之前排序且 B 在 S 中位于 X 之后，则 B 观察到的是 A 的效果或其修改顺序中 M 的后续修改。

6 对原子对象 M 的原子操作 A 和 B，其中 A 修改 M 且 B 读取其值，如果存在 memory_order_seq_cst 栅栏 X 和 Y，使得 A 在 X 之前排序，X 在 B 之前排序，且 X 在 S 中位于 Y 之前，则 B 观察到的是 A 的效果或其修改顺序中 M 的后续修改。

7 对原子对象 M 的原子修改 A 和 B，如果满足以下条件，则 B 在 M 的修改顺序中晚于 A 发生：

- (7.1) 存在 memory_order_seq_cst 栅栏 X，使得 A 在 X 之前排序，且 X 在 S 中位于 B 之前，或
- (7.2) 或存在 memory_order_seq_cst 栅栏 Y，使得 Y 在 B 之前排序，且 A 在 S 中位于 Y 之前，或
- (7.3) 或存在 memory_order_seq_cst 栅栏 X 和 Y，使得 A 在 X 之前排序，Y 在 B 之前排序，且 X 在 S 中位于 Y 之前。

8 [注：memory_order_seq_cst 仅对没有数据竞争且专用 memory_order_seq_cst 操作的程序保证顺序一致性。任何使用较弱排序的做法都将使此保证失效，除非格外小心。特别是，memory_order_seq_cst 栅栏仅为栅栏本身确保全序。一般来说，栅栏不能用于恢复具有较弱排序规范的原子操作的顺序一致性。—— 结束注]

9 实现应确保不会计算出循环依赖于其自身计算的“凭空产生”的值。

[注：例如，在 x 和 y 初始均为零时，

```
// Thread 1:
r1 = y.load(memory_order_relaxed);
x.store(r1, memory_order_relaxed);
// Thread 2:
r2 = x.load(memory_order_relaxed);
y.store(r2, memory_order_relaxed);
```

不应产生 r1 == r2 == 42，因为向 y 存储 42 只有在向 x 存储 42 时才可能，而这又循环依赖于向 y 存储 42。请注意，如果没有此限制，这样的执行是可能的。—— 结束注]

10 [注：该建议同样禁止在以下示例中出现 r1 == r2 == 42，其中 x 和 y 再次初始为零：

```
// Thread 1:
r1 = x.load(memory_order_relaxed);
if (r1 == 42) y.store(42, memory_order_relaxed);
// Thread 2:
r2 = y.load(memory_order_relaxed);
if (r2 == 42) x.store(42, memory_order_relaxed);
```
— 结束注]

11 原子读-改-写操作应始终读取在与该读-改-写操作关联的写入之前（在修改顺序中）写入的最后一个值。

12 实现应在合理时间内使原子存储对原子加载可见。

```
template <class T>
T kill_dependency(T y) noexcept;
```

13 效果：参数不向返回值传递依赖（1.10）。

14 返回：y。

## 29.4 无锁属性 [atomics.lockfree]

```
#define ATOMIC_BOOL_LOCK_FREE unspecified
#define ATOMIC_CHAR_LOCK_FREE unspecified
#define ATOMIC_CHAR16_T_LOCK_FREE unspecified
#define ATOMIC_CHAR32_T_LOCK_FREE unspecified
#define ATOMIC_WCHAR_T_LOCK_FREE unspecified
#define ATOMIC_SHORT_LOCK_FREE unspecified
#define ATOMIC_INT_LOCK_FREE unspecified
#define ATOMIC_LONG_LOCK_FREE unspecified
#define ATOMIC_LLONG_LOCK_FREE unspecified
#define ATOMIC_POINTER_LOCK_FREE unspecified
```

1 ATOMIC_..._LOCK_FREE 宏指示相应原子类型的无锁属性，有符号和无符号变体被归组在一起。这些属性也适用于 atomic 模板的相应（偏）特化。值为 0 表示类型永远不是无锁的。值为 1 表示类型有时是无锁的。值为 2 表示类型始终是无锁的。

2 函数 atomic_is_lock_free（29.6）指示对象是否为无锁。在任何给定的程序执行中，锁自由查询的结果对于所有相同类型的指针应保持一致。

3 非无锁的原子操作被视为可能会阻塞（1.10.2）。

4 [注：无锁操作也应是地址无关的。也就是说，通过两个不同地址对同一内存位置的原子操作将以原子方式进行通信。实现不应依赖于任何每进程状态。此限制允许通过映射到进程多次的内存以及在两个进程之间共享的内存进行通信。—— 结束注]

## 29.5 原子类型 [atomics.types.generic]

```
namespace std {
template <class T> struct atomic {
static constexpr bool is_always_lock_free = implementation-defined;
bool is_lock_free() const volatile noexcept;
bool is_lock_free() const noexcept;
void store(T, memory_order = memory_order_seq_cst) volatile noexcept;
void store(T, memory_order = memory_order_seq_cst) noexcept;
T load(memory_order = memory_order_seq_cst) const volatile noexcept;
T load(memory_order = memory_order_seq_cst) const noexcept;
operator T() const volatile noexcept;
operator T() const noexcept;
T exchange(T, memory_order = memory_order_seq_cst) volatile noexcept;
T exchange(T, memory_order = memory_order_seq_cst) noexcept;
bool compare_exchange_weak(T&, T, memory_order, memory_order) volatile noexcept;
bool compare_exchange_weak(T&, T, memory_order, memory_order) noexcept;
bool compare_exchange_strong(T&, T, memory_order, memory_order) volatile noexcept;
bool compare_exchange_strong(T&, T, memory_order, memory_order) noexcept;
bool compare_exchange_weak(T&, T, memory_order = memory_order_seq_cst) noexcept;
bool compare_exchange_weak(T&, T, memory_order = memory_order_seq_cst) volatile noexcept;
bool compare_exchange_strong(T&, T, memory_order = memory_order_seq_cst) noexcept;
bool compare_exchange_strong(T&, T, memory_order = memory_order_seq_cst) volatile noexcept;

atomic() noexcept = default;
constexpr atomic(T) noexcept;
atomic(const atomic&) = delete;
atomic& operator=(const atomic&) = delete;
atomic& operator=(const atomic&) volatile = delete;
T operator=(T) volatile noexcept;
T operator=(T) noexcept;
};
```

```
template <> struct atomic<integral> {
    static constexpr bool is_always_lock_free = implementation-defined;
    bool is_lock_free() const volatile noexcept;
    bool is_lock_free() const noexcept;
    void store(integral, memory_order = memory_order_seq_cst) volatile noexcept;
    void store(integral, memory_order = memory_order_seq_cst) noexcept;
    integral load(memory_order = memory_order_seq_cst) const volatile noexcept;
    integral load(memory_order = memory_order_seq_cst) const noexcept;
    operator integral() const volatile noexcept;
    operator integral() const noexcept;
    integral exchange(integral, memory_order = memory_order_seq_cst) volatile noexcept;
    integral exchange(integral, memory_order = memory_order_seq_cst) noexcept;
    bool compare_exchange_weak(integral&, integral, memory_order, memory_order) volatile noexcept;
    bool compare_exchange_weak(integral&, integral, memory_order, memory_order) noexcept;
    bool compare_exchange_strong(integral&, integral, memory_order, memory_order) volatile noexcept;
    bool compare_exchange_strong(integral&, integral, memory_order, memory_order) noexcept;
    bool compare_exchange_weak(integral&, integral, memory_order = memory_order_seq_cst) volatile noexcept;
    bool compare_exchange_weak(integral&, integral, memory_order = memory_order_seq_cst) noexcept;
    bool compare_exchange_strong(integral&, integral, memory_order = memory_order_seq_cst) volatile noexcept;
    bool compare_exchange_strong(integral&, integral, memory_order = memory_order_seq_cst) noexcept;
    integral fetch_add(integral, memory_order = memory_order_seq_cst) volatile noexcept;
    integral fetch_add(integral, memory_order = memory_order_seq_cst) noexcept;
    integral fetch_sub(integral, memory_order = memory_order_seq_cst) volatile noexcept;
    integral fetch_sub(integral, memory_order = memory_order_seq_cst) noexcept;
    integral fetch_and(integral, memory_order = memory_order_seq_cst) volatile noexcept;
    integral fetch_and(integral, memory_order = memory_order_seq_cst) noexcept;
    integral fetch_or(integral, memory_order = memory_order_seq_cst) volatile noexcept;
    integral fetch_or(integral, memory_order = memory_order_seq_cst) noexcept;
```

