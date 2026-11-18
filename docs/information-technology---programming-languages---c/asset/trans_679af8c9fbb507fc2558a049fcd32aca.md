

```
bool atomic_compare_exchange_strong(volatile A* object, C* expected, C desired) noexcept;
bool atomic_compare_exchange_strong(A* object, C* expected, C desired) noexcept;
bool atomic_compare_exchange_weak_explicit(volatile A* object, C* expected, C desired,
    memory_order success, memory_order failure) noexcept;
bool atomic_compare_exchange_weak_explicit(A* object, C* expected, C desired,
    memory_order success, memory_order failure) noexcept;
bool atomic_compare_exchange_strong_explicit(volatile A* object, C* expected, C desired,
    memory_order success, memory_order failure) noexcept;
bool atomic_compare_exchange_strong_explicit(A* object, C* expected, C desired,
    memory_order success, memory_order failure) noexcept;
A::compare_exchange_weak(C& expected, C desired);
A::compare_exchange_weak(C& expected, C desired) volatile noexcept;
A::compare_exchange_weak(C& expected, C desired);
A::compare_exchange_weak(C& expected, C desired) volatile noexcept;
A::compare_exchange_strong(C& expected, C desired);
A::compare_exchange_strong(C& expected, C desired) noexcept;
A::compare_exchange_weak(C& expected, C desired);
A::compare_exchange_weak(C& expected, C desired) volatile noexcept;
A::compare_exchange_strong(C& expected, C desired);
A::compare_exchange_strong(C& expected, C desired) noexcept;
A::compare_exchange_weak(C& expected, C desired);
A::compare_exchange_weak(C& expected, C desired) volatile noexcept;
A::compare_exchange_strong(C& expected, C desired);
A::compare_exchange_strong(C& expected, C desired) noexcept;
```

要求：failure 参数不得是 memory_order_release 或 memory_order_acq_rel。failure 参数不得比 success 参数更强。

效果：原子地，将 object 或 this 所指向的内存内容与 expected 中的内容进行相等比较，如果相等，则将 object 或 this 所指向的内存内容替换为 desired 中的内容；如果不相等，则将 expected 中的内存内容更新为 object 或 this 所指向的内存内容。此外，如果比较为真，则根据 success 的值影响内存；如果比较为假，则根据 failure 的值影响内存。当只提供一个 memory_order 参数时，success 的值为 order，failure 的值也为 order，但 memory_order_acq_rel 将被替换为 memory_order_acquire，memory_order_release 将被替换为 memory_order_relaxed。如果操作返回 true，则这些操作是原子读-修改-写操作（1.10）。否则，这些操作是原子加载操作。

返回：比较的结果。

[注：例如，atomic_compare_exchange_strong 的效果是

```
if (memcmp(object, expected, sizeof(*object)) == 0)
    memcpy(object, &desired, sizeof(*object));
else
    memcpy(expected, object, sizeof(*object));
```

— 结束注]

[示例：比较-交换操作的预期用法如下。当需要进行另一次循环迭代时，比较-交换操作将更新 expected。

```
expected = current.load();
do {
    desired = function(expected);
} while (!current.compare_exchange_weak(expected, desired));
```

— 结束示例]

### § 29.6.5

实现应确保弱比较-交换操作不会持续返回 false，除非原子对象的值与 expected 不同，或者原子对象存在并发修改。

备注：弱比较-交换操作可能会偶发失败。也就是说，即使 expected 和 object 所引用的内存内容相等，它也可能返回 false，并将原本的内存内容存回 expected。[注：这种偶发失败使得比较-交换操作可以在更广泛的机器类上实现，例如，加载-锁定 存储-条件机器。偶发失败的后果是，几乎所有弱比较-交换的用法都会在循环中。当比较-交换在循环中时，弱版本在某些平台上性能更好。当弱比较-交换需要循环而强比较-交换不需要时，强比较-交换更可取。— 结束注]

[注：比较-交换操作的 memcpy 和 memcmp 语义可能导致对于使用 operator== 比较相等的值比较失败，如果底层类型具有填充位、陷阱位或同一值的替代表示。因此，compare_exchange_strong 应谨慎使用。另一方面，compare_exchange_weak 应能快速收敛。— 结束注]

以下操作执行算术计算。键、运算符和计算的对应关系如下：

| 键 | 运算符 | 计算 | 键 | 运算符 | 计算 |
|---|---|---|---|---|---|
| add | + | 加法 | sub | - | 减法 |
| or | | 按位包含或 | xor | ^ | 按位异或 |
| and | & | 按位与 | | | |

```
C atomic_fetch_key(volatile A *object, M operand) noexcept;
C atomic_fetch_key(A *object, M operand) noexcept;
C atomic_fetch_key_explicit(volatile A *object, M operand, memory_order order) noexcept;
C atomic_fetch_key_explicit(A *object, M operand, memory_order order) noexcept;
C A::fetch_key(M operand, memory_order order = memory_order_seq_cst) volatile noexcept;
C A::fetch_key(M operand, memory_order order = memory_order_seq_cst) noexcept;
```

效果：原子地将 object 或 this 所指向的值替换为对 object 或 this 所指向的值与给定操作数应用计算的结果。内存根据 order 的值受到影响。这些操作是原子读-修改-写操作（1.10）。

返回：原子地，在效果发生前立即 object 或 this 所指向的值。

备注：对于有符号整数类型，算术运算定义为使用二进制补码表示。没有未定义结果。对于地址类型，结果可能是未定义地址，但这些操作否则没有未定义行为。

```
C A::operator op=(M operand) volatile noexcept;
C A::operator op=(M operand) noexcept;
```

31 效果：fetch_key(operand)

32 返回：fetch_key(operand) op operand

```
C A::operator++(int) volatile noexcept;
C A::operator++(int) noexcept;
```

33 返回：fetch_add(1)

```
C A::operator--(int) volatile noexcept;
C A::operator--(int) noexcept;
```

34 返回：fetch_sub(1)

```
C A::operator++() volatile noexcept;
C A::operator++() noexcept;
```

35 效果：fetch_add(1)

36 返回：fetch_add(1) + 1

```
C A::operator--() volatile noexcept;
C A::operator--() noexcept;
```

37 效果：fetch_sub(1)

38 返回：fetch_sub(1) - 1

## 29.7 标志类型和操作 [atomics.flag]

```
namespace std {
typedef struct atomic_flag {
bool test_and_set(memory_order = memory_order_seq_cst) volatile noexcept;
bool test_and_set(memory_order = memory_order_seq_cst) noexcept;
void clear(memory_order = memory_order_seq_cst) volatile noexcept;
void clear(memory_order = memory_order_seq_cst) noexcept;
} atomic_flag;

atomic_flag() noexcept = default;
atomic_flag(const atomic_flag&) = delete;
atomic_flag& operator=(const atomic_flag&) = delete;
atomic_flag& operator=(const atomic_flag&) volatile = delete;
bool atomic_flag_test_and_set(volatile atomic_flag*) noexcept;
bool atomic_flag_test_and_set(atomic_flag*) noexcept;
bool atomic_flag_test_and_set_explicit(volatile atomic_flag*, memory_order) noexcept;
bool atomic_flag_test_and_set_explicit(atomic_flag*, memory_order) noexcept;
void atomic_flag_clear(volatile atomic_flag*) noexcept;
void atomic_flag_clear(atomic_flag*) noexcept;
void atomic_flag_clear_explicit(volatile atomic_flag*, memory_order) noexcept;
void atomic_flag_clear_explicit(atomic_flag*, memory_order) noexcept;
#define ATOMIC_FLAG_INIT see below
}
```

1 atomic_flag 类型提供经典的测试-设置功能。它有两种状态：设置和清除。

2 对 atomic_flag 类型对象的操作应为无锁操作。[注：因此，这些操作也应是无地址操作。没有其他类型要求无锁操作，因此 atomic_flag 类型是最小

