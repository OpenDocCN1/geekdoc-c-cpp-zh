
template <
    class elementType,
    class Container = deque<elementType>
> class Stack;

参数 `elementType` 是栈收集的对象类型。第二个模板参数 `Container` 是栈的默认底层容器实现类。`std::deque` 是栈内部数据存储的默认值，可以被 `std::vector` 或 `std::list` 替换。因此，整数栈的实例化如下：

```
std::stack<int> numsInStack;
```

如果要创建任意类型对象的栈，例如 `Tuna`，请使用以下内容：

```
std::stack<Tuna> tunasInStack;
```

要创建使用不同底层容器的栈，请使用：

```
std::stack<double, vector<double>> doublesStackedInVec;
```

清单 24.1 演示了不同的实例化技术。

### 输入

### 清单 24.1 实例化 STL 栈

```
0: #include <stack>
1: #include <vector>
2:
3: int main()
4: {
5:     using namespace std;
6:
7:     // A stack of integers
8:     stack<int> numsInStack;
9:
10:    // A stack of doubles
11:    stack <double> dblsInStack;
12:
13:    // A stack of doubles contained in a vector
14:    stack<double, vector<double>> doublesStackedInVec;
15:
16:    // initializing one stack to be a copy of another
17:    stack<int> numsInStackCopy(numsInStack);
18:
19:    return 0;
20: }
```

### 输出

此代码片段不产生任何输出

### 分析

本示例不产生任何输出，但演示了 STL 栈容器的模板实例化。第 8 行和第 11 行分别实例化了两个栈对象，用于保存 int 和 double 类型的元素。第 14 行也实例化了一个 double 栈，但指定了第二个模板参数——栈内部应使用的集合类类型，即 vector。如果未提供此第二个模板参数，栈会自动默认使用 std::deque。最后，第 17 行演示了一个栈对象可以作为另一个栈对象的副本构造。

## 栈成员函数

栈会调整另一个容器（如 deque、list 或 vector），通过限制元素的插入或删除方式来实现其功能，以提供严格符合栈式机制预期的行为。表 24.1 描述了栈类的公共成员函数，并演示了它们在整数栈上的用法。

表 24.1 std::stack 的常用成员函数

| 函数 | 描述 | 示例 |
|---|---|---|
| push() | 在栈顶插入一个元素 | numsInStack.push(25); |
| pop() | 移除栈顶的元素 | numsInStack.pop(); |
| empty() | 测试栈是否为空；返回 bool | if (numsInStack.empty()) DoSomething(); |
| size() | 返回栈中元素的数量 | size_t numElements = numsInStack.size(); |
| top() | 获取栈中最顶部元素的引用 | cout << "Element at the top = " << numsInStack.top(); |

如表所示，栈的公共成员函数仅公开允许在符合栈行为的位置进行插入和删除的方法。也就是说，即使底层容器可能是 deque、vector 或 list，该容器的功能也未被暴露，以强制执行栈的行为特征。

### 使用 push() 和 pop() 在栈顶进行插入和删除

元素的插入是通过使用成员方法 stack<T2>::push() 完成的：

```
numsInStack.push(25); // 25 is atop the stack
```

栈按定义允许访问栈顶的元素。你使用成员方法 top()：

```
cout << numsInStack.top() << endl;
```

### 输入

### 清单 24.2 使用整数栈

```
0: #include <stack>
1: #include <iostream>
2: 
3: int main()
4: {
5:     using namespace std;
6:     stack<int> numsInStack;
7:     // push: insert values at top of the stack
8:     cout << "Pushing (25, 10, -1, 5) on stack in that order:\n";
9:     numsInStack.push(25);
10:    numsInStack.push(10);
11:    numsInStack.push(-1);
12:    numsInStack.push(5);
13:    
14:    cout << "Stack contains " << numsInStack.size() << " elements\n";
15:    while(numsInStack.size() != 0)
16:    {
17:        cout << "Popping topmost element: " << numsInStack.top() << endl;
18:        numsInStack.pop(); // pop: removes topmost element
19:    }
20:    
21:    if(numsInStack.empty()) // true: due to previous pop()s
22:        cout << "Popping all elements empties stack!\n";
23:    
24:    return 0;
25: }
```

### 输出

按该顺序将 (25, 10, -1, 5) 压入栈中：
栈中包含 4 个元素
弹出最顶部元素：5
弹出最顶部元素：-1
弹出最顶部元素：10
弹出最顶部元素：25
弹出所有元素后栈为空！

### 分析

本示例首先通过在第 9 行至第 13 行使用 stack::push() 函数将数字插入到整数栈 numsInStack 中。然后它通过使用 stack::pop() 删除元素。由于栈仅允许访问最顶部的元素，栈顶元素可以使用成员方法 stack::top() 访问，如第 18 行所示。可以通过使用 stack::pop() 一次从栈中删除一个元素，如第 19 行所示。围绕它的 while 循环确保 pop() 操作重复执行，直到栈为空。从被弹出元素的顺序可以看出，最后插入的元素最先被弹出，演示了栈典型的 LIFO 行为。

清单 24.2 演示了栈类的五个成员函数。请注意，push_back() 和 insert()（这些函数可用于所有作为栈类底层容器使用的 STL 顺序容器）不可用作栈的公共成员函数。迭代器也是如此，迭代器可帮助你查看容器中不在顶部的元素。栈仅公开栈顶元素，不公开其他内容。

## 使用 STL queue 类

在 STL 中，queue 是一个模板类，需要包含头文件 <queue>。它是一个泛型类，仅允许在末尾插入元素，仅允许在前端移除元素。队列不允许访问或检查中间的元素；但是，可以访问开头和结尾的元素。从某种意义上说，std::queue 的行为与超市收银台排队的人群非常相似。

## 实例化队列

std::queue 定义为

```
template <
    class elementType,
    class Container = deque<elementType>
> class queue;
```

在这里，elementType 是队列对象收集的元素类型。Container 是 std::queue 类用于维护其数据的集合类型。std::list、vector 和 deque 都是此模板参数的可能候选项，deque 是默认值。

整数队列的最简单实例化如下：

```
std::queue<int> numsInQ;
```

如果要创建包含 double 类型元素且内部使用 std::list（而不是默认的 deque）的队列，请使用以下内容：

```
std::queue<double, list<double>> dblsQInList;
```

就像栈一样，队列也可以作为另一个队列的副本实例化：

```
std::queue<int> copyQ(numsQ);
```

### 输入

### 清单 24.3 实例化 STL 队列

```
0: #include <queue>
1: #include <list>
2:
3: int main()
4: {
5: using namespace std;
6:
7: // A queue of integers
8: queue<int> numsQ;
9:
10: // A queue of doubles
11: queue <double> dblsQ;
12:
13: // A queue of doubles stored internally in a list
14: queue <double, list<double>> dblsQInList;
15:
16: // one queue created as a copy of another
17: queue<int> copyQ(numsQ);
18:
19: return 0;
20: }
```

### 输出

此代码片段不产生任何输出

### 分析

本示例演示了如何实例化泛型 STL 类 `queue` 以创建整数队列（如第 8 行所示），或创建 `double` 类型对象的队列（如第 11 行所示）。`dblsQInList`（如第 14 行实例化）是一个队列，它在第二个模板参数中明确指定应调整的底层容器应为 `std::list`。在没有第二个模板参数的情况下（如前两个队列），`std::deque` 被用作队列内容的默认底层容器。
