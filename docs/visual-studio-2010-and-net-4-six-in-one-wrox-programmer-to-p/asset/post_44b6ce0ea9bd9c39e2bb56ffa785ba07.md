
using System;
using System.Threading;
using System.Threading.Tasks;

namespace DecompositionSample
{
    class Program
    {
        static void Main(string[] args)
        {
            var taskInitialization = Task.Factory.StartNew(() =>
            {
                Console.WriteLine("Prepare to run 'Initialization'");
                var task11 = Task.Factory.StartNew(() =>
                {
                    Thread.Sleep(100);
                    Console.WriteLine(" Executing 'Task 11'");
                });
                var task12 = Task.Factory.StartNew(() =>
                {
                    Thread.Sleep(100);
                    Console.WriteLine(" Executing 'Task 12'");
                });
            });
            taskInitialization.Wait();
            Console.WriteLine("'Initialization' finished.");
            Thread.Sleep(1000);
            Console.WriteLine("Press Enter to exit...");
            Console.ReadLine();
        }
    }
}

When you run this code, you can see that taskInitialization is finished before task11 and task12. Figure 10-18 shows this scenario.

![](img/82380937858cf194794c233587bd3c1e_486_0.png)

FIGURE 10-18: Main task finishes before its subtasks

Moreover, if you omit the last Thread.Sleep(1000) statement from the code, you will not see task11 and task12 execute, because the main task terminates, and the application closes while the two incomplete tasks are waiting.

At a certain point, concurrently running tasks must meet before going on. For example, both Task A and Task B must be finished before Consolidation can run; or finishing both Task A1 and Task A2 is a prerequisite before Task A3 is allowed to run. These scenarios can be handled by the Wait method of a Task instance, or the static WaitAll and WaitAny methods. For example, before Consolidation can run, the following code is used:

```
var taskA = Task.Factory.StartNew(() => { ... });
var taskB = new Task(() => { ... });
taskB.Start();
Task.WaitAll(taskA, taskB);
```

Task 3 uses the Wait method before Task 4 is run:

```
Task.Factory.StartNew(() =>
{
    Console.WriteLine(" Executing 'Task A3'");
    TaskCreationOptions.AttachedToParent.Wait();
});
Task.Factory.StartNew(() =>
{
    Console.WriteLine(" Executing 'Task A4'");
},
TaskCreationOptions.AttachedToParent);
```

Looking back at Listing 10-14 you can see that neither the Initialization nor the Consolidations tasks have an explicit Wait or WaitAll for their concurrently running Task I1, Task I2 and TaskC1, Task C2 pairs. Because they are child tasks, their parents will implicitly wait for their completion.

The sequential relationship between tasks (or among a chain of tasks) can be handled with the ContinueWith method. For example, the synchronization between B1 and B3 is described in this way:

```
var taskB1 = Task.Factory.StartNew(() =>
{
    Console.WriteLine(" Executing 'Task B1'");
},
TaskCreationOptions.AttachedToParent);
//
var taskB3 = taskB1.ContinueWith((task) =>
{
    Console.WriteLine(" Executing 'Task B3'");
});
```

Of course, you could use Wait instead of ContinueWith:

```
var taskB1 = Task.Factory.StartNew(() => { ... });
// ...
taskB1.Wait();
var taskB3 = Task.Factory.StartNew(() => { ... });
```

However, ContinueWith has a few advantages. First of all, it's declarative against the imperative approach represented by Wait. You can pass the preceding task to ContinueWith, and that provides you more control, because your continuation logic can utilize the result and status of that task. Although you can explicitly use the status of the preceding task with the Wait pattern, it is a static approach, because you must know that task at compile-time. ContinueWith allows you to assemble a chain (or net) of your tasks at run-time.

## Tasks with Results

In many cases, tasks are to compute a certain value or even a complex structure — for example a customer account report. You can use the Task<TResult> type for this purpose. Task<TResult> is derived from Task, so you can substitute a Task instance with a Task<Result> instance anywhere. Of course, the delegates representing task bodies must be instances of Func<Result> instead of instances of Action, because they must retrieve a Result. This computed value (object) can be queried through the Task<Result>.Result instance property.

Result has a nice behavior. If the task is not finished, Result will wait for the completion before retrieving the property value. Be aware that Result does not start the task, so, in case of a non-running task, you should wait infinitely for its Result.

Listing 10-16 shows a short example demonstrating Task<Result> concepts.

![](img/82380937858cf194794c233587bd3c1e_488_0.png)

### LISTING 10-16: Using Task<Result>

```
using System;
using System.Threading;
using System.Threading.Tasks;

namespace TasksWithResults
{
    class Program
    {
        static void Main(string[] args)
        {
            var task1 = Task.Factory.StartNew<int>(() =>
            {
                int result = 0;
                for (int i = 0; i < 1000000; i++) result += i + i%10;
                return result;
            });
            var task2 = Task.Factory.StartNew<double>(() =>
            {
                double result = Math.PI;
                for (int i = 0; i < 10; i++)
                {
                    Thread.Sleep(10);
                    result *= (i+1)*Math.E;
                }
                return result;
            });
            var task3 = Task.Factory.StartNew<string>(() => "The result is: ");
            Console.WriteLine(task3.Result + task1.Result + task2.Result);
            Console.WriteLine("Press Enter to exit...");
            Console.ReadLine();
        }
    }
}
```

The three task instances (task1, task2, and task3) are used to calculate a string used by the Console.WriteLine call in the last statement. They do dummy calculations, but these are good for demonstration purposes. All tasks are started right after their instantiation. When the control flow reaches the Console.WriteLine call, there is a high likelihood that task1 and task3 finish, but task2 does not (because it has a Thread.Sleep(10) call within). However, you do not have to handle this situation. The Result properties will take care that each particular factor gets calculated before the final result is computed.

## Executing Tasks

After you have started tasks, TPL takes care of executing them. At the end of the day, each task is executed on a working thread with the help of the System.Threading.TaskScheduler and System.Threading.TaskScheduler classes. TPL does not create a thread for each task. It uses a lighter mechanism to provide concurrency.

It may be easier to understand the essence of this mechanism through a simple example. Let's assume that a console application creates two tasks, Task 1 and Task 2, in this order. Later, when Task 2 runs, it creates three more tasks, namely Task 2A, Task 2B, and Task 2C, also in this order.

The CLR uses its own thread pool to delegate work items to worker threads. These items are added to the Global Queue of the CLR Thread Pool with the static QueueUserWorkItem method of the ThreadPool class. When a working thread becomes available, it gets the next work item waiting in this queue. After processing the item, the working thread becomes available again to process another work item.

TPL wraps tasks into work items so that each working thread implements its own thread-local queue. So, when Task 1 and Task 2 are started, they are put into the Global Queue as work items. Let's assume that Task 1 is delegated to Working Thread #1 (denoted as WT#1) and Task 2 to Working Thread #N (denoted as WT#N). Figure 10-19 shows this scenario.

![](img/82380937858cf194794c233587bd3c1e_489_0.png)

FIGURE 10-19: Working threads have their own local queue

Now, when Task 2 creates new tasks, those go into the local queue of WT#N, and not into the Global Queue. Let's assume that WT#N first finishes with processing Task 2, and then, a bit later, WT#1 with processing Task 1. The working threads do not stop at this point and so they do not become available for other work items! Figure 10-20 shows what happens next.

![](img/82380937858cf194794c233587bd3c1e_490_0.png)

FIGURE 10-20: Work-stealing

Now, the Local Queue of WT#N is not empty; there are three tasks waiting for execution. The thread picks up Task 2C from the queue (as if the queue were a stack) and starts executing it. But Task 2C is the latest task created, and it was put to the Local Queue after Task 2A and 2B! Why does WT#N take this one and not Task 2A? The reason is performance — because Task 2C was created later than task 2A, there is a greater likelihood that more resources of Task 2C are cached into the memory than resources for Task 2A.

When WT#1 finishes (a bit later than WT#N), it sees its Local Queue is empty. However, it also looks at other Local Queues and discovers that WT#N has two tasks in its queue. WT#1 picks up ("steals") Task 2A from the Local Queue of WT#N and starts executing it. This is called work-stealing with TPL terminology. "Stolen" tasks are picked up from the beginning of the queue, intentionally, because of performance reasons.

Should WT#N finish Task 2C earlier than WT#1 finishes Task 2A, WT#N would grab Task 2B for execution; otherwise, WT#1 would steal it.

## Task-Related Types

There are several types that can help you with task-related activities; most of them can be found in the System.Threading.Tasks namespace. Table 10-4 lists them with a brief description of their functionality.
