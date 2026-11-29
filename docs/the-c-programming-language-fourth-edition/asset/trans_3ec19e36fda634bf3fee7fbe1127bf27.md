
## 用于整型 T 的 atomic<T>（§iso.29.6.3）

x.val 表示原子对象 x 的值；所有操作都是 noexcept

| 操作 | 效果 |
| --- | --- |
| z=x.fetch_add(y) | x.val+=y；z 是原先的 x.val |
| z=x.fetch_add(y,order) | z=x.fetch_add(y)；使用 order |
| z=x.fetch_sub(y) | x.val-=y；z 是原先的 x.val |
| z=x.fetch_sub(y,order) | z=x.fetch_sub(y)；使用 order |
| z=x.fetch_and(y) | x.val&=y；z 是原先的 x.val |
| z=x.fetch_and(y,order) | z=x.fetch_and(y)；使用 order |
| z=x.fetch_or(y) | x.val|=y；z 是原先的 x.val |
| z=x.fetch_or(y,order) | z=x.fetch_or(y)；使用 order |
| z=x.fetch_xor(y) | x.val^=y；z 是原先的 x.val |
| z=x.fetch_xor(y,order) | z=x.fetch_xor(y)；使用 order |
| ++x | ++x.val；返回 x.val |
| x++ | x.val++；返回原先的 x.val |
| --x | --x.val；返回 x.val |
| x-- | x.val--；返回原先的 x.val |
| x+=y | x.val+=y；返回 x.val |
| x-=y | x.val-=y；返回 x.val |
| x&=y | x.val&=y；返回 x.val |
| x|=y | x.val|=y；返回 x.val |
| x^=y | x.val^=y；返回 x.val |

考虑常见的双重检查锁定惯用法。其基本思想是：如果初始化某个 x 必须在锁的保护下进行，那么你可能不希望每次访问 x 以查看初始化是否已完成时都要付出获取该锁的代价。相反，只有当变量 x_init 为 false 时才加锁并初始化：

1204 并发

第 41 章

```cpp
X x;

// we need a lock to initialize an X

mutex lx; // the mutex to be used to lock x during initialization
atomic<bool> x_init {false};

// an atomic used to minimize locking

void some_code()
{
    if (!x_init) {
        // proceed if x is uninitialized

        lx.lock();
        if (!x_init) {
            // proceed if x is still uninitialized

            // ... initialize x ...
            x_init = true;
        }
        lx.unlock();
    }
    // ... use x ...
}
```

如果 x_init 不是原子的，指令重排就可能把 x 的初始化移到看似无关的 x_init 测试之前（见 §41.2.2）。把 x_init 声明为原子类型可以防止这种情况。

!x_init 依赖于从 atomic<T> 到 T 的隐式转换。

使用 RAII（§42.3.1.4）可以进一步简化这段代码。

标准库用 once_flag 和 call_once()（§42.3.3）来表示双重检查锁定惯用法，因此你不必直接编写这样的代码。

标准库还支持原子指针：

## 用于指针的 atomic<T>*（§iso.29.6.4）

| 操作 | 效果 |
| --- | --- |
| x.val | 表示原子对象 x 的值；所有操作都是 noexcept |
| z=x.fetch_add(y) | x.val+=y；z 是原先的 x.val |
| z=x.fetch_add(y,order) | z=x.fetch_add(y)；使用 order |
| z=x.fetch_sub(y) | x.val-=y；z 是原先的 x.val |
| z=x.fetch_sub(y,order) | z=x.fetch_sub(y)；使用 order |
| ++x | ++x.val；返回 x.val |
| x++ | x.val++；返回原先的 x.val |
| --x | --x.val；返回 x.val |
| x-- | x.val--；返回原先的 x.val |
| x+=y | x.val+=y；返回 x.val |
| x-=y | x.val-=y；返回 x.val |

为了与 C 标准库兼容，这些 atomic 成员函数类型都有对应的自由函数（freestanding）形式：

## atomic_* 操作（§iso.29.6.5）（续）

所有操作都是 noexcept

| 操作 | 描述 |
| --- | --- |
| atomic_is_lock_free(p) | *p 类型的对象是否为原子的？ |
| atomic_init(p,v) | 用 v 初始化 *p |

第 41.3.1 节

原子类型 1205

## atomic_* 操作（续）（§iso.29.6.5）

所有操作都是 noexcept

| 操作 | 描述 |
| --- | --- |
| atomic_store(p,v) | 将 v 存入 *p |
| x=atomic_load(p) | 将 *p 赋给 x |
| x=atomic_load(p) | 将 *p 载入 x |
| b=atomic_compare_exchange_weak(p,q,v) | 比较并交换 *p 和 *q；b=(*q==v) |

……还有约 70 个函数……

## 41.3.2 标志与栅栏

除了对原子类型的支持外，标准库还提供了两种更低层的同步设施：原子标志（atomic flag）和栅栏（fence）。它们的主要用途是实现最低层的原子设施，例如自旋锁和原子类型。它们是唯一保证在每个实现上都受支持的无锁机制（尽管所有主流平台都支持原子类型）。

基本上没有程序员需要使用标志或栅栏。需要用到它们的人通常与机器架构师密切合作。

### 41.3.2.1 原子标志

atomic_flag 是最简单的原子类型，也是唯一一种其操作保证在每个实现上都是原子的类型。atomic_flag 表示单个比特的信息。如有必要，其他原子类型可以用 atomic_flag 来实现。

atomic_flag 的两个可能取值称为 set（置位）和 clear（清除）。

### atomic_flag（§iso.29.7）

所有操作都是 noexcept

| 操作 | 描述 |
| --- | --- |
| atomic_flag fl; | fl 的值未定义 |
| atomic_flag fl {}; | 默认构造：fl 的值为 0 |
| atomic_flag fl {ATOMIC_FLAG_INIT}; | 将 fl 初始化为 clear |
| b=fl.test_and_set() | 置位 fl，b 为 fl 的旧值 |
| b=fl.test_and_set(order) | 置位 fl，b 为 fl 的旧值；使用内存序 order |
| fl.clear() | 清除 fl |
| fl.clear(order) | 清除 fl；使用内存序 order |
| b=atomic_flag_test_and_set(flp) | 置位 *flp；b 为 *flp 的旧值 |
| b=atomic_flag_test_and_set_explicit(flp,order) | 置位 *flp；b 为 *flp 的旧值；使用内存序 order |
| atomic_flag_clear(flp) | 清除 *flp |
| atomic_flag_clear_explicit(flp,order) | 清除 *flp；使用内存序 order |

bool 返回值在置位时为 true，在清除时为 false。

1206 并发

第 41 章

用 {} 来初始化 atomic_flag 似乎说得通。然而，并不保证 0 表示 clear。据说存在 clear 为 1 的机器。使用 ATOMIC_FLAG_INIT 进行清除是初始化 atomic_flag 唯一可移植且可靠的方式。ATOMIC_FLAG_INIT 是由实现提供的宏。

你可以把 atomic_flag 看作一个非常简单的自旋锁：

```cpp
class spin_mutex {
    atomic_flag flag = ATOMIC_FLAG_INIT;
public:
    void lock() { while(flag.test_and_set()); }
    void unlock() { flag.clear(); };
};
```

注意，自旋锁很容易变得代价高昂。

一如既往，我把内存序及其正确用法留给专业文献去讨论。

### 41.3.2.2 栅栏

*栅栏*（fence），也称为*内存屏障*（memory barrier），是一种按照某种指定的内存序（§41.2.3）来限制操作重排的操作。栅栏操作不做其他任何事情。

可以把它们简单地理解为让程序减速到一个安全的速度，使内存层次结构达到一个相当明确的状态。

### 栅栏（§iso.29.8）

所有操作都是 noexcept

| 操作 | 描述 |
| --- | --- |
| atomic_thread_fence(order) | 强制使用内存序 order |
| atomic_signal_fence(order) | 为线程以及在该线程上执行的信号处理程序强制使用内存序 order |

栅栏与**原子操作**结合使用（需要原子操作来观察栅栏的效果）。

## 41.4 volatile

volatile 说明符用于指示某个对象可能被控制线程之外的东西修改。例如：

```cpp
volatile const long clock_register; // updated by the hardware clock
```

volatile 说明符基本上告诉编译器不要优化掉那些看似冗余的读写。例如：

```cpp
auto t1 {clock_register};
```

```cpp
// ... no use of clock_register here ...
```

```cpp
auto t2 {clock_register};
```

如果 clock_register 不是 volatile，编译器完全有权消除其中一次读取，并假定 t1==t2。

除了直接与硬件打交道的底层代码外，不要使用 volatile。

第 41.4 节

volatile

1207

不要以为 volatile 在内存模型中有特殊含义。它没有。它不像某些后来的语言那样是一种同步机制。要获得同步，请使用 atomic（§41.3）、mutex（§42.3.1）或 condition_variable（§42.3.4）。

## 41.5 建议

- [1] 使用并发来提高响应能力或提高吞吐量；§41.1。
- [2] 在你力所能及的范围内，工作在尽可能高的抽象层次上；§41.1。
- [3] 优先使用 packaged_task 和 future，而不是直接使用线程和互斥量；§41.1。
- [4] 除简单计数器外，优先使用互斥量和 condition_variable，而不是直接使用原子操作；§41.1。
- [5] 尽可能避免显式共享数据；§41.1。
- [6] 考虑用进程作为线程的替代方案；§41.1。
- [7] 标准库的并发设施是类型安全的；§41.1。
- [8] 内存模型的存在是为了让大多数程序员不必去思考计算机的机器体系结构层面；§41.2。
- [9] 内存模型使内存的表现大致符合朴素的预期；§41.2。
- [10] 分别访问结构体中不同位段的各个线程可能会相互干扰；§41.2。
- [11] 避免数据竞争；§41.2.4。
- [12] 原子操作使得无锁编程成为可能；§41.3。

