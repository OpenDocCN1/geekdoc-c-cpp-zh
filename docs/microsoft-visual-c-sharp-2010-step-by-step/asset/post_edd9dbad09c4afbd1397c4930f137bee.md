
![](img/463ad6792591f4a313df4fe3bda5f9d3_709_0.png)

This time, the pointsList collection in the ParallelPI method contains the correct number of points, but the number of points within the circle still appears to be very high; it should be the same as that reported by the SerialPI method.

You should also note that the time taken by the ParallelPI method has increased significantly. This is because the methods in the ConcurrentBag<T> class have to lock and unlock data to guarantee thread safety, and this process adds to the overhead of calling these methods. You need to bear this in mind when considering whether it is appropriate to parallelize an operation.

- 4. Close the console window, and return to Visual Studio.

You now have the correct number of points in the pointsList collection, but the values of these points is now suspect. The code in the Parallel.For construct calls the Next method of a Random object, but like the methods in the generic List<T> class this method is not thread-safe. Sadly, there is no concurrent version of the Random class, so you must resort to using an alternative technique to serialize calls to the Next method. Because each invocation is relatively brief, it makes sense to use a lock to guard calls to this method.

### Use a lock to serialize method calls

- 1. In Solution Explorer, double-click Program.cs to display the file in the Code and Text Editor window if it is not already open.

- 2. Locate the ParallelPI method. Modify the code in the lambda expression in the Parallel.For statement to protect the calls to random.Next by using a lock statement. Specify the pointsList collection as the subject of the lock, as shown here in bold:

```
static double ParallelPI()
{
    ...
    Parallel.For(0, NUMPOINTS, (x) =>
    {
        int xCoord;
        int yCoord;
        lock(pointsList)
        {
            xCoord = random.Next(RADIUS);
            yCoord = random.Next(RADIUS);
        }

        double DistanceFromOrigin = Math.Sqrt(xCoord * xCoord + yCoord * yCoord);
        pointsList.Add(DistanceFromOrigin);
        doAdditionalProcessing();
    }}
    ...
```

- 3. On the Debug menu, click Start Without Debugging.

This time, the values of PI calculated by the SerialPI and ParallelPI methods are the same. The only difference is that the ParallelPI method runs more quickly.

![](img/463ad6792591f4a313df4fe3bda5f9d3_710_0.png)

- 4. Close the console window, and return to Visual Studio.

In this chapter, you learned a little about PLINQ and how you can use the AsParallel extension method to parallelize some LINQ queries. However, PLINQ is a big subject in its own right and this chapter has only shown you how to get started. For more information, see the topic “Parallel LINQ (PLINQ)” in the documentation provided with Visual Studio.

This chapter also showed you how to synchronize data access in concurrent tasks by using the synchronization primitives provided for use with the TPL. You also saw how to use the concurrent collection classes to maintain collections of data in a thread-safe manner.

- If you want to continue to the next chapter

Keep Visual Studio 2010 running, and turn to Chapter 29.

- If you want to exit Visual Studio 2010 now

On the File menu, click Exit. If you see a Save dialog box, click Yes and save the project.

## Chapter 28 Quick Reference

| To | Do this |
|---|---|
| Parallelize a LINQ query | Specify the AsParallel extension method with the data source in the query. For example: var over100 = from n in numbers.AsParallel() where ... select n; |
| Enable cancellation in a PLINQ query | Use the WithCancellation method of the ParallelQuery class in the PLINQ query, and specify a cancellation token. For example: CancellationToken tok = ...; var orderInfoQuery = from c in CustomersInMemory.Customers.AsParallel().WithCancellation(tok) join o in OrdersInMemory.Orders.AsParallel() on ...; |
| Synchronize one or more tasks to implement thread-safe exclusive access to shared data | Use the lock statement to guarantee exclusive access to the data. For example: object myLockObject = new object(); ... lock (myLockObject) { // Code that requires exclusive access to a shared resource } |
| Synchronize threads, and make them wait for an event | Use a ManualResetEventSlim object to synchronize an indeterminate number of threads. Use a CountdownEvent object to wait for an event to be signaled a specified number of times. Use a Barrier object to coordinate a specified number of threads and synchronize them at a particular point in an operation. |
| Synchronize access to a shared pool of resources | Use a SemaphoreSlim object. Specify the number of items in the pool in the constructor. Call the Wait method prior to accessing a resource in the shared pool. Call the Release method when you have finished with the resource. For example: SemaphoreSlim semaphore = new SemaphoreSlim(3); semaphore.Wait(); // Access a resource from the pool ... semaphore.Release(); |
| Provide exclusive write access to a resource, but shared read access | Use a ReaderWriterLockSlim object. Prior to reading the shared resource, call the EnterReadLock method. Call the ExitReadLock method when you have finished. Before writing to the shared resource, call the EnterWriteLock method. Call the ExitWriteLock method when you have completed the write operation. For example:<br>ReaderWriterLockSlim readerWriterLock = new ReaderWriterLockSlim();<br>Task readerTask = Task.Factory.StartNew(() =&gt; {<br>&nbsp;&nbsp;readerWriterLock.EnterReadLock();<br>&nbsp;&nbsp;// Read shared resource.<br>&nbsp;&nbsp;readerWriterLock.ExitReadLock();<br>});<br>Task writerTask = Task.Factory.StartNew(() =&gt; {<br>&nbsp;&nbsp;readerWriterLock.EnterWriteLock();<br>&nbsp;&nbsp;// Write to shared resource.<br>&nbsp;&nbsp;readerWriterLock.ExitWriteLock();<br>}); |
| Cancel a blocking wait operation | Create a cancellation token from a CancellationTokenSource object, and specify this token as a parameter to the wait operation. To cancel the wait operation, call the Cancel method of the CancellationTokenSource object. For example:<br>CancellationTokenSource cancellationTokenSource = new CancellationTokenSource();<br>CancellationToken cancellationToken = cancellationTokenSource.Token;<br>...<br>// Semaphore that protects a pool of 3 resources<br>SemaphoreSlim semaphoreSlim = new SemaphoreSlim(3);<br>...<br>// Wait on the semaphore, and throw an OperationCanceledException if<br>// another thread calls Cancel on cancellationTokenSource<br>semaphoreSlim.Wait(cancellationToken); |
| Create a thread-safe collection object | Depending on the functionality required for the collection, either use one of the classes in the System.Collections.Concurrent namespace (ConcurrentBag&lt;T&gt;, ConcurrentDictionary&lt;TKey, TValue&gt;, ConcurrentQueue&lt;T&gt;, or ConcurrentStack&lt;T&gt;) or create your own class that implements the IProducerConsumerCollection&lt;T&gt; interface and wrap an instance of this type in a BlockingCollection&lt;T&gt; object. For example:<br>class MyCollection&lt;T&gt; : IProducerConsumerCollection&lt;T&gt;<br>{<br>&nbsp;&nbsp;// Implementation details not shown<br>}<br>...<br>// Create an instance of MyCollection&lt;T&gt;,<br>// and wrap it in a BlockingCollection&lt;T&gt; object.<br>MyCollection&lt;int&gt; intCollection = new MyCollection&lt;int&gt;;<br>BlockingCollection&lt;int&gt; collection = new BlockingCollection&lt;int&gt;(myCollection, 1000); |

## Chapter 29
Creating and Using a Web Service

After completing this chapter, you will be able to:

- Create SOAP and REST Web services that expose simple Web methods.
- Display the description of a SOAP Web service by using Internet Explorer.
- Design classes that can be passed as parameters to a Web method and returned from a Web method.
- Create proxies for SOAP and REST Web services in a client application.
- Invoke a REST Web method by using Internet Explorer.
- Invoke Web methods from a client application.

The previous chapters showed you how to build desktop applications that can perform a variety of tasks. However, in this day and age, very few systems operate in isolation. An organization performs business operations and, as such, frequently has existing applications that support this business functionality. An increasingly common requirement is to build new solutions that can reuse much of this functionality and protect the investment the organization has made in building or buying the underlying software components. These components and services might be constructed by using an assortment of technologies and programming languages, and running on a collection of computers connected together over a network. Additionally, now that we are in the Internet age, an organization can elect to compose solutions that incorporate various third-party services. The challenge is to establish how to combine these pieces to enable them to communicate and cooperate in a seamless manner.

Web services provide one possible solution. By using Web services, you can build distributed systems from elements that are spread across the Internet—databases, business services, and so on. Components and services are hosted by a Web server that receives requests from a client application, parses them, and sends the corresponding command to the component or service. The response is routed back through the Web server to the client application.

The aim of this chapter is to show you how to design, build, and test Web services that can be accessed over the Internet and integrated into distributed applications. You’ll also learn how to construct a client application that uses the methods exposed by a Web service.

> Note The purpose of this chapter is to provide a basic introduction to Web services and Microsoft Windows Communication Foundation (WCF). If you want detailed information about how WCF works and how to build secure services by using WCF, you should consult a book such as Microsoft Windows Communication Foundation Step by Step (Microsoft Press, 2007).
