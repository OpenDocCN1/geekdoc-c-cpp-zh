+   - 23.1 Introduction
+   - 23.2 Basics of async and await
+     - 23.2.1 async Modifier
+     - 23.2.2 await Expression
+     - 23.2.3 async, await and Threads
+   - 23.3 Executing an Asynchronous Task from a GUI App
+     - 23.3.1 Performing a Task Asynchronously
+     - 23.3.2 Method CalculateButton_Click
+     - 23.3.3 Task Method Run: Executing Asynchronously in a Separate Thread
+     - 23.3.4 awaiting the Result
+     - 23.3.5 Calculating the Next Fibonacci Value Synchronously
+   - 23.4 Sequential Execution of Two Compute-Intensive Tasks
+   - 23.5 Asynchronous Execution of Two Compute-Intensive Tasks
+     - 23.5.1 awaiting Multiple Tasks with Task Method WhenAll
+     - 23.5.2 Method StartFibonacci
+   - Summary | Terminology | Self-Review Exercises | Answers to Self-Review Exercises | Exercises
+   - 23.5.3 Modifying a GUI from a Separate Thread
+   - 23.5.4 awaiting One of Several Tasks with Task Method WhenAny
+   - 23.6 Invoking a Flickr Web Service Asynchronously with HttpClient
+     - 23.6.1 Using Class HttpClient to Invoke a Web Service
+     - 23.6.2 Invoking the Flickr Web Service's Flickr.photos.search Method
+     - 23.6.3 Processing the XML Response
+     - 23.6.4 Binding the Photo Titles to the ListBox
+     - 23.6.5 Asynchronously Downloading an Image's Bytes
+   - 23.7 Displaying an Asynchronous Task's Progress
+   - 23.8 Wrap-Up

# ## 23.1 Introduction

It would be nice if we could focus our attention on performing only one task at a time and doing it well. That's usually difficult to do in a complex world in which there's so much going on at once. This chapter presents C#'s capabilities for developing programs that create and manage multiple tasks. As we'll demonstrate, this can greatly improve program performance, especially on multicore systems.

# ### Concurrency

When we say that two tasks are operating concurrently, we mean that they're both making progress at once. Until recently, most computers had only a single processor. Operating systems on such computers execute tasks concurrently by rapidly switching between them, doing a small portion of each before moving on to the next, so that all tasks keep progressing. For example, it's common for personal computers to compile a program, send a file to a printer, receive electronic mail messages over a network and more, concurrently. Tasks like these that proceed independently of one another are said to execute asynchronously and are referred to as asynchronous tasks.

# ### Parallelism

When we say that two tasks are operating in parallel, we mean that they're executing simultaneously. In this sense, parallelism is a subset of concurrency. The human body performs a great variety of operations in parallel. Respiration, blood circulation, digestion,