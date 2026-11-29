+   awaitable entry
+   block a calling method
+   callback method
+   CancelPendingRequests method of class HttpClient
+   Client
+   concurrency
+   concurrent operations
+   Descendants method of class XDocument
+   exponential complexity
+   Filter<T> series
+   Func<TResult> delegate
+   GetByArrayAsync method of class HttpClient
+   GetStringAsync method of class HttpClient
+   HttpClient class
+   Invoke method of class Control
+   InvokeRequired property of class Control
+   MethodInvoker delegate
+   Maximum property of class ProgressBar
+   Minimum property of class ProgressBar
+   multithreading
+   parallel operations
+   Parse method of class XDocument
+   performing operations concurrently
+   ProgressBar class
+   responsive GUI
+   REST web service
+   Result property of class Task
+   Run method of class Task
+   System.Net.Http namespace
+   System.Threading.Tasks namespace
+   Task class
+   Task Parallel Library
+   thread of execution
+   Value property of class XAttribute
+   Value property of class ProgressBar
+   web service
+   WhenAll method of class Task
+   WhenAny method of class Task
+   XAttribute class
+   XDocument class
+   XElement class

# Self-Review Exercises

+   23.1 What does it mean to process tasks asynchronously?
+   23.2 What is the key advantage of programming your apps for multicore systems?
+   23.3 Suppose your program an app with two compute-intensive tasks that run on one core of a dual-core system. Then, suppose you program the app so that the two compute-intensive tasks run asynchronously in separate threads on a dual-core system. Should you expect the latter program to run in half the time? Why?
+   23.4 Does the async and await mechanism create new threads?
+   23.5 (True/False) Can you update a GUI from any thread of execution. If false, explain why.

# Answers to Self-Review Exercises

+   23.1 It means that the tasks can proceed independently of one another.
+   23.2 In multicore systems, the hardware can put multiple cores to work simultaneously, thereby enabling faster completion of programs that can be implemented with asynchronous tasks.
+   23.3 No. There's overhead inherent in using threads to perform separate tasks. Simply performing the tasks asynchronously on a dual-core system does not complete the tasks in half the time, though they'll often run faster than if you perform the tasks in sequence.
+   23.4 No. The method that you call to start an asynchronous task on which you await the result is responsible for creating any new threads.
+   23.5 False. When updating a control from a non-GUI thread, you must schedule that update to be performed by the GUI thread. To do so, you check the Form's inherited InvokeRequired property. If this property's value is true, the code is executing in a non-GUI thread and must not update the GUI directly. Instead, you call Form's inherited Invoke method, which receives as an argument a delegate representing a method to invoke.