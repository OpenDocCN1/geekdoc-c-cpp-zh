

- (15) 为了以下算法的正确性，池必须至少能容纳一个向上取整的块。
- (16) 最后一个内存块不链接到下一个块，因此被排除。
- (17) 池中块的总数从一开始计数，以考虑最后一个块。
- (18) 空闲块指针从空闲列表的头部开始。
- (19) 循环将所有空闲块链接成一个单链表，直到提供的缓冲区存储的末尾。
- (20) 下一个链接指向空闲块，该块大小是空闲块大小 nblocks 的整数倍，在第 13 步中计算。
- (21) 最后一个链接显式指向 NULL。
- (22,23) 最初，池中所有块都是空闲的。
- (24) 原始池缓冲区指针存储在 me->start 中。
- (25) 指向最后一个块的指针存储在 me->end 中。

## 7.9.2 从池中获取内存块

清单 7.29 中所示的 QMPool_get() 函数实现非常直接。该函数返回指向新内存块的指针，如果池用完了块则返回 NULL。这意味着当您直接将 QMPool 用作通用内存管理器时，必须在代码中使用之前验证 QMPool_get() 返回的指针。但是，请注意，当 QF 内部将 QMPool 用作事件池时，框架会断言指针有效（参见第 7.5.2 节中的清单 7.12(3)）。QF 认为事件池中事件用完是一个错误。

```
Listing 7.29 Obtaining a block from a pool with QMPool_get()
(file <qp>\qp\qf\source\qmp_get.c)

void *QMPool_get(QMPool *me) {
QFreeBlock *fb;
QF_INT_LOCK_KEY_
QF_INT_LOCK_();
fb = (QFreeBlock *)me->free;          /* get a free block or NULL */
if (fb != (QFreeBlock *)0) {          /* free block available? */
    me->free = fb->next;              /* adjust list head to the next free block */
    --me->nFree;                      /* one less free block */
    if (me->nMin > me->nFree) {       /* remember the minimum so far */
        me->nMin = me->nFree;
    }
}
QF_INT_UNLOCK();                      /* return the block or NULL pointer to the caller */
return fb;
```

## 7.9.3 将内存块回收回池中

清单 7.30 显示了用于将块回收回池中的 QMPool_put() 函数。此实现中最有趣的方面是前置条件。标记 (1) 处的断言确保回收的块指针位于池管理的内存缓冲区范围内（参见图 7.10）。断言 2 检查空闲块数量小于块总数（新块即将插入池中）。

> 注意
> 
> C 标准仅在比较的指针指向同一数组时才保证有意义的指针比较，例如清单 7.30 中的前置条件 (1)。严格来说，只有当指针 'b' 确实在范围内时才是这种情况。当指针 'b' 超出范围时，比较可能没有意义，理论上前置条件可能无法捕获被回收到池中的外来块。

```
Listing 7.30 Recycling a block back to the pool with QMPool_put()
(file <qp>\qpc\qf\source\qmp_put.c)

void QMPool_put(QMPool *me, void *b) {
    QF_INT_LOCK_KEY_
(1)    Q_REQUIRE((me->start <= b) && (b < me->end))    /* must be in range */
(2)    && (me->nFree < me->nTot));    /* # free blocks must be < total */
    QF_INT_UNLOCK();
    ((QFreeBlock *)b)->next = (QFreeBlock *)me->free;    /* link into free list */
    me->free = b;            /* set as new head of the free list */
    ++me->nFree;              /* one more free block in this pool */
    QF_INT_UNLOCK();
}
```

## 7.10 原生 QF 优先级集

原生 QF 优先级集通常用于表示最多 64 个元素（编号 1..64）的集合。例如，您可以使用这样的集合来表示 GPS 卫星组（编号 1..32）或任何其他元素。该集合提供插入、删除和测试元素以及确定集合中最大编号元素的确定性且高效的操作。后一种操作对于快速找出准备运行的最高优先级活动对象非常有帮助，我将其用于协作式“香草”内核中（参见下一节 7.11）以及抢占式运行至完成 QP 内核中（参见第 10 章）。QF 优先级集实现改编自 [Bal Sathe 88 and Labrosse 02] 中描述的算法。清单 7.31 显示了 QPSet64 数据结构的声明。

```
Listing 7.31 QPSet64 structure
typedef struct QPSet64tag {
    uint8_t bytes;    /* condensed representation of the priority set */
    uint8_t bits[8];  /* bitmasks representing elements in the set */
} QPSet64;
```

![](img/7492738fd56bd2632c3f3134e0cf0873_410_0.png)

图 7.11: QPSet64.bits[] 与 QPSet64.bytes 之间的依赖关系。

图 7.11 以图形方式总结了 QPSet64 数据成员的语义。数组 QPSet64.bits[8] 的位与集合元素的对应关系如下：

```
QPSet64.bits[0] represent elements 1..8
QPSet64.bits[1] represent elements 9..16
...
QPSet64.bits[7] represent elements 57..64
```

此外，为了加快对位掩码的访问，位掩码的冗余摘要存储在成员 QPSet64.bytes 中，位的语义如下：

```
bit 0 in QPSet64.bytes is 1 when any bit in QPSet64.bits[0] is 1
bit 1 in QPSet64.bytes is 1 when any bit in QPSet64.bits[1] is 1
...
bit 7 in QPSet64.bytes is 1 when any bit in QPSet64.bits[7] is 1
```

使用这种数据表示，集合上的所有操作都快速且确定性，这意味着无论集合中有多少个元素，操作始终执行相同数量的 CPU 周期。所有 QPSet64 操作都作为宏实现为“内联”，以避免函数调用的开销。

例如，确定集合是否非空非常简单：

```
#define QPSet64_notEmpty(me_) ((me_)->bytes != (uint8_t)0)
```

此外，查找集合中的最大元素是确定性的，如下所示：

```
#define QPSet64_findMax(me_, n_) do { \
    (n_) = (uint8_t) (QP_log2Lkup[(me_)->bytes] - 1); \
    (n_) = (uint8_t) (((n_) << 3) + QP_log2Lkup[(me_)->bits[n_]]); \
} while(0)
```

QPSet64_findMax() 宏假设集合 'me_' 非空。它将集合中最大元素的编号赋给参数 'n_'。该算法使用二进制对数查找表两次（参见图 7.6）：第一次在 QPSet64.bytes 位掩码中查找最大的 1 位，第二次在 QPSet64.bits[n_] 位掩码中查找以确定位掩码中的最大 1 位。最大的集合元素是查找返回的位编号（1..8 范围内的数字）加上索引乘以 8 的组合，以考虑 bits[] 数组中的字节位置。

将元素 'n_' 插入集合 'me_' 的实现如下：

```
#define QPSet64_insert(me_, n_) do { \
(me_)->bits[QP_div8Lkup[n_]] |= QP_pwr2Lkup[n_]; \
(me_)->bytes |= QP_pwr2Lkup[QP_div8Lkup[n_] + 1]; \
} while(0)
```

最后，这是从集合 'me_' 中删除元素 'n_' 的宏：

```
#define QPSet64_remove(me_, n_) do { \
(me_)->bits[QP_div8Lkup[n_]] &= QP_invPwr2Lkup[n_]; \
if ((me_)->bits[QP_div8Lkup[n_]] == (uint8_t)0) { \
(me_)->bytes &= QP_invPwr2Lkup[QP_div8Lkup[n_] + 1]; \
} \
} while(0)
```

## 7.11 原生协作式“香草”内核

QF 包含一个简单的协作式“香草”内核，其工作原理如我在第 6 章第 6.3.7 节中所述。“香草”内核实现在两个文件中：位于 <qp>/qp/include\ 目录中的 qvanilla.h 头文件和位于 <qp>/qp/qf\source\ 目录中的 qvanilla.c 源文件。

“香草”内核通过在无限循环中不断轮询所有活动对象的事件队列来运行。内核始终选择准备运行的最高优先级活动对象，即具有非空事件队列的最高优先级活动对象（参见第 6 章中的图 6.8）。调度程序在名为 QF_readySet_ 的优先级集中维护应用程序中所有事件队列的全局状态。如图 7.12 所示，QF_readySet_ 表示系统中所有非空事件队列的“就绪集”。例如，元素编号 'p' 存在于就绪集中，当且仅当优先级为 'p' 的活动对象的事件队列非空。使用这种表示，将事件发布到优先级为 'p' 的空队列会将元素编号 'p' 插入到 QF_readySet_ 集合中。相反，从优先级为 'q' 的队列中检索最后一个事件会从就绪集 QF_readySet_ 中删除元素编号 'q'。

