

- 定义应用程序 B 的入口点函数，该函数将重用主线程作为其处理器线程，并重用默认内存域作为其应用程序域，并将应用程序 B 分区和共享内存分区添加到此内存域中。
- 入口点函数最终将成为用户空间监控线程。入口点函数的代码
  - 为代表应用程序 A 执行的内核端分配分配堆资源池
  - 将先前描述的必要分区添加到默认内存域中
  - 将其线程（正在运行代码的线程 ID）的访问权限授予共享队列对象
  - 将线程权限降级为运行处理器线程代码的用户模式线程的权限（该代码在处理器线程函数中定义）

虽然本示例中数据交换和数据处理相对简单，但此处特别感兴趣的是其他细节，例如线程权限、为使用内核对象分配权限、实现驱动程序以及使用系统调用。这正是本示例有趣之处：它是一个“多部分示例”，演示了在实现“功能完备”的现实世界应用程序时需要考虑的许多问题。所涵盖的各个部分将扩展您对功能丰富的 Zephyr RTOS API 中有趣特性的了解。

在探索本示例的过程中，涵盖的主题将包括使用 Zephyr RTOS 系统调用、为虚拟接口实现驱动程序（这将作为实现真实物理设备设备驱动程序所涉及技术的入门）、使用内存分区、使用消息队列和队列、堆创建和内存管理，以及此外使用监督线程。

本节的另一个目标是提供开发更复杂安全现实世界应用程序所涉及工作的见解。在首次阅读/研究代码时，不要试图完全理解所有细节，而应试着了解所解决的问题，例如限制用户线程对内核资源的访问、不可信数据处理的沙箱化，以及将线程从特权模式降级到用户模式。您应该尝试在各种开发板以及 Renode 和 QEMU 中构建和运行本示例。

本示例还涉及处理器 MPU（内存保护单元）的使用。在使用处理器 MPU 时，应当注意，在没有嵌入式操作系统的系统中，MPU 可以编程为静态配置，可用于提供诸如将 RAM/SRAM 区域设置为只读以保护其中的数据免受意外损坏、使堆栈底部的一块 RAM/SRAM 空间不可访问以便能够检测堆栈溢出，以及将 RAM/SRAM 区域设置为 XN（不执行）以缓解代码注入攻击等功能。

在具有嵌入式操作系统的系统中，MPU 可以在每次上下文切换时编程，这使得应用程序任务可以拥有其自身的任务特定 MPU 配置。使用这种方法，可以定义内存访问权限，使得在发生堆栈泄漏的情况下，一个线程中的应用程序堆栈操作无法访问另一个应用程序的堆栈，并且还可以将任务内存访问限制为仅任务被允许访问的数据和外设。

生产者-消费者示例还包含一个相当简单的系统调用示例，涉及示例中包含的“魔法 Cookie”，以演示创建和调用系统调用应遵循的模板。

## 使用 Zephyr RTOS 系统调用：基本概念和概述

系统调用提供了一种机制，允许用户线程访问资源并执行其无法直接使用的操作。用户线程访问私有内核数据只能通过系统调用接口函数实现。

深入了解 Zephyr 框架的“工作原理”将揭示存在各种 Python 脚本，用于生成链接器文件和头文件等代码。还有用于处理 devicetree 文件和 Kconfig 文件并因此生成代码的 Python 脚本。这也适用于实现系统调用。Zephyr 系统调用带有为 API 前缀为 __syscall 的 C 原型。该原型从不手动实现，而是由 scripts/gen_syscalls.py 脚本创建。

Zephyr 系统调用的实现中使用了内联函数。内联函数的代码实际上会在调用函数的位置内联展开。与不检查宏参数的 C 宏展开不同，传递给内联函数的参数会被检查。

由 gen_syscalls.py 脚本生成的内联函数要么直接调用实现函数（如果从监督模式调用），要么如果从用户模式调用则经过权限提升和验证步骤。如果从用户模式调用，实现系统调用的函数可以假设所有传入的参数都已验证。实现函数本身由验证函数包装，该函数执行所有传入参数的验证。系统调用代码生成过程还生成一个非封送函数，这是用户源代码必须包含的自动生成的处理程序。

实现 Zephyr 系统调用的架构必须实现七个内联函数，即 _arch_syscall_invoke() 到 _arch_syscall_invoke6()，这些函数将参数封送到指定的 CPU 寄存器并执行必要的权限提升，是系统调用实现代码的关键部分。API 内联函数的参数在作为参数传递给系统调用之前，会被强制转换为 uintptr_t 类型，该类型与寄存器大小匹配。但是，在 32 位系统上传递 64 位参数时，64 位参数会被拆分为低位和高位部分，并作为两个连续的 32 位参数传递。

系统调用执行流程在图 4-10 所示的示意图中概述。

![](img/d57cdf0231fa18401eb26c3ffefbcaf5_192_0.png)

**图 4-10.** Zephyr RTOS 系统调用执行流程

对应的示例代码位于 app_syscall.h 和 app_syscall.c 文件中。

```
#ifndef APP_SYSCALL_H
#define APP_SYSCALL_H

__syscall int magic_syscall (unsigned int *cookie);
#include <syscalls/app_syscall.h>
#endif /* MAGIC_SYSCALL_H */
```

```
#include <syscall_handler.h>
#include <logging/log.h>
LOG_MODULE_REGISTER(app_syscall);
/* magic_syscall() is a custom system call, not part of the
kernel code
* It demonstrates how a syscall can be defined in
application code. */
int z_impl_magic_syscall(unsigned int *cookie) {
	LOG_DBG("magic syscall: got a cookie %u", *cookie);
	if (*cookie > 42) {
		LOG_ERR("bad cookie :(");
		return -EINVAL;
	}
	*cookie = *cookie + 1;
	return 0;
}

static int z_vrfy_magic_syscall (unsigned int *cookie) {
	unsigned int cookie_copy;
	int ret;
	/* Confirm that this user-supplied pointer is valid
memory that
* can be accessed. If it's OK, copy into cookie_copy. */
	if (z_user_from_copy(&cookie_copy, cookie,
	sizeof(*cookie)) != 0) {
		return -EPERM;
	}
}
/* Pass *cookie* to the implementation, to prevent TOCTOU
* (time-of-check to time-of-use) attacks */
ret = z_impl_magic_syscall(&cookie_copy);
if (ret == 0 && z_user_to_copy(cookie, &cookie_copy,
sizeof(*cookie)) != 0) {
	return -EPERM;
}
return ret;
}
#include <syscalls/magic_syscall_mrsh.c>
```

## 生产者-消费者示例示例驱动程序部分

本示例中的驱动程序是虚拟设备的驱动程序。它用于介绍在 Zephyr 中实现设备驱动程序的主题。

文件 sample_driver.h 定义了若干函数指针类型、函数指针类型的驱动程序 API 结构、静态内联驱动程序 API 以及驱动程序 API 关联函数。

sample_driver.h 文件：

```
#ifndef ZEPHYR_FAKE_DRIVER_H
#define ZEPHYR_FAKE_DRIVER_H
#include <device.h>
#define SAMPLE_DRIVER_NAME_O		"SAMPLE_DRIVER_O_"
#define SAMPLE_DRIVER_MSG_SIZE	128
typedef void (*sample_driver_callback_t)(const struct device
*dev, void *context, void *data);
```

