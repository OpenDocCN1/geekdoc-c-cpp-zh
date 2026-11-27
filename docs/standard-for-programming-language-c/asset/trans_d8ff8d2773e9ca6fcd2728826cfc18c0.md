

返回：原子地，效果发生前对象的值。

```
void atomic_flag_clear(volatile atomic_flag* object) noexcept;
void atomic_flag_clear(atomic_flag* object) noexcept;
void atomic_flag_clear_explicit(volatile atomic_flag* object, memory_order order) noexcept;
void atomic_flag_clear_explicit(atomic_flag* object, memory_order order) noexcept;
void atomic_flag::clear(memory_order order = memory_order_seq_cst) volatile noexcept;
void atomic_flag::clear(memory_order order = memory_order_seq_cst) noexcept;
```

要求：order 参数不得是 memory_order_consume、memory_order_acquire 或 memory_order_acq_rel。

效果：原子地将 object 或 this 所指向的值设置为 false。内存根据 order 的值受到影响。

## 29.8 栅栏

- 1. 本节介绍了一种称为栅栏的同步原语。栅栏可以具有获取语义、释放语义或两者兼具。具有获取语义的栅栏称为获取栅栏。具有释放语义的栅栏称为释放栅栏。
- 2. 如果存在针对某个原子对象 M 的原子操作 X 和 Y，使得 A 在 X 之前排序，X 修改 M，Y 在 B 之前排序，并且 Y 读取 X 写入的值或 X 当作释放操作时所推头的假设释放序列中任何副作用写入的值，则释放栅栏 A 与获取栅栏 B 同步。
- 3. 如果存在原子操作 X，使得 A 在 X 之前排序，X 修改 M，并且 B 读取 X 写入的值或 X 当作释放操作时所推头的假设释放序列中任何副作用写入的值，则释放栅栏 A 与对原子对象 M 执行获取操作的原子操作 B 同步。
- 4. 如果存在针对 M 的某个原子操作 X，使得 X 在 B 之前排序并且读取 A 写入的值或由 A 推头的释放序列中任何副作用写入的值，则对原子对象 M 执行释放操作的原子操作 A 与获取栅栏 B 同步。

```
extern "C" void atomic_thread_fence(memory_order order) noexcept;
```

效果：根据 order 的值，此操作：

- (5.1) — 无效果，如果 order == memory_order_relaxed；
- (5.2) — 是获取栅栏，如果 order == memory_order_acquire 或 order == memory_order_consume；
- (5.3) — 是释放栅栏，如果 order == memory_order_release；
- (5.4) — 既是获取栅栏又是释放栅栏，如果 order == memory_order_acq_rel；
- (5.5) — 是顺序一致的获取和释放栅栏，如果 order == memory_order_seq_cst。

```
extern "C" void atomic_signal_fence(memory_order order) noexcept;
```

效果：等效于 atomic_thread_fence(order)，但由此产生的排序约束仅在线程与同一线程中执行的信号处理程序之间建立。

> [注意：atomic_signal_fence 可用于指定线程执行的操作对信号处理程序可见的顺序。编译器优化和加载/存储的重排以与 atomic_thread_fence 相同的方式被抑制，但 atomic_thread_fence 将插入的硬件栅栏指令不会被发出。— 结束注意]

## 30 线程支持库 [thread]

### 30.1 总则 [thread.general]

1 以下小节描述了用于创建和管理线程（1.10）、执行互斥以及在线程之间通信条件和值的组件，如表 141 所总结。

| 小节 | 头文件 |
|---|---|
| 30.2 要求 | |
| 30.3 线程 | `<thread>` |
| 30.4 互斥 | `<mutex>` `<shared_mutex>` |
| 30.5 条件变量 | `<condition_variable>` |
| 30.6 期望 | `<future>` |

### 30.2 要求 [thread.req]

#### 30.2.1 模板参数名 [thread.req.paramname]

1 在本节中，模板参数的名称用于表达类型要求。如果模板参数名为 Predicate，则对模板实参应用 operator() 应返回可转换为 bool 的值。

#### 30.2.2 异常 [thread.req.exception]

1 本节描述的一些函数规定抛出类型为 system_error（19.5.7）的异常。如果检测到函数的任何错误条件，或对操作系统或其他底层 API 的调用导致错误，从而阻止库函数满足其规范，则应抛出此类异常。存储分配失败应按 17.5.5.12 中所述进行报告。

> [示例：考虑本节中一个规定抛出类型为 system_error 的异常，并指定包括 operation_not_permitted 在内的错误条件的函数，用于没有执行该操作权限的线程。假设在此函数执行期间，实现使用的 POSIX API 调用报告了 errno 为 EPERM。由于 POSIX 在“调用者没有执行该操作的权限”时指定 errno 为 EPERM，因此实现将 EPERM 映射为 operation_not_permitted（19.5）的 error_code，并抛出类型为 system_error 的异常。— 结束示例]

2 此类异常的 code() 成员函数报告的 error_code 应与函数的错误条件元素中指定的条件之一相等。

#### 30.2.3 原生句柄 [thread.req.native]

1 本节描述的几个类具有 native_handle_type 和 native_handle 成员。这些成员的存在及其语义由实现定义。[注意：这些成员允许实现提供对实现细节的访问。它们的名称被指定以便于便携式编译时检测。这些成员的实际使用本质上是不可移植的。— 结束注意]

#### 30.2.4 时序规范 [thread.req.timing]

本节描述的几个函数接受一个参数来指定超时。这些超时按 20.17 中规定的方式指定为 duration 或 time_point 类型。

实现在从超时返回时必然存在一些延迟。中断响应、函数返回和调度中的任何开销都会引起“实现质量”延迟，表示为持续时间 Di。理想情况下，此延迟应为零。此外，对处理器和内存资源的任何竞争都会引起“管理质量”延迟，表示为持续时间 Dm。延迟持续时间可能因超时而异，但在所有情况下，越短越好。

名称以 _for 结尾的成员函数接受一个指定持续时间的参数。这些函数生成相对超时。实现应使用稳定时钟来为这些函数测量时间。330 给定持续时间参数 Dt，超时的实时持续时间为 Dt + Di + Dm。

名称以 _until 结尾的成员函数接受一个指定时间点的参数。这些函数生成绝对超时。实现应使用时间点中指定的时钟来为这些函数测量时间。给定时钟时间点参数 Ct，当超时期间时钟未调整时，超时返回的时钟时间点应为 Ct + Di + Dm。如果在超时期间将时钟调整为时间 Ca，则行为应如下：

- (4.1) — 如果 Ca > Ct，等待函数应尽快唤醒，即 Ca + Di + Dm，因为超时已经满足。[注意：此规范可能导致在与稳定时钟比较时等待的总持续时间减少。— 结束注意]
- (4.2) — 如果 Ca <= Ct，等待函数不应在 Clock::now() 返回时间 Cn >= Ct 之前超时，即在 Ct + Di + Dm 时唤醒。[注意：当时钟向后调整时，此规范可能导致在与稳定时钟比较时等待的总持续时间增加。当时钟向前调整时，此规范可能导致在与稳定时钟比较时等待的总持续时间减少。— 结束注意]

实现应在上述指定时间到它将从针对 Ct 与调用 _until 函数的时间点之差的稳定时钟相对超时返回的时间之间的任何时间点返回此类超时。[注意：实现应在时钟向前调整时减少等待的持续时间。— 结束注意]

- 5 [注意：如果时钟未与稳定时钟同步，例如 CPU 时间时钟，这些超时可能无法提供有用功能。— 结束注意]
- 6 实现提供的时序分辨率取决于操作系统和硬件。实现提供的最精细分辨率称为原生分辨率。
- 7 用于这些函数的实现提供的时钟应满足 TrivialClock 要求（20.17.3）。
- 8 接受指定超时参数的函数，如果在其执行期间时钟、时间点或持续时间抛出异常，则会抛出异常。此类异常称为超时相关异常。[注意：按 20.17.7 规定由实现提供的时钟、时间点和持续时间类型的实例化不抛出异常。— 结束注意]

#### 30.2.5 锁类型的要求 [thread.req.lockable]

#### 30.2.5.1 总则 [thread.req.lockable.general]

1 执行代理是诸如线程之类的实体，可以与其他执行代理并行执行工作。[注意：实现或用户可以引入其他类型的代理，例如进程或线程池代理。]

330 对于标准时间单位有意义的所有实现，必然必须在其硬件实现中具有一个稳定时钟。

