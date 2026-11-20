# # Memory Orders

+   - Most operations on atomic types allow a memory order to be specified.

+   - Example:

```
```cpp
std::atomic<int> x = 0;
x.store(42, std::memory_order_seq_cst);
int y = x.load(std::memory_order_seq_cst);
```
```

+   - The following memory orders are supported:

+     - sequentially consistent (std::memory_order_seq_cst)

+     - acquire-release (std::memory_order_acq_rel)

+     - acquire (std::memory_order_acquire)

+     - release (std::memory_order_release)

+     - consume (std::memory_order_consume)

+     - relaxed (std::memory_order_relaxed)

+   - Read operations can use the orders:

+     - sequentially consistent, acquire, consume, and relaxed.

+   - Write operations can use the orders:

+     - sequentially consistent, release, and relaxed.

+   - Read-modify-write operations can use:

+     - all of the orders allowed for read and write operations; and

+     - acquire-release.