
当满时会自动扩展。结构体中的一个位字段配置了区域是否支持垃圾回收、禁用自动扩展，或是否免于加密。

结构体中的 free_elements 指针暗示了一个事实：区域的所有空闲元素都保存在一个链表中。指向空闲列表下一个元素的连接指针存储在空闲块的开头。当分配内存时，空闲列表的第一个元素会被重复使用，空闲列表的头部会被替换为下一个元素。如果空闲列表为空，则区域会被扩展。当页面被添加到区域或区域最初被创建时，新的内存块会一个接一个地被放入空闲列表。因此，空闲列表以逆序包含页面的内存块。

当使用 zalloc() 分配元素时，它会通过 REMOVE_FROM_ZONE 宏从空闲列表中获取。该宏从空闲块的开头读取空闲列表下一个元素的指针，将其设置为空闲列表的新头部，并将空闲列表的先前头部作为分配的块返回：

```
#define REMOVE_FROM_ZONE(zone, ret, type)
MACRO_BEGIN
(ret) = (type) (zone)->free_elements;
if ((ret) != (type) 0) {
    if (check_freed_element) ({
        if (list_kernel_data_addr(((vm_offset_t *)(ret))[0]) ||
            ((zone)->elem_size >= 2 * sizeof(vm_offset_t)) &&
            ((vm_offset_t *)(ret))[((zone)->elem_size/sizeof(vm_offset_t))-1] !=
            ((vm_offset_t *)(ret))[0]))
            panic("a freed zone element has been modified");
    })
    if (zfree_clean) {
        unsigned long ii;
        for (ii = 0; ii < (zone)->elem_size/sizeof(uint32_t); ii++)
        if (((uint32_t *)(ret))[ii] != (uint32_t)0xdeadbeef)
            panic("a freed zone element has been modified");
    }
    (zone)->count++;
    (zone)->sum_count++;
    (zone)->free_elements = *((vm_offset_t *)(ret));
}
MACRO_END
```

该宏的大部分用于执行对空闲元素和空闲列表的检查。这些检查旨在检测内核堆损坏，但有条件地执行，默认未激活。要激活它们，iOS 内核必须使用特殊的启动参数 -zc 和 -zp 引导。从 Mac OS X Lion 的最新源代码来看，似乎苹果正在尝试默认激活这些功能。目前它们仍处于未激活状态，这很可能是出于性能考虑。

由于 iOS 内核默认没有激活安全检查，且空闲列表是内联存储的，因此 iOS 内核中堆溢出的利用与多年前其他平台上的利用非常相似。通过将已分配块的末尾覆写到相邻的空闲块，可以覆写并因此替换空闲列表中指向下一个元素的指针。当被覆写的空闲块后来成为空闲列表的头部时，下一次 `zalloc()` 调用会返回它，并将被覆写的指针设为空闲列表的新头部。因此，接下来的分配将返回攻击者提供的指针。由于该指针可以指向内存中的任何位置，这可能导致任意内存覆写，具体取决于内核代码如何使用返回的内存。在针对 `ndrv` 漏洞的公开利用中，这被用来覆写系统调用处理程序 207，从而允许任意内核代码执行。

## 内核堆风水

就像用户空间堆利用一样，利用堆时最大的问题是，在利用时堆最初处于未知状态。这很糟糕，因为成功利用堆溢出要求你控制溢出块相对于将被覆写的空闲块的位置。为了实现这一点，已经开发出了几种不同的技术。传统上，堆喷射被用于堆溢出利用，以用足够多的块填充堆，从而使覆写有趣块的概率非常高。这非常不可靠，必须加以改进。因此，开发出了一种更复杂的技术，允许进行更可靠的利用。这种技术现在广为人知，称为堆风水，并在第 7 章中讨论过。

请回顾，这种技术是一个简单的多步骤过程，试图将堆带入攻击者控制的状态。要在内核利用中执行此过程，你首先需要一种从用户空间分配和释放任意大小内存块的方法。这意味着你需要扫描所有可访问的内核功能，寻找允许你分配和释放攻击者提供的内存量的函数。对于 `ndrv_setsockopt()` 漏洞，你可以在同一文件中找到这些函数。函数 `ndrv_connect()` 是在 `ndrv` 套接字连接时被调用的处理程序。它允许你通过提供不同长度的套接字名称来分配不同数量的内核内存。

```c
static int
ndrv_connect(struct socket *so, struct sockaddr *nam, __unused struct proc *p)
{
    struct ndrv_cb *np = sotondrvcb(so);

    if (np == 0)
        return EINVAL;

    if (np->nd_faddr)
        return EISCONN;

    /* Allocate memory to store the remote address */
    MALLOC(np->nd_faddr, struct sockaddr_ndrv*,
           sizeof(struct sockaddr_ndrv), M_IFADDR, M_WAITOK);
    if (np->nd_faddr == NULL)
        return ENOMEM;

    bcopy((caddr_t) nam, (caddr_t) np->nd_faddr, nam->sa_len);
    soisconnected(so);

    return 0;
}
```

相反的操作，即从用户空间释放，可以通过对已连接的套接字调用 close() 来再次断开连接，从而实现。这在 ndrv_do_disconnect() 函数中实现：

```c
static int
ndrv_do_disconnect(struct ndrv_cb *np)
{
    struct socket *so = np->nd_socket;
#if NDRV_DEBUG
    kprintf("NDRV disconnect: %x\n", np);
#endif
    if (np->nd_faddr)
    {
        FREE(np->nd_faddr, M_IFADDR);
        np->nd_faddr = 0;
    }
    if (so->so_state & SS_NOFDREF)
        ndrv_do_detach(np);
    soisdisconnected(so);
    return(0);
}
```

既然你已经了解了如何从用户空间分配和释放内核内存，你就可以使用此方法来执行堆风水技术。这种技术假设你从一个未知状态的堆开始，这基本上意味着存在若干已分配块和若干不同大小的空闲空洞。既不知道已分配块的位置，也不知道空洞的数量。基于堆风水技术的利用然后按以下步骤进行：

- 1. 分配足够的内存块，以关闭所有“空洞”。所需分配的确切数量通常未知。
- 2. 分配更多内存块，使它们在内存中彼此相邻。
- 3. 释放两个相邻的内存块。顺序取决于空闲列表实现。下一次分配应返回内存中排在前面的块。
- 4. 触发一个易受攻击的内核函数，它将分配这两个块中的第一个，并溢出到随后的空闲块中。
- 5. 触发一些内核功能，分配被覆写的空闲块，并将被覆写的指针设为空闲列表的头部。
- 6. 触发更多会分配内存的功能，因此会使用攻击者提供的指针，而不是真实的内存块。
- 7. 使用这种任意内存覆写来覆写某个函数指针，例如系统调用表中未使用的处理程序。
- 8. 触发被覆写的系统调用，在内核空间中执行任意代码。

虽然第一步基于猜测的分配数量，但基于堆风水的利用通常非常稳定。然而，在 Mac OS X 和 iOS 中，存在来自内核空间的一份“礼物”，有助于改善这种小小的不确定性。

## 检测内核堆的状态

Mac OS X 和 iOS 都自带一个非常有趣且有用的 mach 陷阱，称为 `host_zone_info( )`。该方法可用于从内核的区域分配器查询所有已注册区域的状态信息。该函数不限于 root 用户，例如，Mac OS X 预安装的 `/usr/bin/zprint` 实用工具在内部就使用了它。对于每个区域，它以填充好的 `zone_info` 结构体形式返回信息：

```c
typedef struct zone_info {
    integer_t zi_count; /* Number of elements used now */
    vm_size_t zi_cur_size; /* current memory utilization */
    vm_size_t zi_max_size; /* how large can this zone grow */
    vm_size_t zi_elem_size; /* size of an element */
    vm_size_t zi_alloc_size; /* size used for more memory */
    integer_t zi_pageable; /* zone pageable? */
    integer_t zi_sleepable; /* sleep if empty? */
    integer_t zi_exhaustible; /* merely return if empty? */
    integer_t zi_collectable; /* garbage collect elements? */
} zone_info_t;
```

虽然通过此 mach 陷阱可以检索的信息不会泄露任何内核内部内存地址，但它仍然允许深入
