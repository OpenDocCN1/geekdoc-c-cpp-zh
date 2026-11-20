

```cpp
//copy the remaining list
while (current != nullptr)
{
    newNode = new nodeType<Type>; //create a node
    newNode->info = current->info; //copy the info
    newNode->link = nullptr; //set the link of
    //newNode to nullptr
    last->link = newNode; //attach newNode after last
    last = newNode; //make last point to
    //the actual last node
    current = current->link; //make current point
    //to the next node
} //end while
} //end else
} //end copyList
```

## 析构函数

析构函数在类对象超出作用域时，释放列表节点所占用的内存。由于内存是动态分配的，仅重置指针 first 和 last 并不会释放列表中节点所占用的内存。我们必须从第一个节点开始遍历列表，并删除列表中的每个节点。可以通过调用函数 destroyList 来销毁列表。因此，析构函数的定义如下：

```cpp
template <class Type>
linkedListType<Type>::~linkedListType() //destructor
{
    destroyList();
}
```

## 拷贝构造函数

由于类 linkedListType 包含指针数据成员，因此该类的定义包含拷贝构造函数。请回顾，如果形参是值参数，拷贝构造函数会为形参提供其自身的数据副本。当使用另一个对象声明并初始化对象时，拷贝构造函数也会执行。（有关更多信息，请参见第 12 章）。

拷贝构造函数会创建链表的一个完全相同的副本。这可以通过调用函数 copyList 来完成。由于函数 copyList 通过检查 first 的值来判断原始列表是否为空，因此在调用函数 copyList 之前，必须先将指针 first 初始化为 nullptr。

拷贝构造函数的定义如下：

```cpp
template <class Type>
linkedListType<Type>::linkedListType
(const linkedListType<Type>& otherList)
{
    first = nullptr;
    copyList(otherList);
} //end copy constructor
```

## 重载赋值运算符

类 linkedListType 重载赋值运算符的函数定义与拷贝构造函数的定义类似。为了完整起见，我们给出其定义。

```cpp
//overload the assignment operator
template <class Type>
const linkedListType<Type>& linkedListType<Type>::operator=
           (const linkedListType<Type>& otherList)
{
   if (this != &otherList) //avoid self-copy
      copyList(otherList);
   } //end else

   return *this;
}
```

## 无序链表

如前一节所述，我们从抽象类 linkedListType 派生出类 unorderedLinkedList，并实现操作 search、insertFirst、insertLast 和 deleteNode。

以下类将无序链表定义为抽象数据类型（ADT）：

```cpp
template <class Type>
class unorderedLinkedList: public linkedListType<Type>
{
public:
   bool search(const Type& searchItem) const;
   //Function to determine whether searchItem is in the list.
   //Postcondition: Returns true if searchItem is in the
   //               list, otherwise the value false is
   //               returned.
   //
   void insertFirst(Type newItem);
   //Function to insert newItem at the beginning of the list.
   //Postcondition: first points to the new list, newItem is
   //               inserted at the beginning of the list,
   //               last points to the last node in the
   //               list, and count is incremented by 1.
   //
   void insertLast(const Type& newItem);
   //Function to insert newItem at the end of the list.
   //Postcondition: first points to the new list, newItem
   //               is inserted at the end of the list,
   //               last points to the last node in the
   //               list, and count is incremented by 1.
   //
   void deleteNode(const Type& deleteItem);
   //Function to delete deleteItem from the list.
   //Postcondition: If found, the node containing
   // deleteItem is deleted from the list.
   // first points to the first node, last
   // points to the last node of the updated
   // list, and count is decremented by 1.
}
```

图 16-21 显示了类 unorderedLinkedList 的 UML 类图及其继承层次结构。

![](img/aa84ba351d82a9d82a66bc1df372151c_1148_0.png)

图 16-21 类 unorderedLinkedList 的 UML 类图及继承层次结构

接下来，我们给出类 unorderedLinkedList 的成员函数定义。

## 搜索列表

成员函数 search 在列表中搜索给定项。如果找到该项，则返回 true；否则返回 false。由于链表不是随机访问数据结构，我们必须从第一个节点开始顺序搜索列表。

该函数包含以下步骤：

- 1. 将搜索项与列表中的当前节点进行比较。如果当前节点的 info 与搜索项相同，则停止搜索；否则，将下一个节点设为当前节点。
- 2. 重复步骤 1，直到找到该项，或者列表中不再有可与搜索项比较的数据。

```cpp
template <class Type>
bool unorderedLinkedList<Type>::search(const Type& searchItem) const
{
    nodeType<Type> *current; //pointer to traverse the list
    bool found = false;
    current = first; //set current to point to the first
    //node in the list
    while (current != nullptr && !found) //search the list
        if (current->info == searchItem) //searchItem is found
            found = true;
        else
            current = current->link; //make current point to
                                     //the next node
    return found;
} //end search
```

> 函数 search 也可以这样编写：
> 
> template <class Type>
> bool unorderedLinkedList<Type>::search(const Type& searchItem)
> const
> {
>     nodeType<Type> *current; //pointer to traverse the list
>     current = first; //set current to point to the first
>                      //node in the list
>     while (current != nullptr) //search the list
>         if (current->info == searchItem) //searchItem is found
>             return true;
>         else
>             current = current->link; //make current point to
>                                      //the next node
>     return false; //searchItem is not in the list, return false
> } //end search

## 插入第一个节点

函数 insertFirst 将新项插入列表的开头，即位于 first 指向的节点之前。实现此函数所需的步骤如下：

- 1. 创建一个新节点。
- 2. 将新项存储在新节点中。
- 3. 将节点插入 first 之前。
- 4. 将 count 加 1。

```cpp
template <class Type>
void unorderedLinkedList<Type>::insertFirst(const Type& newItem)
{
    nodeType<Type> *newNode; //pointer to create the new node
    newNode = new nodeType<Type>; //create the new node
    newNode->info = newItem; //store the new item in the node
    newNode->link = first; //insert newNode before first
    first = newNode; //make first point to the
    //actual first node
    count++; //increment count
    if (last == nullptr) //if the list was empty, newNode is also
    last = newNode; //the last node in the list
}//end insertFirst
```

## 插入最后一个节点

成员函数 insertLast 的定义与成员函数 insertFirst 的定义类似。在此，我们在 last 之后插入新节点。本质上，函数 insertLast 如下：

```cpp
template <class Type>
void unorderedLinkedList<Type>::insertLast(const Type& newItem)
{
    nodeType<Type> *newNode; //pointer to create the new node
    newNode = new nodeType<Type>; //create the new node
    newNode->info = newItem; //store the new item in the node
    newNode->link = nullptr; //set the link field of newNode
    //to nullptr
    if (first == nullptr) //if the list is empty, newNode is
    {
        first = newNode; //both the first and last node
        last = newNode; //increment count
        count++;
    }
    else //the list is not empty, insert newNode after last
    {
        last->link = newNode; //insert newNode after last
        last = newNode; //make last point to the actual
        //last node in the list
        count++; //increment count
    }
}//end insertLast
```

## 删除节点

接下来，我们讨论成员函数 deleteNode 的实现，该函数删除列表中具有给定 info 的节点。我们需要考虑几种情况：

- 情况 1：列表为空。
- 情况 2：第一个节点是具有给定 info 的节点。在这种情况下，我们需要调整指针 first。

