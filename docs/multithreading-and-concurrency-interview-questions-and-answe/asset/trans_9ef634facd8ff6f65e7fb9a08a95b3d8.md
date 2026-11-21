

### 1.80 使用 Fork/Join 框架可以解决什么类型的任务？

Fork/Join 框架的基类 java.util.concurrent.ForkJoinPool 基本上是一个线程池，用于执行 java.util.concurrent.ForkJoinTask 的实例。类 ForkJoinTask 提供了两个方法 fork() 和 join()。而 fork() 用于启动任务的异步执行，方法 join() 用于等待计算结果。因此，Fork/Join 框架可用于实现分治算法，其中更复杂的问题被分解为若干个更小、更容易解决的问题。

### 1.81 是否可以使用 Fork/Join 框架在数字数组中查找最小值？

在数字数组中查找最小值的问题可以通过使用分治算法来解决。可以非常轻松解决的最小问题是包含两个数字的数组，因为我们可以通过一次比较直接确定两个数字中较小的那个。采用分治方法，初始数组被分成两个长度相等的部分，并将两部分分别提供给两个扩展 ForkJoinTask 类的 RecursiveTask 实例。通过 fork 这两个任务，它们将被执行，并要么直接解决问题（如果其数组切片长度为两），要么再次递归地将数组分成两部分并 fork 两个新的 RecursiveTasks。最后，每个任务实例返回其结果（要么直接计算得出，要么等待两个子任务）。根任务随后返回数组中的最小值。

### 1.82 RecursiveTask 和 RecursiveAction 两个类有什么区别？

与 RecursiveTask 相反，RecursiveAction 的 compute() 方法不需要返回值。因此，当操作直接在某些数据结构上工作而无需返回计算值时，可以使用 RecursiveAction。

### 1.83 是否可以在 Java 8 中使用线程池执行流操作？

Collections 提供 parallelStream() 方法来创建由线程池处理的流。或者，您可以在给定流上调用中间方法 parallel() 将顺序流转换为并行流。

### 1.84 如何访问并行流操作所使用的线程池？

用于并行流操作的线程池可以通过 ForkJoinPool.commonPool() 访问。这样，我们可以使用 commonPool.getParallelism() 查询其并行级别。该级别在运行时无法更改，但可以通过提供以下 JVM 参数进行配置：-Djava.util.concurrent.ForkJoinPool.common.parallelism=5。

