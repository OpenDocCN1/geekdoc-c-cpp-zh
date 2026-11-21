
Depending on the processing performed by the body of the loop, you might be able to replace this loop with a `Parallel.For` loop. For construct that can perform iterations in parallel, like this:

```
Parallel.For(0, 100, performLoopProcessing);
...
private void performLoopProcessing(int x)
{
    // Perform loop processing
}
```

Using the overloads of the `Parallel.For` method, you can provide local data that's private to each thread, specify various options for creating the tasks run by the `For` method, and create a `ParallelLoopState` object that can be used to pass state information to other concurrent iterations of the loop. (Using a `ParallelLoopState` object is described later in this chapter, in the section “Canceling tasks and handling exceptions.”)

### Parallel.ForEach<T>

You can use this method in place of a C# `foreach` statement. Like the `For` method, `ForEach` defines a loop in which iterations can run in parallel. You specify a collection that implements the `IEnumerable<T>` generic interface and a reference to a method that takes a single parameter of type `T`. The method is executed for each item in the collection, and the item is passed as the parameter to the method. Overloads are available with which you can provide private local thread data and specify options for creating the tasks run by the `ForEach` method.

### Parallel.Invoke

You can use this method to execute a set of parameter-less method calls as parallel tasks. You specify a list of delegated method calls (or lambda expressions) that take no parameters and don't return values. Each method call can be run on a separate thread, in any order. For example, the following code makes a series of method calls:

```
doWork();
doMoreWork();
doYetMoreWork();
```

You can replace these statements with the following code, which invokes these methods by using a series of tasks:

```
Parallel.Invoke(
    doWork,
    doMoreWork,
    doYetMoreWork
);
```

The `Parallel` class determines the degree of parallelism appropriate for the environment and workload of the computer. For example, if you use `Parallel.For` to implement a loop that performs 1,000 iterations, the `Parallel` class doesn't necessarily create 1,000 concurrent tasks (unless you have an exceptionally powerful processor with 1,000 cores). Instead, the `Parallel` class considers what it considers to be the optimal number of tasks that balances the available resources against the requirement to keep the processors occupied. A single task might perform multiple iterations, and the tasks will coordinate with each other to determine which iterations each task will perform. An important consequence of this is that you cannot guarantee the order in which the iterations are executed, so you must ensure that there are no dependencies between iterations; otherwise, you might encounter unexpected results, as you'll see later in this chapter.

In the next exercise, you'll return to the original version of the GraphDemo application and use the Parallel.ForEach class to perform operations concurrently.

## To use the Parallel class to parallelize operations in the GraphDemo application

- 1. Using Visual Studio 2022, open the GraphDemo solution, which is located in the \\Microsoft Press\\VCSBS\\Chapter 23\\Parallel GraphDemo folder in your Documents folder. This is a copy of the original GraphDemo application. It does not use tasks yet.

- 2. In Solution Explorer, in the GraphDemo project, expand the MainPage.xaml node, and then double-click MainPage.xaml.cs to display the code for the form in the Code and Text Editor window.

- 3. Add the following using directive to the list at the top of the file:

```
using System.Threading.Tasks;
```

- 4. Locate the generateGraphData method. It looks like this:

```
private void generateGraphData(byte[] data)
{
    double a = pixelWidth / 2;
    double b = a * a;
    double c = pixelHeight / 2;
    for (double x = 0; x < a; x++)
    {
        double s = x * x;
        double p = Math.Sqrt(b - s);
        for (double i = -p; i < p; i += 3)
        {
            double r = Math.Sqrt(s + i * i) / a;
            double q = (r - 1) * Math.Sin(24 * r);
            double y = q / 3 * (q * c);
            plotXY(data, (int)(x + (pixelWidth / 2)), (int)(y + (pixelHeight / 2)));
            plotXY(data, (int)(x + (pixelWidth / 2)), (int)(y + (pixelHeight / 2)));
        }
    }
}
```

The outer for loop that iterates through values of the variable x is a prime candidate for parallelization. You might also consider the inner loop based on the variable i. However, if you have nested loops such as those that occur in this code, it's good practice to parallelize the outer loops first and then test to see whether the performance of the application is sufficient. If it's not, work your way through nested loops and parallelize them starting with outer loops and moving to inner loops, testing the performance after you modify each one. You'll find that in many cases, parallelizing outer loops has the most impact on performance, whereas the effects of modifying inner loops are more marginal.

- 5. Cut the local variable definitions and the code in the body of the for loop and create a new private void method called calculateData with this code. The calculateData method should take an int parameter called x and a byte array called data. Also, move the statements that declare the local variables a, b, and c from the generateGraphData method to the start of the calculateData method. The following code shows the generateGraphData method with this code removed and the calculateData method added (do not try to compile this code yet):

```
private void generateGraphData(byte[] data)
{
    for (double x = 0; x < a; ++x)
    {
    }
}

private void calculateData(int x, byte[] data)
{
    double a = pixelWidth / 2;
    double b = a * a;
    double c = pixelHeight / 2;
    double s = x * x;
    double p = Math.Sqrt(b - s);
    for (double i = -p; i < p; i += 3)
    {
        double r = Math.Sqrt(s + i * i) / a;
        double q = (r - 1) * Math.Sin(24 * r);
        double y = q / 3 * (q * c);
        plotXY(data, (int)(x + (pixelWidth / 2)), (int)(y + (pixelHeight / 2)));
        plotXY(data, (int)(x + (pixelWidth / 2)), (int)(y + (pixelHeight / 2)));
    }
}
```

- 6. In the generateGraphData method, replace the for loop with the following statement shown in bold that calls the static Parallel.For method:

```
private void generateGraphData(byte[] data)
{
    Parallel.For(0, pixelWidth / 2, x => calculateData(x, data));
}
```

This code is the parallel equivalent of the original for loop. It iterates through the values from 0 to pixelWidth / 2 - 1 inclusive. Each invocation runs by using a task, and each task might run more than one iteration. The Parallel.For method finishes only when all the tasks it has created complete their work. Remember the Parallel.For method expects the final parameter to be a method that takes single integer parameter. It calls this method passing the current loop index as the parameter. In this example, the calculateData method doesn't match the required signature because it takes two parameters: an integer and a byte array. For this reason, the code uses a lambda expression that acts as an adapter that calls the calculateData method with the appropriate arguments.

- 7. On the Debug menu, select Start Debugging to build and run the application.

- 8. In the Graph Demo window, select Plot Graph. When the graph appears in the Graph Demo window, record the time taken to generate the graph. Repeat this action several times to get an average value.

You should notice that the application runs at least as quickly as the previous version that used Task objects and possibly faster, depending on the number of CPUs you have available.

Close the GraphDemo application and return to Visual Studio.

- 9. On the Debug menu, select Relaunch Performance Profiler. The app starts again, using Performance Profiler to track CPU use.

- 10. Select Plot Graph several times, waiting for a few seconds between selections.

- 11. Close the app and return to Visual Studio.

- 12. In the CPU usage graph, examine the CPU use. It should peak at 100 percent each time Plot Graph was selected. This is because the Parallel.For construct automatically takes advantage of all the available processors. So, on a dual-core machine, it will use two processor cores; on a quad-core machine, it will use four processor cores; and so on. You don't have to amend your code in any way to scale between processor architectures.

![](img/9e8943a8ec32fe260d556824a524bdf0_605_0.png)

## When not to use the Parallel class

Despite appearances and the best efforts of the Microsoft .NET development team, the Parallel class is not magic. You cannot use it without due consideration and just expect your applications to suddenly run significantly faster and produce the same results. The purpose of the Parallel class is to parallelize CPU-bound independent areas of your code.

If you're not running CPU-bound code, parallelizing it might not improve performance. In this case, the overhead of creating a task, running this task on a separate thread, and waiting for the task to complete is likely to be greater than the cost of running this method directly. The additional overhead might account for only a few milliseconds each time a method is called, but you should bear in mind the number of times a method runs. If the method call is located in a nested loop and is executed thousands of times, all these small overhead costs will add up. The general rule is to use Parallel.Invoke only when it is worthwhile. You should reserve Parallel.Invoke for operations that are computationally intensive; otherwise, the overhead of creating and managing tasks can actually slow down an application.

The other key consideration for using the Parallel class is that parallel operations should be independent. For example, if you attempt to use Parallel.For to parallelize a loop in which iterations have a dependency on each other, the results will be unpredictable. To see what I mean, look
