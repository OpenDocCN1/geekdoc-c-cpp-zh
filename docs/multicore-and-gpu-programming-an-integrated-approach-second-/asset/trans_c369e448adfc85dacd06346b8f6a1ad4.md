

- 封装：创建描述任务实体的结构。
- 执行：将任务分配给线程。

task 指令允许这两项活动解耦，这意味着任务可以动态创建并排队以供稍后执行。这不仅解决了前一节中提到的创建可变数量并发块的问题；它还打开了丰富的额外可能性。

task 指令的语法是：

```
#pragma omp task [clauses]
{
    // Block of code to be assigned to a thread
}
```

本节稍后将考察可选列表中的子句（第 8.3 节列出的作用域子句除外）。

作为示例，我们考察遍历数据链表并对每个项目应用操作的问题。数组可以轻松由 parallel for 构造处理，但链表需要顺序遍历。task 构造允许我们遵循顺序遍历，同时分派任务以处理发现项目的并发处理：

清单 8.20：使用 task 指令对链表元素进行多线程处理。

```
// File : linked_list.cpp

// template structure for a list's node
template <class T>
struct Node
{
    T info;
    shared_ptr<Node<T>> next;
};

// Appends a value at the end of a list pointed by the head *h
template <class T>
void append (int v, shared_ptr<Node<T>> &h)
{
    shared_ptr<Node<T>> tmp = make_shared<Node<T>> ();
    tmp->info = v;
    tmp->next = nullptr;

    shared_ptr<Node<T>> aux = h;
    if (aux->next == nullptr) // first node in list
        h->next = tmp;
    else
        while (aux->next != nullptr)
            aux = aux->next;
    aux->next = tmp;
}
}
// function stub for processing a node's data
template <class T>
void process (shared_ptr<Node<T>> p)
{
#pragma omp critical
cout << p->info << " by thread " << omp_get_thread_num () << endl;
}
// main (int argc, char *argv[])
{
// build a sample list
shared_ptr<Node<int>> head = make_shared<Node<int> ()>;
head->next=nullptr;
append (1, head);
append (2, head);
append (3, head);
append (4, head);
append (5, head);
#pragma omp parallel
{
#pragma omp single
{
shared_ptr<Node<int>> tmp = head->next;
while (tmp != nullptr)
{
#pragma omp task
process (tmp);
tmp = tmp->next;
}
}
}
...
```

第 44 行定义的 head 共享指针指向一个哨兵节点。因此，第一个节点实际上由 head->next 指向。

task 指令通常应位于 parallel 指令内部。否则，生成的任务是未定义的，即由主线程顺序执行。这就是在上述清单中将 task 指令嵌套在 parallel 构造内部的理由。

第 54 行使用了一个新的 pragma：single 指令。single 指令通常与 parallel 指令结合使用，以将代码块限制为单线程执行。因此，虽然第 52 行的外部 parallel 指令设置了整个块的多线程执行，single 指令强制使用第 57-62 行的 while 循环对链表进行顺序遍历。

遍历是按顺序进行的，但数据项的处理是通过第 59 行的 `task` 指令并行执行的。我们无法确定节点的实际处理将在何时或由哪个线程进行。但我们确实知道，当 parallel 区域结束时，所有生成的任务也都已完成，这是由于 parallel 块末尾的隐式屏障。

然而，我们绕过的一个问题是：我们允许生成多少个任务？如果链表有一百万个元素，一次性生成一百万个任务是否合理？OpenMP 是否有适合容纳这种场景的适当结构？即使可能，拥有这样的东西是否合理？

OpenMP 以两种方式解决这个问题。首先，如果任务“池”过大，OpenMP 运行时可能会挂起生成任务并执行一个或多个生成的任务。其次，程序员可以指示 OpenMP 挂起当前任务并执行生成的任务。若干可以伴随 `task` 指令的子句可以控制此行为。

影响任务调度的子句如下：

- **`if(scalar-expression)`**：如果表达式求值为 0，则生成的任务变为 **非延迟的**，即当前任务被挂起，直到生成的任务执行完成。生成的任务可能由不同的线程执行。由生成它的线程 **立即** 执行的非延迟任务称为 **内联任务**。
- **`final(scalar-expression)`**：当表达式求值为 true 时，任务及其所有子任务（即其执行可以生成的其他任务）变为 `final` 和 **内联**。这意味着任务及其所有后代将由单个线程执行。
- **`untied`**：默认情况下，任务与线程绑定：如果被挂起，它将等待特定线程再次运行它，即使有其他空闲线程。从原则上讲，这能创建更好的 CPU 缓存利用率。如果给出了 `untied` 子句，任务可以在任何空闲线程上恢复执行。
- **`mergeable`**：**合并任务**是与生成它的任务共享数据环境的任务。如果存在 `mergeable` 子句并且生成了非延迟任务（通过 `if` 或 `final` 子句），则 OpenMP 可能会生成合并任务。

所有类型的非延迟任务都可以防止失控程序生成大量 *挂起的* 任务。下面的清单使用递归定义计算斐波那契数列的一项。为了增加趣味性，每个递归调用都构成一个任务：

清单 8.21：使用 `task` 工作共享构造进行 OpenMP 基础的斐波那契数列第 N 项计算。

```
// File : fibo.cpp

int fib (int i)
{
  int t1, t2;
  if (i == 0 || i == 1)
    return 1;
  else
  {
#pragma omp task shared(t1) if(i>25) mergeable
    t1 = fib (i - 1);
#pragma omp task shared(t2) if(i>25) mergeable
    t2 = fib (i - 2);
#pragma omp taskwait
    return t1 + t2;
  }
}
//
// main (int argc, char *argv[])
{
// build a sample list
int N = atoi (argv[1]);
#pragma omp parallel
{
#pragma omp single
{
cout << fib (N) << endl;
}
}
return 0;
}
```

与我们的链表示例一样，main 函数使用第 25 行的 pragma 设置 parallel 区域，并让单个线程（使用第 27 行的 single 指令）调用递归函数并打印结果。fib 函数使用第 10 行和第 12 行的 task 构造生成两个新任务来计算前两项 t1 和 t2。第 15 行对这两项求和要求相应的任务已完成。parallel 区域末尾有一个隐式屏障，但这显然不够。第 14 行的 taskwait 指令是当前任务子任务的屏障，因此它只是确保 t1 和 t2 已计算，无论其他任务中发生什么。

第 10 行和第 12 行的 if 子句在 i 参数低于 26 时生成非延迟任务，这限制了任务池的大小（25 的阈值是任意的，仅用于我们的测试）。mergeable 子句可能减少与子任务相关的内存管理开销，因为它允许它们使用当前任务的数据环境。

对清单 8.21 的额外优化将是消除第 12 行（pragma，而非它控制的块）。由于生成子任务的线程将在达到第 14 行的屏障之前处于空闲状态，因此让它直接计算第二项 t2 是合理的。

当然，这个程序的最优性不在讨论范围内：它极其低效！如果我们确实消除了第 12 行的 pragma，那么计算第 $N$ 个斐波那契项将生成 $t(N)$ 个子任务，其中

$t(N) = 1 + t(N-1) + t(N-2)$，(8.4)

且 $t(0) = 0$ 与 $t(1) = 0$。第 10 行的 task 指令贡献了 1 项，而 $t(N-1)$ 和 $t(N-2)$ 由递归贡献。

这个递归关系产生序列 0, 0, 1, 2, 4, 7, 12, ...，这只是斐波那契数列，各项减 1：

$t(N) = F(N) - 1$。 (8.5)

作为我们极端示例中 if 子句可能有多重要的例证，使用 `if(i>25)` 和 `mergeable` 子句计算 $F(40)$ 可以在不到 1 秒内完成，而没有它们则需要大约 108 秒，这是由于需要调度总共 165,580,140 个子任务的结果！

这个极端示例只有一个目的：提高意识，即动态生成任务并非免费。只要我们能创建足够多的任务来使执行平台的核心保持繁忙，这样做就是合理的。

最后，我们可以通过使用 `priority` 子句来控制生成任务的优先级。priority 子句接收一个整数值，表示任务的相对优先级：该值越高，优先级越高。例如，如果我们想要生成一组具有反向优先级的任务，例如，最后生成的任务获得最高优先级，我们可以有：

```
#pragma omp parallel
#pragma omp single
{
    for (int i = 0; i < N; ++i)
#pragma omp task priority(i)
        do_work(i);
}
```

优先级必须是 0 到 `omp_get_max_task_priority()` 函数返回的值之间的非负数。

## 8.5.3 任务依赖

当然，`task` 构造是 OpenMP 中建模函数并行程序的主要工具。然而，此类程序通常存在任务之间的依赖关系

