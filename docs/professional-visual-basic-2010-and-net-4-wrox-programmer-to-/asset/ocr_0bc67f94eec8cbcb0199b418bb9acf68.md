instead of the classic

```
Catch ex As Exception
    For Each innerEx As Exception In ex.InnerExceptions
        Debug.WriteLine(innerEx.ToString())
    Next ' Do something considering the innerEx Exception
End Try
```

An AggregateException contains one or more exceptions that occurred during the execution of parallel and concurrent code. However, this class isn’t specifically for parallel computing, it can be used to represent one or more errors that occur during application execution. Therefore, once it is captured, it is possible to iterate through each individual exception contained in the InnerExceptions read-only collection of Exception. In this case, the Parallel.ForEach without the custom partitioner will display the contents of as many exceptions. The loop result will look like it was stopped using the Stop keyword. However, as it is possible to catch the AggregateException, you can make decisions based on the problems that made it impossible to complete all the iterations. In this case, a sequential For Each loop retrieves all the information about each Exception in InnerExceptions. Listing 33-11 shows the information about the first two exceptions converted to a string and sent to the Debug output.

```
Catch ex As AggregateException
    For Each innerEx As Exception In ex.InnerExceptions
        Debug.WriteLine(innerEx.ToString())
    Next ' Do something considering the innerEx Exception
End Try
```

# LISTING 33-11: Debug output, with two exceptions found in the InnerExceptions collection

```
System.TimedOutException: Parallel.ForEach is taking more than 3 seconds to complete.
   at System.ConsoleApplication1.Module1.<Closure$__2>Lambda$__1(Int32 number,
   ParallelLoopState loopState) in
   C:\Users\Public\Documents\Visual Studio 2010\Projects\ConsoleApplication33\Module1.vb:line 255
   at System.Threading.Tasks.Task.<>c__DisplayClass32.<b__31>b__2(PartitionForEachWorker`b__30()
   at System.Threading.Tasks.Task.InnerInvoke()
   at System.Threading.Tasks.Task.InnerInvokeWithArg(Task childTask)
   at System.Threading.Tasks.Task.<>c__DisplayClass7.<ExecuteSelfReplicating_b__6(Object )
System.TimedOutException: Parallel.ForEach is taking more than 3 seconds to complete.
   at System.ConsoleApplication1.Module1.<Closure$__2>Lambda$__1(Int32 number,
   ParallelLoopState loopState) in
   C:\Users\Public\Documents\Visual Studio 2010\Projects\ConsoleApplication33\Module1.vb:line 255
   at System.Threading.Tasks.Task.<>c__DisplayClass32.<b__31>b__2(PartitionForEachWorker`b__30()
   at System.Threading.Tasks.Task.InnerInvoke()
   at System.Threading.Tasks.Task.InnerInvokeWithArg(Task childTask)
   at System.Threading.Tasks.Task.<>c__DisplayClass7.<ExecuteSelfReplicating_b__6(Object )
```

> As you can see in Listing 33-11, the two exceptions display the same information to the Debug output. However, most of the time you will use a more sophisticated exception management technique, and you will provide more information about the iteration that is generating the problem. This example focuses on the differences between an AggregateException and the traditional Exception. It doesn’t promote the practice of writing information about errors to the Debug output as a complete exception management technique.

# SPECIFYING THE DESIRED DEGREE OF PARALLELISM

TPL methods always try to achieve the best results using all the available logical cores. Sometimes, however, you don’t want to use all the available cores in a parallel loop, either because you have specific needs, and therefore better plans for the remaining available cores, or you want to leave one core free to create a