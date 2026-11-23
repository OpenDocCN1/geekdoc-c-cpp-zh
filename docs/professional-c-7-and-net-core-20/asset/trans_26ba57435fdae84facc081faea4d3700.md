

运行程序，可以看到多个任务并发启动，但信号量被锁定后，所有其他任务都需要等待，直到信号量再次释放：

```
RunLockWithAwaitAsync
two waiting for lock
LockWithSemaphore started
LockWithSemaphore started
five waiting for lock
five waiting for lock
six waiting for lock
one waiting for lock
three waiting for lock
three LockWithSemaphore started
three LockWithSemaphore ending
five LockWithSemaphore started
five LockWithSemaphore ending
five LockWithSemaphore ending
four LockWithSemaphore started
four LockWithSemaphore ending
six LockWithSemaphore started
six LockWithSemaphore ending
one LockWithSemaphore ending
one LockWithSemaphore started
one LockWithSemaphore ending
```

为简化锁的使用，可以创建一个实现 IDisposable 接口的类来管理资源。使用此类，可以像使用 lock 语句锁定和释放信号量一样使用 using 语句。

以下代码片段实现了 AsyncSemaphore 类，该类在构造函数中分配一个 SemaphoreSlim，并在调用 AsyncSemaphore 上的 WaitAsync 方法时返回实现 IDisposable 接口的内部类 SemaphoreReleaser。调用 Dispose 方法时，释放信号量（代码文件 LockAcrossAwait/AsyncSemaphore.cs）：

```
public sealed class AsyncSemaphore
{
    private class SemaphoreReleaser : IDisposable
    {
        private SemaphoreSlim _semaphore;

        public SemaphoreReleaser(SemaphoreSlim semaphore) =>
            _semaphore = semaphore;

        public void Dispose() => _semaphore.Release();
    }

    private SemaphoreSlim _semaphore;

    public AsyncSemaphore() =>
        _semaphore = new SemaphoreSlim(1);

    public async Task<IDisposable> WaitAsync()
    {
        await _semaphore.WaitAsync();
        return new SemaphoreReleaser(_semaphore) as IDisposable;
    }
}
```

与之前所示的 LockWithSemaphore 方法不同，现在可以在锁定信号量的位置使用 using 语句。请记住，using 语句会创建 catch/finally 块，并在 finally 块中调用 Dispose 方法（代码文件 LockAcrossAwait/Program.cs）：

```
private static AsyncSemaphore s_asyncSemaphore = new AsyncSemaphore();

public static async Task UseAsyncSemaphore(string title)
{
    using (await s_asyncSemaphore.WaitAsync())
    {
        Console.WriteLine($"{title} {nameof(LockWithSemaphore)} started");
        await Task.Delay(500);
        Console.WriteLine($"{title} {nameof(LockWithSemaphore)} ending");
    }
}
```

使用与 LockWithSemaphore 方法类似的 UseAsyncSemaphore 方法会产生相同的行为。但是，只需编写一次类，跨 await 锁定就会变得更简单。

## 摘要

本章探讨了如何使用 System.Threading.Tasks 命名空间编写使用多个任务的应用程序。在应用程序中使用多线程需要仔细规划。线程过多会导致资源问题，线程过少会导致应用程序迟缓且性能不佳。使用任务，可以获得对线程的抽象。这种抽象有助于避免创建过多线程，因为线程是从线程池中复用的。

你已了解创建多个任务的各种方式，例如 Parallel 类，它通过 Parallel.Invoke、Parallel.ForEach 和 Parallel.For 提供任务并行和数据并行。使用 Task 类，你已了解如何对并行编程获得更多控制。任务可以在调用线程中同步运行，使用线程池中的线程，也可以创建单独的新线程。任务还提供层次模型，可用于创建子任务，并提供取消完整层次结构的方式。

取消框架提供了一种标准机制，可用不同类以相同方式提前取消任务。

你已了解 .NET 中可用的几种同步对象，以及在什么场景下哪种同步对象具有优势。可以使用 lock 关键字进行简单的同步。幕后，是 Monitor 类型允许设置超时，而这使用 lock 关键字无法实现。对于进程间同步，Mutex 对象提供类似功能。使用 Semaphore 对象，你了解了一种带有计数的同步对象——允许某些任务并发运行。为了向其他人通知信息已就绪，讨论了各种事件对象，例如 AutoResetEvent、ManualResetEvent 和 CountdownEvent。ReaderWriterLock 提供了一种让多个读取器和一个写入器的简单方法。Barrier 类型允许更复杂的场景，其中多个任务可以并发运行，直到达到同步点。一旦所有任务都到达此点，所有任务都可以继续并发运行，以在下一个同步点相遇。

以下是关于线程的一些最终准则：

- 尽量将同步要求降至最低。同步很复杂且会阻塞线程。如果尽量避免共享状态，可以避免同步。当然，这并非总是可行。
- 类的静态成员应为线程安全。通常，.NET Framework 中的类也是如此。
- 实例状态不需要线程安全。为了获得最佳性能，同步最好在需要的类外部使用，而不是用于类的每个成员。.NET Framework 类的实例成员通常不是线程安全的。在 Microsoft API 文档中，可以在 .NET Framework 的每个类的“线程安全”部分找到此信息。

下一章将介绍另一个核心 .NET 主题：文件和流。

## 文件和流

### 本章内容

- 探索目录结构
- 移动、复制和删除文件及文件夹
- 读取和写入文件中的文本
- 使用流读取和写入文件
- 使用读取器和写入器读取和写入文件
- 压缩文件
- 监视文件更改
- 使用管道进行通信
- 使用 Windows Runtime 流

### 本章 WROX.COM 代码下载

本章的 Wrox.com 代码下载位于 www.wrox.com 的“下载代码”选项卡中。源代码也可在 https://github.com/ProfessionalCSharp/ProfessionalCSharp7/ 的 FilesAndStreams 目录中找到。

本章代码分为以下主要示例：

- DriveInformation
- WorkingWithFilesAndFolders
- StreamSamples
- ReaderWriterSamples
- CompressFileSample
- FileMonitor
- MemoryMappedFiles
- NamedPipes
- AnonymousPipes
- WindowsAppEditor

## 简介

读取和写入文件及目录时，可以使用简单的 API，也可以提供更多功能的高级 API。还需要区分 .NET 类和 Windows Runtime 提供的功能。从通用 Windows 平台 (UWP) Windows 应用中，无法访问任何目录的文件系统，只能访问特定目录。或者，可以创建和使用用户选择的文件。本章涵盖所有 Windows Runtime 类，这些类可让你使用简单的 API 读取和写入文件，也可使用流读取和写入用户选择的文件。可以同时使用 .NET 类型和 Windows Runtime，并将这两种技术混合使用，以便在 Windows Runtime 中利用 .NET 功能。

在使用流的过程中，你还将了解如何压缩数据，以及如何使用内存映射文件和管道在不同任务之间共享数据。

## 管理文件系统

用于浏览文件系统并执行移动、复制和删除文件等操作的类如图 22-1 所示。

![](img/f39ef1cbdb002552be11a83e02969baf_702_0.png)

图 22-1

以下列表说明了这些类的功能：

- FileSystemInfo—基类表示任何文件系统对象。
- FileInfo 和 File—这些类表示文件系统上的文件。
- DirectoryInfo 和 Directory—这些类表示文件系统上的文件夹。
- Path—此类包含可用于操作路径名的静态成员。
- DriveInfo—此类提供属性和方法，用于提供有关所选驱动器的信息。

> 注意 目录还是文件夹？这些术语经常混用。Directory 是文件系统对象的经典术语。目录包含文件和其他目录。Folder 源自 Apple 的 Lisa，是 GUI 对象。通常与图标关联以映射到目录。

