

4.     treePtr temp=NULL;
5.     if(root)
6.     {
7.         temp=NthInOrder(root->lChild,index);
8.         if(temp)
9.             return temp;
10.        count++;
11.        if(count == index)
12.        {
13.            printf("%d ", root->value);
14.            return root;
15.        }
16.
17.        temp=NthInOrder(root->rChild,index);
18.        if(temp)
19.            return temp;
20.    }
21.    return NULL;
22. }

### 复杂度分析：时间复杂度：O(n)，空间复杂度：O(1)

## 复制树

解决方案：复制树通过在树的遍历的每一层复制输入树的节点来完成。在遍历树节点的每一层，都会创建一个新节点，并将输入树节点的值复制到该节点。左子树被递归复制，然后返回指向新子树的指针，该指针将被赋值给当前新节点的左子节点。右子节点也是如此。最后，树被复制。

## 示例 10.11:

```
1.     treePtr copyTree(treePtr root)
2.     {
3.         treePtr temp;
4.     if(root != NULL)
5.     {
6.         temp=(treePtr)malloc(sizeof(treeNode_t));
7.         if(!temp)
8.         {
9.             return NULL;
10.        temp->value=root->value;
11.        temp->lChild=copyTree(root->lChild);
12.        temp->rChild=copyTree(root->rChild);
13.        return temp;
14.     }
15.     else
16.         return NULL;
17. }
```

### 复杂度分析：时间复杂度：O(n)，空间复杂度：O(n)

## 复制镜像树

解决方案：复制树的镜像图像与复制树的操作相同，但左子节点不再指向由输入树左子节点遍历形成的树，这次左子节点指向由右子节点遍历形成的树。同样，右子节点指向输入树左子节点的遍历。

## 示例 10.12:

```
1. treePtr copyMirrorTree(treePtr root)
2. {
3.     treePtr temp;
4.     if(root != NULL)
5.     {
6.         temp=(treePtr)malloc(sizeof(treeNode_t));
7.         if(!temp)
8.             return NULL;
9.         temp->value=root->value;
10.        temp->lChild=copyMirrorTree(root->rChild);
11.        temp->rChild=copyMirrorTree(root->lChild);
12.        return temp;
13.     }
14.     else
15.         return NULL;
16.     }
```

### 复杂度分析：时间复杂度：O(n)，空间复杂度：O(n)

## 元素个数

解决方案：右子节点的节点数加上左子节点的节点数再加一，即可得到任意树/子树中的节点总数。

## 示例 10.13:

```
1.     int numElement(treePtr root)
2.     {
3.         if(!root)
4.             return 0;
5.         else
6.             return (1 + numElement(root->rChild) +
7.             numElement(root->lChild ));
8.     }
```

### 复杂度分析：时间复杂度：O(n)，空间复杂度：O(n)

## 叶子节点个数

解决方案：如果将右子节点中的叶子节点数与左子节点中的叶子节点数相加，将得到任意树或子树中的叶子节点总数。

## 示例 10.14:

```
1.     int numLeafs(treePtr root)
2.     {
3.         if(!root)
4.             return 0;
5.         if( !root->lChild && !root->rChild )
6.             return 1;
7.         else
8.             return (numLeafs(root->rChild) + numLeafs(root->lChild);
9.         }
```

### 复杂度分析：时间复杂度：O(n)，空间复杂度：O(n)

## 打印镜像

解决方案：打印镜像树非常简单，只需先打印右子节点而非先打印左子节点，这样打印出的树即为输入树镜像的前序遍历。

## 示例 10.15:

```
1.         void printMirror(treePtr root) /* pre order */
2.         {
3.             if(root != NULL)
4.             {
5.                 printf(" %d ", root->value);
6.                 printMirror(root->rChild);
7.                 printMirror(root->lChild);
8.                 return;
9.             }
10.            else
11.                return;
12.        }
```

### 复杂度分析：时间复杂度：O(n)，空间复杂度：O(n)

## 相同

解决方案：如果在每一层节点值都相等，则两棵树具有相同的值。

## 示例 10.16:

```
1.         int identical(treePtr root1, treePtr root2)
2.  {
3.      if(!root1 && !root2)
4.          return 1;
5.      else if(!root1 || !root2)
6.          return 0;
7.      else
8.          return ( identical(root1->lChild, root2->lChild) &&
identical(root1->rChild, root2->rChild) && (root1->value == root2->value));
9.  }
```

### 复杂度分析：时间复杂度：O(n)，空间复杂度：O(n)

## 释放树

解决方案：遍历树并释放树节点，方式是所有子节点都在其父节点之前被释放。

## 示例 10.17:

```
1.  treePtr freeTree(treePtr root)
2.  {
3.      if(root)
4.      {
5.          root->lChild=freeTree(root->lChild);
6.          root->rChild=freeTree(root->rChild);
7.          if(root->lChild == NULL && root->rChild == NULL)
8.          {
9.              free(root);
10.             return NULL;
11.         }
12.     }
13.     return NULL;
14. }
```

```
1.  void freeTree(treePtr * rootPtr)
2.  {
3.      *rootPtr=freeTree(*rootPtr);
4.  }
```

### 复杂度分析：时间复杂度：O(n)，空间复杂度：O(n)

## 树转链表（递归）

解决方案：树转链表采用递归方式完成。在每个节点处，我们假设树转链表函数会分别处理左子节点和右子节点。然后，我们将合并左子节点和右子节点遍历的结果。我们需要左链表和右链表的头指针和尾指针，以便将它们与当前节点合并。在集成过程中，当前节点将被添加到左链表的尾部，当前节点将被添加到右链表的头部。左链表的头将成为新形成链表的头，右链表的尾将成为新创建链表的尾。

## 示例 10.18:

```
treePtr treeToListRec(treePtr curr)
{
    treePtr Head, Tail, tempHead;
    if(!(curr))
        return NULL;

    if(curr->lChild == NULL && curr->rChild == NULL)
    {
        curr->lChild = curr;
        curr->rChild = curr;
        return curr;
    }
    if(curr->lChild)
    {
        Head = treeToListRec(curr->lChild);
        Tail = Head->lChild;
        curr->lChild = Tail;
        Tail->rChild = curr;
    }
    else
Head=curr;
if(curr->rChild)
{
    tempHead = treeToListRec(curr->rChild);
    Tail = tempHead->lChild;
    curr->rChild = tempHead;
    tempHead->lChild = curr;
}
else
    Tail = curr;
Head->lChild = Tail;
Tail->rChild = Head;
return Head;
}
```

### 复杂度分析：时间复杂度：O(n)，空间复杂度：O(n)

## 打印所有路径

打印从根节点到叶子节点的所有路径

解决方案：每当遍历一个节点时，我们将该节点添加到列表中。当到达叶子节点时，我们打印整个列表。当从函数返回时，我们删除进入该函数时添加到列表中的元素。

## 示例 10.19:

```
1. void printList(list<int> L1)
2. {
3.     list<int>::iterator iterB= L1.begin();
4.     list<int>::iterator iterE = L1.end();
5.     while(iterB != iterE)
6.     {
7.         cout<<(*iterB)<<" ";
8.         iterB++;
9. }
10. cout<<endl;
11. }
```

```
1. void printPath(treePtr head, list<int>& L1)
2. {
3.     if(!head)
4.         return;
5.     if(head->rChild == NULL || head->lChild == NULL)
6.     {
7.         printList(L1);
8.         L1.pop_back();
9.         return;
10.     }
11.     L1.push_back(head->value);
12.     printPath(head->rChild,L1);
13.     printPath(head->lChild,L1);
14.     L1.pop_back();
15. }
```

```
1. void printPathWrapper(treePtr head)
2. {
3.     list<int> L1;
4.     printPath(head,L1);
5. }
```

### 复杂度分析：时间复杂度：O(n)，空间复杂度：O(n)

## 最近公共祖先

解决方案：我们递归遍历二叉树的节点。如果找到正在搜索的任一节点，则返回该节点。当左子树和右子树都返回非NULL的有效指针位置时，我们将该节点作为公共祖先返回。

## 示例 10.20:

