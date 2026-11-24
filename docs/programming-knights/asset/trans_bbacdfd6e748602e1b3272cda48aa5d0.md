

## 17.4 链表：插入

为了构建链表，我们必须能够将项目插入到现有链表中。通常，列表最初为空，并向其中插入值。为了使初始插入正常工作，重要的是将初始列表设置为 NULL，因为这是我们检测空列表的方式。此外，始终显式地将列表的最后一个节点设置为 NULL 也很重要，因为我们将使用该 NULL 值来检查是否到达了列表的末尾。

### 向头部插入

在某些链表中，项目的存储顺序无关紧要。在这种情况下，插入操作最高效的做法是将项目插入到列表的前面，因为不需要遍历到现有列表的末尾来插入项目。将项目插入到现有链表前面所需的时间是常数。也就是说，它不取决于现有列表的大小。无论现有列表有多长，我们的代码都会执行相同数量的步骤。

我们的策略如下：

- 1) 创建一个新节点以插入到列表中，用于存储我们想要插入的项目。将使用 malloc 来创建这个新节点。
- 2) 将所需值存储到这个新节点中。
- 3) 通过更改新节点的 next 指针，将这个新节点连接到现有列表的前面。
- 4) 由于我们正在编写一个函数来执行此任务，并且该函数无法更改调用函数中的指针，因此我们必须返回生成的链表的新头部。调用 insert 的函数必须存储这个返回值。（这将在稍后说明。）

首先，让我们查看此函数的代码：

```
struct node* insert_front(struct node *front, int num) {
    struct node *temp;

    // Create the new node.
    temp = (struct node*)malloc(sizeof(struct node));

    // Store the new data in this node.
    temp->data = num;

// Link this new node to the original list.
temp->next = front;

// Return the new head of the list.
return temp;
}
```

从字面上看，我们策略中的列表与此函数中的四行实质性代码之间存在一一对应关系。

让我们跟踪一下此函数从 main 函数调用的一个示例。

让我们假设在 main 中我们创建了一个指向名为 my_list 的链表前面的指针，并且 my_list 指向一个包含三个值 3、1 和 7 的列表，如我们之前的示例所示。从这个位置来看，考虑来自 main 的以下函数调用：

```
my_list = insert_front(my_list, 4);
```

在函数调用之前，图片如下：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_477_0.png)

函数调用后立即，我们的图片将如下所示：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_477_1.png)

在 malloc 行之后，我们有：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_477_2.png)

以下两行代码会产生此图片：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_478_0.png)

此时，我们将 temp 返回到 main。从那里，main 重新分配 my_list 以指向函数期间 temp 所指向的内容。当此赋值完成时，insert_front 中的所有变量都已消失，但动态分配的内存（存储 4 的节点）仍然存在，main 中的最终图片如下所示：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_478_1.png)

因此，函数完成后，我们已将所需项目插入到原始列表的前面。如果原始列表为空，请注意此函数仍然有效，因为在函数调用之前 my_list 将指向 NULL。考虑 main 中的以下代码行：

```
struct node* my_list = NULL;
my_list = insert_front(my_list, 7);
```

在函数中运行代码行 temp->next = front; 后，图片如下所示：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_478_2.png)

关键在于，当 insert_front 完成时，由于 my_list 最初为 NULL，现在存储 7 的节点的 next 组件将为 NULL。从这个示例中，我们可以清楚地看到多次调用此函数将如何构建列表。

### 按顺序插入

将项目插入到链表前面的机制已经讨论过了。现在，我们必须利用这些信息来创建一个按顺序将项目插入到链表中的函数。关键思想是，我们需要使用一个辅助指针（iter）来遍历我们的列表。特别是，我们需要该辅助指针最终位于我们想要插入新节点的节点之前。考虑下面的示例，我们正在将存储 7 的节点插入到显示的列表中：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_479_0.png)

请注意，最终，我们需要将 5 的 next 指针移动到 temp。如果 iter 指向 9，我们将无法访问 5 的 next 指针，因此这正是我们希望 iter 指向的位置。

从这一点开始，我们需要做两个更改：

- (1) 使 temp 的 next 指向 9（即 iter->next）
- (2) 使 iter 的 next 指向 7（即 temp）

处理 (1) 的代码行是

```
temp->next = iter->next;
```

![](img/bbbd8c71a6bd5bba7787e429c04163d6_479_1.png)

现在，让我们看看 (2) 的效果：

```
iter->next = temp;
```

![](img/bbbd8c71a6bd5bba7787e429c04163d6_480_0.png)

现在我们已经解决了这个问题，唯一要处理的问题是如何将 iter 移动到正确的位置。由于它需要移动到“前一个位置”，我们需要在选择移动 iter 之前实际查看 iter->next->data。假设我们的列表不是 NULL，以下代码将有效：

```
iter = front;
while (iter->next != NULL && iter->next->value < num)
    iter = iter->next;
```

请注意这里短路求值的关键用法。特别是，如果 iter->next 是 NULL，我们永远不会求值 iter->next->value。如果我们要插入的值大于列表中的所有值，那么 iter 将简单地指向 front 指向的列表中的最后一个值。

现在我们已经了解了所有这些具体细节，我们可以将这些想法与之前关于将项目插入列表前面的想法相结合，来创建一个按顺序将项目插入链表的函数。以下是该函数任务的分解：

- (1) 创建一个新节点以存储要插入的项目。
- (2) 处理向空列表插入的情况。（在这里，我们必须返回指向列表新前面的指针。）
- (3) 处理将项目插入为列表第一个元素的情况。（在这种情况下，我们也必须返回指向列表新前面的指针。）

如果我们已经越过了这一点，我们知道我们必须将新项目插入到列表中间（或末尾）的某个位置。以下是这些步骤：

- (4) 将我们的 iter 指针移动到我们要插入的节点的前一个节点。
- (5) 将要插入的节点连接到列表。
- (6) 将 iter 指针连接到要插入的节点。
- (7) 返回列表的原始前面。

```
struct node* insert_inorder(struct node *front, int num) {
    struct node *temp;
    struct node *iter;

    // Create the new node.
    temp = (struct node*)malloc(sizeof(struct node));
    temp->data = num;
    temp->next = NULL;

    // Take care of case inserting into an empty list.
    if (front == NULL)
        return temp;

    if (num < front->value) {
        temp->next = front;
        return temp;
    }

    // Start iter at the front of the linked list.
    iter = front;

    // Use front to iterate to the right spot to insert temp.
    while (iter->next != NULL && iter->next->value < num)
        iter = iter->next;

    // Patch temp to rest of the list.
    temp->next = iter->next;

    // Patch temp fully into the list by linking to it.
    iter->next = temp;

    // Return a pointer to the front of the list.
    return front;
}
```

## 17.5 链表：删除

在本章的开头部分，我们了解到每个 malloc 都应该有一个相应的 free。因此，最终，一旦使用完链表，列表中每个节点的内存都应该被释放。此外，在链表的生命周期中，想要从列表中删除一些节点是完全合理的。想象将电话簿存储在链表中。随着时间的推移，一些新朋友的

