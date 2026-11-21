

```cpp
public:
    virtual const char* what() const noexcept { return "Stack is empty"; }
};
//******************************************************************************************
template<typename T>
class stack{
private:
    std::vector<T> store;
    std::mutex l;
public:
    bool empty();
    int size();
    void push(T &);
    T pop();
};
template<typename T> bool stack<T>::empty()
{
    std::lock_guard<std::mutex> lg(l);
    return store.empty();
}
template<typename T> int stack<T>::size()
{
    std::lock_guard<std::mutex> lg(l);
    return store.size();
}
template<typename T> void stack<T>::push(T &i)
{
    std::lock_guard<std::mutex> lg(l);
    store.push_back(i);
}
template<typename T> T stack<T>::pop()
{
    std::lock_guard<std::mutex> lg(l);
    if(store.size()==0)
        throw empty_stack();
    T temp = std::move(store.at(store.size()-1));
    store.pop_back();
    return std::move(temp);
}
```

遵循 C++ 标准库 stack 类模板的传统，该模板被指定为 *容器适配器*，我们的类依赖 vector 来实际存储数据。由于每个方法在尝试对结构进行任何更改或检查之前，都会通过互斥锁（定义于第 12 行）锁定栈，因此不存在竞态条件的可能性。

![](img/3bb2d26f75394d1c5a3c31f11b290faf_205_0.png)

图 4.1 当 top() 和 pop() 栈调用被中断时产生的竞态条件示例。

然而，上述方法中有一个明显的缺失：top() 缺失。相反，pop() 充当了 top 和 pop 的组合，通过移除并返回栈顶元素，在栈为空时抛出异常（第 41-42 行）。这种省略是出于必要，因为拥有独立的 top 和 pop 方法会引入竞态条件，如图 4.1 所示。

除了缺少 top 方法这一小小不便之外，实现一个线程安全的栈似乎相当直接。我们甚至可以修改/增强 pop 的语义，使线程等待元素被压入栈中，如下所示：

清单 4.2：允许“推入线程”和“弹出线程”之间进行信号传递的并发栈。

```cpp
// File : stack_coarse_v2.hpp

template <typename T>
class stack{
private:
    std::condition_variable c;
    ...
};

template <typename T> void stack<T>::push(T & i)
{
    std::lock_guard<std::mutex> lg(l);
    store.push_back(i);
    c.notify_one();
}

template <typename T> T stack<T>::pop()
{
    std::unique_lock<std::mutex> ul(l) ;
    while (store.size() == 0)
        c.wait(ul);
    T temp = std::move(store.at(store.size() - 1));
    store.pop_back();
    return std::move(temp);
}
```

然而，我们的栈是一个特例：方法执行时间很短，在大多数场景下强制互斥不会牺牲性能。但想象一下，有一个包含数百万个节点的链表，正被多个线程搜索。

因此，虽然使用互斥锁封装常规非并发容器（如 `list`、`deque` 等）并调节其方法访问相当容易，但这种为单个线程独占使用而锁定整个结构的粗粒度方法很快就会失去吸引力。

在以下部分中，我们将探讨四种适用于不同使用场景的替代设计：

- **细粒度同步**：结构可以由多个不需要同时锁定的组件组成。在这种设计中，我们有选择地锁定相关部分，可能允许更多线程访问该结构。
- **乐观同步**：锁定保留用于操作的最终阶段。例如，搜索列表将在不加锁的情况下完成。只有在找到项目后，才会获取锁并执行检查，以确保在搜索期间该项目未被修改（例如，被删除）。
- **惰性同步**：某些操作可以分为几个阶段。例如，删除节点可以通过将其标记为已移除来在逻辑上执行。需要锁定的物理移除可以较少频繁地发生。
- **非阻塞同步**：使用原子操作来避免竞态条件，而无需锁定。

介绍的非阻塞同步方法可以是无锁或无等待。无锁方法保证至少有一些调用它的线程可以在有限步数内完成。因此，虽然有些线程可能会饥饿，但总体上系统在进展。另一方面，无等待方法保证所有调用它的线程都可以在有限步数内完成。显然，满足无等待条件比满足无锁条件更难。

以下部分讨论的简单数据结构基于两种设计替代方案实现：使用指针或使用数组。后者允许更快的内存管理，但会创建“有界”结构，即由底层数组施加上限大小的结构。另一方面，使用指针允许“无界”结构，但在内存管理方面可能会出问题，尤其是在需要释放或重用节点时。在两种情况下，我们都使用哨兵节点，即结构开头和结尾（如需要）的占位符，允许优雅地处理特殊情况，例如空结构。

图 4.2 展示了这两种设计替代方案在整数有序列表中的示例。假设要存储在列表中的 32 位数字范围为 [0, 10]，我们可以使用 -1 和 2^31 - 1 作为哨兵值。基于数组的表示仍在每个节点中使用“next”字段，以避免在添加/删除操作期间移动数据，但“指针”现在是数组索引。

![](img/3bb2d26f75394d1c5a3c31f11b290faf_207_0.png)

图 4.2 非负整数的有序列表，实现为 (a),(b) 使用指针的链表，以及 (c),(d) 节点数组。在 (a) 和 (c) 中，我们有一个空列表，而在 (b) 和 (d) 中，我们包含两个数字。

基于数组的表示中缺少的组件是关于空闲节点管理的部分。这和其他细节将在以下部分中进行探讨。

## 4.2 基于锁的结构

### 4.2.1 队列

C++ 标准库 queue 类模板与 stack 同样是一种容器适配器。但是，如果我们要允许多个线程并发访问队列，就不能满足于黑盒，而必须提供自己的实现。为了避免栈在图 4.1 中突出显示的问题，我们不考虑实现独立的 front 和 back 方法，这些方法仅查询相应的项目。

![](img/3bb2d26f75394d1c5a3c31f11b290faf_208_0.png)

图 4.3 (a) 空队列。(b) 插入项目 20 和 6 后的 `queue<int>`。

我们的实现基于链表。由于操作仅在列表的两个端点上进行，我们需要两个独立的锁，一个用于头，一个用于尾。这种分离可以使并发访问队列的线程数量翻倍。唯一的复杂情况发生在队列为空时，此时队列的头和尾都需要修改。

为了避免这种特殊情况，我们在队列构造函数中引入了一个哨兵节点，即一个空节点，其存在只是为了保持 `head` 和 `tail` 指针不纠缠。队列的节点布局如图 4.3 所示。

代码如下所示：

```cpp
// File: queue_fine.hpp

template <typename T>
class queue {
private:
    template <typename W>
    struct Node {
        W data;
        std::unique_ptr<Node<W>> next;
    };

    std::unique_ptr<Node<T>> head;
    Node<T>* tail;
    std::mutex htl, ttl;
    std::atomic<int> numItems = 0;

public:
    bool empty();
    void push_back(T &);
    T pop_front();
};
```

