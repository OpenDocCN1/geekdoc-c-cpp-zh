

```
}
int main()
{
    treePtr root = NULL;
    int A[] = { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };
    root = CompleteBinaryTree(A, 0, 10);
    return 0;
}
```

### 复杂度分析：时间复杂度：O(n)，空间复杂度：O(n)

这是创建完全二叉树的高效算法。

## 前序遍历

遍历是访问树中每个节点的过程。在前序遍历中，先访问/遍历父节点，然后是左子节点和右子节点。前序遍历是一种深度优先遍历。

![](img/d30fe075b79bcfb1f5ef7440f98517d8_349_0.png)

**解法：** 前序遍历使用递归实现。在每个节点，先打印其存储的值，然后打印左子节点和右子节点的值。在每个节点，先打印其值，然后调用 printTree() 函数分别处理其左子节点和右子节点，以打印左右子树。

### 示例 10.2：

```
1. void printPreorder (treePtr root) /* pre order */
2. {
3. if(root)
4. {
5. printf("%d ", root->value);
6. printPreorder (root->lChild);
7. printPreorder (root->rChild);
8. }
9. }
```

### 输出：

6 4 2 1 3 5 8 7 9 10

### 复杂度分析：时间复杂度：O(n)，空间复杂度：O(n)

注意：当存在遍历所有节点的算法时，其复杂度不能低于 O(n)。当树的大部分未被遍历时，复杂度会降低。

## 后序遍历

在后序遍历中，先访问/遍历左子节点，然后是右子节点，最后是父节点

后序遍历是一种深度优先遍历。

![](img/d30fe075b79bcfb1f5ef7440f98517d8_351_0.png)

解法：在后序遍历中，先遍历左子节点，然后遍历右子节点，最后将当前节点的值打印到屏幕上。

### 示例 10.3：

```
1. void printPostorder(treePtr root) /* post order */
2. {
3.     if(root)
4.     {
5.         printPostorder (root->lChild);
6.         printPostorder (root->rChild);
7.         printf("%d ", root->value);
8.     }
9. }
```

### 输出：

1 3 2 5 4 7 10 9 8 6

### 复杂度分析：时间复杂度：O(n)，空间复杂度：O(n)

## 中序遍历

在中序遍历中，先访问/遍历左子节点，然后是父节点，最后是右子节点

中序遍历是一种深度优先遍历。BST 的中序遍历输出是一个有序列表。

**解法：** 中序遍历，先遍历左子节点的值，然后将节点的值打印到屏幕上，最后遍历右子节点的值。

![](img/d30fe075b79bcfb1f5ef7440f98517d8_352_0.png)

### 示例 10.4：

```
void printInorder (treePtr root) /* in order */
{
    if(root)
    {
        printInorder (root->lChild);
        printf("%d ", root->value);
        printInorder (root->rChild);
    }
}
```

### 输出：

1 2 3 4 5 6 7 8 9 10

### 复杂度分析：时间复杂度：**O(n)**，空间复杂度：**O(n)**

注意：前序遍历、后序遍历和中序遍历适用于所有二叉树。它们可以用于遍历任何类型的二叉树。

## 层序遍历 / 广度优先遍历

编写 C 代码实现树的层序遍历，使得深度为 k 的节点在深度为 k+1 的节点之前打印。

![](img/d30fe075b79bcfb1f5ef7440f98517d8_353_0.png)

解法：树的层序遍历或广度优先遍历使用队列实现。开始时，将根节点指针加入队列。遍历持续进行直到队列为空。遍历树时，先从队列中出队一个元素，打印该节点存储的值，然后将其左子节点和右子节点加入队列。

### 示例 10.5：

```
void printBreadthFirst(treePtr root)
{
    std::queue<treePtr> que;
    treePtr temp;
    que.push(root);
    while(!que.empty())
    {
        temp= que.front();
        que.pop();
10.     printf("%d ", temp->value);
11.     if(temp->lChild)
12.         que.push(temp->lChild);
13.     if(temp->rChild)
14.         que.push(temp->rChild);
15.     }
16. }
```

### 复杂度分析：时间复杂度：O(n)，空间复杂度：O(n)

## 不使用递归/系统栈打印深度优先遍历

解法：树的深度优先遍历通过使用系统栈的递归实现。同样可以使用栈来实现。开始时，将根节点指针加入栈中。遍历整棵树直到栈为空。在每次迭代中，从栈中弹出一个元素，将其值打印到屏幕上。然后将该节点的右子节点和左子节点加入栈中。

### 示例 10.6：

```
1.     void printDepthFirst(treePtr root)
2.     {
3.         std::stack<treePtr> st;
4.         treePtr temp;
5.         st.push(root);
6.         while(!st.empty() )
7.         {
8.             temp=st.top();
9.             st.pop();
10.            printf(" %d ", temp->value);
11.            if(temp->rChild)
12.                st.push(temp->rChild);
13.            if(temp->lChild)
14.                st.push(temp->lChild);
15.        }
16.    }
```

### 复杂度分析：时间复杂度：O(n)，空间复杂度：O(n)

## 树的深度

解法：树的深度通过递归遍历根节点的左子节点和右子节点来计算。在每一层遍历中，计算左子节点的深度和右子节点的深度。在左右子节点中较大的深度加一（即当前节点的深度），并返回该值。

### 示例 10.7：

```
1. int treeDepth(treePtr root)
2. {
3. if(!root)
4. return 0;
5. else
6. {
7. int lDepth=treeDepth(root->lChild);
8. int rDepth=treeDepth(root->rChild);
9. if(lDepth > rDepth)
10. return lDepth+1;
11. else
12. return rDepth+1;
13. }
14. }
```

### 复杂度分析：时间复杂度：O(n)，空间复杂度：O(n)

## 第 N 个前序节点

解法：我们希望打印在前序遍历中位于第 n 个索引的节点。因此，我们保留一个计数器来跟踪索引。当计数器等于索引时，打印该值并返回第 N 个前序索引节点。

### 示例 10.8：

```
1. treePtr NthPreOrder(treePtr root, int index)/\* pre order \*/
2. {
3. static int counter=0;
4. treePtr temp=NULL;
5. if(root)
6. {
7. counter ++;
8. if(counter == index)
9. {
10. printf(" %d ", root->value);
11. return root;
12. }
13. temp=NthPreOrder(root->lChild,index);
14. if(temp)
15. return temp;
16. temp=NthPreOrder(root->rChild,index);
17. if(temp)
18. return temp;
19. }
20. return NULL;
21. }
```

### 复杂度分析：时间复杂度：**O(n)**，空间复杂度：**O(n)**

## 第 N 个后序节点

**解法：** 我们希望打印在后序遍历中位于第 n 个索引的节点。因此，我们保留一个计数器来跟踪索引，但这次，我们会在左子节点和右子节点遍历后递增计数器。当计数器等于索引时，打印该值并返回第 n 个后序节点。

### 示例 10.9

```
1. treePtr NthPostOrder(treePtr root, int index)/* post order */
2. {
3. static int count=0;
4. treePtr temp=NULL;
5. if(root)
6. {
7. temp=NthPostOrder(root->lChild,index);
8. if(temp)
9. return temp;
10. temp=NthPostOrder(root->rChild,index);
11. if(temp)
12. return temp;
13. count++;
14. if(count == index)
15. {
16. printf("%d ", root->value);
17. return root;
18. }
19. }
20. return NULL;
21. }
```

### 复杂度分析：时间复杂度：O(n)，空间复杂度：O(n)

## 第 N 个中序节点

解法：我们希望打印在中序遍历中位于第 n 个索引的节点。因此，我们保留一个计数器来跟踪索引，但这次，我们会在左子节点遍历后、右子节点遍历前递增计数器。当计数器等于索引时，打印该值并返回第 n 个中序索引节点。

### 程序 10.10：

```
1. treePtr NthInOrder(treePtr root, int index)/* in order */
2. {
3. static int count=0;
```

