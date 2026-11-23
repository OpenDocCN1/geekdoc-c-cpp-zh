

## DISPLAY 13.3 向链表添加节点（第 2 部分，共 2 部分）

![](img/c90b04008604404dac5baf37159858ca_780_0.png)

## DISPLAY 13.4 在链表头部添加节点的函数

### 函数声明

```
struct Node
{
   int data;
   Node *link;
};
typedef Node* NodePtr;
void head_insert(NodePtr& head, int the_number);
/*Precondition: The pointer variable head points to
//the head of a linked list.
//Postcondition: A new list containing the_number
//has been added at the head of the linked list.
```

### 函数定义

```
void head_insert(NodePtr& head, int the_number)
{
   NodePtr temp_ptr;
   temp_ptr = new Node;
   temp_ptr->data = the_number;
   temp_ptr->link = head;
   head = temp_ptr;
}
```

你需要考虑列表可能为空的情况。例如，购物清单可能为空，因为本周没有东西可买。不包含任何内容的列表称为空列表。链表通过指向链表头节点的指针来命名，但空列表没有头节点。要指定空列表，你使用指针 NULL。如果指针变量 head 应该指向链表的头节点，而你想指示列表为空，则按如下方式设置 head 的值：

```
head = NULL;
```

每当你设计操作链表的函数时，都应始终检查它是否适用于空列表。如果不适用，你可能可以为空列表添加一种特殊情况。如果无法设计适用于空列表的函数，那么你的程序必须以其他方式处理空列表，或完全避免空列表。幸运的是，空列表通常可以像其他任何列表一样处理。例如，显示 13.4 中的函数 head_insert 是以非空列表为模型设计的，但检查会发现它对空列表也适用。

## 陷阱 丢失节点

你可能会想使用指针变量 head 而不是局部指针变量 temp_ptr 来构造新节点，从而为 head_insert（显示 13.4）编写函数定义。如果你尝试这样做，可能会按如下方式开始函数：

```
head = new Node;
head->data = the_number;
```

此时，新节点已构造，包含正确的数据，并由指针 head 指向，一切如预期。剩下要做的就是将列表的其余部分附加到此节点上，即设置下面给出的指针成员，使其指向原先列表的第一个节点。

```
head->link
```

显示 13.5 展示了新数据值为 12 时的情况。该插图揭示了问题。如果你按这种方式继续，将没有任何指针指向包含 15 的节点。由于没有命名指针指向它（或指向以该节点结尾的指针链），程序无法引用此节点。此节点下面的节点也丢失了。程序无法让指针指向这两个节点中的任何一个，也无法访问这些节点中的数据，更无法对这些节点执行任何其他操作。它根本无法引用这些节点。

这种情况会在程序运行期间占用内存。丢失节点的程序有时被认为存在“内存泄漏”。严重的内存泄漏可能导致程序内存耗尽，从而引起异常终止。更糟糕的是，普通用户程序中的内存泄漏（丢失节点）可能导致操作系统崩溃。为避免此类节点丢失，程序必须始终保持某个指针指向列表的头部，通常是像 head 这样的指针变量中的指针。

## DISPLAY 13.5 丢失的节点

![](img/c90b04008604404dac5baf37159858ca_782_0.png)

## 搜索链表

接下来，我们将设计一个函数来搜索链表，以定位特定节点。我们将使用与之前小节中相同的节点类型，称为 Node。（节点和指针类型的定义在显示 13.4 中给出。）我们设计的函数将有两个参数：一个用于链表，另一个用于要定位的整数。该函数将返回一个指针，指向第一个包含该整数的节点。如果没有节点包含该整数，函数将返回指针 NULL。这样，我们的程序可以通过检查函数返回的指针值是否不等于 NULL 来测试该整数是否在列表中。我们函数的函数声明和头注释如下：

```
NodePtr search(NodePtr head, int target);
//Precondition The pointer head points to the head of
//a linked list. The pointer variable in the last node
//is NULL. If the list is empty, then head is NULL.
//Returns a pointer that points to the first node that
//contains the target. If no node contains the target,
//the function returns NULL.
```

我们将使用一个名为 here 的局部指针变量来遍历列表并查找目标。在链表或任何其他由节点和指针组成的数据结构中，移动的唯一方法是遵循指针。因此，我们将从 here 指向第一个节点开始，沿着每个节点的指针从一个节点移动到下一个节点。这种技术在显示 13.6 中有图示。由于空列表会带来一些小问题，会使我们的讨论变得混乱，我们最初将假设链表至少包含一个节点。稍后我们会回来确保该算法也适用于空列表。这种搜索技术产生了以下算法：

## search 函数的伪代码

```
Make the pointer variable here point to the head node (that is, first node) of the linked list.
while (here is not pointing to a node containing target
and here is not pointing to the last node)
{
 Make here point to the next node in the list.
}
if (the node pointed to by here contains target)
 return here;
else
 return NULL;
```

为了将指针 here 移动到下一个节点，我们必须从可用的命名指针角度来思考。下一个节点是 here 当前指向的节点的指针成员所指向的节点。here 当前指向的节点的指针成员由表达式 here->link 给出。

要将 here 移动到下一个节点，我们希望更改 here，使其指向上述命名指针（成员）变量所指向的节点。因此，以下语句将把指针 here 移动到列表中的下一个节点：
here = here->link;

将这些部分组合在一起，得出了算法伪代码的以下改进版本：

## search 函数的代码初步版本

```
here = head;
while (here->data != target && here->link != NULL)
 here = here->link;
if (here->data == target)
 return here;
else
 return NULL;
```

请注意 while 语句中的布尔表达式。我们通过测试成员变量 here->link 是否不等于 NULL 来检查 here 是否未指向最后一个节点。

## DISPLAY 13.6 搜索链表

![](img/c90b04008604404dac5baf37159858ca_784_0.png)

我们仍然需要回头处理空列表。如果我们检查代码，会发现空列表存在问题。如果列表为空，则 here 等于 NULL，因此以下表达式未定义：

```
here->data
here->link
```

当 here 为 NULL 时，它不指向任何节点，因此没有名为 data 的成员，也没有名为 link 的成员。因此，我们将空列表作为一种特殊情况处理。完整的函数定义在显示 13.7 中给出。

## DISPLAY 13.7 在链表中定位节点的函数

### 函数声明

```
struct Node
{
   int data;
   Node *link;
};
typedef Node* NodePtr;
NodePtr search(NodePtr head, int target);
//Precondition: The pointer head points to the head of
//a linked list. The pointer variable in the last node
//is NULL. If the list is empty, then head is NULL.
//Returns a pointer that points to the first node that
//contains the target. If no node contains the target,
//the function returns NULL.
```

### 函数定义

```
//Uses cstddef:
NodePtr search(NodePtr head, int target)
{
   NodePtr here = head;
   if (here == NULL)
   {
      return NULL;
   }
   else
   {
      while (here->data != target &&
             here->link != NULL)
      here = here->link;
      if (here->data == target)
         return here;
      else
         return NULL;
   }
}

