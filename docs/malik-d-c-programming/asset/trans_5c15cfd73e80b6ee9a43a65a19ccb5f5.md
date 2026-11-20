

当然，如果要删除的结点是根结点，那么对函数 deleteFromTree 的调用是：

```cpp
deleteFromTree(root);
```

我们现在定义 C++ 函数 deleteFromTree：

```cpp
template <class elemType>
void bSearchTreeType<elemType>::deleteFromTree
(nodeType<elemType>* &p)
{
    nodeType<elemType> *current; //pointer to traverse the tree
    nodeType<elemType> *trailCurrent; //pointer behind current
    nodeType<elemType> *temp; //pointer to delete the node

    if (p == nullptr)
        cout << "Error: The node to be deleted does not exist."
             << endl;
    else if (p->lLink == nullptr && p->rLink == nullptr)
    {
        temp = p;
        p = nullptr;
        delete temp;
    }
    else if (p->lLink == nullptr)
    {
        temp = p;
        p = temp->rLink;
        delete temp;
    }
    else if (p->rLink == nullptr)
    {
        temp = p;
        p = temp->lLink;
        delete temp;
    }
    else
    {
        current = p->lLink;
        trailCurrent = nullptr;

        while (current->rLink != nullptr)
        {
            trailCurrent = current;
            current = current->rLink;
        } //end while

        p->info = current->info;

        if (trailCurrent == nullptr) //current did not move;
            //current = p->lLink; adjust p
        p->lLink = current->lLink;
        else
        {
            trailCurrent->rLink = current->lLink;
            delete current;
        }
    } //end else
} //end deleteFromTree
```

接下来，我们描述函数 deleteNode。函数 deleteNode 首先在二叉排序树中查找包含要删除项的结点。要删除的项 deleteItem 作为参数传递给函数。如果在二叉排序树中找到包含 deleteItem 的结点，则函数 deleteNode 调用函数 deleteFromTree 删除该结点。函数 deleteNode 的定义如下。

```cpp
template <class elemType>
void bSearchTreeType<elemType>::deleteNode
(const elemType& deleteItem)
{
    nodeType<elemType> *current; //pointer to traverse the tree
    nodeType<elemType> *trailCurrent; //pointer behind current
    bool found = false;

    if (root == nullptr)
        cout << "Cannot delete from an empty tree."
        << endl;
    else
    {
        current = root;
        trailCurrent = root;

        while (current != nullptr && !found)
        {
            if (current->info == deleteItem)
                found = true;
            else
            {
                trailCurrent = current;

                if (current->info > deleteItem)
                    current = current->lLink;
                else
                    current = current->rLink;
            }
        } //end while

        if (current == nullptr)
            cout << "The item to be deleted is not in the tree."
            << endl;
        else if (found)
        {
            if (current == root)
                deleteFromTree(root);
            else if (trailCurrent->info > deleteItem)
                deleteFromTree(trailCurrent->lLink);
            else
                deleteFromTree(trailCurrent->rLink);
        }
        else
            cout << "The item to be deleted is not in the tree."
            << endl;
    } // end deleteNode
}
```

## 二叉排序树：分析

设 T 为含 n 个结点的二叉排序树，且 n > 0。假设我们要判断某项 x 是否在 T 中。查找算法的性能取决于 T 的形状。我们先考虑最坏情况。在最坏情况下，T 是线性的。也就是说，T 是图 19-11 所示的一种形式。

![](img/aa84ba351d82a9d82a66bc1df372151c_1428_0.png)

**图 19-11** 线性二叉排序树

由于 T 是线性的，查找算法在 T 上的性能与其在线性表上的性能相同。因此，在成功情况下，平均而言，查找算法进行 \(\frac{n+1}{2} = O(n)\) 次关键字比较。在失败情况下，它进行 n 次比较。

现在让我们考虑平均情况行为。在成功情况下，查找将在某个结点处结束。由于有 n 个项，键有 n! 种可能的排列。我们假设键的所有 n! 种排列都是可能的。设 S(n) 表示平均成功情况下的比较次数，设 U(n) 表示平均失败情况下的比较次数。

判断 x 是否在 T 中所需的比较次数比在 T 中插入 x 所需的比较次数多一次。此外，在 T 中插入 x 所需的比较次数与在失败查找中进行的比较次数相同，反映了 x 不在 T 中。由此可得：

```
S(n) = 1 + \frac{U(0) + U(1) + ... + U(n-1)}{n} (19-1)
```

还知道：

```
S(n) = \left(1 + \frac{1}{n}\right)U(n) - 3 (19-2)
```

求解方程 (19-1) 和 (19-2)，可以证明：

```
U(n) ≈ 2.77log₂n = O(log₂n)
```

以及：

```
S(n) ≈ 2.77log₂n = O(log₂n)
```

我们现在可以提出以下结果。

**定理：** 设 T 为含 n 个结点的二叉排序树，且 n > 0。在 T 中查找时平均访问的结点数约为 1.39log₂n = O(log₂n)，关键字比较次数约为 2.77log₂n = O(log₂n)。

## 非递归二叉树遍历算法

前面的各节描述了如何执行以下操作：

- 使用中序、先序和后序方法遍历二叉树。
- 构造一棵二叉树。
- 在二叉树中插入一项。
- 从二叉树中删除一项。

前面讨论的遍历算法——中序、先序和后序——都是递归的。由于遍历二叉树是一项基本操作，本节讨论非递归中序、先序和后序遍历算法。

### 非递归中序遍历

在二叉树的中序遍历中，对于每个结点，先访问左子树，再访问该结点，最后访问右子树。因此，在中序遍历中，首先被访问的结点是二叉树的最左结点。例如，在图 19-12 的二叉树中，最左结点是 info 为 28 的结点。

![](img/aa84ba351d82a9d82a66bc1df372151c_1430_0.png)

图 19-12 二叉树；最左结点是 28

要到达二叉树的最左结点，我们从根结点开始遍历二叉树，然后沿每个结点的左链向下，直到某个结点的左链为 null。从这一点，我们回退到父结点，访问该结点，然后移动到右结点。由于链只能单向指向，要回到某个结点，我们必须在移动到子结点之前保存指向该结点的指针。此外，结点必须按照遍历顺序进行回溯。因此，在回溯过程中，结点必须以先进后出的方式访问。这可以通过使用栈来实现。因此，我们将指向结点的指针保存在栈中。一般算法如下：

- 1. current = root；//从根结点开始遍历二叉树
- 2. while (current 不是 nullptr 或 栈非空)
   - if (current 不是 nullptr)
     {
     将 current 压入栈；
     current = current->lLink；
     }
   - else
     {
     current = stack.top()；
     弹出栈；
     访问 current；//访问该结点
     current = current->rLink；//移动到右子结点
     }

以下函数实现二叉树的非递归中序遍历：

```cpp
template <class elemType>
void binaryTreeType<elemType>::nonRecursiveInTraversal() const
{
    stackType<nodeType<elemType>*> stack;
    nodeType<elemType> *current;
    current = root;

    while ((current != nullptr) || (!stack.isEmptyStack()))
    {
        if (current != nullptr)
        {
            stack.push(current);
            current = current->lLink;
        }
        else
        {
            current = stack.top();
            stack.pop();
            cout << current->info << " ";
            current = current->rLink;
        }
    }
    cout << endl;
    //end nonRecursiveInTraversal
}
```

### 非递归先序遍历

在二叉树的先序遍历中，对于每个结点，先访问该结点，再访问左子树，最后访问右子树。在中序遍历的情况下，在访问一个结点并移动到左子树之前，必须保存指向该结点的指针，以便在访问完左子树后，可以访问右子树。一般算法如下：

- 1. current = root；//从根结点开始遍历
- 2. while (current 不是 nullptr 或 栈非空)
   - if (current 不是 nullptr)
     - 访问当前结点；
     - 将 current 压入栈；
     - current = current->lLink；
   - else
     - current = stack.top()；
     - 弹出栈；
     - current = current->rLink；//移动到右子结点

以下函数实现非递归先序遍历算法：

```cpp
template <class elemType>
void binaryTreeType<elemType>::nonRecursivePreTraversal() const
{
    stackType<nodeType<elemType>*> stack;
    nodeType<elemType> *current;
    current = root;
}
```

