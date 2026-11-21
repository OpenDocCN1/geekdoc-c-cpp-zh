

```cpp
unique_ptr<MandelResult[]> r = make_unique<MandelResult[]>
(2*numCores); // preallocated result items
for(int i=0; i<2*numCores; i++)
r[i].init(0,0);
// populate the two queues with the preallocated objects
shared_ptr< QueueMonitor<MandelWorkItem > > inque =
make_shared< QueueMonitor<MandelWorkItem > > (2*numCores)
.get();
shared_ptr< QueueMonitor<MandelResult > > outque =
make_shared< QueueMonitor<MandelResult > > (2*numCores)
.get();
unique_ptr< thread > thr[numCores];
unique_ptr< WorkerThread > workFunc[numCores];
for(int i=0; i<numCores; i++)
{
workFunc[i] = make_unique< WorkerThread >(i, inque, outque
);
thr[i] = make_unique< thread >(ref(*workFunc[i]));
}
// one loop for sending and recv messages
bool endOfWork=false;
int numWorkerThreads = numCores;
int assigned=0;
while (1)
{
// receiving part
if( !endOfWork && assigned != numCores )
{
MandelWorkItem *w = inque->reserve();
MPI_Recv( w, 1, MandelWorkItem::type, 0, MPI_ANY_TAG, MPI_COMM_WORLD, &status); // get a new work item
int tag = status.MPI_TAG;
if (tag == ENDTAG)
{
for(int i=0; i<numCores; i++)
inque->enqueue(NULL);
endOfWork=true;
}
else
{
inque->enqueue(w);
assigned++;
}
// sending part
MandelResult *res;
if(outque->availableItems() > 0)
{
    res = outque->dequeue();
    if(res == NULL)
    {
        numWorkerThreads--;
    }
    else
    {
        MPI_Request r;
        MPI_Status s;

        MPI_Isend (res->imgPart.get(), res->getResultSize(), MandelResult::type, 0, RESULTTAG, MPI_COMM_WORLD, &r); // return the results
        MPI_Wait(&r, &s);

        outque->release(res);
        assigned--;
    }
}

if(numWorkerThreads) // terminate the loop
    break;
}

for(int i=0;i<numCores;i++)
    thr[i]->join();
}

MPI_Finalize ();
return 0;
}
```

上面的代码可以轻松修改以适用于其他场景。核心更改大多会影响类 MandelWorkItem、MandelResult 和 MandelCompute 以及修改或初始化其实例的行。

## 练习

- 1. 编写图 5.2 中“Hello World”程序的 MPMD 版本，实际上消除程序围绕其构建的 if/else 结构。你可以使用 C 或 C++ 绑定。

- 2. 编写清单 5.5 中所示两个程序的 SPMD 版本。

- 3. 修改清单 5.5 中所示的程序，使主节点打印出尚未读取消息的进程 ID 列表。你的输出应类似于：

    ```
    $ mpirun -np 1 master -np 3 worker
    Node 2 says Hi. Awaiting nodes : 1 3
    Node 3 says HI. Awaiting nodes : 1
    Node 1 says HI. Awaiting nodes :
    ```

- 4. 创建连接在两台不同机器上运行的两个进程之间的通信链路特性模型，即通过实现和测试一个 ping-pong 基准程序来计算启动延迟和通信速率。ping-pong 程序测量发送消息、在目标处反弹并将其接收回原点之间经过的时间。通过改变消息大小，你可以使用统计方法（最小二乘法）将启动延迟和速率分别估计为拟合实验数据的直线的截距和斜率。

- 5. 如果消息源是任意进程而不是秩为 0 的进程，我们需要如何修改清单 5.9 中的广播程序？

- 6. 假设你的程序执行平台由四台架构相同但 CPU 时钟不同的机器组成：一台 4 GHz，一台 3 GHz，两台 2 GHz。为了以最短可能时间解决矩阵-向量乘积问题，你应该如何分割第 5.11.1 节示例中使用的矩阵 A？

- 7. 编写一个使用点对点通信尽可能高效地执行收集操作的程序，即 MPI_Gather 的等价物。你的算法的时间复杂度是多少？

- 8. 编写一个使用点对点通信尽可能高效地执行分散操作的程序，即 MPI_Scatter 的等价物。如果每个进程要接收 K 个项目，则集体通信的数据量是多少？将此数表示为 K 和进程数 N 的函数。

- 9. 图 5.9 中蝴蝶模式每个步骤交换的数据量相对于前一步骤翻倍。如果最初每个进程都有大小为 K 字节的数据需要交换，那么假设每次消息交换所需时间为 t_i + t_v * V，其中 t_i 是链路的启动延迟，V 是要发送的数据量，t_v 是通信速率的倒数，则该操作完成所需的总时间是多少？

- 10. 一种替代的并行桶排序算法将由 N 进程运行的根进程扫描输入数据，并将其分割为 N 个桶，然后将桶分散到相应的进程。实现这种替代设计，并将其性能与第 5.11.5 节中介绍的版本进行比较。

- 11. 编写一个可用于为程序提供多播功能的函数，即能够向通信子的子集进程发送消息。为该任务使用适当的集体操作。

- 12. 使用 RMA 函数编写 ping-pong 程序的等价物，并测量所使用消息大小所达到的通信速度。将你的结果与点对点通信实现的数据速率进行比较。

- 13. 修改清单 5.7 中的程序，使范围的分区取决于参与节点的相对速度。一种简单的方法是使范围与 CPU 操作频率或计算出的 bogomips 成正比。这两个数字在 Linux 机器的 /proc/cpuinfo 伪文件中均可用。主节点可以收集这些数字，并将计算出的范围回复给工作节点。如果我们将 \(m_i\) 表示为第 \(i\) 个节点的 bogomips，则应分配给节点 \(i\) 的范围百分比 \(\alpha_i\) 可以计算为 \(\alpha_i = \frac{m_i}{\sum_{j=0}^{p-1} m_j}\)。

- 14. 第 5.11.4 节概述的蝴蝶通信方案只是全对全或全归约数据交换的可能策略之一。如果底层通信基础设施未提供所需链路，则需要采用不同的方法，这将使过程效率低下。这种架构的一个示例是环，其中每个节点直接连接到另外两个节点。
  - (a) 编写一个 MPI 程序，在机器环上实现高效的全对全数据交换。
  - (b) 如果节点/进程数为 \(N = 2^k\)，与蝴蝶方案相比需要多少步骤？
  - (c) 如果假设在通信链路上发送 \(V\) 字节所需的时间为 \(I \cdot V\)，其中 \(I\) 是链路速度（字节/秒的倒数），那么你的算法在总通信时间方面与蝴蝶方案相比如何？

- 15. 第 5.23 节中关于扩散限制聚集（Diffusion-Limited Aggregation）的案例研究基于颗粒逐个基础分解问题的数据。探索分区 2D 网格并将其分配给相关进程的替代方案。这种方法的优点和缺点是什么？在这种情况下，涉及的通信模式是否不同？这种方法是否产生与顺序程序和替代并行程序相似的结果？

- 16. 通过扩展第 5.23 节提供的解决方案，实现 3D 空间扩散限制聚集（Diffusion-Limited Aggregation）模拟。

- 17. 在 NoWs 设置中，拥有性能不同的机器并不罕见。创建一个 MPI 程序，使每个进程从文件中读取与其 CPU 速度（由操作频率指示，即其“时钟”）成正比的整数数量。使用适当的 fftypes 和视图以循环块方式执行数据分发。

- 18. 第 3.7.2 节讨论了计算函数积分的梯形法则的细节。使用以下方法实现基于 MPI 的梯形法则版本：(a) 动态分区和 (b) 静态分区。对于部分 (a)，你可以基于第 5.25.1 节的主-从实现来构建你的解决方案。

- 19. 使用第 5.25 节提供的主-从代码作为基础，创建分层主-从配置，其中节点组织成三级（或更高）树，而不是简单设置的两级树。中间树层的次要主节点应负责管理其子树中的负载分布，而树根处的主要主节点应负责整体工作负载分布。

- 20. 修改第 5.25.2 节的多线程主-从代码，使每个工作进程中有两个用于通信的独立线程：一个用于

