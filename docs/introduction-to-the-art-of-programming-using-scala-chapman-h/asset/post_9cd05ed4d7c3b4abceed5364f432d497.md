
for running a piece of code. There are some useful methods in Executors that will provide ExecutorService objects which behave in generally useful ways. Many of these allow for the reuse of threads as there is significant overhead in creating Thread objects.

- The Callable type allows you to run a task on an ExecutorService that gives you back a value. When such a task is submitted, you are given a Future object that will provide the result.

- The concurrency library includes a number of parallel data structures as well.

- The CyclicBarrier and CountDownLatch classes make it easy to have multiple threads pause at a point in the code until all threads have gotten there.

- An Exchanger can be used to pass a value between threads at some particular point.

- The BlockingQueue is a data structure that lets one group of threads exchange objects with another group of threads and blocks in situations when there is not space to put something or nothing is available.

- A Semaphore provides a way to control how many threads are working in a particular part of the code at any given time.

- The java.util.concurrent.atomic package provides classes for basic types that have operations which can not be interrupted. These often provide a simpler and more efficient approach to preventing race conditions than synchronization.

- The java.util.concurrent.locks package defines locks that can be used for synchronization type behaviors that can span beyond a single method call or code block.

- Scala makes certain types of parallelism simple with parallel collections. These collections have methods that automatically split the work across multiple threads. Calling par on a regular collection gives you a parallel version. Calling seq on the parallel version gives you back a sequential one.

- There is another parallel library in Scala for Actor-based parallelism. For our current purposes, it provides easy, Scala-style methods for creating threads using Actor.actor and Futures.future.

## 21.9.2 Exercises

- 1. In the discussion of the parallel factorial and Amdahl's law we concluded that the primary limitation in the code we had written for scaling was the final product. Using techniques from java.util.concurrent, write code to make that operation happen in parallel.

- 2. A good way to make sure you understand parallelism is to work on implementing a number of different simple problems using each of the different techniques that were presented in this chapter. The problems you should solve are listed below. For each of them, try to write a solution using the following methods.

- Normal java.lang.Threads calls or calls to Actor.actor with synchronized and wait/notifyAll.

- Elements from java.util.concurrent such as ExecutorServices, thread-safe data structures, and atomic values.

- Scala parallel collections. (Note that this is not flexible enough to handle all problems so only use it for those that work.)

For each solution that you write, you should do timing tests to see how the different solutions compare for speed using the highest core count machine you have access to. For speed comparisons, you should consider writing a sequential version as well. For most of these to be of interest for parallel, the inputs will need to be fairly large.

- (a) Find the minimum value in a sequence of Doubles.

- (b) Given a Seq[Int], find the value for which the following function returns the largest value.

```
def goldbach(num: Int): Int = {
    var ret = 0
    var n = num
    while(n>1) {
        n = if(n%2==0) 3*n-1 else n/2
        ret += 1
    }
    ret
}
```

- (c) Matrix addition using two matrices stored as Array[Array[Double]].

- (d) Matrix multiplication using two matrices stored as Array[Array[Double]].

- (e) Find all occurrences of a substring in a given String.

## 21.9.3 Projects

As you would expect, all of the projects for this chapter have you adding multithreading to your project. How you do this depends a lot on the project. There are two aspects of this that are worth noting in general. First, you can not generally multithread drawing to the screen. That is because the graphics is being done by a single device. Often, drawing to different images in parallel will not help either because drawing to images often involves the graphics pipeline on your graphics card so it is a bottleneck, even when you have separate threads doing separate work on separate images.

The other thing to note is not to overdo multithreading. Spawning many threads with little work for each to do will only slow your program down. Spawning too many can even consume enough resources to bring your machine to its knees. It is easy to spawn threads with things like Actor.actor, but you need to think about what you are doing when you use it. Overuse of threading can also lead to race conditions that are extremely difficult to debug. Appropriate usage of the thread-safe collections from java.util.concurrent can help dramatically with that problem.

- 1. Text adventures typically did not do anything unless the user entered a command. The code you have written at this point is probably the same. The call to readLine is blocking and nothing happens without that. This is not the case with a MUD. For one thing, there will be multiple players that could all be trying to do things at different rates. In addition, the other characters in a MUD have the ability to walk around even if the user is simply standing in one place doing nothing.

Now that you know how to multithread, you can change this behavior. You will have the logic for the game run in one thread and the task of collecting input happen in another. The game thread will be like a GUI timer. It will run through updating everything that needs to be updated, then sleep for a while before doing it again. The updates of the other characters can just be random walks at this point though you should consider how you will add combat or other features as well. The update of the player will interact with the input reading thread in some thread-safe manner. Some of the collections from java.util.concurrent could come in handy for this.

The thread takes user input will still block on readLine(). When the user inputs a line, that line will be put into whatever you are using to pass information across so that the main game thread can get it and execute it the next time through. The input thread then loops around and does another readLine.

- 2. Networking, like reading from and writing to a disk, can be a significant bottleneck. Unlike the disk though, it is possible that the bottleneck is not related to your machine. For this reason, there can be significant speed benefits to having multiple threads reading from the network all at once. If you are working on the web spider, this is exactly what you should do for this project. You can also set the stage for multiple threads processing data as well, in case that becomes a bottleneck.

To do this, you can basically make two pools of threads, one that reads data and another that processes the data. Over time you can balance the number of threads in each to get maximum performance. Data needs to be passed between these threads in a thread-safe manner. One or more java.util.concurrent.BlockingQueues would probably work well. As the data collecting threads pull down the data and get them into a form with minimal processing, they put their results on a queue. The analysis threads pull data off the queue and do the proper analysis on it. In the final version of this, the analysis will inevitably find more data that needs to be collected. That will be put on a different queue that the reading threads will pull from.

You can stick with pulled data from files for this project, though it is unlikely the threading will help in that situation or that you have a large enough data set. In the next two chapters we will introduce concepts that will make it easier to pull the data from the web or other network sources.

- 3. If you are writing a networked game, you will be forced to put in multithreading to deal the networking. However, you can start preparing for that now. You can put in code to handle two players from the keyboard where the different players get messages from a single keyboard handler and a main thread runs the primary game logic. You might also be able to think of ways to split the game logic across multiple threads.

- 4. For a non-networked game, the threading will primarily be done to help with the computer-controlled entities in the game. Care must be taken to avoid race conditions, but you should look for intelligent ways to split the work across different threads. This could include grouping active entities if they have complex decision-making needs. It could also be just breaking things up by type. Note that the second option generally does not scale to high core counts as well.

- 5. If you are doing the Math worksheet problem, you have quite a few options for parallelism. Worksheets do not have to be linear. If one section of a worksheet does not depend on the results of another, they can be processed in parallel. In addition, complex calculations can often be done in parallel by working on different data values using different threads.

If you have not done so already, you should consider integrating code for formula parsing and evaluation like that from project 16.1 into this program. The fact that
