
devotes a small amount of time to another task. The CPU never actually performs two tasks at the same instant. Instead, it performs a piece of one task, and then a piece of another task. The CPU performs so quickly that each task seems to execute without interruption. The tasks execute concurrently, or during the same time period.

![](img/eb7f478c8faf5839c481ed4df6f56c8b_704_0.png)

Figure 15-2 Executing multiple threads in a single-processor processing system

> NOTE
> Programmers say that concurrent tasks run in parallel. When you examine Figure 15-2, you can understand the use of this term.

In Figure 15-2, you can see that over time, the processor executes part of the first thread (T1). Then T1 must wait while the processor devotes some time to the second thread (T2), and then to the third thread (T3). Eventually, T1 runs for a while again, and then the other threads get more processing time. The intervals might not always be equal, as shown in Figure 15-2, but each thread gets a slice of the processor's time.

The concept of sharing processor time is known as timeslicing. With timeslicing, each thread receives a small segment of processor time, called a quantum. A thread can execute for this brief period, but at the end of the quantum, the processor can be assigned to a new thread.

Perhaps you have seen an expert chess player participate in chess games with several opponents at once. The chess player makes a move on the first playing board, and then moves to the second board against a second opponent while the first opponent analyzes his next move. The master can move to the third board, make a move, and return to the first board before the first opponent is even ready to respond. To the first opponent, it might seem as though the expert player is devoting all of her time to him. Because the expert is so fast, she can play other opponents in the first opponent's "downtime." Executing multiple threads on a single CPU works in a similar way. The CPU transfers its intention from thread to thread so quickly that the tasks don't even "miss" the CPU's attention.

You use multithreading to improve the performance of your programs. Multithreaded programs often run faster, but more important, they are more user friendly. With a multithreaded program, your user can continue to click buttons while your program is reading a data file. With multithreading, an animated figure can perform on one part of the screen while the user makes menu selections on another part of the screen. When you use the Internet, multithreading increases in importance. For example, you can begin to read a long text file or listen to an audio file while it is still downloading. Web users are likely to abandon a site if downloading a file takes too long. When you use multithreading to perform concurrent tasks, you are more likely to retain visitors to your Web site—this is particularly important if your site sells a product or service.

> NOTE Programmers sometimes use the terms “thread of execution” or “execution context” to describe a thread. They also describe a thread as a lightweight process because it is not a full-blown program. Rather, a thread must run within the context of a full, heavyweight program.

## TWO TRUTHS AND A LIE: UNDERSTANDING THREADS AND MULTITHREADING
- 1. Single-thread programs contain statements that execute in very rapid sequence, but only one statement executes at a time.
- 2. On modern computers with a single CPU, any number of threads can execute simultaneously.
- 3. With timeslicing, each executing thread receives a small segment of processor time, called a quantum.
- The statement is false if you use a computer system that contains more than one CPU. Multiple threads can execute simultaneously on any one quantum at a time. Multithreading allows programs to perform concurrent operations.

## LEARNING ABOUT A THREAD'S LIFE CYCLE

Technically, every program you have created is a thread. You can use the Thread class to create additional threads. A thread object can be in one of several states during its life, including Unstarted, Running, and Stopped. Figure 15-3 shows the relationship of many thread states, and Table 15-1 summarizes how they operate. Continue to refer to Figure 15-3 and Table 15-1 as you read through this section.

> NOTE “Started” is not a Thread state. In other words, there is no definition of the ThreadState enumeration in the .NET documentation. However, “started” describes many threads.

> NOTE Figure 15-3 does not show the Suspended state. Later in this chapter, you will learn that any thread might move into the background as well as being in one of the other states.

![](img/eb7f478c8faf5839c481ed4df6f56c8b_705_0.png)

| Thread state | Description |
| --- | --- |
| Unstarted | The Thread.Start() method has not yet been invoked on the thread |
| Running | The thread has been started, it is not blocked, and there is no pending abort request |
| StopRequested | The thread has been requested to stop |
| SuspendRequested | The thread is being requested to suspend |
| Background | The thread is being executed in the background |
| Stopped | The thread has stopped |
| WaitSleepJoin | The thread is blocked |
| Suspended | The thread has been suspended |
| AbortRequested | The Thread Abort() method has been invoked on the thread, but the thread is not yet dead |
| Aborted | The thread state includes AbortRequested and the thread is dead, but its state has not yet been changed to Stopped |

Table 15-1 The execution states of a Thread

A program that instantiates a Thread object passes a ThreadStart delegate to the object's constructor. A ThreadStart delegate acts as a reference to a method that the Thread executes. The delegate is initialized with a parameterless void method. When you create a thread, it is in the Unstarted state. For example, the following statement instantiates a Thread named myThread:

```
Thread myThread = new Thread(WriteB);
```

In this statement, WriteB is the name of a method with return type void and no parameters. When you use the method's name as a parameter to Thread, you do not include parentheses. For example, WriteB() might be defined as follows:

```
public static void WriteB()
{
    Console.WriteLine("B");
}
```

Alternatively, you can create a ThreadStart object and assign it as the delegate as follows:

```
ThreadStart ts = new ThreadStart(WriteB);
Thread t = new Thread(ts);
```

Creating a ThreadStart object and then passing it to the Thread constructor is necessary in some other programming languages and in older versions of C#. However, in newer versions of C#, you do not need to create a ThreadStart object explicitly.

> NOTE
> You learned about delegates in Chapter 12. They are objects that act as intermediaries in transferring messages from senders to receivers.

Threads created within the common language runtime are initially in the Unstarted state. External threads that come into the runtime are already in the Running state.

## THE UNSTARTED, RUNNING, AND STOPPED STATES

A Thread that has been created remains Unstarted until a program calls the Thread's Start() method. The Start() method places the Thread in the Running state and returns control to the program. The name of the Running state is misleading. A better description for a started Thread is runnable, which means that the Thread can run. A Running Thread might not actually be running or executing at the moment because the CPU might be busy elsewhere. Just as your runnable automobile might not be running at the moment and cannot pass through an intersection until the traffic light allows it, a runnable Thread cannot run until the CPU allocates some time to it. When the operating system assigns a processor to a thread, it is dispatching the thread. A Thread that is Running has the capability of executing concurrently with other Threads; at any moment the CPU might be running a different Thread. When processor time is assigned to the Thread, the method that was specified as the ThreadStart delegate starts to execute.

You can also use a ParameterizedThreadStart delegate to which you can pass a method that requires arguments. For more information, visit msdn2.microsoft.com.

Figure 15-4 shows a program that demonstrates a running thread. To use a Thread in a program, you include the statement using System.Threading; at the top of the file. Within the Main() method of the Thread1 class, a Thread named t is declared. The ThreadStart delegate WriteB is passed to the constructor. Before the shaded statement, the Thread named t is Unstarted; in the shaded statement, the Thread becomes Started. The Main() method runs in its own thread, writing “A” 200 times, and the Thread named t runs separately, writing “B” 200 times.

```
using System;
using System.Threading;
class Thread1
{
   const int TIMES = 200;
   public static void Main()
   {
      Thread t = new Thread(WriteB);
      t.Start();
      for(int x = 0; x < TIMES; ++x)
         Console.Write("A ");
   }
   public static void WriteB()
   {
      for(int x = 0; x < TIMES; ++x)
         Console.Write("B ");
   }
}
```

Figure 15-4 The Thread1 class

Figure 15-5 shows two executions of the program. Notice that in the first execution, “A” prints 15 times before “B” prints for the first time, but in the second execution, “A” prints 28 times before “B” is written. If you ran the program additional times, each output might appear differently. Depending on available resources, the operating system might alternate
