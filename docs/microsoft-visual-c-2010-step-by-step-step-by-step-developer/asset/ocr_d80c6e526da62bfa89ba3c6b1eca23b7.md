In the next exercise, you will attempt to report the status of each task so that you can see when they have completed or have been canceled.

# # Canceling a Parallel For or ForEach Loop

The Parallel.For and Parallel.ForEach methods don't provide you with direct access to the Task objects that have been created. Indeed, you don't even know how many tasks are running—the .NET Framework uses its own heuristics to work out the optimal number to use based on the resources available and the current workload of the computer.

If you want to stop the Parallel.For or Parallel.ForEach method early, you must use a ParallelLoopState object. The method you specify as the body of the loop must include an additional ParallelLoopState parameter. The TPL creates a ParallelLoopState object and passes it as this parameter into the method. The TPL uses this object to hold information about each method invocation. The method can call the Stop method of this object to indicate that the TPL should not attempt to perform any iterations beyond those that have already started and finished. The following example shows the Parallel.For method calling the doLoopWork method for each iteration. The doLoopWork method examines the iteration variable; if it is greater than 600, the method calls the Stop method of the ParallelLoopState parameter. This causes the Parallel.For method to stop running further iterations of the loop. (Iterations currently running might continue to completion.)

![](bbox=[0.13, 0.53, 0.17, 0.57])

> > **Note** Remember that the iterations in a Parallel.For loop are not run in a specific sequence. Consequently, canceling the loop when the iteration variable has the value 600 does not guarantee that the previous 599 iterations have already run. Equally, some iterations with values greater than 600 might already have completed.

```
```csharp
Parallel.For(0, 1000, doLoopWork);
...
private void doLoopWork(int i, ParallelLoopState p)
{
    ...
    if (i > 600)
    {
        p.Stop();
    }
}
```
```