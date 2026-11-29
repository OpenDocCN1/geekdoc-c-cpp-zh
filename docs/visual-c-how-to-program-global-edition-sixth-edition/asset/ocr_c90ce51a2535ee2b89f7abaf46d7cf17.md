thinking and walking, for example, can occur in parallel, as can all the senses—sight, hearing, touch, smell and taste. It’s believed that this parallelism is possible because the human brain is thought to contain billions of “processors.” Today’s multicore computers have multiple processors that can perform tasks in parallel.

# Multithreading

C# makes concurrency available to you through the language and APIs. C# programs can have multiple **threads of execution**, where each thread has its own method-call stack, allowing it to execute concurrently with other threads while sharing with them application-wide resources such as memory and files. This capability is called **multithreading**.

![](bbox=[0.13, 0.29, 0.85, 0.41])

# Multithreading Is Difficult

People find it difficult to jump between concurrent trains of thought. To see why multithreaded programs can be difficult to write and understand, try the following experiment: Open three books to page 1, and try reading the books concurrently. Read a few words from the first book, then a few from the second, then a few from the third, then loop back and read the next few words from the first book, the second and so on. After this experiment, you’ll appreciate many of the challenges of multithreading—switching between the books, reading briefly, remembering your place in each book, moving the book you’re reading closer so that you can see it and pushing the books you’re not reading aside—and, amid all this chaos, trying to comprehend the content of the books!

# Asynchronous Programming, async and await

To take full advantage of multicore architectures you need to write applications that can process tasks **asynchronously**. **Asynchronous programming** is a technique for writing apps containing tasks that can execute asynchronously, which can improve app performance and GUI responsiveness in apps with long-running or compute-intensive tasks. Before languages like C#, such apps were implemented with operating-system primitives available only to experienced systems programmers. Then C# and other programming languages began enabling app developers to specify concurrent operations. Initially, these capabilities were complex to use, which led to frequent and subtle bugs.

The async modifier and await operator greatly simplify asynchronous programming, reduce errors and enable your apps to take advantage of the processing power in today’s multicore computers, smartphones and tablets. Many .NET classes for web access, file processing, networking, image processing and more have methods that return Task objects for use with async and await, so you can take advantage of asynchronous programming model. This chapter presents a simple introduction to asynchronous programming with async and await.