

## 使用 ParallelJava 的并发

![](img/81c9dc4f446215f3827ad5c523130d89_54_0.png)

图 3-12. 使用 Parallel Java 库的并发

## 使用 ParallelJava 的执行抖动

![](img/81c9dc4f446215f3827ad5c523130d89_54_1.png)

图 3-13. 使用 Parallel Java 库的执行抖动

## 3.2.5 使用 Javolution 库的并行性

Javolution 库是一个为实时和嵌入式系统开发的开源库。它由 Jean-Marie Dautelle 开发，旨在提供确定性的执行时间。它提供了并发执行代码块的设施，以及便于与 C 语言交互的设施。它还提供了诸如 Maps 和 Lists 等 Java 结构，这些结构旨在最大限度地减少内存分配，从而减少垃圾回收器的中断。

使用 Parallel Java 的示例显示在清单 3-6 中。基准性能显示在图 3-14 中，抖动显示在图 3-15 中。归一化执行时间显示在表 3-1 中。在此测试中，Javolution 表现出最小的双向交叉点，因此比替代方法更适合并行化小工作负载。

### 清单 3-6. 使用 Javolution 库的并行执行示例

```
import javolution.context.ConcurrentContext;
public class JavolutionExample {
 void work(final int nThreads, final int length) throws InterruptedException {
 // This increment may be off a little for
 // the last thread but is good enough for this example
 final int increment = length/nThreads;
 ConcurrentContext.enter();
 try {
 int baseIndex = 0;
 for (int j = 0; j < nThreads; j++) {
 final int startIndex = baseIndex;
 ConcurrentContext.execute(new Runnable(){
 @Override
 public void run() {
 doWorkFragment(startIndex, increment);
 });
 }
 baseIndex += increment;
 }
 }
 finally {
 ConcurrentContext.exit();
 }
 }
 void doWorkFragment(int startIndex, int numberOfIterations) {
 // work done here
 }
}
```

## 使用 Javolution 的并发

![](img/81c9dc4f446215f3827ad5c523130d89_56_0.png)

图 3-14. 使用 Javolution 库的并发

## 使用 Javolution 的执行抖动

![](img/81c9dc4f446215f3827ad5c523130d89_56_1.png)

图 3-15. 使用 Javolution 库的执行抖动

## 3.2.6 使用 OpenMP 的 C 并行性

为进行比较，图 3-16 和图 3-17 显示了 C 代码的性能和抖动。方法相同，即每隔一毫秒让出一毫秒时间，以大约半载运行，并将进程以 Linux 实时级别五十运行。有趣的是，无并发抖动比 Java 更大。双向、三向和四向并发抖动要小得多——C 约为 0.002 毫秒 (ms)，而 Java 约为 0.0325 毫秒。

![](img/81c9dc4f446215f3827ad5c523130d89_57_0.png)

图 3-16. 使用 OpenMP 的 C 并发

## 使用 C/OpenMP 的半载执行抖动

![](img/81c9dc4f446215f3827ad5c523130d89_58_0.png)

图 3-17. C 和 OpenMP 的执行抖动

### 表 3-1. “半载”下的归一化并行化时间比较

| 案例 | 2路交叉点 | 3路交叉点 | 4路交叉点 | 2路负载分割 | 3路负载分割 | 4路负载分割 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| N-1-Timer | 35,600 | 28,300 | 23,600 | 55% | 39% | 31% |
| N-Timer | 36,200 | 30,400 | 24,700 | 55% | 39% | 32% |
| ExecutorService | 34,400 | 35,000 | 27,700 | 54% | 40% | 34% |
| ForkJoinPool | 68,500 | 47,900 | 42,100 | 60% | 44% | 37% |
| ParallelJava | 28,600 | 23,500 | 21,200 | 53% | 38% | 30% |
| Javolution | 10,600 | 28,100 | 27,500 | 51% | 39% | 32% |
| C | 10,400 | 7,800 | 7,200 | 47% | 32% | 25% |

## 3.3 在“全载”下使用实时调度进行并行化

在上一节中，基准代码在大约每毫秒连续计算后显式让出 1 毫秒——结果大约为 50% 的负载。在本节中，计算任务以 100% 负载运行。为了帮助前面描述的线程抖动问题，Java 测试使用 Linux 实时优先级五十运行。

图 3-18 显示了所有技术的双向工作负载性能曲线。由于差异在图形上难以看清，图例按性能改进顺序列出了方法。分叉-合并池和执行器服务表现最差。Parallel Java 性能最好。

图 3-19 显示了三向负载分割的结果。同样，分叉-合并池和执行器服务表现最差，Parallel Java 最好。图 3-20 显示了四向负载分割。

没有一种 Java 并发计算技术在利用可用核心方面能比得上 C。

## 2路分割的执行时间

![](img/81c9dc4f446215f3827ad5c523130d89_59_0.png)

图 3-18. 实时优先级下双向负载分割的性能曲线

## 3路分割的执行时间

![](img/81c9dc4f446215f3827ad5c523130d89_60_0.png)

图 3-19. 实时优先级下三向负载分割的性能曲线

## 4路分割的执行时间

![](img/81c9dc4f446215f3827ad5c523130d89_60_1.png)

图 3-20. 实时优先级下四向负载分割的性能曲线

表 3-2 数值总结了研究结果。图 3-21 至图 3-23 显示执行抖动。比较 N 计时器和 N-1 计时器的性能显示结果不一。一种在双向并行性上表现更好，另一种在四向并行性上表现更好。

ExecutorService 的性能优于 ForkJoinPool，抖动更低。Parallel Java 始终表现出最佳的并行性，并且表现出良好的抖动行为。

将 C 与 Java 结果进行比较可以看出，最佳的双向 Java 并行负载分割比 C 差约 3%。在四向负载分割下，此差异增加到 4%。

### 表 3-2. 全载下的归一化并行化时间比较

| 案例 | 2路交叉点 | 3路交叉点 | 4路交叉点 | 2路负载分割 | 3路负载分割 | 4路负载分割 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| N-1-Timer | 39,500 | 28,600 | 29,500 | 56% | 40% | 35% |
| N-Timer | 43,900 | 29,400 | 27,500 | 57% | 40% | 31% |
| ExecutorService | 47,700 | 39,300 | 30,900 | 56% | 41% | 33% |
| ForkJoinPool | 79,300 | 54,200 | 46,200 | 62% | 46% | 36% |
| ParallelJava | 30,800 | 26,800 | 25,200 | 55% | 39% | 31% |
| Javolution | 40,000 | 32,500 | 30,300 | 56% | 40% | 32% |
| C | 13,000 | 10,400 | 9,100 | 52% | 35% | 27% |

## 2向工作负载的执行抖动

![](img/81c9dc4f446215f3827ad5c523130d89_62_0.png)

图 3-21. 全载下的 2向执行抖动

## 3向工作负载的执行抖动

![](img/81c9dc4f446215f3827ad5c523130d89_62_1.png)

图 3-22. 3-Way Execution Jitter at Full Loading (1 of 2)

![](img/81c9dc4f446215f3827ad5c523130d89_63_0.png)

### 图 3-23. 3-Way Execution Jitter at Full Loading (2 of 2)

## 3.4 数值计算中 Java 并行性总结

在四核 Linux 系统上进行了测试，以查看 Java 能多有效地并行化简单工作负载。Linux 可以使用默认调度运行应用程序，也可以使用实时优先级的实时调度运行应用程序。

测试了各种 Java 实用程序类，以查看它们在 50% 负载和 100% 负载下的表现。使用默认 Linux 调度时，出现了各种“线程抖动”情况，导致线程执行时间不稳定。在一种情况下，线程抖动很严重，以至于添加第三个或第四个核心没有带来计算收益。问题可能与测试反复“同时”启动多个工作负载且这些工作负载也同时完成的方式有关。但是，该研究没有资源调查这是否是问题的根源。请注意，C 版本的测试没有这个问题。

完全消除 Java 线程抖动的方法是使用 Linux 轮转调度在实时优先级下安排应用程序运行。

在 50% 负载下，C 四向负载分割能够实现“完美”的 25% 执行时间缩减。在 100% 负载下，这增加到 27%。最佳 Java 并行化方法效果低 4% 到 5%。

比较了五种 Java 并行性机制。三种标准机制是 Timer、ExecutorService 和 ForkJoinPool。两种第三方机制是使用 ParallelJava 库和 Javolution 库。ParallelJava 始终获得最佳吞吐量。Javolution 和基于 Timer 的方法总体性能居次。ForkJoinPool 始终获得最差吞吐量。

