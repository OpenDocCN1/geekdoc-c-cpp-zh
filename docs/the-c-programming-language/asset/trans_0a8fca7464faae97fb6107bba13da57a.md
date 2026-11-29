

### 31.5.1 stack

```cpp
public:
    explicit stack(const C&); // 从容器复制
    explicit stack(C&& = C());    // 从容器移动

    // 默认的复制、移动、赋值、析构函数

    template<typename A>
        explicit stack(const A& a);    // 默认容器，分配器 a
    template<typename A>
        stack(const C& c, const A& a);    // 元素来自 c，分配器 a
    template<typename A>
        stack(C&&, const A&);
    template<typename A>
        stack(const stack&, const A&);
    template<typename A>
        stack(stack&&, const A&);

    bool empty() const { return c.empty(); }
    size_type size() const { return c.size(); }
    reference top() { return c.back(); }
    const_reference top() const { return c.back(); }
    void push(const value_type& x) { c.push_back(x); }
    void push(value_type&& x) { c.push_back(std::move(x)); }
    void pop() { c.pop_back(); }    // 弹出最后一个元素

    template<typename... Args>
    void emplace(Args&&... args)
    {
        c.emplace_back(std::forward<Args>(args)...);
    }

    void swap(stack& s) noexcept(noexcept(swap(c, s.c)))
    {
        using std::swap;    // 确保使用标准 swap()
        swap(c,s.c);
    }
protected:
    C c;
};
```

也就是说，`stack` 是一个接口，用于访问作为模板参数传递给它的类型的容器。`stack` 从接口中移除了容器上的非堆栈操作，并提供了惯用名称：`top()`、`push()` 和 `pop()`。

此外，`stack` 提供了通常的比较运算符（`==`、`<` 等）和一个非成员 `swap()`。

默认情况下，`stack` 使用 `deque` 来存储其元素，但任何提供 `back()`、`push_back()` 和 `pop_back()` 的序列都可以使用。例如：

```cpp
stack<char> s1;            // 使用 deque<char> 来存储元素
stack<int, vector<int>> s2; // 使用 vector<int> 来存储元素
```

通常，**vector** 比 **deque** 速度更快，且占用更少的内存。

元素通过底层容器上的 **push_back()** 添加到 **stack** 中。因此，只要机器上仍有内存可供容器获取，**stack** 就不会“溢出”。另一方面，**stack** 可能会下溢：

```cpp
void f()
{
    stack<int> s;
    s.push(2);
    if (!s.empty()) {        // 下溢是可以预防的
        // 不要弹出
    }
    else {                  // 但并非不可能发生
        // 没问题：s.size() 变为 0
        s.pop();
        // 未定义的效果，很可能很糟糕
        s.pop();
    }
}
```

我们不会通过 **pop()** 一个元素来使用它。相反，访问 **top()**，然后当它不再需要时再 **pop()** 掉它。这并不太麻烦，当不需要 **pop()** 时可以更高效，并且大大简化了异常保证的实现。例如：

```cpp
void f(stack<char>& s)
{
    if (s.top()=='c') s.pop(); // 可选地移除可选的 'c'
    // ...
}
```

默认情况下，**stack** 依赖于其底层容器的分配器。如果那还不够，有一些构造函数可以提供另一个分配器。

### 31.5.2 queue

定义在 `<queue>` 中，**queue** 是一个容器的接口，允许在 **back()** 处插入元素并在 **front()** 处提取元素：

```cpp
template<typename T, typename C = deque<T>>
class queue {          // §30.2.3.1
    // ... 类似于 stack ...
    void pop() { c.pop_front();}    // 弹出第一个元素
};
```

队列似乎出现在每个系统的某个地方。可以为类似以下简单基于消息的系统定义一个服务器：

```cpp
void server(queue<Message>& q, mutex& m)
{
    while (!q.empty()) {
        Message mess;
        {    lock_guard<mutex> lck(m);    // 在提取消息时锁定
            if (q.empty()) return;         // 其他人已经获取了消息
            mess = q.front();
            q.pop();
        }
        // 处理请求
    }
}
```

### 31.5.3 priority_queue

priority_queue 是一种队列，其中每个元素都被赋予一个优先级，该优先级控制元素成为 top() 的顺序。priority_queue 的声明与 queue 的声明非常相似，但增加了用于处理比较对象和几个从序列初始化的构造函数的内容：

```cpp
template<typename T, typename C = vector<T>, typename Cmp = less<typename C::value_type>>
class priority_queue {    // §iso.23.6.4
protected:
   C c;
   Cmp comp;
public:
   priority_queue(const Cmp& x, const C&);
   explicit priority_queue(const Cmp& x = Cmp(), C&& = C());
   template<typename In>
      priority_queue(In b, In e, const Cmp& x, const C& c);    // 将 [b:e) 插入 c
   // ...
};
```

priority_queue 的声明位于 `<queue>` 中。

默认情况下，priority_queue 简单地使用 < 运算符比较元素，top() 返回最大的元素：

```cpp
struct Message {
   int priority;
   bool operator<(const Message& x) const { return priority < x.priority; }
   // ...
};
```

```cpp
void server(priority_queue<Message>& q, mutex& m)
{
    while (!q.empty()) {
        Message mess;
        {
            lock_guard<mutex> lk(m);    // 在提取消息时持有锁
            if (q.empty()) return;    // 其他人已经获取了消息
            mess = q.top();
            q.pop();
        }
        // 处理最高优先级的请求
    }
}
```

这与 `queue` 版本（§31.5.2）的不同之处在于，具有较高优先级的 `Messages` 将首先得到处理。具有相同优先级的元素到达队列头部的顺序是未定义的。如果一个元素的优先级不低于另一个元素，则两个元素被视为具有相同优先级（§31.2.2.1）。

保持元素有序并非免费，但也不应该昂贵。实现 `priority_queue` 的一种有用方法是使用树结构来跟踪元素的相对位置。这使得 `push()` 和 `pop()` 的成本都为 `O(log(n))`。`priority_queue` 几乎肯定是使用 `heap`（堆）实现的（§32.6.4）。

## 31.6 建议

- [1] STL 容器定义了一个序列；§31.2。
- [2] 使用 `vector` 作为你的默认容器；§31.2，§31.4。
- [3] 插入运算符，如 `insert()` 和 `push_back()`，在 `vector` 上通常比在 `list` 上更高效；§31.2，§31.4.1.1。
- [4] 对于通常为空的序列，使用 `forward_list`；§31.2，§31.4.2。
- [5] 在性能方面，不要相信你的直觉；要测量；§31.3。
- [6] 不要盲目相信渐近复杂度度量；有些序列很短，单个操作的成本可能会有巨大差异；§31.3。
- [7] STL 容器是资源句柄；§31.2.1。
- [8] `map` 通常实现为红黑树；§31.2.1，§31.4.3。
- [9] `unordered_map` 是一个哈希表；§31.2.1，§31.4.3.2。
- [10] 要成为 STL 容器的元素类型，类型必须提供复制或移动操作；§31.2.2。
- [11] 当需要保留多态行为时，使用指针或智能指针的容器；§31.2.2。
- [12] 比较操作应实现严格弱序；§31.2.2.1。
- [13] 通过引用传递容器，按值返回容器；§31.3.2。
- [14] 对于容器，使用 `()` 初始化器语法用于大小，使用 `{}` 初始化器语法用于元素列表；§31.3.2。
- [15] 对于容器的简单遍历，使用 `range-for` 循环或一对 begin/end 迭代器；§31.3.4。
- [16] 在不需要修改容器元素的地方，使用 `const` 迭代器；§31.3.4。
- [17] 使用 `auto` 在使用迭代器时避免冗长和拼写错误；§31.3.4。
- [18] 使用 `reserve()` 避免使指向元素的指针和迭代器失效；§31.3.3，§31.4.1。
- [19] 没有测量时，不要假设 `reserve()` 的性能好处；§31.3.3。
- [20] 对容器使用 `push_back()` 或 `resize()`，而不是对数组使用 `realloc()`；§31.3.3，§31.4.1.1。
- [21] 不要使用指向调整大小后的 `vector` 或 `deque` 的迭代器；§31.3.3。
- [22] 必要时，使用 `reserve()` 使性能可预测；§31.3.3。
- [23] 不要假设 `[]` 进行范围检查；§31.2.2。
- [24] 当你需要保证范围检查时，使用 `at()`；§31.2.2。
- [25] 使用 `emplace()` 以简化表示法；§31.3.7。

