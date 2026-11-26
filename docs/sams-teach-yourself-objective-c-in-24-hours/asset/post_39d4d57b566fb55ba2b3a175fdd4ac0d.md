
implementation of the square root function that you and other apps call, but that single process is unlikely to benefit from concurrency.

Calculation-heavy processes that might benefit from concurrency and multicore processors have typically been found in image- and video-processing apps as well as apps for long-term weather and climate forecasts and calculation-intensive apps such as brute-force decryption of data as well as artificial intelligence applications, including language and image recognition. In addition to calculation-intensive apps, real-time apps that must run at a given speed also traditionally have used multiprocessing and concurrency to stay on top of their changing data.

## Introducing Queues

Queues are at the heart of GCD and of many other computer structures. A *queue* is a line of objects, whether those objects are people at a bus stop or tasks to be run in a computer. The queues used in GCD are first in, first out (FIFO) just like the queue at a bus stop. If you are the first person in line, you are the first person on the bus.

Just as with the bus queue, there are exceptions to the FIFO rule. Passengers with disabilities may jump the queue at the suggestion of a dispatcher or bus driver. In some societies, passengers may also jump the queue by brute force; others may jump the queue by bribing their way onto the bus ahead of other people.

At this point, the real-life instance of bus queues is left behind with the note that jumping the FIFO queue in GCD is possible at the behest of the developer. The chaos of brute force or bribery have no parallels in GCD.

GCD has several types of queues, which are outlined in this section. In thinking about these types of queues, remember that their characteristics are designed not only to allow developers to use the appropriate features for the concurrent processes, but also to create queues that, by their characteristics, are amenable to being managed by the kernel. You do not worry about scheduling your queues; you just set them up and the operating system does the scheduling.

Here are the types of GCD queues:

- Dispatch queues—These are based on C, but they can contain Objective-C objects.
- Dispatch sources—These are for system events that are handled asynchronously. They are also based on C.
- Operation queues—These use Cocoa for their management. They are the queues you generally focus on in your code.

### Dispatch Queues

Dispatch queues are FIFO queues that can contain either function pointers or block objects. The queue objects are generically referred to as tasks.

- GO TO > Hour 20, “Working with Blocks,” p. 259, for more about blocks and function pointers.

A dispatch queue can be either serial or concurrent. Both types dequeue each task in the queue in turn. Serial queues execute the dequeued task and, when it is complete, execute the next task. Concurrent queues dequeue the tasks in turn, but, instead of waiting for completion, if there is a CPU available, the next task can be dequeued and execution can begin without waiting for the completion of the first one.

### Synchronizing Using Locks

In concurrent processing that you have to manage for yourself (such as using threads rather than queues), you can lock resources so that only one thread can access it at a time. With serial queues, you do not have to worry about locking. The nature of the serial queue is that only one of your tasks runs at a time.

It is GCD that handles this dequeuing and starting of processes from queues as well as managing the availability of CPU.

### Dispatch Sources

Like dispatch queues, dispatch sources are C-based; they process system events asynchronously. They handle events such as timers, signal handlers, Mach port events, and custom events. They are beyond the scope of this book.

### Operation Queues

These are the queues that you most frequently worry about with GCD. They are manipulated through Cocoa (and Cocoa Touch) using the NSOperationQueue class, and the tasks they contain are instances of NSOperation. You construct your NSOperation instances and enqueue them. Go to the NSOperation class reference in Xcode or on developer.apple.com for more information.

### NOTE

### True Stories from Developers

The release of Xcode 4 and a new generation of Macs, including the MacBook Pro, provided an interesting example of the power of multicore processors interacting with the tuned operating system and Xcode. More than one developer reported performance improvements that subjectively appeared to be much greater than the revised specs for the new hardware would have suggested. Much of the performance improvement appears to have been the result of better use of concurrency.

### Using Dispatch Queues

Dispatch queues are the simplest type of queues you can use to achieve concurrency.

- GO TO > Hour 20, “Working with Blocks,” p. 259, for the simplest way to work with queues using blocks.

### TIP

### Using Block Pseudocode

For simplicity, blocks used in the pseudocode in this section are shown as

```
^ { ... }
```

Replace the { ... } with your own code.

### Using Global Concurrent Dispatch Queues

GCD does its best to use your queues and the tasks within them as efficiently as possible with the available CPUs. As you design your app (and particularly the concurrent sections of it), bear in mind that you can make life easier for GCD and your users by using concurrent rather than serial queues. With serial queues, a task might wait for a previous one to complete, and during that time, a CPU might be idle. For the same basic reason, asynchronous tasks, rather than synchronous tasks, allow GCD to improve performance on multicore processors.

### NOTE

Keeping these points in mind is important. You might want to revise the structure of some very computation-intensive sections of your app so that you can take advantage of concurrent and asynchronous processes.

There are three global concurrent dispatch queues for each app. You do not have to create them because they are ready for your use. You access a global concurrent dispatch queue with the following code:

```
dispatch_queue_t myQueue =
    dispatch_get_global_queue (DISPATCH_QUEUE_PRIORITY_DEFAULT, 0);
```

dispatch_queue_t is a typedef that is declared in the GCD framework code.

The zero as the last argument is a placeholder for future expansion. You can get the other three global dispatch queues using these terms:

- DISPATCH_QUEUE_PRIORITY_LOW
- DISPATCH_QUEUE_PRIORITY_HIGH
- DISPATCH_QUEUE_PRIORITY_BACKGROUND

These provide lower and higher priorities than the default queue. Using the different queues can improve performance because you can send tasks to one or the other depending on considerations such as the task itself and the data that it is using. Tasks that are going to be updating the user interface usually should run at a higher priority than a task designed to index data that is not currently displayed.

### Adding a Task to a Global Concurrent Queue

As noted previously, asynchronous tasks generally provide greater concurrency throughput. You distinguish between synchronous and asynchronous tasks when you add them to a queue. Note that synchronicity is a property of each task and not of the queue as a whole.

### Add an Asynchronous Task to a Queue

If you have created a block to encapsulate a task, you can add that block (and, thus, the task) to a queue using the following steps:

- 1. Get the appropriate queue for your task. Most commonly, it is the default queue:

  ```
  dispatch_queue_t myQueue =
      dispatch_get_global_queue (DISPATCH_QUEUE_PRIORITY_DEFAULT, 0);
  ```

- 2. Add the block to the queue:

  ```
  dispatch_async(myQueue, ^{ ... });
  ```

This function returns immediately (it is atomic so it completes within one cycle). You can continue and add other tasks to the queue.

> Remember that because this is a concurrent queue, the tasks may execute in an order other than the order in which they are added to the queue.
