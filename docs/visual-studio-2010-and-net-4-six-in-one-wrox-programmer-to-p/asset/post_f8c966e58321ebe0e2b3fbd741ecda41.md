
```
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("*** Invoke with default ParallelOptions");
            var start = DateTime.Now;
            Parallel.Invoke(
                () => { CPUSpinningAction("Task A", start); },
                () => { CPUSpinningAction("Task B", start); },
                () => { CPUSpinningAction("Task C", start); },
                () => { CPUSpinningAction("Task D", start); }
            );
            Console.WriteLine();
            Console.WriteLine("*** Invoke with manual ParallelOptions");
            var maxTwoCPUs = new ParallelOptions { MaxDegreeOfParallelism = 2 };
            start = DateTime.Now;
            Parallel.Invoke(maxTwoCPUs,
                () => { CPUSpinningAction("Task A", start); },
                () => { CPUSpinningAction("Task B", start); },
                () => { CPUSpinningAction("Task C", start); },
                () => { CPUSpinningAction("Task D", start); }
            );
        }

        static void CPUSpinningAction(string message, DateTime start)
        {
            Console.WriteLine("{0,6:0} {1} started",
                (DateTime.Now - start).TotalMilliseconds, message);
            long sum = 0;
            for (int i = 0; i < 10000000; i++)
            {
                if (Environment.ProcessorCount > 0)
                    sum += i;
            }
            Console.WriteLine("{0,6:0} {1} finished",
                (DateTime.Now - start).TotalMilliseconds, message);
        }
    }
}
```

Code file [Program.cs] available for download at Wrox.com

The first Invoke call uses the default options, while the second one passes a ParallelOptions instance, setting it up so that up to two concurrent operations can be executed at the same time. For demonstration purposes, the CPUSpinningAction method is invoked, which runs a cycle just for consuming CPU resources to emulate a long computation. Having a look at Figure 10-14, you can recognize the degree of parallelism changing.

![](img/82380937858cf194794c233587bd3c1e_473_0.png)

FIGURE 10-14: Parallel.Invoke calls with different degrees of parallelism

The numbers before task messages are the time in milliseconds elapsed from the start of the Invoke call. The first Invoke started all the four parallel tasks (the demo was run on a quad-core machine). The second Invoke call started only two tasks (because of the maximum degree of parallelism specified), and the other two had to wait while a thread became free for the task.

## Parallel.For

While Parallel.Invoke has only two overloads, Parallel.For offers a dozen methods that fall into two categories: For and the generic For<TLocal> method. For has the following overloads:

```
ParallelLoopResult For(int fromInclusive, int toExclusive, Action<int> body);
ParallelLoopResult For(int fromInclusive, int toExclusive, Action<int, ParallelLoopState> body);
ParallelLoopResult For(int fromInclusive, int toExclusive, ParallelOptions options, Action<int> body);
ParallelLoopResult For(int fromInclusive, int toExclusive, ParallelOptions options, Action<int, ParallelLoopState> body);
ParallelLoopResult For(long fromInclusive, long toExclusive, Action<long> body);
ParallelLoopResult For(long fromInclusive, long toExclusive, Action<long, ParallelLoopState> body);
ParallelLoopResult For(long fromInclusive, long toExclusive, ParallelOptions options, Action<long> body);
ParallelLoopResult For(long fromInclusive, long toExclusive, ParallelOptions options, Action<long, ParallelLoopState> body);
```

As you see, the first four methods use int parameters, while the second four mirror them with long arguments.

The cycle iterates from the fromInclusive value to the one before toExclusive. When you use the values 0 and 3, the iteration body will be executed for 0, 1, and 2, but not for 3. When you set fromInclusive greater than or equal to toExclusive, the cycle won't execute the body.

Just as in the case of Parallel.Invoke, you can use a ParallelOptions instance during the execution. You can run two kinds of bodies with the For method. The first, represented by an Action<int> or Action<long> instance, simply takes the iteration counter that can be used in the bodies. When your logic requires that, in certain conditions, you break the cycle, use the Action<int>, ParallelLoopState, or Action<long>, ParallelLoopState instances. In this case, the body code will get a ParallelLoopState instance, letting you break a cycle, or be aware of the fact that one of the body methods has already requested a break.

ParallelLoopState instances will be created by the Parallel.For method for each thread. You must not instantiate this class, or pass an instance among the threads. Within the iteration body you are allowed to call the loop state instance's Stop or Break method, or read its properties. Table 10-3 describes the semantics of ParallelLoopState members.

### TABLE 10-3: ParallelLoopState Members

| MEMBER | DESCRIPTION |
| :--- | :--- |
| Break | This method communicates that the parallel loop should cease execution (at the system's earliest convenience) of iterations beyond the current iteration. You may use Break to communicate to the loop that no other iterations after the current iteration need to be run. For example, if Break is called from the third iteration of a for loop iterating in parallel from 0 to 10, all iterations less than 3 should still be run, but the iterations from 4 through to 10 are not necessary. The loop does not start iterations with indices greater than the index of iteration invoking Break, but does not abort iterations already started. It may happen that any iteration with an index that is not assumed to run after Break has already been started. Instead, the LowestBreakIteration property is set to the iteration index calling Break. Iterations already started can check for this property to decide whether to break the cycle or not. More iterations can call Break. In this case, LowestBreakIteration is set to the current iteration's index, if that index is less than the current value of LowestBreakIteration. |
| Stop | This method communicates that the parallel loop should cease execution at the system's earliest convenience. You may use Stop to communicate to the loop that no other iterations need to be run. Invoking Stop will halt starting new iterations. However, it does not abort iterations already started. Instead, it sets the IsStopped property to true. |
| IsExceptional | This property tells whether any iteration of the loop has thrown an exception that went unhandled by that iteration. |
| IsStopped | The true value of this property indicates that one of the iterations has called Stop. |
| LowestBreakIteration | This property retrieves a Nullable<long> value that represents the lowest iteration of the loop from which Break was called. If no iteration of the loop called Break, it will return null. |
| ShouldExitCurrentIteration | The true value of this property indicates that the current iteration of the loop should exit based on requests made by this or other iterations. It may be either because a Stop was invoked, or a Break, where the breaking iteration's index was less than the current iteration index. |

Each method retrieves a ParallelLoopResult instance that provides a completion status on the execution of the loop. The IsCompleted property of the structure tells you whether the loop has finished, or interrupted before all iterations could run. The LowestBreakIteration property tells you the index of the lowest iteration from which Break was called.

Let's demonstrate these concepts with a simple example searching for a specific byte in an array of blobs. Listing 10-12 shows the source code of the Program.cs file in the example's console application.

```
LISTING 10-12: Program.cs Demonstrating Parallel.For with ParallelLoopState

using System;
using System.Threading.Tasks;

namespace ParallelFor
{
    class Program
    {
        static void Main(string[] args)
        {
            const int ByteSeries = 100000;
            const int BlobSize = 100;
```
