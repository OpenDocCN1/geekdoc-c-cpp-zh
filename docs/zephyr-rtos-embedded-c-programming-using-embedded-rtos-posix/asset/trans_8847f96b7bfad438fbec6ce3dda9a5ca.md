

```
ARG_UNUSED(p3);
LOG_DBG("processor thread entered");

/* The sleep call is used, here, to simulate the
processor_thread taking some initialization time. During
this time data coming in from the driver will be buffered
in the incoming queue */
k_sleep(K_MSEC(400));

/* This while loop consumes data blobs from shared_queue_incoming, does some processing, and then puts the
processed data into shared_queue_outgoing. */
while (process_count < NUM_LOOPS) {
    payload = k_queue_get(&shared_queue_incoming,
                          K_FOREVER);
    /* the following pretends that some complicated/time-consuming
    data processing is being done on untrusted data
    which is processed in the sandboxed App B */
    LOG_DBG("processing payload %#xd", process_count);
    k_busy_wait(1000000);
    process_count++;
    LOG_INF("processing payload %#d complete",
            process_count);
    /* The processed data is put into the outgoing queue
    for handling App A's writeback thread. */
    k_queue_alloc_append(&shared_queue_outgoing,
                         payload);
}
LOG_DBG("processor thread exiting");
}
```

```
void app_b_entry(void *p1, void *p2, void *p3) {
    int ret;

    /* Re-use the default memory domain as the domain for
     * Application B. */
    ret = k_mem_domain_add_partition(&k_mem_domain_default,
                                     &app_b_partition);

    if (ret != 0) {
        LOG_ERR("Failed to add app_b_partition to mem domain (%d)", ret);
        k_oops();
    }

    ret = k_mem_domain_add_partition(&k_mem_domain_default,
                                     &shared_partition);

    if (ret != 0) {
        LOG_ERR("Failed to add shared_partition to mem domain (%d)", ret);
        k_oops();
    }

    /* Assign a resource pool for kernel-side allocations on
     * behalf of application A. Needed for k_queue_alloc_append(). */
    k_thread_heap_assign(k_current_get(), &app_b_resource_pool);
    /* Drop to user mode and become the monitor thread,
     * first granting self access to the kernel objects needed
     * by the monitor thread.
     * Here, access is required to both the shared queue
     * objects. Access to the sample driver is not required as
     * it is handled by App A */
    k_thread_access_grant(k_current_get(), &shared_queue_incoming, &shared_queue_outgoing);
    k_thread_user_mode_enter(processor_thread, NULL, NULL, NULL);
}
```

The main.c file code:

```c
#include <kernel.h>
#include <device.h>
#include <sys/printk.h>
#include <app_memory/app_memdomain.h>
#include <sys/libc-hooks.h>
#include <logging/log.h>
#include "main.h"
#include "sample_driver.h"
#include "app_a.h"
#include "app_b.h"

#define APP_A_STACKSIZE 2048
LOG_MODULE_REGISTER(app_main);
/* Define the shared partition, for a memory region accessible
by both applications A and B. */
K_APPMEM_PARTITION_DEFINE(shared_partition);
/* Define a memory pool to place in the shared memory area. */
#define BLK_SIZE (SAMPLE_DRIVER_MSG_SIZE + sizeof(void *))
#define HEAP_BYTES (BLK_SIZE * 16)
K_APP_DMEM(shared_partition) struct sys_heap shared_pool;
K_APP_DMEM(shared_partition) uint8_t shared_pool_mem[HEAP_BYTES];
/* Define queues for exchanging data between App A and App B */
K_MSGQ_DEFINE(shared_queue_incoming);
K_MSGQ_DEFINE(shared_queue_outgoing);
/* Define a thread for the root of application A.
Application B, will re-use the main thread. */
struct k_thread app_a_thread;
K_THREAD_STACK_DEFINE(app_a_stack, APP_A_STACKSIZE);
void main(void) {
    LOG_INF("APP A partition: %p %zu", (void *)app_a_partition.start, (size_t)app_a_partition.size);
    LOG_INF("Started partition: %p %zu", (void *)shared_partition.start, (size_t)shared_partition.size);
#ifdef Z_LIBC_PARTITION_EXISTS
    LOG_INF("libc partition: %p %zu", (void *)z_libc_partition.start,
    (size_t)z_libc_partition.size);
#endif
    sys_heap_init(&shared_pool, shared_pool_mem, HEAP_BYTES);
    /* Spawn supervisor entry for application A */
    k_thread_create(&app_a_thread, app_a_stack, APP_A_STACKSIZE, app_a_entry, NULL, NULL, -1,
    K_INHERIT_PERMS, K_NO_WAIT);
    /* Re-use main for app B supervisor mode setup */
    app_b_entry(NULL, NULL, NULL);
}
```

## 共享内存、受保护内存分区和内存域

在 Linux 中，任务间共享内存涉及使用 Linux 内存映射 API，该 API 使用 Linux 内核虚拟内存管理框架。Zephyr 设计用于在没有内存管理单元的系统上运行，但当可用时，它设计为利用内存保护单元。Zephyr 内存域框架提供了向用户线程提供额外内存块访问权限的手段。内存域本质上只是指定内存分区的集合。给定的 MPU 支持的 MPU 区域数量有上限，当然，这也限制了内存域可以包含的分区数量。在 Zephyr 中，内存域 API 只能在管理模式下使用。从用户模式角度看，线程的子线程会自动成为父域的成员。

在 Zephyr 中，线程是某个内存域的成员。Zephyr 提供了一个默认域 `k_mem_domain_default`，它会分配给未分配到特定域或未从父线程继承内存域成员资格的线程。主线程初始为默认域的成员。

### 内存分区

内存分区的属性包括起始内存地址、大小和访问属性。内存分区的目的是控制对系统内存的访问。分区代表一个可由底层内存管理硬件编程且符合底层处理器实现设计硬件约束的内存区域。在基于 MMU 的系统中，分区必须按页边界对齐，且其大小是页大小的倍数。给定内存域内分区之间不允许重叠。给定分区可以在多个内存域中指定，例如多个域授予访问权限的共享内存区域。出于安全和保密原因，不应允许用户模式访问包含私有内核数据的内存。

在 Zephyr 中，内存分区可以通过两种方式之一定义：手动或自动。

手动定义内存分区通常涉及声明全局内存数组、声明具有适当读写权限的内存分区，然后将声明的数组添加到指定分区，例如：

```
uint8_t __aligned(32) buf[32];
K_MEM_PARTITION_DEFINE(my_partition, buf, sizeof(buf),
                         K_MEM_PARTITION_P_RW_U_RW);
```

手动定义内存分区的缺点是，这种方法不太适合将分散在多个 C 文件中的多个对象分配到同一个公共分区的情况。在自动内存分区创建中，要放入分区中的全局变量会被标记目标分区。Zephyr 构建系统会将它们合并为相应的单个连续内存块，在启动时将任何 BSS 变量置零，并定义一个具有适当基址和大小的内存分区，该分区将包含所有标记的数据。

这是由 Zephyr `gen_app_partitions.py` 脚本处理的，该脚本是 west 驱动的应用程序构建过程中使用的多个 Python 脚本之一（参见图 4-11）。

![img/d57cdf0231fa18401eb26c3ffefbcaf5_217_0.png]

图 4-11. gen_app_partitions.py 执行的处理概要

自动内存分区仅配置为读写区域，并使用宏 `K_APPMEM_PARTITION_DEFINE()` 定义。然后通过为初始化数据使用宏 `K_APP_DMEM()` 和为 BSS 使用 `K_APP_BMEM()` 将全局变量路由到给定分区。应遵循的模式/模板如下代码片段所示：

```
#include <zephyr/app_memory/app_memdomain.h>

/* Declare a k_mem_partition "my_partition" .
Note that this will be read-write to user mode, and that the
definition does not specify a base address or size. */
K_APPMEM_PARTITION_DEFINE(my_partition);

/* For a global variable var1 to be placed inside the bounds of
my_partition and to be initialized with 37 at boot time */
K_APP_DMEM(my_partition) int var1 = 37;

/* For a global variable var2 to be placed inside the bounds of
my_partition and to be zeroed at boot time K_APP_BMEM(), which
indicates a BSS variable is used */
K_APP_BMEM(my_partition) int var2;
```

