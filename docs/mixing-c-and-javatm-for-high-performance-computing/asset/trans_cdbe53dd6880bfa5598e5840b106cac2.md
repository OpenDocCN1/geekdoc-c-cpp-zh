
本页故意留空。

## 3 Java 并行性

运行在多核机器上的计算解决方案会希望在可能时并发利用多个核心。Java 自 Java 1.0 起就为此提供了标准语言结构和库支持。然而，试图实现“简单”并行 for 循环的开发者会发现，Java 中不存在像 C 语言使用 OpenMP™ 29 那样的简单语法。OpenMP 通过利用 pragma 语句“扩展” C 语言，这些语句允许支持 OpenMP 的编译器将 for 循环工作负载分发到可用核心中。pragma 语句看起来像 C 注释。不支持 OpenMP 的编译器会在单个线程中正常编译 for 循环。

Java 规范请求（JSR）166 30 将简化 Java 8 中代码块的并行执行。JSR 不涉及并行循环。相反，它提供了允许各种集合自行并行化并将函数应用于其成员的更改。

Java 7 开发者有几种并行性替代方案。本研究比较了三种 Java 7 并行性替代方案的性能。本研究还比较了另外两种第三方开源替代方案的性能。

### 3.1 测试并行性的方法论

并行 for 循环的概念被用于设计以并行方式执行的简单工作负载。目标是确定 Java 能多高效地在可用 CPU 核心之间分发纯计算工作负载。在单个核心上需要一定时间的计算工作负载，理想情况下在四个核心上只需四分之一的时间。在现实中，将计算任务拆分为多个独立核心会有微小的时间惩罚。等待核心完成并汇总结果也有惩罚。出于这个原因，小工作负载可能不值得拆分。大工作负载可能只能渐近地接近理想收益。

设计了可变大小的工作负载，以便测量不同并行执行级别下完成工作所需的时间。工作可以在测试系统上内联执行，或分割为最多四个线程。工作负载如清单 3-1 所示。每个测试执行多次。每次迭代执行四个操作——循环递增、循环测试、除法和累加。

### 清单 3-1. 工作任务

```java
static double sumStartLength(int startIndex, int length){
double cum = 0;
final int endIndex = startIndex+length;
for (double i = startIndex+1; i<endIndex; i++){
cum += 1.0/i;
}
return cum;
}
```

以下各部分展示了这些测试的结果。在用于这些测试的 Linux 系统上，应用程序线程、管理线程和操作系统线程调度之间似乎存在不利交互，导致“线程抖动”和不规则的执行时间。图 4 至 6 提供了此方面的示例。

图 3-1 是一个示例，随着工作负载增加，会出现性能差的“尖峰”。图 3-2 是一个示例，显示随着线程增加整体性能有所提高，但随着工作负载增加，执行时间出现不规则波动。最后，图 3-3 显示一线程和两线程的执行时间按预期减少，但三线程时执行时间反而增加。四线程性能曲线也并不比两线程好多少。

测试了各种并发技术（在以下部分中描述）。抖动并不一致。有时一种在某个 Linux 版本下表现不佳的技术“受影响”，在不同版本的 Linux 内核下可能正常。最终，研究人员发现，获得一致行为的最佳方法是使用 Linux 实时优先级的轮转调度运行，即使总工作负载使 CPU 核心未完全繁忙。

### 不良“尖峰”并行性示例

![](img/81c9dc4f446215f3827ad5c523130d89_41_0.png)

### 图 3-1. 不良并行性行为示例 1

### 不良“异常”并行性示例

![](img/81c9dc4f446215f3827ad5c523130d89_42_0.png)

### 图 3-2. 不良并行性行为示例 2

### 不良“无收益”并行性示例

![](img/81c9dc4f446215f3827ad5c523130d89_42_1.png)

### 图 3-3. 不良并行性行为示例 3

### 3.2 Linux 实时调度下的“半载”并行性

### 3.2.1 使用定时器的并行性

java.util.Timer 和 java.util.TimerTask 可用于并发。这些自 Java 1.0 起即可用。清单 3-2 中的示例展示了一种使用 CountDownLatch 协调工作完成，将“for 循环”拆分到多个定时器线程的方法。示例：

- 使用与可用处理器数量相同数量的 Timers
- 创建用于等待所有线程完成的 CountDownLatch
- 声明在内部 Runnable 中引用的 final 外部循环变量，以便从不同线程访问该值
- 在每个内部线程完成时发出信号
- 让外部线程等待内部线程完成

### 清单 3-2. 使用 Timer 和 CountDownLatch 的并行执行示例

```java
import java.util.Timer;
import java.util.TimerTask;
import java.util.concurrent.CountDownLatch;

class TimerExample {
    final int nThreads = Runtime.getRuntime().availableProcessors();
    private Timer[] timers;

    /*
     * Create the Timers
     */
    private void init(){
        timers = new Timer[nThreads];
        for (int n = 0; n < nThreads; ++n){
            timers[n] = new Timer("Timer"+n,true);
        }
    }

    void work() throws InterruptedException {
        int startIndex = 0;
        int loopLength = 1000;
        // this increment is not exactly correct, but ok for illustration
        final int increment = loopLength/nThreads;

        final CountDownLatch latch = new CountDownLatch(nThreads);
        for (int j = 0; j < nThreads; j++) {
            // Can't access the non-final field inside the inner class.
            final int _start = startIndex;

            timers[j].schedule(new TimerTask() {
                @Override
                public void run() {
                    doWorkFragment(_start, increment);
                    latch.countDown();
                }
            }, 0);
            startIndex += increment;
        }
        latch.await();
    }

    void doWorkFragment(int startIndex, int numberOfIterations) {
        // work done here
    }
}
```

该方法由于必须编码的细节而显得繁琐。示例中未显示的一个细节是，确保 CountDownLatch 的初始计数正确，即使存在可能阻止创建内部 Runnable 实例之一的运行时错误。

在示例中，每个要执行的工作片段都使用一个定时器线程。没有必要拥有与可用处理器数量相同数量的定时器线程。调用线程在等待工作线程完成时将处于空闲状态。如果主线程处理最后一个工作片段，避免调度和等待额外线程的开销，效率应该更高。因此，对于所需的并行度 N，只需使用 N-1 个定时器线程。然而，更高效的代码（未显示）也稍微复杂一些。

图 3-4 和图 3-5 分别使用 N-1 和 N 定时器策略绘制了执行时间与工作负载大小的关系图。这两者之间没有显著差异，除了 N 定时器图可以清楚地看到并行性的开销，表现为内联曲线和 1 线程曲线之间的分离。然而，除非对至少双向并行性感兴趣，否则不会使用任何一种方案。表 3-1 列出了其中一些交叉点。

抖动图显示在图 3-6 和图 3-7 中。存在微小但无关紧要的差异。

### 使用 N-1 个定时器和 CountDownLatch 的并发

![](img/81c9dc4f446215f3827ad5c523130d89_45_0.png)

### 图 3-4. 带有 CountDownLatch 和 N-1 个线程的 TimerTask
