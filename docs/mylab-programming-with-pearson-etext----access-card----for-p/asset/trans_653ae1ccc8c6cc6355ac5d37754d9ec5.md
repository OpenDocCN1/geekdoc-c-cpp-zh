

## 指针作为迭代器

**迭代器**是一种结构，允许你遍历数据结构中存储的数据项，以便你可以对每个数据项执行所需的任何操作。迭代器可以是某个迭代器类的对象，也可以是更简单的东西，例如数组索引或指针。指针提供了迭代器的一个简单示例。事实上，指针是迭代器的典型示例。基本思想在链表的上下文中可以轻松理解。你可以通过从链表头部开始，一次移动一个节点并遍历列表中的所有节点，将指针用作迭代器。一般轮廓如下：

```
Node_Type *iter;
for (iter = head; iter != NULL; iter = iter->link)
    Do whatever you want with the node pointed to by iter;
```

其中 head 是指向链表头节点的指针，link 是节点的成员变量名，用于指向列表中的下一个节点。例如，要输出我们一直在讨论的那种链表中所有节点的数据，你可以使用

```
NodePtr iter; // Equivalent to: Node *iter;
for (iter = head; iter != NULL; iter = iter->link)
    cout << (iter->data);
```

Node 和 NodePtr 的定义在显示 13.7 中给出。

## 在列表中插入和删除节点

接下来，我们设计一个函数，在链表的指定位置插入一个节点。如果你希望节点按某种特定顺序排列，例如数字顺序或字母顺序，则不能简单地将节点插入列表的开头或结尾。因此，我们将设计一个函数，在链表中指定节点之后插入一个节点。我们假设其他函数或程序部分已正确放置一个名为 after_me 的指针，指向链表中的某个节点。我们希望新节点放置在 after_me 指向的节点之后，如显示 13.8 所示。同样的技术适用于任何类型数据的节点，但为了具体起见，我们使用与前面小节相同的节点类型。类型定义在显示 13.7 中给出。我们要定义的函数的函数声明如下：

### 在列表中间插入

```
void insert(NodePtr after_me, int the_number);
//Precondition: after_me points to a node in a linked list.
//Postcondition: A new node containing the_number
//has been added after the node pointed to by after_me.
```

新节点的设置方式与显示 13.4 中的函数 head_insert 相同。此函数与该函数的区别在于，我们现在希望将节点插入列表头之后，而是在 after_me 指向的节点之后。

### 显示 13.8 在链表中间插入

![](img/5a11fc34633840a56950175c34ea4b9c_786_0.png)

after_me 指向的节点。插入的方法如显示 13.8 所示，并用 C++ 代码表示如下：

```
//add a link from the new node to the list;
temp_ptr->link = after_me->link;
//add a link from the list to the new node;
after_me->link = temp_ptr;
```

这两个赋值语句的顺序至关重要。在第一个赋值中，我们希望在 after_me->link 被更改之前获取其指针值。完整函数在显示 13.9 中给出。

## 在两端插入

如果你查看函数 insert 的代码，你会发现即使 after_me 指向的节点是列表中的最后一个节点，它也能正确工作。但是，insert 不能用于在链表开头插入节点。显示 13.4 中给出的函数 head_insert 可用于在列表开头插入节点。

## 与数组的比较

通过使用函数 insert，你可以将链表按数字顺序、字母顺序或其他顺序维护。你可以通过简单调整两个指针，将新节点“挤入”正确位置。无论链表有多长，或者你希望新数据放在列表中的哪个位置，这都适用。如果你改用数组，则数组的大部分，在极端情况下甚至全部，都必须被复制，以便在正确位置为新值腾出空间。尽管定位指针 after_me 涉及一些开销，但向链表插入通常比向数组插入更高效。

## 删除节点

从链表中删除一个节点也非常简单。显示 13.10 说明了该方法。一旦指针 before 和 discard 已

### 显示 13.9 在链表中间添加节点的函数

### 函数声明

```
struct Node
{
   int data;
   Node *link;
};
typedef Node* NodePtr;
void insert(NodePtr after_me, int the_number);
//Precondition: after_me points to a node in a linked
//List.
//Postcondition: A new node containing the_number
//has been added after the node pointed to by after_me.
```

### 函数定义

```
void insert(NodePtr after_me, int the_number)
{
   NodePtr temp_ptr;
   temp_ptr = new Node;
   temp_ptr->data = the_number;
   temp_ptr->link = after_me->link;
   after_me->link = temp_ptr;
}
```

定位，删除节点所需的只是以下语句：

```
before->link = discard->link;
```

这足以从链表中删除该节点。但是，如果你不打算将此节点用于其他用途，则应销毁它并将其使用的内存返回到自由存储区；你可以通过调用 `delete` 来完成，如下所示：

```
delete discard;
```

## 陷阱：在动态数据结构中使用赋值运算符

如果 head1 和 head2 是指针变量，且 head1 指向链表的头节点，则以下语句将使 head2 指向同一个头节点，因此指向同一个链表：

```
head2 = head1;
```

### 显示 13.10 删除节点

- 1. 将指针 discard 定位到指向要删除的节点，并将指针 before 定位到指向要删除节点的前一个节点。

  ```
  2. before->link = discard->link;
  ```

  ![](img/5a11fc34633840a56950175c34ea4b9c_788_0.png)

  ```
  3. delete discard;
  ```

  ![](img/5a11fc34633840a56950175c34ea4b9c_788_1.png)

但是，你必须记住只有一个链表，而不是两个。如果你更改 head1 指向的链表，那么你也会更改 head2 指向的链表，因为它们是同一个链表。

如果 head1 指向一个链表，而你希望 head2 指向该链表的第二个完全相同的副本，则上述赋值语句将不起作用。相反，你必须逐个节点复制整个链表。或者，你可以重载赋值运算符 =，使其具有你想要的任何含义。重载 = 在第 11 章的小节“重载赋值运算符”中讨论。

## 自我测试练习

5. 为链表中的节点和指针编写类型定义。将节点类型命名为 NodeType，将指针类型命名为 PointerType。这些链表将是字母列表。

6. 链表通常通过给出指向列表中第一个节点的指针来表示，但空列表没有第一个节点。通常使用什么指针值来表示空列表？

7. 假设你的程序包含以下类型定义和指针变量声明：

```
struct Node
{
   double data;
   Node *next;
};
typedef Node* Pointer;
Pointer p1, p2;
```

假设 p1 指向链表上这种类型的一个节点。编写代码，使 p1 指向该链表上的下一个节点。（指针 p2 用于下一个练习，与本练习无关。）

8. 假设你的程序包含与自我测试练习 7 中相同的类型定义和指针变量声明。进一步假设 p2 指向链表上类型为 Node 的一个节点，且该节点不是列表上的最后一个节点。编写代码，删除 p2 指向的节点之后的节点。执行此代码后，链表应保持不变，只是链表上的节点少了一个。（提示：你可能需要声明另一个指针变量。）

9. 选择一个答案并解释它。

对于持有相同类型对象的大型数组和大型列表，在链表中已知位置的中间插入新对象与在数组中插入相比是

- a. 更高效
- b. 效率更低
- c. 大致相同
- d. 取决于两个列表的大小

