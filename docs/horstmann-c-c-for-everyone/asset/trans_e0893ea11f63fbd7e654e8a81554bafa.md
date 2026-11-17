

```cpp
string WorkOrder::get_description() const
{
    return description;
}

bool operator<(WorkOrder a, WorkOrder b)
{
    return a.get_priority() < b.get_priority();
}

int main()
{
    priority_queue<WorkOrder> tasks;
    tasks.push(WorkOrder(2, "Shampoo carpets"));
    tasks.push(WorkOrder(3, "Empty trash"));
    tasks.push(WorkOrder(2, "Water plants"));
    tasks.push(WorkOrder(1, "Remove pencil sharpener shavings"));
    tasks.push(WorkOrder(4, "Replace light bulb"));
    tasks.push(WorkOrder(9, "Fix overflowing sink"));
    tasks.push(WorkOrder(1, "Clean coffee maker"));
    tasks.push(WorkOrder(5, "Order cleaning supplies"));

    while (tasks.size() > 0)
    {
        WorkOrder task = tasks.top();
        tasks.pop();
        cout << task.get_priority() << " - "
             << task.get_description() << endl;
    }

    return 0;
}
```

# Program Run

9 - Fix overflowing sink
5 - Order cleaning supplies
4 - Replace light bulb
3 - Empty trash
2 - Water plants
2 - Shampoo carpets
1 - Remove pencil sharpener shavings
1 - Clean coffee maker

![](img/a735f9b626e35f219906b2e4385b73b7_622_0.png)

- 16. 控制用户界面中事件的软件将事件保存在一种数据结构中。每当发生鼠标移动或重绘请求等事件时，就会添加该事件。事件根据其重要性被检索。哪种C++容器类型适用于此应用程序？

- 17. 我们本可以如何使用map来实现本节中的pqueue.cpp程序？

- 18. 使用优先队列而不是将优先级值映射到任务的map有什么优势？

立即练习 现在你可以尝试本章末尾的练习：R14.15，P14.14。

## 专题 14.3

### 离散事件模拟

![](img/a735f9b626e35f219906b2e4385b73b7_623_0.png)

优先队列的一个经典应用是一种称为离散事件模拟的模拟类型。事件有一个计划发生的时间和一个动作。

```cpp
class Event
{
public:
   double get_time() const;
   virtual void act();
   ...
};
```

你可以为每种事件类型派生Event类的子类。例如，到达事件可以表示客户的到达，离开事件可以表示客户正在离开。每个派生类都重写act函数。该函数在事件计划的时间被调用。

考虑离开事件的act函数。它将把客户从其当前位置（可能是一张桌子或一个收银台，具体取决于模拟）移除。该位置现在可供另一位客户使用。act函数将找到这样的客户（可能在等待客户的队列中）。最后，act函数为该客户在未来的某个（通常是随机）时间生成一个离开事件。以这种方式，随着模拟的演进，会生成新事件。

现在考虑一个到达事件。其act函数处理新客户正在到达这一事实。如果有空间为客户提供服务，那么act函数应将客户放置在一个空闲位置（例如桌子或收银台），并为该客户在未来的某个时间安排一个离开事件。此外，为了模拟客户的稳定流动，act函数还应为另一位客户安排一个到达事件。

模拟的核心是事件循环。该循环从等待事件的优先队列中获取下一个事件。两个事件根据其时间进行比较。比较被反转，因此最高优先级的元素是计划时间最早的那个。事件可以以任何顺序插入，但会根据其时间按顺序移除。每移除一个事件，“系统时钟”就会推进到该事件的时间，并执行该事件的虚拟act函数。

```cpp
while (event_queue.size() > 0)
{
   Event* next_event = event_queue.top();
   current_time = next_event->get_time();
   next_event->act(); // Typically adds new events
   delete next_event;
}
```

在定义事件队列时，我们面临一个技术问题。事件队列持有指向派生类实例的Event*指针。由于指针已经定义了<运算符，我们无法定义一个按时间戳比较Event*指针的operator<。相反，我们为此目的定义了一个函数：

```cpp
bool event_less(const Event* e1, const Event* e2)
{
   return e1->get_time() > e2->get_time();
   // The earliest event should have the largest priority
}
```

然后我们告诉优先队列使用这个比较函数：

```cpp
priority_queue<Event*, vector<Event*>,
   bool (*)(const Event*, const Event*)> event_queue(event_less);
```

练习14.16要求你模拟银行中的客户。此类模拟在实践中很重要，因为它们为业务经理提供了有价值的信息。例如，假设你预计每小时有60位客户，每位客户需要与出纳员交谈平均5分钟。雇佣5名出纳员应该足以服务所有客户，但如果你运行模拟，可能会发现平均客户需要在队列中等待大约10分钟。通过运行模拟，你可以确定不满意的客户和空闲出纳员之间的权衡。

## 14.5 堆

堆是一种几乎完全的树，其中所有节点的值都至少与其后代的值一样大。

堆（或者，为了更清晰，最大堆）是一种具有两个特殊属性的二叉树：

- 1. 堆是*几乎完全*的：所有节点都被填充，除了最后一级可能缺少向右的一些节点（参见图12）。
- 2. 树满足*堆属性*：所有节点存储的值都至少与其后代存储的值一样大（参见图13）。

很容易看出，堆属性确保树中最大的元素存储在根节点中。

![](img/a735f9b626e35f219906b2e4385b73b7_624_0.png)

![](img/a735f9b626e35f219906b2e4385b73b7_624_1.png)

堆表面上与二叉搜索树相似，但有两个重要区别：

- 1. 堆的形状非常规整。二叉搜索树可以有任意形状。

- 2. 在堆中，左子树和右子树都存储比根元素小的元素。相比之下，在二叉搜索树中，较小的元素存储在左子树，较大的元素存储在右子树。

假设我们有一个堆并想要插入一个新元素。插入后，堆属性应再次得到满足。以下算法执行插入操作（参见图14）。

- 1. 首先，在树的末尾添加一个空位。

- 2. 接下来，如果空位的父节点比要插入的元素小，则降级该父节点。也就是说，将父节点的值移入空位，并将空位向上移动。只要空位的父节点比要插入的元素小，就重复此降级过程。

- 3. 此时，要么空位位于根节点，要么空位的父节点比要插入的元素大。将元素插入空位。

图14 向堆中插入元素

![](img/a735f9b626e35f219906b2e4385b73b7_625_0.png)

图14（续）
向堆中插入元素

![](img/a735f9b626e35f219906b2e4385b73b7_626_0.png)

![](img/a735f9b626e35f219906b2e4385b73b7_626_1.png)

![](img/a735f9b626e35f219906b2e4385b73b7_626_2.png)

我们不会考虑从堆中移除任意节点的算法。我们将移除的唯一节点是根节点，它包含堆中所有值的最大值。

图15展示了该算法的运行过程。

- 1. 提取根节点的值。

- 2. 将堆中最后一个节点的值移入根节点，并移除最后一个节点。现在根节点可能违反堆属性，因为它的一个或两个子节点可能更大。

- 3. 提升根节点较大的子节点。（参见图15续。）现在根节点再次满足堆属性。对被降级的子节点重复此过程。也就是说，提升其较大的子节点。继续直到被降级的子节点没有更大的子节点。堆属性现在再次得到满足。此过程称为“修复堆”。

![](img/a735f9b626e35f219906b2e4385b73b7_627_0.png)

图15 从堆中移除最大元素

