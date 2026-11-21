
To improve scalability If an operation is CPU bound, you can improve scalability by making efficient use of available processing resources and using these resources to reduce the time required to execute the operation. A developer can determine which operations include tasks that can be performed in parallel and arrange for these elements to run concurrently. As more computing resources are added, more instances of these tasks can be run in parallel. Until relatively recently, this model was suitable only for scientific and engineering systems that either had multiple CPUs or could spread the processing across different computers networked together. However, most modern computing devices now contain powerful CPUs that are capable of supporting true multitasking, and many operating systems provide primitives that enable you to parallelize tasks quite easily.

## The rise of the multicore processor

At the turn of the 21st century, the cost of a decent personal computer was in the range of $800 to $1,500. Today, a decent personal computer still costs about the same—even after 2 decades of price inflation.

The specification of a typical computer these days is likely to include a processor running at a speed of between 3 GHz and 5 GHz, more than 1,000 GB of hard disk storage (possibly using solid-state technology, for speed), 8 GB to 16 GB of RAM, high-speed and high-resolution graphics, fast network interfaces, and a rewritable DVD drive. In contrast, the processor speed for a typical machine 17 years ago was between 500 MHz and 1 GHz. 80 GB was a large hard disk, Windows ran quite happily with 256 MB or less of RAM, rewritable CD drives cost well over $100, and rewritable DVD drives were rare and extremely expensive. This is the joy of technological progress: ever-faster and more-powerful hardware at cheaper and cheaper prices.

This is not a new trend. In 1965, Gordon E. Moore, cofounder of Intel, wrote a paper titled “Cramming More Components onto Integrated Circuits,” which discussed how the increasing miniaturization of components enabled more transistors to be embedded on a silicon chip, and how, as the technology became more accessible and the costs of production fell, economics would dictate the need to squeeze as many as 65,000 components onto a single chip by 1975. Moore’s observations led to the dictum frequently referred to as _Moore’s Law_, which states that the number of transistors that can be placed inexpensively on an integrated circuit will increase exponentially, doubling approximately every two years. (Actually, Moore was initially more optimistic than this, postulating that the volume of transistors was likely to double every year, but he later modified his calculations.)

The ability to pack transistors together led to the ability to pass data between them more quickly. This meant we could expect to see chip manufacturers produce faster and more powerful microprocessors at an almost unrelenting pace, enabling software developers to write even more complicated software that would run more quickly.

Moore’s Law concerning the miniaturization of electronic components still holds, even half a century later. However, physics has started to intervene. A limit occurs when it is not possible to transmit signals between transistors on a single chip any faster, no matter how small or densely packed they are. To a software developer, the most noticeable result of this limitation is that processors have stopped getting faster at the same rate. Fifteen years ago, a fast processor ran at 3 GHz. Today, a fast processor runs at 5 GHz. This is still a sizable increase in speed, but not to the same scale as Moore's Law.

The limit to the speed at which processors can transmit data between components has caused chip companies to look at alternative mechanisms for increasing the amount of work a processor can do. The result is that most modern processors now have two or more processor cores. Effectively, chip manufacturers have put multiple processors on the same chip and added the necessary logic to enable them to communicate and coordinate with one another. Quad-core (four cores) and eight-core processors are now common, and chips with 16, 32, and 64 cores are also available. Moreover, the price of dual-core and quad-core processors is now sufficiently low that they are an expected element in laptops, tablets, and smartphones. So, although processors have stopped speeding up, you can now expect to get more of them on a single chip.

What does this mean to a C# developer? In the days before multicore processors, you could speed up a single-threaded application simply by running it on a faster processor. With multicore processors, this is no longer the case. A single-threaded application will run at the same speed on a single-core, dual-core, or quad-core processor that all have the same clock frequency. The difference is that on a dual-core processor, as far as your application is concerned, one of the processor cores will be sitting around idle, and on a quad-core processor, three of the cores will be simply ticking away, waiting for work. To make the best use of multicore processors, you must write your applications to take advantage of multitasking.

## Implementing multitasking by using Microsoft .NET

Multitasking is the ability to do more than one thing at the same time. It is one of those concepts that's easy to describe but until recently has been difficult to implement.

In the optimal scenario, an application running on a multicore processor performs as many concurrent tasks as there are processor cores available, keeping each of the cores busy. However, to implement concurrency, you must consider many issues, including the following:

- How can you divide an application into a set of concurrent operations?
- How can you arrange for a set of operations to execute concurrently, on multiple processors?
- How can you ensure that you attempt to perform only as many concurrent operations as there are processors available?
- If an operation is blocked (such as while waiting for I/O to complete), how can you detect this and arrange for the processor to run a different operation rather than sit idle?
- How can you determine when one or more concurrent operations have completed?

To an application developer, the first question is a matter of application design. The remaining questions depend on the programmatic infrastructure. Microsoft provides the Task class and a collection of associated types in the System.Threading.Tasks namespace to help address these issues.

Important The point about application design is fundamental. If an application is not designed with multitasking in mind, then it doesn't matter how many processor cores you throw at it; it won't run any faster than it would on a single-core machine.

### Tasks, threads, and the ThreadPool

The Task class is an abstraction of a concurrent operation. You create a Task object to run a block of code. You can instantiate multiple Task objects and run them in parallel if sufficient processors or processor cores are available.

Note From now on, I'll use the term processor to refer to either a single-core processor or a single processor core on a multicore processor.

Internally, the Windows Runtime (WinRT) implements tasks and schedules them for execution by using Thread objects and the ThreadPool class. Multithreading and thread pools have been available as part of .NET since version 1.0. If you're building traditional desktop applications, you can use the Thread class in the System.Threading namespace directly in your code. However, the Thread class is not available for Universal Windows Platform (UWP) apps. Instead, you use the Task class.

The Task class provides a powerful abstraction for threading with which you can easily distinguish between the degree of parallelization in an application (the tasks) and the units of parallelization (the threads). On a single-processor computer, these items are usually the same. However, on a computer with multiple processors or with a multicore processor, they are different.

If you design a program based directly on threads, you'll find that your application might not scale very well. The program will use the number of threads you create explicitly, and the operating system will schedule only that number of threads. This can lead to overloading and poor response time if the number of threads greatly exceeds the number of available processors. It can also lead to inefficiency and poor throughput if the number of threads is less than the number of processors.

WinRT optimizes the number of threads required to implement a set of concurrent tasks and schedules them efficiently according to the number of available processors. It implements a queuing mechanism to distribute the workload across a set of threads allocated to a thread pool (implemented by using a ThreadPool object). When a program creates a Task object, the task is added to a global queue. When a thread becomes available, the task is removed from the global queue and is executed by that thread. The ThreadPool class implements a number of optimizations and uses a work-stealing algorithm to ensure that threads are scheduled efficiently.

The number of threads created to handle your tasks is not necessarily the same as the number of processors. Depending on the nature of the workload, one or more processors might be busy performing high-priority work for other applications and services. Consequently, the optimal number of threads for your application might be less than the number of processors in the machine. Alternatively,
