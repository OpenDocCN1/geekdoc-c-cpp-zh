

// main(int argc, char *argv[])
{
    // build a sample tree
    Node<int>* head =
    ...
    #pragma omp parallel
    {
    #pragma omp single
    {
        postOrder(head);
    }
    }
    return 0;
}

第 43 行的并行 pragma 为其后的结构化块设置了多线程执行。虽然 single 指令将 postOrder() 函数的调用限制为一次，但这反过来又创建了两个新任务来处理节点的两个子节点（通过任务指令在第 27 行和第 29 行）。postOrder() 函数的递归性质意味着我们最终会为树中的每个节点获得一个任务。如前所述，我们可以通过在任务指令中使用 if 或 final 子句来限制任务创建的“爆炸”，但这并不是我们示例的本质。

为了强制进行后序遍历，节点子节点关联的任务必须在第 33 行的调用处理节点本身之前完成。第 31 行的 taskwait 指令正是为此目的，通过阻塞运行 postOrder() 函数的当前任务的执行，直到它生成的所有子任务都完成。

- ordered：用于 parallel for 区域内部，以强制其所引导的结构化块按顺序执行。因此，虽然 for 循环的迭代可能会根据 schedule 子句进行划分并分配给不同的线程以乱序执行，但 ordered 块必须像顺序执行一样执行。其后果是，如果两个线程被分配了连续的循环迭代组，则第二个线程将在其 ordered 块的入口处阻塞，直到第一个线程完成其自己的 ordered 块（或多个块）。

包含 ordered 指令的 parallel for 可以使用任何类型的 schedule。唯一的限制是 parallel for 必须指定 ordered 子句。但是，如果 ordered 块在每次迭代中都执行，则块大小为 1 的 static 或 dynamic schedule 应该最大化并发潜力。另一方面，guided schedule 将导致大部分顺序执行。

需要注意的是，ordered 指令不必在词法上包含在 parallel for 中。它同样可以位于循环调用的函数中。ordered 子句仍应包含在 for pragma 中。如果带有 ordered 子句的 for 指令在执行其主体期间未遇到 ordered 块，则不会产生任何后果。

在以下示例中，我们使用 ordered 指令来确保程序的输出与相应顺序程序生成的输出匹配：

```
double data[N];
#pragma omp parallel shared(data, N)
{
#pragma omp for ordered schedule(static, 1)
for(int i = 0; i < N; ++i)
{
    // process the data

    // print the results in order
#pragma omp ordered
    cout << data[i];
}
}
```

- flush：用于使线程对共享数据的视图与主内存保持一致。这是一个需要澄清的奇怪说法。共享数据存储在主内存位置中，理论上所有线程都应能访问这些位置。人们会预期读取或写入这些变量涉及从相应内存位置传输数据或修改这些位置。不幸的是，CPU 缓存和/或编译器优化导致偏离这些预期：共享数据可能保存在不相连的、CPU 特定的缓存内存中，甚至保存在 CPU 寄存器中以实现更快的访问。因此，当修改共享变量时，此修改可能不会立即传播到相应的主内存位置。如果在另一个 CPU 的缓存和主内存再次保持一致之前，运行在另一个核心上的线程尝试访问此变量，则可能会获取“过时”的数据。flush 指令类似于内存栅栏：在 flush 之前启动的所有内存操作必须在 flush 完成前完成，即，修改必须从缓存/寄存器传播到主内存。在 flush 指令之后的所有操作都不能在 flush 完成前开始。flush 是一个独立的指令，仅影响执行它的线程。它只伴随一个可选的变量列表，这些变量将被恢复到一致状态：

```
#pragma omp flush [(list_of_variables)]
```

如果列表缺失，_全部_ 线程可见的数据将返回到一致状态。线程修改的和未修改的数据都会受到影响：修改过的数据必须在 flush 完成 _之前_ 存储到主内存，而未修改的数据必须在 flush 完成 _之后_ 从主内存重新读取（刷新）。

当发生以下任一情况时，会执行隐式 flush 操作：

- 屏障指令，
- 进入和退出 parallel、critical 和 ordered 区域时，
- 退出工作共享区域时，除非指定了 nowait 子句，
- 进入和退出 atomic 操作时，
- 在任何导致锁被设置或释放的 OpenMP 锁操作期间（例如，omp_set_lock、omp_test_lock 等），
- 每个任务调度点之前和之后立即。

上述列表的范围意味着在正常情况下，不需要显式的 flush 指令。flush 指令是一个低级同步指令，因为它不仅影响一个线程。这既是优点，因为它可以用于优化线程子集之间的协调，也是缺点，因为它需要仔细设计以避免逻辑编程错误。

在清单 8.29 中，我们使用 flush 指令在两个线程之间发送信号。

清单 8.29：使用 flush 指令在两个线程之间以共享布尔值的形式传播信号。

```
// File: flush_test.cpp

bool flag = false;
#pragma omp parallel sections default(none) shared(flag, cout)
{
#pragma omp section
{
// wait for signal
while (flag == false)
#pragma omp flush(flag)
// do something
cout << "First section\n";
}
#pragma omp section
{
// do something first
cout << "Second section\n";
sleep(1);
// signal other section
flag = true;
#pragma omp flush(flag)
}
}
```

第 12 行的第一个 flush 指令确保每次都从主内存获取 flag 的更新值。第 26 行的第二个指令使主内存与 flag 布尔值的更新状态保持一致。

没有 flush 指令这行不通吗？这个问题在特定执行平台的上下文之外无法回答。我们需要知道目标平台如何处理缓存更新。flush 指令允许我们以跨平台的方式保持内存一致性，而无需考虑底层机器的限制。

## 8.7 取消构造

取消构造允许终止其所包围的最内层区域。当条件要求时，这是控制并行执行流程的一种便捷方式，但 OpenMP 限制禁止典型的 C++ 流程控制。例如，parallel for 强制使用规范循环形式，即单个入口点和单个出口点。除非能以某种方式让所有团队线程了解终止并相应协调，否则无法在完成所有迭代之前离开 parallel for 循环。

取消通过使用两个指令来实现：

- 1. cancel：用于向 OpenMP 运行时建立/声明应取消并行区域。
- 2. 取消点：允许执行线程检查是否已激活取消。

取消点指令的使用不是强制性的。当线程遇到屏障（显式或隐式）时，也可以检测到取消。当线程检测到取消事件时，它会将执行转移到取消区域的末尾。当所有团队线程到达这个隐式屏障时，无论是通过发现取消还是通过完成其分配的负载，正常执行都可以恢复。

这两个指令的语法涉及命名受影响的封闭构造：

```
#pragma omp cancel affected_construct [if (logical_expr)]
#pragma omp cancellation point affected_construct
```

其中 affected_construct 可以是 parallel、for、sections 或 taskgroup 之一。

以下示例展示了这些构造如何与 parallel for 一起工作：

