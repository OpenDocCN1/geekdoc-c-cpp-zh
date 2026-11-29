

## 3.13.8. 入队策略

```cpp
enum class enqueue_policy
{
    no_wait,
    wait_kernel,
    wait_work_group
};
```

入队策略枚举用于指定入队内核的启动策略。其定义如下：

**表 18. 入队策略**

| 策略 | 描述 |
| --- | --- |
| no_wait | 表示入队的内核无需等待父内核执行完成即可开始执行。 |
| wait_kernel | 表示父内核的所有工作项必须执行完成，并且所有直接[14]副作用均已提交，之后入队的子内核才能开始执行。 |
| wait_work_group [15] | 表示入队的内核只需等待入队这些内核的工作组执行完成即可开始执行。 |

## 3.13.8. 入队状态

```cpp
enum class enqueue_status
{
    success,
    failure,
    invalid_queue,
    invalid_ndrange,
    invalid_event_wait_list,
    queue_full,
    invalid_arg_size,
    event_allocation_failure,
    out_of_resources
};
```

`enqueue_kernel` 和 `enqueue_marker` 方法在命令成功入队时返回 `enqueue_status::success`，否则返回 `enqueue_status::failure`。如果在传递给 `clBuildProgram` 的编译器选项中指定了 `-g` 编译选项，则可能返回其他错误而非 `enqueue_status::failure`，以指明 `enqueue_kernel` 或 `enqueue_marker` 失败的原因。入队状态的定义如下：

**表 19. 入队状态**

| 状态 | 描述 |
| --- | --- |
| `success` | |
| `failure` | |
| `invalid_queue` | `queue` 不是有效的设备队列。 |
| `invalid_ndrange` | 如果 `ndrange` 不是有效的 ND-range 描述符，或者程序在编译时指定了 `-cl-uniform-work-group-size`，且在 `ndrange` 中指定了本地工作大小，但 `ndrange` 中指定的全局工作大小不是本地工作大小的整数倍。 |
| `invalid_event_wait_list` | 如果 `event_wait_list` 为 `nullptr` 且 `num_events_in_wait_list` > 0，或者 `event_wait_list` 不为 `nullptr` 而 `num_events_in_wait_list` 为 0，或者 `event_wait_list` 中的事件对象不是有效事件。 |
| `queue_full` | 如果 `queue` 已满。 |
| `invalid_arg_size` | 如果局部内存参数的大小为 0。 |
| `event_allocation_failure` | 如果 `event_ret` 不为 `nullptr` 且无法分配事件。 |
| `out_of_resources` | 如果由于执行内核所需的资源不足，导致无法将内核排队到 `queue` 中。 |

## 3.13.9. 事件状态

```cpp
enum class event_status
{
    submitted,
    complete,
    error,
};
```

事件状态枚举用于设置用户事件的状态。其定义如下：

**表 20. 事件状态**

| 状态 | 描述 |
| --- | --- |
| `submitted` | 用户事件的初始状态 |
| `complete` | |
| `error` | 表示发生错误的状态 |

## 3.13.10. 确定父内核何时执行完成

当父内核及其所有子内核都执行完成时，父内核的执行状态即被视为完成。如果该内核及其所有子内核都成功执行完成，则父内核的执行状态为 `event_status::complete`。如果该内核或其任一子内核遇到错误，或被异常终止，则该内核的执行状态为 `event_status::error`。

例如，假设主机将一个内核 k 入队以在设备上执行。内核 k 在设备上执行时，将内核 A 和 B 入队到一个设备队列。将内核 B 入队的 `enqueue_kernel` 调用在 `event_wait_list` 参数中指定了与内核 A 关联的事件，即等待内核 A 执行完成后内核 B 才能开始执行。假设内核 A 又入队了内核 X、Y 和 Z。只有在 A 以及 A 所入队的内核（以及这些被入队的内核所入队的内核，依此类推）都执行完成后，内核 A 才被视为执行完成，即其执行状态为 `event_status::complete`。

## 3.13.11. 事件性能分析信息

```cpp
enum class event_profiling_info
{
    exec_time,
};
```

事件性能分析信息枚举用于确定 `event::profiling_info` 函数的结果。其定义如下：

**表 21. 事件性能分析信息**

| 状态 | 描述 |
| --- | --- |
| `exec_time` | 标识要查询的性能分析信息。如果指定该项，则返回两个 64 位值<br><br>第一个 64 位值描述所经过的时间：由事件所标识的命令的 `CL_PROFILING_COMMAND_END` - `CL_PROFILING_COMMAND_START`，单位为纳秒。<br><br>第二个 64 位值描述所经过的时间：由事件所标识的命令的 `CL_PROFILING_COMMAND_COMPLETE` - `CL_PROFILING_COMMAND_START`，单位为纳秒。 |

## 3.13.12. 要求

传递给设备队列 `enqueue_kernel` 方法的仿函数和 lambda 对象必须遵循特定的限制：

- 它必须是可平凡复制的（trivially copyable）。
- 它必须是可平凡复制构造的（trivially copy constructible）。
- 它必须是可平凡析构的（trivially destructible）。

对不符合这些标准的函数对象进行入队的代码是格式不良的（ill-formed）。

## 3.13.13. 指针、引用和标记类型

被入队的仿函数不能有任何引用和指针字段，也不能有标记类型的字段。如果入队了包含此类字段的对象，则行为未定义。

同样的限制适用于 lambda 中的捕获列表变量。

> 这一要求的原因是：内核可能在父内核终止之后才入队，届时所有指针和引用都将失效。

## 事件

事件可用于标识从主机端入队到命令队列的命令。这些由 OpenCL 运行时创建的事件只能在主机端使用，即作为传递给各种 clEnqueue* API 的 event_wait_list 参数的事件，或作为以事件为参数的运行时 API（如 clRetainEvent、clReleaseEvent、clGetEventProfilingInfo）的参数。

类似地，事件可用于标识（由内核）入队到设备队列的命令。这些事件对象不能传递给主机，也不能被 OpenCL 运行时 API（如 clEnqueue* API 或以事件为参数的运行时 API）使用。

如果指定的事件是使用 enqueue_kernel 或 enqueue_marker 入队到设备队列的任意内核所对应的事件，或者是通过 make_user_event 创建的用户事件，则 clRetainEvent 和 clReleaseEvent 将返回 CL_INVALID_OPERATION。

类似地，clSetUserEventStatus 只能用于设置使用 clCreateUserEvent 创建的事件的执行状态。在设备上创建的用户事件可以使用 event::set_status 方法来设置。

## 3.13.14. 限制

- device_queue 类型不能用于类或联合体字段内声明的变量、指针类型、数组、在程序作用域声明的全局变量或函数的返回类型。
- event 类型不能用于类或联合体字段内声明的变量、在程序作用域声明的全局变量或函数的返回类型。
- event 和 device_queue 类型不能与 global、local、priv 和 constant 地址空间存储类一起使用（参见“显式地址空间存储类”一节）。
- 对 device_queue 和 event 类型应用 sizeof 运算符所返回的值由实现定义。

## 3.13.15. 示例

### 示例 1

```cpp
#include <opencl_device_queue>
#include <opencl_work_item>
using namespace cl;

kernel void foo() {
    auto q = get_default_device_queue();
    q.enqueue_kernel(enqueue_policy::no_wait,
                ndrange(1),
                []() { uint tid = get_global_id(0); } });
}
```

### 示例 2

在 enqueue_kernel 方法中使用显式局部指针类的示例。

```cpp
#include <opencl_device_queue>
#include <opencl_work_item>
using namespace cl;

kernel void foo(device_queue q) {
    auto lambda = [] (local_ptr<ushort16> p) { uint tid = get_global_id(0); };
    q.enqueue_kernel(enqueue_policy::no_wait,
                    ndrange(1),
                    lambda,
                    local_ptr<ushort16>::size_type(1));
}
```

### 示例 3

将仿函数入队到 device_queue 对象的示例。

```cpp
#include <opencl_device_queue>
#include <opencl_work_item>
using namespace cl;

struct Lambda {
    template <typename T>
    void operator ()(T t) const { uint tid = get_global_id(0); }
};

kernel void foo(device_queue q) {
    auto lambda = Lambda{};
    q.enqueue_kernel(enqueue_policy::no_wait,
                    ndrange(1),
                    lambda,
                    local_ptr<ushort16>::size_type(1));
}
```

