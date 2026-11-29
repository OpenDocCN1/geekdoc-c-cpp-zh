```
memory_scope scope) noexcept;

#define ATOMIC_VAR_INIT(value) as described in cpp14 specification
[atomics.types.operations]

}
```

# 3.24.2. Order and scope

```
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

An enumeration `memory_order` is described in section [atomics.order] of C++14 specification. [7]

The enumerated type `memory_scope` specifies whether the memory ordering constraints given by `memory_order` apply to work-items in a work-group or work-items of a kernel(s) executing on the device or across devices (in the case of shared virtual memory). Its enumeration constants are as follows:

+   * `memory_scope_work_item` [8]
+   * `memory_scope_sub_group`
+   * `memory_scope_work_group`
+   * `memory_scope_device`
+   * `memory_scope_all_svm_devices`

The memory scope should only be used when performing atomic operations to global memory. Atomic operations to local memory only guarantee memory ordering in the work-group not across work-groups and therefore ignore the `memory_scope` value.