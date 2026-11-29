
true，我们沿着线索回溯到祖先节点并打印该祖先节点的数据。这样我们继续向上移动，直到发现右线索为 false，然后再次通过移动到右子节点并检查其左子树来继续。

在遵循这些步骤时，我们有时可能会到达头节点，这时就是停止过程的时候。以下语句即实现了这一点：

```c
if (p == root)
    break;
```

## 图

目前为止我们看到的唯一非线性数据结构是树。事实上，树是一种特殊的图。图是具有广泛实际应用的数据结构，例如电路分析、最短路径查找、统计分析等。要理解和使用图数据结构，首先必须熟悉与图相关的定义和术语。这些将在下面讨论。

### 定义和术语

图由两个集合 v 和 e 组成，其中 v 是一个有限非空的顶点集，e 是顶点对的集合。顶点对称为边。图可分为两种类型：无向图和有向图。

在无向图中，表示任意边的顶点对是无序的。因此，顶点对 (v1, v2) 和 (v2, v1) 表示同一条边。

在有向图中，每条边由有向对 <v1, v2> 表示。v1 是边的尾，v2 是边的头。因此 <v2, v1> 和 <v1, v2> 表示两条不同的边。有向图也称为有向图（Digraph）。在图 5.22 中，图 G1 是无向图，而图 G2 是有向图。

![](img/6577173eed0a4e69b21775a979fdd704_181_0.png)

图 5.22

请注意，有向图的边是从尾指向头绘制的带箭头的线。

### 邻接顶点与关联边

在无向图中，如果 (v1, v2) 是边集中的一条边，则顶点 v1 和 v2 被称为邻接，且边 (v1, v2) 关联于顶点 v1 和 v2。G1 中的顶点 2 与顶点 1、3 和 4 邻接。G1 中关联于顶点 3 的边为 (1, 3)、(2, 3) 和 (4, 3)。

如果 <v1, v2> 是一条有向边，则顶点 v1 被认为邻接于 v2，而 v2 从 v1 邻接。边 <v1, v2> 关联于 v1 和 v2。在 G2 中，关联于顶点 2 的边为 <1, 2>、<2, 1> 和 <2, 3>。

### 图的表示

图最常用的表示方法是邻接矩阵和邻接表。图 G 的邻接矩阵是一个大小为 n x n 的二维数组（其中 n 是图中的顶点数），其属性为：如果边 (vi, vj) 在边集中，则 a[i][j] = 1；如果不存在这样的边，则 a[i][j] = 0。图 G1 和 G2 的邻接矩阵如下所示。

| | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| 1 | 0 | 1 | 1 | 1 |
| 2 | 1 | 0 | 1 | 1 |
| 3 | 1 | 1 | 0 | 1 |
| 4 | 1 | 1 | 1 | 0 |

| | 1 | 2 | 3 |
|---|---|---|---|
| 1 | 0 | 1 | 0 |
| 2 | 1 | 0 | 1 |
| 3 | 0 | 0 | 0 |

从上面可以看出，无向图的邻接矩阵是对称的。有向图的邻接矩阵不一定是对称的。使用邻接矩阵表示图所需的空间是 n^2 个位置。在无向图的情况下，通过仅存储矩阵的上三角或下三角，可以节省大约一半的空间。

### 邻接表

在这种表示中，邻接矩阵的 n 行被表示为 n 个链表。图中的每个顶点都有一个链表。链表 i 中的节点表示与顶点 i 邻接的顶点。每个链表都有一个头节点。头节点是顺序排列的，从而可以轻松随机访问任何特定顶点的邻接表。图 G1 和 G2 的邻接表如下所示。

![](img/6577173eed0a4e69b21775a979fdd704_182_0.png)

图 5.23

给定二叉树的根节点，最常见的操作之一是按某种顺序访问树的每个节点。同样，给定有向图或无向图中的一个顶点，我们可能希望访问图中从该顶点可达的所有顶点。这可以通过两种方式完成——使用深度优先搜索和广度优先搜索算法。

### 深度优先搜索

无向图的深度优先搜索过程如下。首先访问起始顶点 v。接下来，选择一个与 v 邻接的未访问顶点 w，并从 w 发起深度优先搜索。当到达一个顶点 u，使得其所有邻接顶点都已被访问时，我们回溯到最后一个被访问的、具有未访问邻接顶点 w 的顶点，并从 w 发起深度优先搜索。当从任何已访问顶点都无法到达未访问顶点时，搜索终止。该过程最好用递归描述，并在下面给出的程序中实现。

```c
/* Program 69 */
#define TRUE 1
#define FALSE 0
#define MAX 8
#include "alloc.h"
#include "stdio.h"

int visited[MAX];
int q[8];

struct node
{
   int data;
   struct node *next;
};

struct node *newnode;
main()
{
   struct node *arr[MAX];
   struct node *getnode_write(int val);
   struct node *v1, *v2, *v3, *v4, *v5, *v6, *v7, *v8;

   clrscr();

   v1 = getnode_write(2);
   arr[0] = v1;
   v1->next = v2 = getnode_write(3);
   v2->next = NULL;

   v1 = getnode_write(1);
   arr[1] = v1;
   v1->next = v2 = getnode_write(4);
   v2->next = v3 = getnode_write(5);
   v3->next = NULL;

   v1 = getnode_write(1);
   arr[2] = v1;
   v1->next = v2 = getnode_write(6);
   v2->next = v3 = getnode_write(7);
   v3->next = NULL;

   v1 = getnode_write(2);
   arr[3] = v1;
   v1->next = v2 = getnode_write(8);
   v2->next = NULL;

   v1 = getnode_write(2);
   arr[4] = v1;
   v1->next = v2 = getnode_write(8);
   v2->next = NULL;

   v1 = getnode_write(3);
   arr[5] = v1;
   v1->next = v2 = getnode_write(8);
   v2->next = NULL;

   v1 = getnode_write(3);
   arr[6] = v1;
   v1->next = v2 = getnode_write(8);
   v2->next = NULL;

   v1 = getnode_write(4);
   arr[7] = v1;
   v1->next = v2 = getnode_write(5);
   v2->next = v3 = getnode_write(6);
   v3->next = v4 = getnode_write(7);
   v4->next = NULL;

   clrscr();
   dfs(1, arr, 8);
   getch();
}

dfs(int v, struct node **p, int n)
{
    struct node *q;
    visited[v - 1] = TRUE;

    printf(" %d", v);

    q = *(p + v - 1);

    while (q != NULL)
    {
        if (visited[q->data - 1] == FALSE)
            dfs(q->data, p, n);
        else
            q = q->next;
    }
}

struct node *getnode_write(int val)
{
    newnode = (struct node *)malloc(sizeof(struct node));
    newnode->data = val;
    return newnode;
}
```

图 5.24 (a) 中的图 G 由图 5.24 (b) 所示的邻接表表示。如果从顶点 v1 发起深度优先搜索，则 G 的顶点按以下顺序被访问：v1, v2, v4, v8, v5, v6, v3, v7。

![](img/6577173eed0a4e69b21775a979fdd704_184_0.png)

### 广度优先搜索

从顶点 v 开始并将其标记为已访问，广度优先搜索与深度优先搜索的不同之处在于，接下来会访问所有与 v 邻接的未访问顶点。然后访问与这些顶点邻接的未访问顶点，以此类推。从图 5.24 的顶点 v1 开始的广度优先搜索将首先访问 v1，然后访问 v2 和 v3。接下来将访问顶点 v4、v5、v6 和 v7，最后访问 v8。下面的程序实现了该算法。

```c
/* Program 70 */
#define TRUE 1
#define FALSE 0
#define MAX 8
#include "alloc.h"
#include "stdio.h"
int visited[MAX];
int q[8];
int front, rear;
struct node
{
    int data;
    struct node *next;
};
struct node *newnode;
main()
{
    struct node *arr[MAX];
    struct node *getnode_write(int val);
    struct node *v1, *v2, *v3, *v4, *v5, *v6, *v7, *v8;
    clrscr();
    v1 = getnode_write(2);
    arr[0] = v1;
    v1->next = v2 = getnode_write(3);
    v2->next = NULL;

    v1 = getnode_write(1);
    arr[1] = v1;
    v1->next = v2 = getnode_write(4);
    v2->next = v3 = getnode_write(5);
    v3->next = NULL;

    v1 = getnode_write(1);
    arr[2] = v1;
    v1->next = v2 = getnode_write(6);
    v2->next = v3 = getnode_write(7);
    v3->next = NULL;

    v1 = getnode_write(2);
    arr[3] = v1;
    v1->next = v2 = getnode_write(8);
    v2->next = NULL;

    v1 = getnode_write(2);
    arr[4] = v1;
    v1->next = v2 = getnode_write(8);
    v2->next = NULL;

    v1 = getnode_write(3);
    arr[5] = v1;
    v1->next = v2 = getnode_write(8);
    v2->next = NULL;

    v1 = getnode_write(3);
    arr[6] = v1;
    v1->next = v2 = getnode_write(8);
    v2->next = NULL;

    v1 = getnode_write(4);
    arr[7] = v1;
```
