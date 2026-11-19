

if (proto_param.demux_array == NULL)
 error = -ENOMEM;

MALLOC()的两次调用都包含整数乘法，当demux_count设置为类似0x4000000a的值时会发生溢出。因此，两个缓冲区都会比提供的demux_count所需的长度短。该函数继续将数据从用户空间复制到nrdv_demux缓冲区。但是，因为复制的数量是用相同的公式计算的，这不会导致缓冲区溢出，因为只会复制相同数量的字节，如你在这里看到：

```
/* Copy the nrdv demux array from userland */
error = copyin(user_addr, nrdvDemux,
 nrdvSpec.demux_count *
 sizeof(struct nrdv_demux_desc));
nrdvSpec.demux_list = nrdvDemux;
```

实际的缓冲区溢出隐藏在一个循环中，该循环将来自用户空间的传入数据转换为内核结构，该循环紧随此复制操作之后：

```
proto_param.demux_count = nrdvSpec.demux_count;
proto_param.input = nrdv_input;
proto_param.event = nrdv_event;
for (demuxOn = 0; demuxOn < nrdvSpec.demux_count; demuxOn++)
{
 /* Convert an nrdv_demux_desc to a ifnet_demux_desc */
 error = nrdv_to_ifnet_demux(&nrdvSpec.demux_list[demuxOn],
 &proto_param.demux_array[demuxOn]);
 if (error)
 break;
}
```

你可以看到，该循环将继续转换，直到所有内容都转换完毕或触发错误。显而易见，你需要以某种方式触发此错误，否则复制的数量将过大并导致内核崩溃。这不是问题，当你查看转换函数nrdv_to_ifnet_demux()时就会明白。但在这样做之前，请先查看内核堆的实现。

## 内核堆区域分配器

要理解内核堆中的缓冲区溢出如何导致可利用的情况，有必要查看内核堆的实现。iOS内核中存在多种内核堆实现，但我们只讨论最被分析的一种。我们剖析的分配器称为区域分配器，也是iOS中最常用的一种。它定义在文件/osfmk/kern/zalloc.c中，并通过zalloc()、zalloc_canblock()和zfree()函数使用。在许多情况下，它不是直接使用的，而是通过包装函数使用。最常见的用法是通过_MALLOC()函数，该函数调用kalloc()进行实际分配。kalloc()封装了两个不同的分配器，并根据分配块的大小在两者之间进行选择。较小的块通过zalloc()分配，较大的块通过kmem_alloc()函数分配。

在查看区域分配器的实际实现之前，先看看包装函数，因为它们本身就很有趣。_MALLOC()函数定义在文件/bsd/kern/kern_malloc.c中。它很特别，因为它为分配的数据添加了一个包含块大小的头部。这是必需的，因为它在内部使用kalloc()/kfree()函数，而这两个函数都需要传入块的大小。

```
void *
_MALLOC(
    size_t size,
    int type,
    int flags
)
{
    struct __mhead *hdr;
    size_t memsize = sizeof (*hdr) + size;

    if (type > M_LAST)
        panic("_malloc TYPE*");

    if (size == 0)
        return (NULL);

    if (flags & M_NOWAIT) {
        hdr = (void *)kalloc_noblock(memsize);
    } else {
        hdr = (void *)kalloc(memsize);
    }

    if (hdr == NULL) {
        panic("_MALLOC: kalloc returned NULL (potential leak), size %llu",
            (uint64_t) size);
    }

    if (!hdr)
        return (0);

    hdr->mlen = memsize;

    if (flags & M_ZERO)
        bzero(hdr->dat, size);

    return (hdr->dat);
}
```

此函数最有趣的部分是分配中的可能整数溢出，当分配0xFFFFFFFFC或更多字节时会触发。过去，这在几个不同的位置都可能被触发；然而，Apple在iOS 5.0中悄然修复了此漏洞。现在_MALLOC()会检测可能的整数溢出，并根据M_NOWAIT标志返回NULL或发生panic。

尽管如此，MALLOC()只是kalloc()的一个包装函数，它稍微复杂一些，因为它封装了两个不同的内核堆分配器。它定义在文件/osfmk/kern/kern_alloc.c中。我们只显示涉及区域分配器的相关部分，因为kmem_alloc()分配器尚未被分析：

```
void *
kalloc_canblock(
    vm_size_t size,
    boolean_t canblock
)
{
    register int zindex;
    register vm_size_t allocsize;
    vm_map_t alloc_map = VM_MAP_NULL;

/*
 * If size is too large for a zone, then use kmem_alloc.
 */

if (size >= kalloc_max_prerounded) {
    ...
}

/* compute the size of the block that we will actually allocate */
allocsize = KALLOC_MINSIZE;
zindex = first_k_zone;
while (allocsize < size) {
    allocsize <<= 1;
    zindex++;
}

/* allocate from the appropriate zone */
assert(allocsize < kalloc_max);
return(zalloc_canblock(k_zone[zindex], canblock));
}
```

在iOS 4中，kalloc()为16到8192之间的每个2的幂注册了不同的区域。自iOS 5.0以来，还为24、40、48、88、112、192、384、786、1536、3072和6144的大小注册了几个额外的区域。假设添加这些区域是因为它们代表经常请求的内存大小。分配内存时，内存会被分配到能完全容纳它的最小区域中。这意味着大小为513的块在iOS 4中会进入1024字节区域，而在iOS 5中会进入786字节区域。

在挖掘完所有这些包装函数后，你终于来到了区域分配器的核心，并可以分析其内部实现。该分配器之所以被称为区域分配器，是因为它以区域的方式组织内存。在一个区域内，所有内存块的大小都相同。对于大多数内核对象，甚至有一个专用区域来收集相同结构类型的所有内存块。此类区域包括socket、tasks、vnodes和kernel.stacks。其他通用区域，例如由kalloc()注册的区域，被称为kalloc.16到kalloc.8192。在iOS和Mac OS X上，你可以使用/usr/bin/zprint工具获取完整的区域列表。一个区域由其区域结构描述：

```
struct zone {
    int count; /* Number of elements used now */
    vm_offset_t free_elements;
    decl_lck_mtx_data(,lock); /* zone lock */
    lck_mtx_ext_t lock_ext; /* placeholder for indirect mutex */
    lock_attr_t lock_attr; /* zone lock attribute */
    lck_grp_t lock_grp; /* zone lock group */
    lck_grp_attr_t lock_grp_attr; /* zone lock group attribute */
    vm_size_t cur_size; /* current memory utilization */
    vm_size_t max_size; /* how large can this zone grow */
    vm_size_t elem_size; /* size of an element */
    vm_size_t alloc_size; /* size used for more memory */
    uint64_t sum_count; /* count of allocs (life of zone) */
    unsigned int
    // boolean_t / executable : 1,
    // boolean_t / collectable : 1,
    // boolean_t / expandable : 1,
    // boolean_t / allows_foreign : 1,
    // boolean_t / doing_alloc : 1,
    // boolean_t / waiting : 1,
    // boolean_t / async_pending : 1,
    // boolean_t / dying_gc : 1,
    // boolean_t / memory : 1;
    int index; /* index into zone_info arrays for this zone */
    struct zone * next_zone; /* Link for all-zones list */
    call_entry_data_t call_async_alloc; /* callout for asynchronous alloc */
    const char *zone_name; /* a name for the zone */
};
```

所有区域都保存在一个单链表中，通过next_zone指针连接到下一个元素。一个区域会跟踪当前分配的元素数量和当前分配的内存量。它不会跟踪属于某个区域的页面的地址。除此之外，许多字段包含区域的配置：元素的大小、区域的最大大小以及区域

