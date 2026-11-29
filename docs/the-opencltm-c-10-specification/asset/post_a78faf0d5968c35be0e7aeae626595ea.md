
## 3.13.8. Enqueue policy

```cpp
enum class enqueue_policy
{
    no_wait,
    wait_kernel,
    wait_work_group
};
```

Enqueue policy enumerable is used to specify launch policy of enqueued kernel. It is defined as follows:

**Table 18. Enqueue policy**

| Policy | Description |
| --- | --- |
| no_wait | Indicates that the enqueued kernels do not need to wait for the parent kernel to finish execution before they begin execution. |
| wait_kernel | Indicates that all work-items of the parent kernel must finish executing and all immediate [14] side effects committed before the enqueued child kernel may begin execution. |
| wait_work_group [15] | Indicates that the enqueued kernels wait only for the work-group that enqueued the kernels to finish before they begin execution. |

## 3.13.8. Enqueue status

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

The `enqueue_kernel` and `enqueue_marker` methods return `enqueue_status::success` if the command is enqueued successfully and return `enqueue_status::failure` otherwise. If the `-g` compile option is specified in compiler options passed to `clBuildProgram`, the other errors may be returned instead of `enqueue_status::failure` to indicate why `enqueue_kernel` or `enqueue_marker` failed. Enqueue status is defined as follows:

**Table 19. Enqueue status**

| Status | Description |
| --- | --- |
| `success` | |
| `failure` | |
| `invalid_queue` | `queue` is not a valid device queue. |
| `invalid_ndrange` | If `ndrange` is not a valid ND-range descriptor or if the program was compiled with `-cl-uniform-work-group-size` and the local work size is specified in `ndrange` but the global work size specified in `ndrange` is not a multiple of the local work size. |
| `invalid_event_wait_list` | If `event_wait_list` is `nullptr` and `num_events_in_wait_list` > 0, or if `event_wait_list` is not `nullptr` and `num_events_in_wait_list` is 0, or if event objects in `event_wait_list` are not valid events. |
| `queue_full` | If `queue` is full. |
| `invalid_arg_size` | If size of local memory arguments is 0. |
| `event_allocation_failure` | If `event_ret` is not `nullptr` and an event could not be allocated. |
| `out_of_resources` | If there is a failure to queue the kernel in `queue` because of insufficient resources needed to execute the kernel. |

## 3.13.9. Event status

```cpp
enum class event_status
{
    submitted,
    complete,
    error,
};
```

Event status enumerable is used to set a user event status. It is defined as follows:

**Table 20. Event status**

| Status | Description |
| --- | --- |
| `submitted` | Initial status of a user event |
| `complete` | |
| `error` | Status indicating an error |

## 3.13.10. Determining when a parent kernel has finished execution

A parent kernel's execution status is considered to be complete when it and all its child kernels have finished execution. The execution status of a parent kernel will be `event_status::complete` if this kernel and all its child kernels finish execution successfully. The execution status of the kernel will be `event_status::error` if it or any of its child kernels encounter an error, or are abnormally terminated.

For example, assume that the host enqueues a kernel k for execution on a device. Kernel k when executing on the device enqueues kernels A and B to a device queue(s). The `enqueue_kernel` call to enqueue kernel B specifies the event associated with kernel A in the `event_wait_list` argument i.e. wait for kernel A to finish execution before kernel B can begin execution. Let’s assume kernel A enqueues kernels X, Y and Z. Kernel A is considered to have finished execution i.e. its execution status is `event_status::complete` only after A and the kernels A enqueued (and any kernels these enqueued kernels enqueue and so on) have finished execution.

## 3.13.11. Event profiling info

```cpp
enum class event_profiling_info
{
    exec_time,
};
```

Event profiling info enumerable is used to determine the outcome of `event::profiling_info` function. It is defined as follows:

**Table 21. Event profiling info**

| Status | Description |
| --- | --- |
| `exec_time` | Identifies profiling information to be queried. If specified, the two 64-bit values are returned<br><br>The first 64-bit value describes the elapsed time: `CL_PROFILING_COMMAND_END` - `CL_PROFILING_COMMAND_START` for the command identified by event in nanoseconds.<br><br>The second 64-bit value describes the elapsed time `CL_PROFILING_COMMAND_COMPLETE` - `CL_PROFILING_COMMAND_START` for the command identified by event in nanoseconds. |

## 3.13.12. Requirements

Functor and lambda objects passed to `enqueue_kernel` method of device queue has to follow specific restrictions:

- It has to be trivially copyable.
- It has to be trivially copy constructible.
- It has to be trivially destructible.

Code enqueuing function objects that do not meet this criteria is ill-formed.

## 3.13.13. Pointers, references and marker types

Functors that are enqueued cannot have any reference and pointer fields, nor can have fields of marker types. If object containing such fields is enqueued the behavior is undefined.

The same restrictions apply to capture-list variables in lambda.

> This requirement is caused by the fact that kernel may be enqueued after parent kernel terminated all pointers and references will be invalidated by then.

## Events

Events can be used to identify commands enqueued to a command-queue from the host. These events created by the OpenCL runtime can only be used on the host i.e. as events passed in event_wait_list argument to various clEnqueue* APIs or runtime APIs that take events as arguments such as clRetainEvent, clReleaseEvent, clGetEventProfilingInfo.

Similarly, events can be used to identify commands enqueued to a device queue (from a kernel). These event objects cannot be passed to the host or used by OpenCL runtime APIs such as the clEnqueue* APIs or runtime APIs that take event arguments.

clRetainEvent and clReleaseEvent will return CL_INVALID_OPERATION if event specified is an event that refers to any kernel enqueued to a device queue using enqueue_kernel or enqueue_marker or is a user event created by make_user_event.

Similarly, clSetUserEventStatus can only be used to set the execution status of events created using clCreateUserEvent. User events created on the device can be set using event::set_status method.

## 3.13.14. Restrictions

- The device_queue type cannot be used with variables declared inside a class or union field, a pointer type, an array, global variables declared at program scope or the return type of a function.
- The event type cannot be used with variables declared inside a class or union field, global variables declared at program scope or the return type of a function.
- The event and device_queue type cannot be used with the global, local, priv and constant address space storage classes (see the Explicit address space storage classes section).
- The values returned by applying the sizeof operator to the device_queue and event types is implementation-defined.

## 3.13.15. Examples

### Example 1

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

### Example 2

Example of using the explicit local pointer class with enqueue_kernel method.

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

### Example 3

Example of enqueuing a functor to a device_queue object.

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
