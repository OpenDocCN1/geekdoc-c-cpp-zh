
### 图 13.28（续）

```
21.		printf("Enter A(dd), R(emove), D(isplay), or Q(uit) > ");
22.		scanf(" %c", &choice);
23.		switch (toupper(choice)) {
24.		case 'A':
25.			printf("Enter passenger data> ");
26.			scan_passenger(&next_pass);
27.			add_to_q(&pass_q, next_pass);
28.			break;
29.
30.		case 'R':
31.			if (pass_q.size > 0) {
32.				fst_pass = remove_from_q(&pass_q);
33.				printf("Passenger removed from queue: \n");
34.				print_passenger(fst_pass);
35.			} else {
36.				printf("Queue empty - no one to delete\n");
37.			}
38.			break;
39.
40.		case 'D':
41.			if (pass_q.size > 0)
42				display_q(pass_q);
43.			else
44				printf("Queue is empty\n");
45.			break;
46.
47.		case 'Q':
48.			printf("Leaving passenger queue program with %d \n",
49.				pass_q.size);
50.			printf("passengers in the queue\n");
51.			break;
52.
53.		default:
54.			printf("Invalid choice -- try again\n");
55.		}
56.	} while (toupper(choice) != 'Q');
57.	return (0);
58.
59.	}
```

图 13.29 显示了函数 add_to_q 和 remove_from_q。因为队列元素总是在队列末尾添加，add_to_q 主要使用指针 rearp。只有在队列之前为空时，向队列添加元素才会影响指针 frontp。另一方面，元素总是从队列前端移除，因此 remove_from_q 仅处理指针 frontp，除非被移除的元素是仅剩的一个。由于队列节点是动态分配的，当不再需要时，我们必须显式释放其内存。函数 remove_from_q 在将新值放入 frontp 之前，将 frontp 指针的副本保存在变量 to_free 中。然后它使用 to_free 释放被移除节点所分配的空间。图 13.30 显示将乘客 Carson 添加到已包含乘客 Brown 和 Watson 的队列中。“After”图显示了颜色变化。图 13.31 显示从队列中移除乘客 Brown。

### 图 13.29 函数 add_to_q 和 remove_from_q

```
1. /*
2.  * Adds ele at the end of queue accessed through qp
3.  * Pre: queue is not empty
4.  */
5. void
6. add_to_q(queue_t
7.       *qp, /* input/output - queue */
8.       queue_element_t ele) /* input - element to add */
9. {
10.   if (qp->size == 0) { /* adds to empty queue */
11.     qp->rearp = (queue_node_t *)malloc(sizeof(queue_node_t));
12.     qp->frontp = qp->rearp;
13.   } else { /* adds to nonempty queue */
14.     qp->rearp->restp =
15.        (queue_node_t *)malloc(sizeof(queue_node_t));
16.     qp->rearp = qp->rearp->restp;
17.   }
18.   qp->rearp->element = ele; /* defines newly added node */
19.   qp->rearp->restp = NULL;
20.   ++(qp->size);
21. }
22.
23. /*
24.  * Removes and frees first node of queue, returning value stored there.
25.  * Pre: queue is not empty
26.  */
27. queue_element_t
28. remove_from_q(queue_t *qp) /* input/output - queue */ (continued)
```

### 图 13.29（续）

```
{
    queue_node_t *to_free;    /* pointer to node removed */
    queue_element_t ans;      /* initial queue value which is to */
                            /* be returned                     */
    to_free = qp->frontp;     /* saves pointer to node being deleted */
    ans = to_free->element;   /* retrieves value to return       */
    qp->frontp = to_free->restp; /* deletes first node           */
    free(to_free);            /* deallocates space               */
    --(qp->size);

    if (qp->size == 0)        /* queue's ONLY node was deleted   */
        qp->rearp = NULL;

    return (ans);
}
```

### 图 13.30

向队列添加一名乘客

![](img/944e01ebbdc28f505e9d5f582696b394_755_0.png)

### 图 13.31 从队列移除一名乘客

![](img/944e01ebbdc28f505e9d5f582696b394_756_0.png)

## 第 13.6 节练习

### 自查

- 1. 如图 13.31 所示，以下代码段对最终队列 q 有什么影响？绘制结果。

```
queue_element_t one_pass = {"Johnson", 'E', 5};
...
```

```
q.rearp->restp =
    (queue_node_t *)malloc(sizeof (queue_node_t));
q.rearp = q.rearp->restp;
q.rearp->element = one_pass;
q.rearp->restp = NULL;
++(q.size);
```

- 2. 绘制执行以下操作后得到的队列
- one = remove_from_q(&pass_q);
- 如果 pass_q 为

![](img/944e01ebbdc28f505e9d5f582696b394_757_0.png)

## 13.7 有序列表

**有序列表** 是一种数据结构，其中每个元素的位置由其关键字分量决定；关键字的值构成递增或递减序列

在队列和栈中，节点插入列表的时间决定了节点在列表中的位置。**有序列表** 中节点的数据包括一个 *关键字* 分量，用于标识结构（例如，ID 号）。有序列表是一种列表，其中每个节点的位置由其关键字分量的值决定，因此当我们沿列表向下移动时，关键字的值构成递增或递减序列。

维护有序列表是一个链表特别有用的问题，因为可以轻松插入和删除节点而不打乱整个列表。如你所料，我们可以使用有序列表来维护整数、实数或航空乘客列表。我们可以修改图 13.28 中的菜单驱动程序，以维护乘客的有序列表，而不是将乘客放入队列。通过使用乘客姓名作为关键字分量，我们可以保持列表按字母顺序排列。

使用有序列表的一个优点是，我们可以从列表中删除 *任意* 乘客，而在队列中只能移除前端的乘客。此外，我们可以轻松按关键字字段顺序显示有序列表中的乘客。本章末尾的编程项目 1 要求你修改菜单驱动程序，以使用乘客数据的有序列表。接下来我们解决一个更简单的问题。

## 案例研究 维护整数的有序列表

### 问题

为了说明有序列表的一些常见操作，我们将编写一个程序，通过重复插入构建整数值的有序列表，然后显示列表的大小和列表中的值。程序的下一部分按请求删除值，并在每次删除后重新显示列表。

### 分析

有序列表的表示应包含一个用于表示列表大小的分量，以便在需要大小时无需遍历所有节点来计数。让我们先画出几个有序列表，然后再指定我们的数据需求。

非空有序列表如下

![](img/944e01ebbdc28f505e9d5f582696b394_758_0.png)

空有序列表如下

![](img/944e01ebbdc28f505e9d5f582696b394_758_1.png)

### 数据需求

### 结构类型

```
ordered_list_t
components:
headp             /* pointer to first of a linked list
                   of nodes                             */
size              /* number of nodes currently in list  */

list_node_t
components:
key               /* integer used to determine node order */
restp             /* pointer to rest of linked list     */
```

### 问题常量

SENT -999 /* sentinel value */

### 问题输入

int next_key /* each record key */

### 问题输出

ordered_list_t my_list /* the ordered list */

### 设计

### 算法

- 1. 创建一个空的有序列表。
- 2. 对每个非哨兵输入键
- 3. 将键插入有序列表。
- 4. 显示有序列表及其大小。
- 5. 对每个非哨兵输入键
- 6. 删除由键标记的节点。
- 7. 如果删除成功
- 8. 显示有序列表及其大小。
- 否则
- 9. 显示错误消息。

### 实现

类型定义和 main 函数如图 13.32 所示。算法步骤 1 通过在声明时初始化有序列表变量来完成。步骤 2 和 5 使用典型的哨兵控制 for 循环。步骤 6 和 7 合并，因为我们可以设计函数 delete，以返回一个标志作为函数值，指示其删除节点尝试是否成功。

### 函数 INSERT、DELETE 和 PRINT LIST

函数 insert 与我们的 add_to_queue 函数类似，因为有序列表结构的大小和指针分量都需要修改。但是，函数 insert 与我们的队列函数不同，因为我们必须首先在链表节点中搜索插入的正确位置。如果使用递归方法，找到正确的插入位置相当容易概念化。我们在辅助函数 insert_in_order 的设计中使用递归，该函数处理元素插入的链表方面。然后，函数 insert 可以简单地递增列表大小，并使用对 insert_in_order 的调用所得值更新列表头指针的值。
