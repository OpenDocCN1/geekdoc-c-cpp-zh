
以下 C++ 代码的输出是什么？（本章定义了类 unorderedLinkedList。）（8）

```
unorderedLinkedList<int> list;
unorderedLinkedList<int> copyList;
int num;

cin >> num;
while (num != -999)
{
    if (num % 4 == 0 || num % 3 == 0)
        list.insertFirst(num);
    else
        list.insertLast(num);
    cin >> num;
}

cout << "list = ";
list.print();
cout << endl;

copyList = list;
copyList.deleteNode(33);
copyList.deleteNode(58);

cout << "copyList = ";
copyList.print();
cout << endl;
```

- 23. 绘制本章讨论的类 doublyLinkedList 的 UML 图。（10）
- 24. 绘制 DVD Store 编程示例中类 dvdType 的 UML 图。
- 25. 绘制 DVD Store 编程示例中类 dvdListType 的 UML 图。

## 编程练习

- 1. （重访在线地址簿）第 11 章编程练习 5 最多只能处理 500 个条目。使用链表重写该程序，以处理所需数量的条目。向程序中添加以下操作：
  - a. 向地址簿添加或删除新条目。
  - b. 允许用户保存地址簿中的数据。

- 2. 通过添加以下操作扩展类 linkedListType：
  - a. 查找并删除列表中 info 最小的节点。（仅删除第一个出现的节点，且只遍历列表一次。）
  - b. 从列表中查找并删除给定 info 的所有出现。（只遍历列表一次。）

将这些作为抽象函数添加到类 linkedListType 中，并在类 unorderedLinkedList 中提供这些函数的定义。另外，编写一个程序来测试这些函数。

- 3. 通过添加以下操作扩展类 linkedListType：
  - a. 编写一个函数，返回链表中第 k 个元素的 info。如果不存在这样的元素，则终止程序。
  - b. 编写一个函数，删除链表中的第 k 个元素。如果不存在这样的元素，则终止程序。

在类 linkedListType 中提供这些函数的定义。另外，编写一个程序来测试这些函数。（使用类 unorderedLinkedList 或类 orderedLinkedList 来测试你的函数。）

- 4. （逆序打印单链表）将本章讨论的函数 reversePrint 和 recursiveReversePrint 包含在类 linkedListType 中。另外，编写一个程序函数来逆序打印（单）链表。（使用类 unorderedLinkedList 或类 orderedLinkedList 来测试你的函数。）

- 5. （将链表分成两个大小几乎相等的子列表）
  - a. 将操作 divideMid 添加到类 linkedListType 中，如下所示：

```
void divideMid(linkedListType<Type>& subList);
//This operation divides the given list into two sublists
//of (almost) equal sizes.
//Postcondition: first points to the first node and last
// points to the last node of the first
// sublist.
// sublist.first points to the first node
// and subList.last points to the last node
// of the second sublist.
```

考虑以下语句：
unorderedLinkedList<int> myList;
unorderedLinkedList<int> subList;

假设 myList 指向包含元素 34 65 27 89 12（按此顺序）的列表。语句：

```
myList.divideMid(subList);
```

将 myList 分成两个子列表：myList 指向包含元素 34 65 27 的列表，subList 指向包含元素 89 12 的子列表。

  - b. 编写函数模板的定义以实现操作 divideMid。另外，编写一个程序来测试你的函数。

- 6. **（在给定节点处将链表分成两个子列表）**
  - a. 将以下操作添加到类 `linkedListType`：

```
void divideAt(linkedListType<Type>& secondList,
             const Type& item);
//Divide the list at the node with the info item into two
//sublists.
//Postcondition: first and last point to the first and
//    last nodes of the first sublist.
//    secondList.first and secondList.last point to the
//    first and last nodes of the second sublist.
```

考虑以下语句：

```
unorderedLinkedList<int> myList;
unorderedLinkedList<int> otherList;
```

假设 myList 指向包含元素 34 65 18 39 27 89 12（按此顺序）的列表。语句：

```
myList.divideAt(otherList, 18);
```

将 myList 分成两个子列表：myList 指向包含元素 34 65 的列表，otherList 指向包含元素 18 39 27 89 12 的子列表。

  - b. 编写函数模板的定义以实现操作 divideAt。另外，编写一个程序来测试你的函数。

- 7. a. 将以下操作添加到类 `orderedLinkedList`：

```
void mergeLists(orderedLinkedList<Type> &list1,
             orderedLinkedList<Type> &list2);
//This function creates a new list by merging the
//elements of list1 and list2.
//Postcondition: first points to the merged list
//    list1 and list2 are empty
```

考虑以下语句：

```
orderedLinkedList<int> newList;
orderedLinkedList<int> list1;
orderedLinkedList<int> list2;
```

假设 list1 指向包含元素 2 6 7 的列表，list2 指向包含元素 3 5 8 的列表。语句：

```
newList.mergeLists(list1, list2);
```

创建一个新链表，元素顺序为 2 3 5 6 7 8，对象 newList 指向此列表。另外，在上述语句执行后，list1 和 list2 为空。

  - b. 编写函数模板 mergeLists 的定义以实现操作 mergeLists。

- 8. 类 orderedLinkedList 的函数 insert 不检查要插入的项是否已在列表中；也就是说，它不检查重复项。重写函数 insert 的定义，以便在插入项之前，检查要插入的项是否已在列表中。如果要插入的项已在列表中，则函数输出适当的错误消息。另外，编写一个程序来测试你的函数。

- 9. 在本章中，实现链表节点的类被定义为 struct。以下将 struct nodeType 的定义重写为类，并将成员变量设为私有。

```
template <class Type>
class nodeType
{
public:
    const nodeType<Type>& operator=(const nodeType<Type>&);
    //Overload the assignment operator.

    void setInfo(const Type& elem);
    //Function to set the info of the node.
    //Postcondition: info = elem;

    Type getInfo() const;
    //Function to return the info of the node.
    //Postcondition: The value of info is returned.

    void setLink(nodeType<Type>* ptr);
    //Function to set the link of the node.
    //Postcondition: link = ptr;

    nodeType<Type>* getLink() const;
    //Function to return the link of the node.
    //Postcondition: The value of link is returned.

    nodeType();
    //Default constructor
    //Postcondition: link = nullptr;

    nodeType(const Type& elem, nodeType<Type>* ptr);
    //Constructor with parameters
    //Sets info to point to the object elem points to, and
    //link is set to point to the object ptr points to.
    //Postcondition: info = elem; link = ptr

    nodeType(const nodeType<Type>& otherNode);
    //Copy constructor
    ~nodeType();
    //Destructor

private:
    Type info;
    nodeType<Type> *link;
};
```

编写类 nodeType 的成员函数定义。另外，编写一个程序来测试你的类。

- 10. 编程练习 9 要求你重新定义实现链表节点的类，使实例变量为私有。因此，类 linkedListType 及其派生类 unorderedLinkedList 和 orderedLinkedList 无法再直接访问类 nodeType 的实例变量。重写这些类的定义，以便它们使用类 nodeType 的成员函数来访问节点的 info 和 link 字段。另外，编写程序来测试类 unorderedLinkedList 和 orderedLinkedList 的各种操作。

- 11. 为类 doublyLinkedList 编写函数 copyList、拷贝构造函数和重载赋值运算符函数的定义。

- 12. 编写一个程序来测试类 doublyLinkedList 的各种操作。

- 13. （循环链表）本章定义并识别了循环链表上的各种操作。
  - a. 编写类 circularLinkedList 及其成员函数的定义。（你可以假设循环链表的元素按升序排列。）
  - b. 编写一个程序来测试 (a) 中定义的类的各种操作。

- 14. （DVD Store 编程示例）
  - a. 完成 DVD Store 编程示例中定义的类 customerType 的设计和实现。
  - b. 设计并实现类 customerListType，以创建和维护 DVD 商店的客户列表。

- 15. （DVD Store 编程示例）完成 DVD 商店程序的设计和实现。换句话说，编写一个程序，使用 DVD Store 编程示例和编程练习 14 中设计的类，使 DVD 商店能够运行。

- 16. 通过添加以下函数扩展类 linkedListType：void rotate(); //函数：删除链表的第一个节点并将其放在链表末尾。另外编写一个程序来测试你的函数。使用类 unorderedLinkedList 创建一个链表。

- 17. 编写一个程序，提示用户输入一个字符串，然后以 pig Latin 形式输出该字符串。将字符串转换为 pig Latin 形式的规则在第 7 章的编程示例：Pig Latin 字符串中描述。你的程序必须将字符串的字符存储到链表中，并使用编程练习 16 中描述的函数 rotate 来旋转字符串。
