
variable name in the Address section and the body of the window shows the memory around that address.

![](img/4b094f2fedf2a850ca45ab75a3c83389_899_0.png)

### FIGURE 30-12

## Disassembly

Interesting debates arise periodically over the relative performance of two different code blocks. Occasionally this discussion devolves to talking about which MSIL instructions are used, and why one code block is faster because it generates one fewer instruction. Clearly, if you call that code block millions of times, disassembly might give your application a significant benefit. However, more often than not, a bit of high-level refactoring saves more time and involves less arguing. Figure 30-13 shows the Disassembly window (Debug > Windows > Disassembly) where a new GUID is created and then assigned to a variable. You can see MSIL instructions that make up this action.

![](img/4b094f2fedf2a850ca45ab75a3c83389_900_0.png)

### FIGURE 30-13

A breakpoint has been set on the call to the constructor, and the execution point is at this breakpoint (refer to Figure 30-13). While still in this window, you can step through the lines of MSIL and review what instructions are executed.

## Registers

Using the Disassembly window to step through MSIL instructions can become difficult to follow as different information is loaded, moved, and compared using a series of registers. The Registers window (Debug > Windows > Registers), as shown in Figure 30-14, enables the contents of the various registers to be monitored. Changes in a register value are highlighted in red, making it easy to see what happens as each line steps through in the Disassembly window.

![](img/4b094f2fedf2a850ca45ab75a3c83389_901_0.png)

### FIGURE 30-14

## THE PARALLEL DEBUGGING WINDOWS

Nowadays it is almost impossible to purchase a new computer that has a single processor. The trend to include multiple CPUs, which has been necessary due to physical limitations that have been reached in CPU architecture, will certainly continue into the future as the primary way for hardware vendors to release faster computers.

Unfortunately, software that has not been written to explicitly run on multiple CPUs does not run faster on a multi-core machine. This is a problem for many users who have been conditioned over the past couple of decades to expect their applications to run faster when they upgrade to newer hardware.

The solution is to ensure that your applications can execute different code paths concurrently on multiple CPUs. The traditional approach is to develop software using multiple threads or processes. Unfortunately, writing and debugging multithreaded applications is difficult and error-prone, even for an experienced developer.

Visual Studio 2017 and .NET Framework (since version 4.6) include a number of features aimed to simplify the act of writing such software. The Task Parallel Library (TPL) is a set of extensions to the .NET Framework to provide this functionality. The TPL includes language constructs, such as the `Parallel.For` and `Parallel.ForEach` loops, and collections specifically designed for concurrent access, including ConcurrentDictionary and ConcurrentQueue.

In the System.Threading.Tasks namespace are several classes that greatly simplify the effort involved in writing multithreaded and asynchronous code. The Task class is similar to a thread; however, it is more lightweight and therefore performs much better at run time. Writing parallel applications is only one part of the overall development life cycle — you also need effective tools for debugging parallel applications. To that end Visual Studio 2017 includes two debugging windows aimed specifically at parallel debugging — the Parallel Stacks window and the Parallel Tasks window.

## Parallel Stacks

You can use the Call Stack window to view the execution path of the current line of code when debugging. One of the limitations of this window is that you can see only a single call stack at a time. To see the call stack of other threads, you must use the Threads window or Debug Location toolbar to switch the debugger to a different thread.

The Parallel Stacks window (Debug > Windows > Parallel Stacks), as shown in Figure 30-15, is one of the more useful windows for debugging multithreaded and parallelized applications. It provides not just a way to view multiple call stacks at once but also provides a graphical visualization of the code execution, including showing how multiple threads are tied together and the execution paths that they share.

![](img/4b094f2fedf2a850ca45ab75a3c83389_903_0.png)

### FIGURE 30-15

The Parallel Stacks window in Figure 30-15 shows an application currently executing multiple threads. The call graph is read from bottom to top. The Main thread appears in one box (bottom left), and the other threads are grouped together in different boxes. The reason for these threads being grouped is because they share the same call stack. For example, at the current breakpoint, there are four threads that share a call stack that starts with __ThreadPoolWaitCallback.PerformWaitCallback and ends (at the top) with `FuncC`. Of those four threads, one continues on to execute `FuncD` and `FuncE`. Another executes `FuncF`, `FuncG`, and `FuncH`. The last two threads start with executing `FuncI` and `FuncJ` before splitting their call stack into `FuncK` on one hand and a `Task.Wait` on the other. You can see how visualizing all the call stacks at once provides a much better understanding of the state of the application as a whole and what has led to this state, rather than just the history of an individual thread.

A number of other icons are used on this screen. The execution point of the current thread is shown with a yellow arrow. This is against `FuncE` in a box on the center left side of the diagram (refer to Figure 30-15). Each box that the current thread has progressed through as part of its execution path is highlighted in blue. The wavy lines (also known as the cloth thread icon) shown against the calls to `FuncK` and `FuncH` in the top-right boxes indicates that these are the current execution points of a noncurrent thread.

You can hover over the thread count label at the top of each box to see the Thread IDs of the applicable threads. You can also right-click any entry in a call stack to access various functions such as navigating to the applicable line of source code in the code editor or switching the visualization to a different thread.

If you work with an application that uses numerous threads or tasks, or has a deep call stack, you may find that the Parallel Stacks call graph visualization does not fit into one window. In this case a thumbnail view appears in the bottom-right corner of the window, which enables you to easily pan around the visualization. You can see this in Figure 30-16.

![](img/4b094f2fedf2a850ca45ab75a3c83389_905_0.png)

### FIGURE 30-16

## Parallel Tasks

At the beginning of this section, the Task Parallel Library was introduced, which includes the `Task` class found in `System.Threading.Tasks` and the `Parallel.For` loops. The Tasks window (Debug > Windows > Tasks), as shown in [Figure 30-17], assists you in debugging applications that use these features by displaying a list with the state of all the current tasks.

![](img/4b094f2fedf2a850ca45ab75a3c83389_906_0.png)

### FIGURE 30-17

The application that has been paused has created a variety of tasks that are running, deadlocked, or in a waiting state. You can click the flag icon to flag one or more tasks for easier tracking.

> **NOTE**
> *Parallel.For, Parallel.ForEach, and the Parallel LINQ library (PLINQ) use the System.Threading.Tasks.Task class as part of their underlying implementation.*

## EXCEPTIONS

Visual Studio 2017 has a sophisticated exception handler that provides you with a lot of useful information. Figure 30-18 shows the Exception Assistant screen that appears when an exception is raised. In addition to providing more information, it also displays a series of actions. The list of possible actions varies depending on the type of exception being thrown. Common options include the ability to view details of the exception, to copy it to the clipboard, and to open exception settings.
