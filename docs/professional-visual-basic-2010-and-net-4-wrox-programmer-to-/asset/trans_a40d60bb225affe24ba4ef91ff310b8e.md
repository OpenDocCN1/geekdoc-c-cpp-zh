
## ParallelOptions

TPL 使你能够通过创建新 ParallelOptions 类的实例并更改其 MaxDegreeOfParallelism 属性的值来指定不同的最大所需并行度。清单 33-12 显示了两个著名子例程的新版本，它们使用 Parallel.For，即 Parallel.GenerateAESKeysMaxDegree 和 Parallel.GenerateMD5HashesMaxDegree。

现在，它们接收一个表示最大所需并行度的 Integer maxDegree。每个子例程都会创建一个 ParallelOptions 的本地实例，并将作为参数接收的值赋给其 MaxDegreeOfParallelism 属性，该属性是每个并行循环在循环体之前的新参数。这样一来，循环不会被优化以利用所有可用内核（因此，你将无法充分利用所有可用内核的实际数量，除非它们等于属性中指定的最大并行度）。

```vb
Dim ParallelOptions As New ParallelOptions()
ParallelOptions.MaxDegreeOfParallelism = maxDegree
```

## 清单 33-12：为 Parallel.For 循环指定最大所需并行度

![](img/855329d412afe94041d9d66af91073f1_1120_0.png)

```vb
Sub ParallelGenerateAESKeysMaxDegree(ByVal maxDegree As Integer)
    Dim parallelOptions As New ParallelOptions()
    parallelOptions.MaxDegreeOfParallelism = maxDegree
    Dim sw = Stopwatch.StartNew()
    Parallel.For(1, NUM_AES_KEYS + 1, parallelOptions,
        Sub(i As Integer)
            Dim result() As Byte
            Dim hexString As String
            Dim aesm As New AesManaged()
            aesm.GenerateKey()
            result = aesm.Key
            hexString = Convert.ToHexString(result)
            Console.WriteLine("AES: " + hexString)
        End Sub)
    Debug.WriteLine("AES: " + sw.Elapsed.ToString())
End Sub

Sub ParallelGenerateMD5HashesMaxDegree(ByVal maxDegree As Integer)
    Dim parallelOptions As New ParallelOptions()
    parallelOptions.MaxDegreeOfParallelism = maxDegree
    Dim sw = Stopwatch.StartNew()
    Parallel.For(1, NUM_MD5_HASHES + 1, parallelOptions,
        Sub(i As Integer)
            Dim md5 As MD5 = MD5.Create()
            Dim result() As Byte
            Dim data() As Byte
            Dim hexString As String
            data = Encoding.Unicode.GetBytes(Environment.UserName + i.ToString())
            result = md5.ComputeHash(data)
            hexString = Convert.ToHexString(result)
            Console.WriteLine("MD5: " + hexString)
        End Sub)
    Debug.WriteLine("MD5: " + sw.Elapsed.ToString())
End Sub
```

使用所需并行度的静态值并不方便，因为在更多内核可用时，这可能会限制可扩展性。应谨慎使用这些选项；最好根据可用逻辑内核的数量使用相对值，或考虑此数量，以便为代码的进一步可扩展性做好准备。

这样一来，就可以在运行时考虑逻辑内核数量，使用动态值调用这两个子例程。

```
Parallel.GenerateAESKeysMaxDegree(Environment.ProcessorCount - 1)
Parallel.GenerateMD5HashesMaxDegree(Environment.ProcessorCount - 1)
```

这两个 Parallel.For 循环都将尝试使用逻辑内核数量减 1 来工作。如果代码在四核微处理器上运行，则它将仅使用三个内核。

以下做法不适合最终代码的最佳实践。但是，有时你想知道两个并行化的子例程是否在同时执行时能提供更好的性能，同时限制每个子例程使用的内核数量。你可以使用以下行来测试这种情况：

```
Parallel.Invoke(Sub() ParallelGenerateAESKeysMaxDegree(2), Sub() ParallelGenerateAESKeysMaxDegree(2))
```

清单 33-12 中的代码片段

这两个子例程将并行启动，每个子例程都将尝试优化其执行，以使用四核微处理器中四个内核中的两个。前一行的明显缺点是它使用静态数量的内核。尽管如此，这仅用于性能测试目的。

ParallelOptions 还提供两个其他属性来控制更高级的选项：

- CancellationToken — 允许分配新的 System.Threading.CancellationToken 实例，以便传播通知，指示应取消并行操作。本章后面将详细介绍此属性的用法。
- TaskScheduler — 允许分配自定义的 System.Threading.Tasks.TaskScheduler 实例。除非你正在处理非常特定的算法，否则通常不需要定义自定义任务调度程序来调度并行任务。

## 了解硬件线程和逻辑内核

Environment.ProcessorCount 属性提供逻辑内核的数量。但是，有时逻辑内核（也称为硬件线程）的数量与物理内核的数量不同。

例如，具有四个物理内核并提供超线程技术的 Intel Core i7 微处理器会将数量翻倍至八个逻辑内核。因此，在这种情况下，Environment.ProcessorCount 为八，而非四。操作系统也使用八个逻辑处理器。

使用 TPL 创建的所有代码都使用多个软件线程运行。线程是低级通道，用于并行运行许多代码部分，以利用底层硬件中多个内核的存在。但是，大多数时候，在这些通道中运行的代码存在一些不足之处。它会等待 I/O 数据或其他线程完成，或者在等待从微处理器或系统内存中可用的不同缓存获取数据时会导致延迟。这意味着存在空闲执行单元。

超线程技术通过为每个物理内核复制架构状态，提供了更高的指令级并行度，以缓解当第一个线程在等待时，从第二个线程运行的并行代码的不足之处。这样一来，它看起来就像是一个具有真实物理内核数量两倍的微处理器。

> 逻辑内核与真实物理内核不同。虽然当每个物理内核拥有两个具有独立指令流的线程时，此技术有时可以通过提高指令级并行度来改善性能，但如果软件线程之间没有许多数据依赖关系，性能改善可能低于预期。这取决于应用程序。

由于 TPL 使用硬件线程（即逻辑内核）的数量来优化其执行，因此有时某些算法在出现更多内核时无法提供预期的可扩展性，因为它们不是真实的物理内核。例如，如果某个算法在使用八个物理内核执行时提供了 6.5 倍的加速比，那么在具有四个物理内核和八个逻辑内核（带有超线程技术）的微处理器上，它只会提供更为平淡的 4.5 倍加速比。

## 创建和管理任务

TPL 引入了新的基于任务的编程模型，以将多核性能转化为应用程序性能，而无需使用低级、更复杂且更笨重的线程。非常重要的是要理解，任务不是线程。任务使用线程运行。但是，这并不意味着它们替代了线程。事实上，前面示例中使用的所有并行循环都是通过创建任务来运行的，它们的并行和并发执行由底层线程支持，如图 33-8 所示。

![](img/855329d412afe94041d9d66af91073f1_1122_0.png)

## 图 33-8

使用任务时，它们使用底层线程（在特定硬件线程或逻辑内核上调度的软件线程）来运行其代码。但是，任务和线程之间不存在一对一关系。这意味着你在创建每个新任务时并不会创建一个新线程。CLR 会创建支持任务执行所需的必要线程。当然，这是创建任务时所发生情况的简化视图。

同步在多个线程中运行的代码确实很复杂。因此，基于任务的替代方案提供了一个绝佳的机会，可以将一些同步问题抛在脑后，尤其是那些关于工作调度机制的问题。CLR 使用 _工作窃取队列_ 来减少锁，并调度小工作块而不增加显著开销。创建新线程会引入巨大开销，但创建新任务会从现有线程“窃取”工作。因此，任务为能够利用多个内核的代码部分提供了一种新的轻量级机制。

默认任务调度程序依赖于底层线程池引擎。因此，当你创建新任务时，它将使用工作窃取队列来找到最合适的线程以将其入队。它会从现有线程窃取工作，或在必要时创建一个新线程。任务中包含的代码将在一个线程中运行，但这发生在底层，其开销小于手动创建新线程。

## System.Threading.Tasks.Task

到目前为止，TPL 一直在底层创建 System.Threading.Tasks.Task 的实例，以支持迭代的并行执行。此外，调用 Parallel.Invoke 也会创建与所调用委托数量相同的 Task 实例。

Task 表示异步操作。它提供许多方法和属性，使你能够控制其执行并获取其状态信息。Task 的创建与其执行独立。这意味着你对关联操作的执行拥有完全控制权。Task 类提供以下属性：

> 当你启动许多作为 Task 实例的异步操作时，任务调度程序会尝试并行运行它们，以便在运行时对所有可用逻辑内核进行负载平衡。但是，使用任务运行任何现有代码片段并不方便，因为任务会增加开销。有时使用任务没有意义。虽然此开销小于线程增加的开销，但它仍然是必须考虑的开销。例如，创建任务来运行两行代码作为两个独立的异步任务来解决非常简单的计算，这没有意义。请记住，测量并行执行与顺序版本之间实现的加速比，以决定并行性是否合适。

表 33-2 解释了本示例中考虑的三种可能情况。

## 表 33-2：Task 只读属性

| 属性 | 说明 |
| :--- | :--- |
| AsyncState | 创建 Task 实例时提供的状态对象 |
| CreationOptions | TaskCreationOptions 枚举值，用于向任务调度程序提供提示，以帮助其做出最佳调度决策 |
| CurrentId | 正在执行的 Task 的唯一 ID。它不等同于非托管代码中的线程 ID。 |
| Exception | 导致 Task 过早结束的 AggregateException。如果 Task 根本未抛出异常或在未抛出异常的情况下完成，则该值为 null。 |

