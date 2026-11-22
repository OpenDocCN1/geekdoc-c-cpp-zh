
break;
}
}
totalPrimes += prime;
}

外层循环对 2 到 n 之间的所有数字进行暴力枚举（0 和 1 不是素数）。对于每个数字 i，我们判断它是否是 j 的倍数。如果存在这样的倍数，则结束对 i 的探测，因为它显然不是素数。如果未找到除数，即 i 是素数，则将变量 totalPrimes 加 1。

并行程序的开头与之前的示例非常相似（参见清单 9.7）：MPI 初始化和相关参数的解析。不过，我们引入了一点修改。只有进程 0 从标准输入读取数字 n，因此在开始计算之前，我们需要将其发送到其他进程。请注意，此示例是人为构造的，因为所有进程实际上都可以访问 MPI 程序的参数。然而，它有助于解释如何高效地将相同数据从一个进程发送到其他进程。因此，初始化部分如下：

```
#include <stdlib.h>
#include "mpi.h"

int main (int argc, char *argv[]){
    // Initialize MPI
    MPI::Init(argc,argv);

    // Get the number of processes
    int numProcs = MPI::COMM_WORLD.Get_size();
    // Get the ID of the process
    int myId=MPI::COMM_WORLD.Get_rank();

    if(argc < 2){
        // Only the first process prints the output message
        if(!myId)
            std::cout << "ERROR: The syntax of the program is ./primes n"
            << std::endl;
        MPI::COMM_WORLD.Abort(1);
    }

    int n;
    if(!myId)
        n = atoi(argv[1]);

    // Barrier to synchronize the processes before measuring time
    MPI::COMM_WORLD.Barrier();

    // Measure the current time
    double start = MPI::Wtime();
```

### 清单 9.7 统计素数个数的程序初始部分

前面的代码中包含了两个需要进一步说明的新 MPI 方法。`MPI::Wtime()` 是一个以 double 类型返回当前时间的方法。它用于测量程序的执行时间。然而，在并行程序中，希望所有进程在同一时刻开始测量执行时间。这就是我们在代码中包含该方法的原因。

![](img/060e94bd0995d0022741c9074160fafb_327_0.png)

### 图 9.5 从进程 0 广播一个元素

代码中的 `Barrier()`。这是 MPI 中可用的最简单的集体通信操作，用于同步指定通信域中的进程：在所有进程都到达屏障之前，没有进程可以继续执行。

计时器正确初始化后，我们广播上界 n 的值，即将其从进程 0 发送到指定通信域中的所有其他进程，如图 9.5 所示。`Bcast()` 是另一种集体通信操作，因为通信域中的所有进程都参与其中。当然，同样的效果也可以通过简单的点对点通信实现：

```
if(myId)
for(i=1; i<numP; i++)
MPI::COMM_WORLD.Send(&n, 1, MPI::INT, i, 0);
else
MPI::COMM_WORLD.Recv(&n, 1, MPI::INT, 0, 0);
```

不过，通过使用 MPI 实现为常见集体通信（如前所述的广播）提供的方法，可以减少编程工作量。此外，这些方法通常比我们的临时实现获得更好的性能，因为它们通常采用树或其他针对底层互连网络特性和拓扑优化的通信模式设计。广播方法的语法如下：

- `void Bcast(void* buffer, int count, const MPI::Datatype& datatype, int root)`

该例程必须由通信域中的所有进程调用。大多数参数已在讨论点对点通信的章节中解释过。唯一的新参数是 root：它指定持有数据的源进程。尽管根进程和接收进程执行不同的任务，但它们都调用相同的方法。当根进程（在我们的示例中，即进程 0）调用 `Bcast()` 时，数据会发送到所有其他进程。当接收进程调用 `Bcast()` 时，来自根进程的数据会被复制到其局部变量中。当所有进程都接收到数据时，广播完成。如果同一通信域中的某个接收进程未参与广播（即在源代码中未声明参与），将发生死锁。我们包含清单 9.8 中的片段来执行广播代码并检查 n 的值是否正确。

```
// Send the value of n to all processes
MPI::COMM_WORLD.Bcast(&n, 1, MPI::INT, 0);

if (n < 1) {
// Only the first process prints the output message
if(!myId)
std::cout << "ERROR: The parameter 'n' must be higher than 0"
<< std::endl;
MPI::COMM_WORLD.Abort(1);
}
```

### 清单 9.8：将上界广播到所有进程

既然 n 对所有进程都可用，我们可以开始统计素数了。我们划分工作负载，使每个进程探测不同的整数，即将外层循环中的元素 i 分发给各个进程。具体来说，我们采用循环分发方式，数字逐个分配给不同的进程。如清单 9.9 所示，在循环语法中包含变量 myId 和 numP，使每个进程可以处理多个 i 值。

```
// Perform the computation of the number of primes
// between 0 and n in parallel
int myCount = 0;
int total;
bool prime;

// Each process analyzes only part of the numbers below n
// The distribution is cyclic for better workload balance
for(int i = 2+myId; i < n; i += 1+numP){
prime = true;
for(int j = 2; j < j*j; j++){
if((i%j) == 0){
prime = false;
break;
}
}
myCount += prime;
}
```

### 清单 9.9：计算素数个数

在程序的这一点，每个进程在 myCount 中累积了不同的值，该值表示在其特定索引范围内找到的素数个数。素数总数是所有进程中存储的 myCount 值之和。类似于广播，我们可以将所有进程的 myCount 值发送到进程 0，最后以顺序方式将这些值相加来执行此求和操作：

```
if(!myId){
    total = myCount;
    for(int i=1; i<numP; i++){
        MPI::COMM_WORLD.Recv(&myCount, 1, MPI::INT, i, 0);
        total += myCount;
    }
}
else
    MPI::COMM_WORLD.Send(&myCount, 1, MPI::INT, 0, 0);
```

这是使用点对点通信实现归约的一种正确但低效的方法。一个重要的缺点是，目标进程的代码要求有序接收。假设进程 2 比进程 1 早几秒发送消息。高效的无序实现会利用这些秒数，用进程 2 的值更新变量 total。然而，在之前的实现中，total 必须先用进程 1 的值更新，然后再用进程 2 的值，依此类推。我们现在修改之前的归约实现，以支持无序更新：

```
MPI::Status status;
if(!myId){
    total = myCount;
    for(int i=1; i<numP; i++){
        MPI::COMM_WORLD.Recv(&myCount, 1, MPI::INT,
                             MPI::ANY_SOURCE, 0, status);
        total += myCount;
    }
}
else {
    MPI::COMM_WORLD.Send(&myCount, 1, MPI::INT, 0, 0);
}
```

只需在 root 值中指定 `MPI::ANY_SOURCE`，目标进程在收到一条消息后就会立即更新 total。不论哪个进程先发送都无关紧要。`MPI::ANY_TAG` 为 tag 参数提供了类似的功能。此外，我们可以在 `Recv()` 中指定 `MPI::Status` 类的一个对象，该对象包含 `Get_source()`、`Get_tag()` 和 `Get_error()` 方法，用于获取消息状态的信息。

一般来说，使用专门为此类操作设计的集体通信 `Reduce()` 更高效（见图 9.6）。MPI 归约集体通信的语法如下：

- `void Reduce(const void* sendbuf, void* recvbuf, int count, const MPI::Datatype& datatype, const MPI::Op& op, int root)`

唯一需要解释的参数是 op，它表示归约期间将执行的操作。在我们的程序中，需要使用加法（`MPI::SUM`），但 MPI 还定义了其他操作，例如乘法、逻辑与/或、最小值/最大值等。此外，我们可以使用用户定义的自定义操作。请注意，确保自定义操作是结合映射；否则，结果可能不正确。我们程序的其余部分（清单 9.10）包括：
