

### 使用 N 个定时器和 CountDownLatch 的并发

![](img/81c9dc4f446215f3827ad5c523130d89_46_0.png)

图 3-5. 带有 CountDownLatch 和 N 个线程的 TimerTask

### 使用 N-1 个定时器和 CountDownLatch 的执行抖动

![](img/81c9dc4f446215f3827ad5c523130d89_46_1.png)

图 3-6. 基于 N-1 定时器并发的执行抖动

![](img/81c9dc4f446215f3827ad5c523130d89_47_0.png)

图 3-7. 基于 N 定时器并发的执行抖动

## 3.2.2 利用 ExecutorService 线程的并行

在多核之间分配工作的另一种选择是使用 java.util.concurrent.ExecutorService。与 java.util.Timer 相比，ExecutorService 使用起来稍微容易一些，因为 invokeAll() 方法提供了一种更简单的方式来启动并等待所有任务完成。示例见清单 3-3。还可以使用 submit() 方法单独提交工作片段，并使用 CountDownLatch 等待完成。经过测试，但发现其速度比使用 invokeAll() 方法要慢。

### 清单 3-3. 使用 ExecutorService 的并行执行示例

```
import java.util.ArrayList;
import java.util.Collection;
import java.util.concurrent.BrokenBarrierException;
import java.util.concurrent.Callable;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

class ExecServiceExample {
    final int nThreads = Runtime.getRuntime().availableProcessors();
    final ExecutorService threads = Executors.newFixedThreadPool(nThreads);
    final Collection<Callable<Object>> tasks = new ArrayList<Callable<Object>>(nThreads);

    void work() throws InterruptedException, BrokenBarrierException {
        int startIndex = 0;
        int loopLength = 1000;
        // this increment is not exactly correct, but ok for illustration
        final int increment = loopLength/nThreads;
        tasks.clear();
        for (int j = 0; j < nThreads; j++) {
            // Can't access the non-final field inside the inner class.
            final int _start = startIndex;
            tasks.add(new Callable<Object>() {
                @Override
                public Object call() {
                    doWorkFragment(_start, increment);
                    return null;
                }
            });
            startIndex += increment;
        }
        threads.invokeAll(tasks);
    }

    void doWorkFragment(int startIndex, int numberOfIterations) {
        // work done here
    }
}
```

图 3-8 显示了使用 ExecutorService 结合 invokeAll() 的结果。图 3-9 显示了执行抖动。表 3-1 列出了归一化的执行时间。将其与基于定时器的并发进行比较表明，定时器的调度开销略小。两路、三路和四路并发线与基准线的交叉点代表了开销。

### 使用 ExecutorService 及 .invokeAll() 的并发

![](img/81c9dc4f446215f3827ad5c523130d89_49_0.png)

图 3-8. 使用 ExecutorService 的并发

### 使用 ExecutorService 及 .invokeAll() 的执行抖动

![](img/81c9dc4f446215f3827ad5c523130d89_49_1.png)

图 3-9. 使用 ExecutorService 的执行抖动

## 3.2.3 使用 Java 7 Fork/Join 的并行

Java 7 增加了对并行的支持，其与 Unix 中的 fork/join 指令有相似之处。然而，Unix 的 fork/join 会创建 Unix 进程，而 Java 的 fork/join 则不会。在 Java 7 中，fork/join 机制创建在 ForkJoinPool 上运行的轻量级任务。清单 3-4 展示了其工作原理。

ForkJoinPool 并行性能图如图 3-10 和图 3-11 所示。表 3-1 列出了归一化的执行时间。总体而言，其性能与 ExecutorService 大致相当，尽管开销略高，导致四线程线的执行时间稍长。然而，fork/join 机制提供了大量使用 ExecutorService 很难实现的灵活性。ForkJoinPool 在并行化 for 循环时可能有些大材小用，但它非常适合更复杂的“分治”计算算法。

关于 ForkJoinPool 的一点说明是，有些人发现它在多核机器上的扩展性不佳31。Doug Lea 已注意到该问题，并发布了超越 Java 7 实现的池扩展更新32。这些更新可作为 JSR-166y 获得。对该版本的 ForkJoinPool 进行了测试，但未发现对于仅有少数核心的并发能提供显著的性能改进。出于此原因，下面仅展示标准 Java 7 ForkJoinPool 的数据。

### 清单 3-4. 使用 Java 7 Fork/Join 的并行执行示例

```
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.ForkJoinPool;
import java.util.concurrent.RecursiveAction;

class ForkJoinExample {
    int nThreads = Runtime.getRuntime().availableProcessors();
    ForkJoinPool forkJoinPool = new ForkJoinPool(nThreads);
    List<RecursiveAction> forks = new ArrayList<RecursiveAction>(nThreads);

    void work(){
        int startIndex = 0;
        int totalIterations = 1000;
        // this increment is not exactly correct, but ok for illustration
        final int increment = totalIterations/nThreads ;
        forkJoinPool.invoke(new RecursiveAction() {
            int baseIndex = 0;
            @Override
            protected void compute() {
                forks.clear();
                for (int j = 0; j < nThreads; j++) {
                    final int startIndex = baseIndex;
                    RecursiveAction subComputation = new RecursiveAction(){
                        @Override
                        protected void compute() {
                            doWorkFragment(startIndex, increment);
                        }
                    };
                    forks.add(subComputation);
                    baseIndex += increment;
                }
                invokeAll(forks);
            }});
    }

    void doWorkFragment(int startIndex, int numberOfIterations) {
        // work done here
    }
}
```

### 使用 ForkJoinPool 的并发

![](img/81c9dc4f446215f3827ad5c523130d89_52_0.png)

图 3-10. 使用 ForkJoinPool 的并发

### 使用 Fork/Join 的执行抖动

![](img/81c9dc4f446215f3827ad5c523130d89_52_1.png)

图 3-11. 使用 ForkJoinPool 并发的执行抖动

## 3.2.4 使用 Parallel Java 库的并行

Parallel Java (PJ) 库是作为一个纯 Java 库开发的，用于在单节点或多节点上进行并行编程。PJ 由罗切斯特理工学院的 Alan Kaminsky 和 Luke McOmber 开发。

PJ 提供了一系列类，简化了并行代码的语法和可读性。执行并行 for 循环的示例见清单 3-5。存在多种结构，与 OpenMP™ 中的概念相似。这些结构包括 ParallelTeam、ParallelRegions、ParallelSections、ParallelForLoops 和 ParallelIterations。有关它们的描述，请参阅 PJ 文档。性能如图 3-12 所示，抖动如图 3-13 所示。归一化执行时间列于表 3-1 中。在迄今描述的所有并发机制中，该机制的性能最佳。它还需要最少的代码行数。

### 清单 3-5. 使用 Parallel Java 库的并行执行示例

```
import edu.rit.pj.IntegerForLoop;
import edu.rit.pj.ParallelRegion;
import edu.rit.pj.ParallelTeam;

class ParallelJavaExample {
    ParallelTeam parThreads =
        new ParallelTeam(Runtime.getRuntime().availableProcessors());
    int loopIndexBegin = 0;
    int loopIndexEnd = 99;
    void work() throws Exception {
        parThreads.execute(new ParallelRegion() {
            @Override
            public void run() throws Exception {
                execute(loopIndexBegin, loopIndexEnd, new IntegerForLoop() {
                    @Override
                    public void run(int first, int last) {
                        // work for a range of loop indexes done here
                    }
                });
            }
        });
    }
}
```

33 Kaminsky, Alan. “Parallel Java Library.” 罗切斯特理工学院。<http://www.cs.rit.edu/~ark/pj.shtml>

