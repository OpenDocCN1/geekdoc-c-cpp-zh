

让我们从递归的角度来思考。在打印列表的其余部分（即第一个节点的尾部）之前，我们无法打印第一个节点的信息。同样，在打印第二个节点的尾部之前，我们无法打印第二个节点的信息，以此类推。每次我们考虑一个节点的尾部时，都会将列表的大小减少 1。最终，列表的大小将减少到零，此时递归将停止。让我们先用伪代码编写算法。（假设 current 是指向链表的指针）

```
if (current != nullptr)
{
    reversePrint(current->link); //print the tail
    cout << current->info << endl; //print the node
}
```

在这里，我们看不到基本情况；它是隐藏的。只有当指向列表的指针不是 nullptr 时，才会打印列表。此外，在 if 语句的函数体中，递归调用是针对列表的尾部的。因为最终列表的尾部将为空，下一次调用中的 if 语句将失败，递归将停止。另外，请注意，语句（例如，打印节点的信息）出现在递归调用之后；因此，当控制权返回到调用函数时，我们必须执行剩余的语句。请记住，函数仅在最后一条语句执行后才退出。（这里的“最后一条语句”并非指物理上的最后一条语句，而是指逻辑上的最后一条语句。）

让我们用 C++ 编写前面的函数，然后将其应用于一个列表。

```
template <class Type>
void linkedListType<Type>::reversePrint
    (nodeType<Type> *current) const
{
    if (current != nullptr)
    {
        reversePrint(current->link); //print the tail
        cout << current->info << " "; //print the node
    }
}
```

考虑语句：

```
reversePrint(first);
```

其中 first 是 nodeType<Type> 类型的指针。

让我们跟踪该语句（即函数调用）的执行过程，针对图 16-37 所示的列表。因为形式参数是值参数，实际参数的值被传递给形式参数。参见图 16-38。

![](img/aa84ba351d82a9d82a66bc1df372151c_1169_0.png)

图 16-38 语句 reversePrint(first) 的执行；

## printListReverse

既然我们已经编写了函数 reversePrint，现在可以编写函数 printListReverse 的定义。其定义如下：

```
template <class Type>
void linkedListType<Type>::printListReverse() const
{
    reversePrint(first);
    cout << endl;
}
```

## 双向链表

双向链表是一种链表，其中每个节点都有一个 next 指针和一个 back 指针。换句话说，每个节点包含下一个节点的地址（最后一个节点除外），每个节点包含前一个节点的地址（第一个节点除外）（参见图 16-39）。

![](img/aa84ba351d82a9d82a66bc1df372151c_1170_0.png)

图 16-39 双向链表

双向链表可以向两个方向遍历。也就是说，我们可以从第一个节点开始遍历列表，或者，如果给定了指向最后一个节点的指针，我们可以从最后一个节点开始遍历列表。

与之前一样，双向链表上的典型操作如下：

- 初始化列表。
- 销毁列表。
- 确定列表是否为空。
- 在列表中搜索给定项。
- 检索列表的第一个元素。
- 检索列表的最后一个元素。
- 在列表中插入一项。
- 从列表中删除一项。
- 查找列表的长度。
- 打印列表。
- 复制双向链表。

接下来，我们将为有序双向链表描述这些操作。以下类将双向链表定义为 ADT：

```
//Definition of the node
template <class Type>
struct nodeType
{
    Type info;
    nodeType<Type> *next;
    nodeType<Type> *back;
};

template <class Type>
class doublyLinkedList
{
public:
    const doublyLinkedList<Type>& operator=
        (const doublyLinkedList<Type>& );
    //Overload the assignment operator.

    void initializeList();
    //Function to initialize the list to an empty state.
    //Postcondition: first = nullptr; last = nullptr; count = 0;

    bool isEmptyList() const;
    //Function to determine whether the list is empty.
    //Postcondition: Returns true if the list is empty,
    //               otherwise returns false.

    void destroy();
    //Function to delete all the nodes from the list.
    //Postcondition: first = nullptr; last = nullptr; count = 0;

    void print() const;
    //Function to output the info contained in each node.

    void reversePrint() const;
    //Function to output the info contained in each node
    //in reverse order.

    int length() const;
    //Function to return the number of nodes in the list.
    //Postcondition: The value of count is returned.

    Type front() const;
    //Function to return the first element of the list.
    //Precondition: The list must exist and must not be empty.
    //Postcondition: If the list is empty, the program
    //             terminates; otherwise, the first
    //             element of the list is returned.

    Type back() const;
    //Function to return the last element of the list.
    //Precondition: The list must exist and must not be empty.
    //Postcondition: If the list is empty, the program
    //             terminates; otherwise, the last
    //             element of the list is returned.

    bool search(const Type& searchItem) const;
    //Function to determine whether searchItem is in the list.
    //Postcondition: Returns true if searchItem is found in
    //               the list, otherwise returns false.

    void insert(const Type& insertItem);
    //Function to insert insertItem in the list.
    //Postcondition: If the list is nonempty, it must be in
    // order.
    //Postcondition: insertItem is inserted at the proper place
    // in the list, first points to the first node,
    // last points to the last node of the
    // new list, and count is incremented by 1.

    void deleteNode(const Type& deleteItem);
    //Function to delete deleteItem from the list.
    //Postcondition: If found, the node containing deleteItem
    // is deleted from the list; first points
    // to the first node of the new list, last
    // points to the last node of the new list,
    // and count is decremented by 1; otherwise
    // an appropriate message is printed.

    doublyLinkedList();
    //default constructor
    //Initializes the list to an empty state.
    //Postcondition: first = nullptr; last = nullptr; count = 0;

    doublyLinkedList(const doublyLinkedList<Type>& otherList);
    //copy constructor
    ~doublyLinkedList();
    //destructor
    //Postcondition: The list object is destroyed.

protected:
    int count;
    nodeType<Type> *first; //pointer to the first node
    nodeType<Type> *last; //pointer to the last node

private:
    void copyList(const doublyLinkedList<Type>& otherList);
    //Function to make a copy of otherList.
    //Postcondition: A copy of otherList is created and
    // assigned to this list.
};
```

我们将类 doublyLinkedList 的 UML 类图留作练习。

实现双向链表操作的函数与之前讨论的类似。在这里，因为每个节点都有两个指针 back 和 next，某些操作需要调整每个节点中的两个指针。对于插入和删除操作，因为我们可以向两个方向遍历列表，所以只使用一个指针来遍历列表。让我们将此指针称为 current。我们可以通过 current 指针和 current 指向的节点的 back 指针来设置 trailCurrent 的值。我们在此给出每个函数的定义，有四个例外。函数 copyList、拷贝构造函数、重载赋值运算符和析构函数的定义留作练习。（参见本章末尾的编程练习 11。）此外，函数 copyList 仅用于实现拷贝构造函数和重载赋值运算符。

### 默认构造函数

默认构造函数将双向链表初始化为空状态。它将 first 和 last 设置为 nullptr，将 count 设置为 0。

```
template <class Type>
doublyLinkedList<Type>::doublyLinkedList()
{
    first = nullptr;
    last = nullptr;
    count = 0;
}
```

### isEmptyList

如果列表为空，此操作返回 true；否则返回 false。如果指针 first 为 nullptr，则列表为空。

```
template <class Type>
bool doublyLinkedList<Type>::isEmptyList() const
{
    return (first == nullptr);
}
```

### 销毁列表

此操作删除列表中的所有节点，使列表处于空状态。我们从第一个节点开始遍历列表，然后删除每个节点。此外，count 设置为 0。

```
template <class Type>
void doublyLinkedList<Type>::destroy()
{
    nodeType<Type> *temp; //pointer to delete the node

    while (first != nullptr)
    {
        temp = first;
        first = first->next;
        delete temp;
    }

    last = nullptr;
    count = 0;
}
```

