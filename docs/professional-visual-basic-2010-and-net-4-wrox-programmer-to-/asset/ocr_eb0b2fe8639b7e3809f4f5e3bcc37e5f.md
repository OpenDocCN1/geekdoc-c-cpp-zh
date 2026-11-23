The first two lines create two instances of Task with a lambda expression to create a delegate for GenerateAESKeys and GenerateMD5Hashes. t1 is associated with the first subroutine, and t2 with the second. It is also possible to use multi-line lambda expression syntax to define the action that the Task constructor receives as a parameter. At this point, the Status for both Task instances is TaskStatus.Created. The subroutines aren't running yet, but the code continues with the next line.

# # Starting Tasks

Then, the following line starts the asynchronous execution of t1:

```
t1.Start()
```

The Start method initiates the execution of the delegate in an independent way, and the program flow continues with the instruction after this method, even though the delegate has not finished its execution. The code in the delegate associated with the task runs concurrently and potentially in parallel with the main program flow, the main thread. This means that at this point, there is a main thread and another thread or threads supporting the execution of this new task.

The execution of the main program flow, the main thread, is synchronous. This means that it will continue with the next instruction, the line that starts the asynchronous execution of t2:

```
t2.Start()
```

Now the Start method initiates the execution of the delegate in another independent way and the program flow continues with the instruction after this method, even though this other delegate has not finished its execution. The code in the delegate associated with the task runs concurrently and potentially in parallel with the main thread and the code inside GenerateAESKeys that is already running. This means that at this point, there is a main thread and other threads supporting the execution of the two tasks.

> It is indeed easy to run asynchronous code using Task instances and the latest language improvements added to Visual Basic. With just a few lines, you can create code that runs asynchronously, control its execution flow, and take advantage of multicore microprocessors or multiple processors.

The sequence diagram in Figure 33-10 shows the parallel and asynchronous execution flow for the main thread and the two tasks.

# ## Visualizing Tasks Using Parallel Tasks and Parallel Stacks

The Visual Basic 2010 IDE offers two new debugging windows: Parallel Tasks and Parallel Stacks. They offer information about the tasks that are running, including their status and their relationship with the underlying threads. These debugging windows allow you to see what is going on inside your code with tasks and threads in .NET Framework 4 but they also let you see the Visual Basic code that is running in each task and thread. By running the code, step by step, you can see the differences between synchronous and asynchronous execution.

![](bbox=[0.55, 0.563, 0.93, 0.753])

For example, if you insert a breakpoint on the line `Task.WaitAll(t1, t2)` and your microprocessor has at least two cores, you will be able to see two tasks running in parallel. To do so, select Debug > Windows > Parallel Tasks (Ctrl + Shift + D, K). The IDE will