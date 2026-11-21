

MPI_Recv (imgPart.get(), workItemPixelsPerSide *
    workItemPixelsPerSide, MPI_INT, MPI_ANY_SOURCE,
    MPI_ANY_TAG, MPI_COMM_WORLD, &status);
int workerID = status.MPI_SOURCE;
int tag = status.MPI_TAG;
int assignedPart[workItemPixelsPerSide];
assignPart(&assignedPart[0], workerID);
MPI_Isend (&v[i][0], 1, workItemType, workerID,
    WORKITEMTAG, MPI_COMM_WORLD, &request);
if (tag == RESULTTAG)
{
    savePixels (img, imgPart.get(), w[widx].imageX, w[widx]
        .imageY, workItemPixelsPerSide,
        workItemPixelsPerSide);
}
// now send termination messages
for (int i = 1; i < N; i++)
{
    MPI_Recv (imgPart.get(), workItemPixelsPerSide *
    workItemPixelsPerSide, MPI_INT, MPI_ANY_SOURCE,
    MPI_ANY_TAG, MPI_COMM_WORLD, &status);
    int workerID = status.MPI_SOURCE;
    int tag = status.MPI_TAG;
    if (tag == RESULTTAG)
    {
        int widx = assignedPart[workerID];
        savePixels (img, imgPart.get(), w[widx].imageX, w[widx]
            .imageY, workItemPixelsPerSide,
            workItemPixelsPerSide);
    }
    assignedPart[workerID] = -1;
    MPI_Isend (NULL, 0, workItemType, workerID, ENDTAG,
        MPI_COMM_WORLD, &request);
}
img->save ("mandel.png", "PNG", 0); // save the resulting image
delete img;
end_time = MPI_Wtime ();
cout << "Total time : " << end_time - start_time << endl;
}

工作节点首先在第231行与主节点建立通信。这可以被视为一种隐式可用性消息：“我们在这里等待您的命令！” 这比让主节点仅按等级顺序分配工作项更可取，原因很简单：在程序初始化期间，并非所有MPI进程都同时启动，因为它们受到网络流量和系统负载的影响。通过让“启动更快”的工作节点更早接收工作，可以提升性能。

```
else // worker code
{
    MandelCompute c;
    MPI_Send(NULL, 0, MPI_INT, 0, NULLRESULTTAG, MPI_COMM_WORLD);
    // establish communication with master
    while (1)
    {
        WorkItem w;
        MPI_Recv (&w, 1, workItemType, 0, MPI_ANY_TAG, &status); // get a new work item
        int tag = status.MPI_TAG;
        if (tag == ENDTAG)
            break;
        c.init (&w);
        c.compute ();
        MPI_Send (c.img.get(), w.pixelsX * w.pixelsY, MPI_INT, 0, RESULTTAG, MPI_COMM_WORLD); // return the results
    }
}
MPI_Finalize ();
return 0;
}
```

## 5.25.2 多线程主–工作节点设置

在本节中，我们对清单5.38中的主–工作节点代码进行了两方面的主要改进：

- 每个工作节点生成若干线程，旨在更有效地利用多核执行平台。
- 每个工作节点中的一个独立线程（即主线程）负责与主节点通信，确保通信与计算尽可能重叠。

为了使本节介绍的代码正常工作，您的MPI实现必须启用线程支持进行编译（参见第5.19节）。

后续代码的总体架构如图5.30所示。每个工作节点进程内部使用两个独立的FIFO队列：

- *入队列: 用于保存从主节点到达的工作项。

![](img/3bb2d26f75394d1c5a3c31f11b290faf_391_0.png)

图5.30 清单5.40中使用的软件架构概览。带圈数字表示事件顺序。

- *出队列: 用于保存由线程生成并等待转发到主节点的结果。

如图5.30所示，工作项转换为部分结果的事件序列如下：

- ①: 主节点将工作项（由 MandelWorkItem 类的实例表示）分发到工作节点进程。
- ②: 每个工作节点进程中的主线程将接收到的工作项存入队列 *入队列。
- ③: 当工作节点线程处理完一个工作项后，它会从 *入队列 中获取下一个可用的工作项。
- ④: 当一个工作项完成后，结果（由 MandelResult 类的实例表示）会被存入队列 *出队列。
- ⑤: 主线程从出队列 中读取任何可用的结果并将其发送到主节点进程。
- ⑥: 主节点进程在结果到达时汇总部分结果。

由于代码体积较大，我们将分别讨论各个构建模块。这两个队列对于工作节点进程中线程的正确协调至关重要，因此我们首先讨论此组件。两个队列都是清单5.39中所示的类模板 QueueMonitor 的实例。由于它们由工作节点线程共享，QueueMonitor 是一个基于监视器的类（关于监视器的讨论见第3.9节），其方法由互斥量保护。QueueMonitor 提供了一个带有变体的 FIFO 接口：入队和出队操作都是两步操作。

这种设计源于消除内存分配开销的需求。工作项和结果结构被预先分配并由队列管理，队列维护两个列表：一个用于当前正在填充的结构（queue，定义于第8行），另一个用于空闲结构（freeList，定义于第7行）。一个预先分配的结构数组作为参数传递给类的构造函数（第22–26行），其元素用于填充 freeList。

## 清单5.39：一个基于监视器的类模板，实现带有两阶段入队和出队操作的FIFO接口。此类使用头文件，因为C++模板在未实例化时不会生成代码。

```
// File: mandelbrot_mt/shared.Que.h
template <typename T>
class QueueMonitor
{
private:
    list<T> freeList;
    list<T> queue;

    mutex m;
    condition_variable full, empty;

public:
    QueueMonitor(int s, T prealloc);
    T reserve(); // reserve an item for management. reserve and enqueue are supposed to be used in tandem
    void dequeue(); // dequeue and release are supposed to be used in tandem
    void release(T); // returns an item to the free list
    int availItems();
};

template <typename T> QueueMonitor<T>::QueueMonitor(int s, T prealloc)
{
    for(int i = 0; i < s; i++)
        freeList.push_back(prealloc++);
}
```

当线程希望将一项存入 `QueueMonitor` 实例时，它应该（a）通过调用 `reserve` 方法保留对象管理的一项，（b）用所需数据填充该项，（c）通过调用 `enqueue` 方法存入该项。

```
// reserves an item so that its fields can be populated before it is enqueued
template<typename T> T QueueMonitor<T>::reserve()
{
    unique_lock<mutex> ul(m);
    while(freeList.empty())
        full.wait(ul);
    T tmp = freeList.front();
    freeList.pop_front();
    return tmp;
}

// this is non-blocking because the item has been reserved before
template<typename T> void QueueMonitor<T>::enqueue(T item)
{
    lock_guard<mutex> lg(m);
    queue.push_back(item);
    empty.notify_one();
}
```

当线程希望从 `QueueMonitor` 实例中取出一项时，它应该（a）通过调用 `dequeue` 方法保留对象管理的一项可用项，（b）从该项中提取所需信息，（c）通过调用 `release` 方法将获取的项释放回对象。

```
template<typename T> T QueueMonitor<T>::dequeue()
{
    unique_lock<mutex> ul(m);
    while(queue.empty())
        empty.wait(ul);
    T tmp = queue.front();
    queue.pop_front();
    return tmp;
}
template<typename T> void QueueMonitor<T>::release(T item)
{
    lock_guard<mutex> lg(m);
    freeList.push_back(item);
    full.notify_one();
}
```

```
template <typename T> int QueueMonitor<T>::availItems()
{
    lock_guard<mutex> lg(m);
    return queue.size();
}
```

程序的主文件包含描述工作项和结果集的类。MandelWorkItem 类封装了描述工作项的数据。它还为主节点和工作节点进程之间类实例的成功通信提供了MPI注册。需要调用静态 init 方法来创建和注册派生数据类型。

## 清单5.40：多线程主–工作节点实现的曼德勃罗特分形集计算器。

```
// File: mandelbrot_mt/mandelbrot_mt.cpp
//**************************************************************
class MandelWorkItem
{
public:
    double upperX, upperY, lowerX, lowerY;
    int imageX, imageY, pixelsX, pixelsY;
    static MPI_Datatype type;
    static void initType();
};
MPI_Datatype MandelWorkItem::type;
//**************************************************************
void MandelWorkItem::initType()
{
    MandelWorkItem sample;

    int bklen[2];
    MPI_Aint disp[2], off, base;
    MPI_Datatype types[2];

    bklen[0] = 4;
    bklen[1] = 4;

    types[0] = MPI_DOUBLE;
    types[1] = MPI_INT;

    disp[0] = 0;
    MPI_Get_address(&(sample.upperX), &base);
    MPI_Get_address(&(sample.imageX), &off);
    disp[1] = off - base;

    MPI_Type_create_struct (2, bklen, disp, types, &type);
    MPI_Type_commit (&type);
}
```

