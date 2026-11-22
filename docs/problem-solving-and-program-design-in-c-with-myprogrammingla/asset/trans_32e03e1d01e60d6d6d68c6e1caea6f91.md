

## 图 13.36 使用递归辅助函数的 delete 函数

```
/*
 * Deletes first node containing the target key from an ordered list.
 * Returns 1 if target found and deleted, 0 otherwise.
 */
int
delete(ordered_list_t *listp, /* input/output - ordered list */
       int target) /* input - key of node to delete */
{
   int is_deleted;

   listp->headp = delete_ordered_node(listp->headp, target,
                                      &is_deleted);

   if (is_deleted)
      --(listp->size);

   return (is_deleted);
}
```

### delete_ordered_node 的算法

- 1. 如果 listp 为 NULL
  - 2. 将 is_deleted 输出参数设置为 0。/* 简单情况 1 */
  - 3. 将 ansp 设置为 NULL。
- 否则如果第一个节点包含目标 /* 简单情况 2 */
  - 4. 将 is_deleted 输出参数设置为 1。
  - 5. 将 listp 复制到 to_free。
  - 6. 将 ansp 设置为第一个节点的 rest 指针。
  - 7. 释放 to_free 访问的内存块。
- 否则如果第一个节点中的键 > 目标键 /* 简单情况 3 */
  - 8. 将 is_deleted 输出参数设置为 0。
  - 9. 将 listp 复制到 ansp。
- 否则 /* 递归步骤 */
  - 10. 将 listp 复制到 ansp。
  - 11. 使用递归调用从列表的其余部分删除目标，并将结果存储在第一个节点的 rest 指针中。
- 12. 返回 ansp。

图 13.37 展示了该算法的一个实现。我们将 print_list 函数作为练习留给你完成。

## 图 13.37 递归辅助函数 delete_ordered_node

```
/*
 * If possible, deletes node containing target key from list whose first
 * node is pointed to by listp, returning pointer to modified list and
 * freeing deleted node. Sets output parameter flag to indicate whether or
 * not deletion occurred.
 */
list_node_t *
delete_ordered_node(list_node_t *listp,
                    /* input/output - list to modify */
                   int target,
                   /* input - key of node to delete */
                   int *is_deletedp)
/* output - flag indicating
   whether or not target node
   found and deleted */
{
   list_node_t *to_free, *ansp;

   /* if list is empty - can't find target node  - simple case 1 */
   if (listp == NULL) {
      *is_deletedp = 0;
      ansp = NULL;
   }

   /* if first node is the target, delete it  - simple case 2 */
   else if (listp->key == target) {
      *is_deletedp = 1;
      to_free = listp;
      ansp = listp->restp;
      free(to_free);
   }

   /* if past the target value, give up  - simple case 3 */
   else if (listp->key > target) {
      *is_deletedp = 0;
      ansp = listp;
   }

   /* in case target node is farther down the list,  - recursive step
      have recursive call modify rest of list and then return list */
   else {
      ansp = listp;
      ansp->restp = delete_ordered_node(listp->restp, target,
                                       is_deletedp);
   }

   return (ansp);
}
```

## 第 13.7 节练习

### 自查

- 1. 比较对 `delete_ordered_node` 的原始调用（来自函数 `delete`）`listp->headp = delete_ordered_node(listp->headp, target, &is_deleted);` 与对同一函数的递归调用 `ansp->restp = delete_ordered_node(listp->restp, target, &is_deletedp);` 为什么一个调用对第三个参数应用取地址运算符，而另一个不应用？

- 2. 修改辅助函数 `insert_in_order`，使其不会插入重复键。使用输出参数来指示插入的成功或失败。

### 编程

- 1. 编写图 13.32 中程序调用的 `print_list` 函数。

- 2. 编写一个函数 `retrieve_node`，返回指向包含特定键的节点的指针。该函数应接受单个 `ordered_list_t` 输入参数。如果未找到所需节点，`retrieve_node` 应返回 `NULL` 指针。

## 13.8 二叉树

- **根节点**：二叉树中的第一个节点
- **叶节点**：没有后继节点的二叉树节点
- **左子树**：由根节点的左指针指向的树的部分
- **右子树**：由根节点的右指针指向的树的部分

我们可以将链式数据结构的概念扩展到包含具有多个指针字段的节点的结构中。其中一种结构是二叉树（或树），其节点包含两个指针字段。因为一个或两个指针可以具有 NULL 值，二叉树中的每个节点可以有 0、1 或 2 个后继节点。

## 图 13.38 二叉树

![](img/944e01ebbdc28f505e9d5f582696b394_770_0.png)

是 FOX；包含 DOG 的节点是根为 DOG 的树的左子树的根；包含 CAT 的节点是根为 DOG 的树的左子树的根；包含 CAT 的节点是叶节点，因为它的两个子树都是空树。

二叉树类似于家谱，其成员之间的关系使用与家谱相同的术语来描述。在图 13.38 中，包含 HEN 的节点是包含 HAT 和 HOG 的节点的父节点。同样，包含 HAT 和 HOG 的节点是兄弟节点，因为它们都是同一父节点的子节点。树的根是树中所有其他节点的祖先，而它们反过来是根节点的后代。

为简单起见，我们没有在图 13.38 中显示指针字段。请注意，每个节点都有两个指针字段，并且 (b) 中包含整数 45 和 42 的节点的存储方式如下。

![](img/944e01ebbdc28f505e9d5f582696b394_770_1.png)

### 二叉搜索树

在本节的其余部分，我们将关注一种特殊的二叉树，称为二叉搜索树——一种以这种方式存储数据的树结构，以便可以非常高效地检索数据。存储在二叉搜索树中的每个项目都有一个唯一的键。

二叉搜索树要么为空，要么具有这样的属性：其根中的项目的键大于其左子树中每个项目的键，且小于其右子树中每个项目的键。此外，其左子树和右子树必须也是二叉搜索树。

图 13.38 中的树是二叉搜索树的示例；每个节点都有一个作为其键的单个数据字段。对于树 (a)，每个节点中存储的字符串在字母顺序上大于其左子树中所有字符串，且在字母顺序上小于其右子树中所有字符串。对于树 (b)，每个节点中存储的数字大于其左子树中所有数字，且小于其右子树中所有数字。请注意，这对于二叉搜索树中的每个节点都必须成立，而不仅仅是根节点。例如，数字 40 必须小于其右子树中存储的两个数字（45、42）。

### 搜索二叉搜索树

接下来，我们解释如何在二叉搜索树中搜索一个项目。要查找特定项目（例如 e1），我们将 e1 的键与根项目的键进行比较。如果 e1 的键较小，我们知道 e1 只能在左子树中，因此我们搜索它。如果 e1 的键较大，我们搜索根的右子树。我们现在用伪代码编写这个递归算法；前两个情况是简单情况。

### 搜索二叉搜索树的算法

- 1. 如果树为空
  - 2. 目标键不在树中。
- 否则如果目标键在根项目中
  - 3. 目标键在根项目中找到。
- 否则如果目标键小于根的键
  - 4. 搜索左子树。
- 否则
  - 搜索右子树。

图 13.39 跟踪在包含整数键的二叉搜索树中搜索 42 的过程。标记为 Root 的指针指示每个步骤中正在将其键与 42 进行比较的根节点。彩色箭头显示搜索路径。搜索从顶部（节点 35）向下进行，直到包含 42 的节点。

### 构建二叉搜索树

在我们能从二叉搜索树中检索项目之前，当然必须先构建树。此过程要求我们扫描一组无特定顺序的数据项，并逐个插入每一项，确保扩展后的树是二叉搜索树。二叉搜索树从根节点向下构建，因此我们必须将第一个数据项存储在根节点中。要存储每个后续数据项，我们必须找到适合作为其父节点的节点，将新节点附加到父节点，然后将该数据项存储在新节点中。

在插入项目时，我们必须搜索现有树以查找该项目的键或定位其父节点。如果我们的搜索成功，该项目的键已经在

