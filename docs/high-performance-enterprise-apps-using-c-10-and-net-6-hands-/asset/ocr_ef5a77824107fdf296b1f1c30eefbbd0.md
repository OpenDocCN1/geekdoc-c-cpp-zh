occupy on the heap.

+   4. Click on the View Heap button. A new profiling window will open, displaying the Memory Management of all the objects, as shown in figure 7.12:

![](bbox=[0.18, 0.18, 0.88, 0.56])

Figure 7.12: Managed memory

# Analyze asynchronous code

We can investigate async and await usage in our .NET applications with the .NET Async tool. This tool is found in the performance profiler. Let us follow these steps to have a look at async calls.

+   1. Click Debug.

+   2. Click Performance profiler.

> A quick note: When the configuration is set to Release instead of Debug, the results may be more reliable.

+   3. Select .NET Async. This is shown in the following screenshot: