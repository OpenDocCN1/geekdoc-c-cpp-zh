![](bbox=[0.145, 0.105, 0.785, 0.425])

FIGURE 10-10: Stack of Parallel Computing Platform elements

The two main blocks (represented by Programming Models and Concurrency Run-time) are shipped with .NET Framework and with the Visual C++ 2010 Run-time, while the Integrated Tools are the part of Visual Studio 2010. As you can see, there are separate (but very similar) stacks for managed code (in the middle part of Figure 10-10) and native code (the right part of the figure). This discussion addresses only the managed stack.

Contrary to the thread-based model developers have used for a long time, the new programming model is declarative. Developers can split up their algorithms and longer code into smaller tasks, and can declare control flow among them. For example, they can declare that certain tasks can run concurrently, while others should run in a certain, well-defined order. Executing tasks according to the defined control flow is the responsibility of the run-time. Thread management, synchronization, and recovery from exceptions are all done by the run-time.

Following are key components of the Managed Code stack:

+   > Task Parallel Library (TPL) — This is the run-time element providing this functionality with its high-level programming concepts.

+   > Parallel Language Integrated Query (PLINQ) — This utilizes TPL for data parallelism. Standard LINQ expressions can be easily marked for concurrent execution (even a degree of parallelism can be set up), and so data can be processed in a multithreaded fashion without knowing anything about threads or TPL concepts.

+   > The Concurrency Run-time — This is responsible for translating the concept using tasks into threading. It uses the ThreadPool as its fundamental tool to manage .NET Framework-level and operating system-level threads.