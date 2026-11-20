

```cpp
while ((current != nullptr) || (!stack.isEmptyStack()))
{
    if (current != nullptr)
    {
        cout << current->info << " ";
        stack.push(current);
        current = current->lLink;
    }
    else
    {
        current = stack.top();
        stack.pop();
        current = current->rLink;
    }
} cout << endl;
} //end nonRecursivePreorderTraversal
```

## 非递归后序遍历

在二叉树的后序遍历中，对于每个节点，首先访问左子树，然后访问右子树，最后访问该节点。与中序遍历的情况类似，在后序遍历中，首先被访问的节点是二叉树的最左侧节点。因为对于每个节点，左子树和右子树都在访问该节点之前被访问，我们必须向节点指示左子树和右子树是否已被访问。在访问完一个节点的左子树后，在访问该节点之前，我们必须访问其右子树。因此，从左子树返回后，我们必须告诉该节点右子树需要被访问，而在访问完右子树后，我们必须告诉该节点现在可以被访问了。为此，除了保存指向节点的指针（以便返回到右子树和节点本身）之外，我们还在移动到左子树之前保存一个整数值 1，在移动到右子树之前保存一个整数值 2。每当栈被弹出时，与该指针关联的整数值也会被一起弹出。这个整数值用于判断一个节点的左子树和右子树是否已被访问。

通用算法如下：

- 1. current = root; //start the traversal at the root node
- 2. v = 0;
- 3. if current is nullptr
    二叉树为空
- 4. if current is not nullptr
    a. push current onto stack;
    b. push 1 onto stack;
    c. current = current->lLink;
    d. while (stack is not empty)
       if (current is not nullptr and v is 0)
       {
          push current and 1 onto stack;
          current = current->lLink;
       }
       else
       {
          assign the top element of stack to current and v;
          pop stack;
          if (v == 1)
          {
             push current and 2 onto stack;
             current = current->rLink;
             v = 0;
          }
          else
             visit current;
       }

我们将使用两个（并行）栈：一个用于保存指向节点的指针，另一个用于保存与此指针关联的整数值（1 或 2）。编写一个 C++ 函数的定义以实现上述后序遍历算法留作练习。参见本章末尾的编程练习 6。

## 二叉树遍历算法和作为参数的函数

假设你已将员工数据存储在二叉搜索树中，并且在年底要为每位员工发放加薪或奖金。这项任务要求访问二叉搜索树中的每个节点，并更新每位员工的薪水。前面的各节讨论了遍历二叉树的各种方法。然而，在这些遍历算法——中序、前序和后序——中，每当我们访问一个节点时，为简单起见且为了说明目的，我们只输出每个节点中包含的数据。我们如何使用遍历算法来访问每个节点并更新每个节点中的数据？一种方法是先创建另一个二叉搜索树，其中每个节点的数据是原始二叉搜索树的更新数据，然后销毁旧的二叉搜索树。这将需要额外的计算机时间，也许还需要额外的内存，因此效率不高。另一种解决方案是编写单独的遍历算法来更新数据。该解决方案要求你频繁修改实现二叉搜索树的类的定义。但是，如果用户可以编写一个适当的函数来更新每位员工的数据，然后将该函数作为参数传递给遍历算法，我们可以大大增强程序的灵活性。本节描述如何将函数作为参数传递给其他函数。

在 C++ 中，没有任何括号的函数名被视为指向该函数的指针。要将函数指定为另一个函数的形式参数，我们指定函数类型，后跟作为指针的函数名，后跟函数的参数类型。例如，考虑以下语句：

```
void fParamFunc1(void (*visit) (int)); //Line 1
void fParamFunc2(void (*visit) (elemType&)); //Line 2
```

第 1 行的语句将 fParamFunc1 声明为一个函数，该函数将任何具有一个类型为 int 的值参数的 void 函数作为参数。第 2 行的语句将 fParamFunc2 声明为一个函数，该函数将任何具有一个类型为 elemType 的引用参数的 void 函数作为参数。

我们现在可以重写，例如，类 binaryTreeType 的中序遍历函数。或者，我们可以重载现有的中序遍历函数。为了进一步说明函数重载，我们将重载中序遍历函数。因此，我们在类 binaryTreeType 的定义中包含以下语句：

```
void inorderTraversal(void (*visit) (elemType&)) const;
//Function to do an inorder traversal of the binary tree.
//The parameter visit, which is a function, specifies
//the action to be taken at each node.
//Postcondition: The action specified by the function
//    visit is applied to each node of the
//    binary tree.
//
```

```
void inorder(nodeType<elemType>* p,
                 void (*visit) (elemType&)) const;
//Function to do an inorder traversal of the binary tree
//starting at the node specified by the parameter p.
//The parameter visit, which is a function, specifies
//the action to be taken at each node.
//Postcondition: The action specified by the function visit
//    is applied to each node of the binary tree
//    to which p points.
//
```

这些函数的定义如下：

```
template <class elemType>
void binaryTreeType<elemType>::inorderTraversal
    (void (*visit) (elemType& item)) const
{
    inorder(root, *visit);
}
```

```
template <class elemType>
void binaryTreeType<elemType>::inorder (nodeType<elemType>* p,
    void (*visit) (elemType& item)) const
{
    if (p != nullptr)
    {
        inorder(p->lLink, *visit);
        (*visit) (p->info);
        inorder(p->rLink, *visit);
    }
}
```

语句：

```
(*visit) (p->info);
```

在函数 inorder 的定义中，对指针 visit 所指向的具有一个类型为 elemType 的引用参数的函数进行调用。

## 示例 19-5

本示例展示了如何将用户定义的函数作为参数传递给二叉树遍历算法。为了说明目的，我们展示了如何仅使用中序遍历函数。

以下程序使用从类 binaryTreeType 派生的类 bSearchTreeType 来构建二叉树。遍历函数包含在类 binaryTreeType 中，随后由类 bSearchTreeType 继承。

```
#include <iostream>
#include "binarySearchTree.h"

using namespace std;

void print(int& x);
void update(int& x);

int main()
{
    bSearchTreeType<int> treeRoot;       //Line 1

    int num;                             //Line 2

    cout << "Line 3: Enter numbers ending "
         << "with -999." << endl;        //Line 3
    cin >> num;                          //Line 4

    while (num != -999)                  //Line 5
    {
        treeRoot.insert(num);            //Line 6
        cin >> num;                      //Line 7
    }

    cout << endl
         << "Line 8: Tree nodes in inorder: " ; //Line 8
    treeRoot.inorderTraversal(print);    //Line 9
    cout << endl << "Line 10: Tree Height: "
         << treeRoot.treeHeight()        //Line 10
         << endl << endl;

    cout << "Line 11: ******** Update Nodes "
         << "********" << endl;          //Line 11
    treeRoot.inorderTraversal(update);   //Line 12

    cout << "Line 13: Tree nodes in inorder "
         << "after the update: " << endl
         << " ";                         //Line 13
    treeRoot.inorderTraversal(print);    //Line 14
}
```

