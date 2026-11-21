
For example, the MemoryStream class in the System.IO namespace provides the Write method to write data synchronously to a stream in memory, but it also provides the BeginWrite and EndWrite methods to perform the same operation asynchronously. The BeginWrite method initiates the write operation that’s performed on a new thread. The BeginWrite method expects the programmer to provide a reference to a callback method that runs when the write operation completes; this reference is in the form of an AsyncCallback delegate. In this method, the programmer should implement any appropriate tidying up and call the EndWrite method to signify that the operation has completed. The following code example shows this pattern in action:

```
...
Byte[] buffer = ...; // populated with data to write to the MemoryStream
MemoryStream ms = new MemoryStream();
AsyncCallback callBack = new AsyncCallback(handleWriteCompleted);
ms.BeginWrite(buffer, 0, buffer.Length, callBack, ms);
...
private void handleWriteCompleted(IAsyncResult ar)
{
    MemoryStream ms = ar.AsyncState as MemoryStream;
    ...// Perform any appropriate tidying up
    ms.EndWrite(ar);
}
```

The parameter to the callback method (handleWriteCompleted) is an IAsyncResult object that contains information about the status of the asynchronous operation and any other state information. You can pass user-defined information to the callback in this parameter; the final argument supplied to the BeginOperationName method is packaged into this parameter. In this example, the callback is passed a reference to MemoryStream.

Although this sequence works, it’s a messy paradigm that obscures the operation you’re performing. The code for the operation is split into two methods, and it’s easy to lose the mental connection between these methods if you have to maintain this code. If you’re using Task objects, you can simplify this model by calling the static FromAsync method of the TaskFactory class. This method takes the BeginOperationName and EndOperationName methods and wraps them into code that is performed by using a Task object. There’s no need to create an AsyncCallback delegate because this is generated behind the scenes by the FromAsync method. So, you can perform the same operation shown in the previous example like this:

```
...
Byte[] buffer = ...;
MemoryStream s = new MemoryStream();
Task t = Task<int>.Factory.FromAsync(
    s.BeginWrite, s.EndWrite, buffer, 0, buffer.Length, null);
t.Start();
...
await t;
...
```

This technique is useful if you need to access asynchronous functionality exposed by types developed in earlier versions of .NET.

## Using PLINQ to parallelize declarative data access

Data access is another area where response time is important, especially if you're building applications that must search through lengthy data structures. In earlier chapters, you saw how powerful LINQ is for retrieving data from an enumerable data structure, but the examples shown were inherently single-threaded. Parallel LINQ (PLINQ) provides a set of extensions to LINQ that is based on Task objects and that can help you boost performance and parallelize some query operations.

PLINQ works by dividing a data set into partitions and then using tasks to retrieve the data that matches the criteria specified by the query for each partition in parallel. When the tasks have completed, the results retrieved for each partition are combined into a single enumerable result set. PLINQ is ideal for scenarios that involve data sets with large numbers of elements or if the criteria specified for matching data involve operations that are complex and computationally expensive.

An important aim of PLINQ is to be as nonintrusive as possible. To convert a LINQ query into a PLINQ query, you use the AsParallel<T> extension method. The AsParallel<T> method returns a Parallel<T>Query object that acts similarly to the original enumerable object, except that it provides parallel implementations of many of the LINQ operators, such as Join and Where. These implementations of the LINQ operators are based on tasks and use various algorithms to try to run parts of your LINQ query in parallel wherever possible. However, as ever in the world of parallel computing, the AsParallel<T> method is not magic. You can't guarantee that your code will speed up; it all depends on the nature of your LINQ queries and whether the tasks they're performing lend themselves to parallelization.

To understand how PLINQ works and the situations it is useful in, it helps to see some examples. The exercises in the following sections demonstrate a pair of simple scenarios.

## Using PLINQ to improve performance while iterating through a collection

The first scenario is simple. Consider a LINQ query that iterates through a collection and retrieves elements from the collection based on a processor-intensive calculation. This form of query can benefit from parallel execution as long as the calculations are independent. The elements in the collection can be divided into some partitions; the exact number depends on the current load of the computer and the number of CPUs available. The elements in each partition can be processed by a separate thread. When all the partitions have been processed, the results can be merged. Any collection that supports access to elements through an index, such as an array or a collection that implements the IList<T> interface, can be managed in this way.

### To parallelize a LINQ query over a simple collection

- 1. Using Visual Studio 2022, open the PLINQ solution, which is located in the \\Microsoft Press\\VCSBS\Chapter 24\PLINQ folder in your Documents folder.
- 2. In Solution Explorer, double-click Program.cs in the PLINQ project to display the file in the Code and Text Editor window.

This is a console application. The skeleton structure of the application has been created for you. The Program class contains methods named Test1 and Test2 that illustrate a pair of common scenarios. The Main method calls each of these test methods in turn.

Both test methods have the same general structure: They create a LINQ query (you will add the code to do this later in this set of exercises), run it, and display the time taken. The code for each of these methods is almost completely separate from the statements that actually create and run the queries.

- 3. Add the following using directive to the list at the top of the file:

```
using System.Linq;
```

The operators used by LINQ are implemented as extension methods in this namespace.

- 4. Examine the Test1 method. This method creates a large array of integers and populates it with a set of random numbers between 0 and 200. The random number generator is seeded, so you should get the same results every time you run the application.

- 5. Immediately after the first // TO DO: comment in this method, add the LINQ query shown here in bold:

```
// TO DO: Create a LINQ query that retrieves all numbers greater than 100
var over100 = from n in numbers
where TestIfTrue(n > 100)
select n;
```

This LINQ query retrieves all the items in the numbers array that have a value greater than 100. The test n > 100 is not by itself computationally intensive enough to show the benefits of parallelizing this query, so the code calls a method named TestIfTrue, which slows it down a little by performing a SpinWait operation. The SpinWait method causes the processor to continuously execute a loop of special “no operation” instructions for a short period, keeping the processor busy but not actually doing any work. (This is known as spinning.) The TestIfTrue method looks like this:

```
public static bool TestIfTrue(bool expr)
{
    Thread.SpinWait(100);
    return expr;
}
```

- 6. After the second // TO DO: comment in the Test1 method, add the following code shown in bold:

```
// TO DO: Run the LINQ query, and save the results in a List<int> object
List<int> numbersOver100 = new List<int>(over100);
```

Remember that LINQ queries use deferred execution, so they don’t run until you retrieve the results from them. This statement creates a List<int> object and populates it with the results of running the over100 query.
