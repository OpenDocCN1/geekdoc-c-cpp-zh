This concept of computing is also known as *dataflow*: data flows as output of one operation to another; an operation can start executing when all its inputs are available. Another concept connected to this definition of tasks is that of a directed acyclic graph: the dependencies between tasks form a graph, and you cannot have cycles in this graph, otherwise you could never get started...

You can interpret the MPI examples in terms of tasks. The local computation of a task can start when data from the neighboring tasks is available, and a task finds out about that from the messages coming in. However, this view does not add much information.

On the other hand, if you have shared memory, and tasks that do not all take the same amount of running time, the task view can be productive. In this case, we adopt a *master-worker model*: there is one master process that keeps a list of tasks, and there are a number of worker processors that can execute the tasks. The master executes the following program:

+   1. The master finds which running tasks have finished.
+   2. For each scheduled task, if it needs the data of a finished task, mark that the data is available.
+   3. Find a task that can now execute, find a processor for it, and execute it there.

The pseudocode for this is as follows:

```
while there_are_tasks_left():
    for r in running_tasks:
        if r.finished():
            for t in scheduled_tasks:
                t.mark_available_input(r)
            t = find_available_task()
            p = find_available_processor()
            schedule(t,p)
```

The master-worker model assumes that in general there are more available tasks than processors. In the Game of Life we can easily get this situation if we divide the board into more parts than there are processing elements. (Why would you do that? This mostly makes sense if you think about the memory hierarchy and cache sizes; see Section 1.3 in [2]). So with \(N \times N\) divisions of the board and \(T\) time steps, we define the queue of tasks:

```
for t in [0:T]:
    for i in [0:N]:
        for j in [0:N]:
            task = d[t+i,j],
            prereqs= [t,i,j],[t,i-1,j],[t,i+1,j] # et cetera
            ]
```

Exercise 8. Argue that this model mostly makes sense on shared memory. Hint: if you were to execute this model on distributed memory, how much data would need to be moved in general when you start a task?