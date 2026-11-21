

```
20 {
21 ...
22 unique_ptr<thread> thr[numThr - 1];
23 PartialSumFunctor f[numThr];
24 for (int i = 0; i < numThr - 1; i++)
25 {
26 localEnd = localStart + step;
27 f[i].start = localStart;
28 f[i].end = localEnd;
29 thr[i] = make_unique<thread>(ref(f[i]));
30 localStart += step;
31 }
32 f[numThr - 1].start = localStart;
33 f[numThr - 1].end = data_end();
34 f[numThr - 1](); // using the main thread to process part of the workload
35 double total = f[numThr - 1].res;
36 for (int i = 0; i < numThr - 1; i++)
37 {
38 thr[i]->join();
39 total += f[i].res;
40 }
41 ...
```

虽然整体代码长度略有增加，但可以说这是一种更不杂乱且远不易出错的方法。代码的关键更改如下：

- 引入了在第 4–17 行的 `PartialSumFunctor` 结构，用于保存每个线程执行所需的参数，该结构将运行 `operator()` 函数。由于相应的实例与线程分别管理（函数对象数组在第 23 行声明），我们可以在内部保留局部结果（第 8 行的数据成员），并在线程结束后收集它们（第 40 行）。

- 每个函数对象都被显式地 *按引用传递* 给线程构造函数（第 29 行）。否则，它们将按值传递，虽然计算仍将使用所有正确的参数进行，但不会使用主线程创建的函数对象，导致结果无法访问。

- `unique_ptr` 类模板和 `make_unique` 函数（定义在 `memory` 头文件中）允许消除清单 3.3 中看到的显式内存释放，遵循资源获取即初始化（RAII）原则。

- 清单 3.4 中存在的最终优化是使用主线程通过减少第 24 行和第 37 行的 `for` 循环限制，并直接在第 34 行调用 `partialSum` 函数来计算最后一部分负载。

`thread` 类的实例有一个特性，即无法被复制。例如，如果有一个用于设置线程的函数，这些线程只能以指针形式返回给调用者，或者通过 *移动* 对象来返回。

也可以通过“分离”线程来“发射并忘记”它，即将其从父线程分离。这允许线程在启动它的 `thread` 对象被销毁后继续执行。

例如，在以下函数中，线程会继续运行，尽管 `thr_name` 是一个局部变量，会在 `for` 循环块结束时被销毁：

```
template <typename T>
void setup(vector<T>&& input)
{
    for(auto i : input)
    {
        thread thr(process, i); // call function "process" for parameter i
        thr.detach();
    }
}
```

这使得对 `join()` 的调用变得不必要，并允许线程在设置它的函数生命周期结束后继续存活。上述示例在其简单性中隐藏了数据访问问题：创建的线程如何安全地访问父线程的数据，以及父线程如何收集执行结果？

一方面，线程构造函数的默认行为是按值接收参数。这是一个允许线程与创建它的上下文解耦的特性，但可能非常低效。这些问题将在后续章节中详细解答。

避免显式“连接”的另一种方法是遵循 RAII 原则，用一个对象包装线程，该对象在销毁时会隐式调用 `join()`。下面展示了一种依赖自定义析构函数的可能实现：

```
class ThreadGuard
{
private:
    thread &thr;
public:
    explicit ThreadGuard(thread &t) : thr(t) {}
    ~ThreadGuard()
    {
        if(thr.joinable())
            thr.join();
    }
    ThreadGuard & operator=(const ThreadGuard &) = delete;
    ThreadGuard(const ThreadGuard &) = delete;
};
```

`ThreadGuard` 类的构造函数只能通过传递一个线程引用来显式调用，该引用在内部存储（第 6 行）。当 `ThreadGuard` 实例被销毁时，它会检查线程是否仍可连接（以防对其执行了其他操作），然后再等待线程终止（第 9 行和第 10 行）。

复制赋值运算符和复制构造函数被标记为删除（第 13 行和第 14 行），以避免编译器自动生成默认版本。否则，ThreadGuard 实例的副本可能会在其预定作用域之外存活，这可能会带来问题（例如，如果相应的线程对象已经被销毁）。

以下示例说明了这一原则，尽管方式并非最优，因为以无错误方式共享数据的主题留给了下一节。

可以通过以下方式为上一节的程序实现 RAII，利用 ThreadGuard 类：

## 清单 3.5：使用函数对象和 RAII 进行线程管理，计算 N 个数据的平均值。仅显示与清单 3.4 的差异。

```
// File : aver3.cpp
..
void process_aux(vector<double> &data, int numThr, vector<PartialSumFunctor> &f)
{
    int nData = data.size();
    int step = (int) ceil(nData * 1.0 / numThr);
    unique_ptr<thread> thr[numThr];
    unique_ptr<ThreadGuard> tg[numThr];
    vector<double>::iterator localStart = data.begin();
    vector<double>::iterator localEnd;
    for (int i = 0; i < numThr; i++)
    {
        localEnd = localStart + step;
        if (i == numThr - 1)
            localEnd = data.end();
        f[i].start = localStart;
        f[i].end = localEnd;
        thr[i] = make_unique<thread>(ref(f[i]));
        tg[i] = make_unique<ThreadGuard>(ref(*thr[i]));
        localStart = localEnd;
    }
}
//
double process(vector<double> &data)
{
    int numThr = thread::hardware_concurrency();
    vector<PartialSumFunctor> f;
    f.resize(numThr);
    process_aux(data, numThr, f);
    double total = 0;
    for (int i = 0; i < numThr; i++)
        total += f[i].res;
    return total / data.size();
}
```

```
// main (int argc, char **argv)
{
    int N = atoi(argv[1]);

    vector<double> data(N);
    init(data.begin(), data.end(), 1);
    double aver = process(data);

    cout << " Average is : " << aver << endl;
    return 0;
}
```

在清单 3.5 中，我们使用一对函数 process 和 process_aux 来执行所需的计算。关键点如下：

- process 函数（第 26–38 行）在第 28 行通过调用 thread::hardware_concurrency() 静态方法获取可用硬件线程的数量。随后，它创建一个可供线程使用的函数对象向量，并在线程完成执行后保留其结果。

- PartialSumFunctor 结构的向量被按引用传递给 process_aux 函数（第 3–24 行），其中结构被初始化（第 15–19 行），并用于创建线程（第 20 行）和 ThreadGuard 实例（第 21 行）。

- 一旦第 13–23 行的循环结束且 process_aux 即将返回，ThreadGuard 对象的析构函数会被调用，这迫使主线程等待所有子线程完成。

- 当第 31 行对 process_aux 的调用返回时，第 33–35 行从函数对象中收集部分结果并返回计算出的平均值。

## 3.4 在线程之间共享数据

如图 3.3 所示，共享全局数据简化了线程对公共数据存储库的访问。但是，有一个前提：访问必须是只读的。否则，必须采用特殊机制来确保当一个线程正在写入共享变量时，它是隔离进行的，即不允许任何其他线程同时执行此操作。在进行修改时，读取操作也应被阻止，否则可能会检索到不一致的状态。通常情况下，使写入操作“原子化”（即不可分割、不可中断）是不够的。可能需要在状态修改操作期间锁定对象或数据结构（即完全不可访问）。

例如，考虑两个操作银行账户对象的线程。一个正在尝试提取资金支付公用事业账单，另一个正在尝试存入月薪。假设账户由一个简单的数据结构表示

