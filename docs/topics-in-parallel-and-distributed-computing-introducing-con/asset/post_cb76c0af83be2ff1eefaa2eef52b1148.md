
This concept of computing is also known as *dataflow*: data flows as output of one operation to another; an operation can start executing when all its inputs are available. Another concept connected to this definition of tasks is that of a directed acyclic graph: the dependencies between tasks form a graph, and you cannot have cycles in this graph, otherwise you could never get started...

You can interpret the MPI examples in terms of tasks. The local computation of a task can start when data from the neighboring tasks is available, and a task finds out about that from the messages coming in. However, this view does not add much information.

On the other hand, if you have shared memory, and tasks that do not all take the same amount of running time, the task view can be productive. In this case, we adopt a *master-worker model*: there is one master process that keeps a list of tasks, and there are a number of worker processors that can execute the tasks. The master executes the following program:

- 1. The master finds which running tasks have finished.
- 2. For each scheduled task, if it needs the data of a finished task, mark that the data is available.
- 3. Find a task that can now execute, find a processor for it, and execute it there.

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

## 10.3 ADVANCED TOPICS

### 10.3.1 DATA PARTITIONING

The previous sections approached parallelization of the Game of Life by taking the sequential implementation and the basic loop structure. For instance, in Section 10.2.3 we assigned a number of lines to each processor. This corresponds to a one-dimensional partitioning of the data. Sometimes, however, it is a good idea to use a two-dimensional one instead. (See Figure 10.8 for an illustration of the basic idea.) In this section you will get the flavor of the argument.

Suppose each processor stores one line of the Life board. As you saw in the previous section, to update that line it needs to receive two lines worth of data, and this takes time. In fact, receiving one item of data from another node is much slower than reading one item from local memory. If we inventory the cost of one time step in the distributed case, that comes down to

- 1. receiving 2N Life cells from other processors³; and
- 2. adding 8N values together to get the counts.

For most architectures, the cost of sending and receiving data will far outweigh the computation.

Let us now assume that we have N processors, each storing a \(\sqrt{N} \times \sqrt{N}\) part of the Life board. We sometimes call this the processor's *subdomain*. To update this, a processor now needs to receive data from the lines above, under, and to the left and right of its part (we are ignoring the edge of the board here). That means four

![](img/3a2b81c338fc85031426a5c50f88eb20_319_0.png)

**FIGURE 10.8** One-dimensional and two-dimensional distribution communication.

messages, each of size \(\sqrt{N} + 2\). On the other hand, the update takes \(8N\) operations. For large enough \(N\), the communication, which is slow, will be outweighed by the computation, which is much faster.

Our analysis here was very simple, based on having exactly \(N\) processors. In practice you will have fewer processors, and each processor will have a subdomain rather than a single point. However, a more refined analysis gives the same conclusion: a two-dimensional distribution is to be preferred over a one-dimensional one; see, for instance, Section 6.2.2.3 in [2] for the analysis of the matrix-vector product algorithm.

Let us do just a little analysis on the following scenario:

- You have a parallel machine where each processor has an amount \(M\) of memory to store the Life board.
- You can buy extra processors for this machine, thereby expanding both the processing power (in operations per second) and the total memory.
- As you buy more processors, you can store a larger Life board: we are assuming that the amount \(M\) of memory per processor is kept constant. (This strategy of scaling up the problem as you scale up the computer is called weak scaling. The scenario where you increase only the number of processors, keeping the problem fixed and therefore putting fewer and fewer Life cells on each processor, is called strong scaling.)

Let \(P\) be the number of processors, and let \(N\) the size of the board. In terms of the amount of memory \(M\), we then have

\(M = N^2 / P\).

Let us now consider a one-dimensional distribution (left half of Figure 10.9). Every processor but the first and the last one needs to communicate two whole lines,

![](img/3a2b81c338fc85031426a5c50f88eb20_320_0.png)

**FIGURE 10.9**
One-dimensional and two-dimensional distribution of a Life board

meaning 2N elements. If you express this in terms of M, you find a formula that contains the variable P. This means that as you buy more processors, and can store a larger problem, the amount of communication becomes a function of the number of processors.

Exercise 9. Show that the amount of communication goes up with the number of processors. On the other hand, show that the amount of work stays constant, and that it corresponds to a perfect distribution of the work over the processors.

Now consider a two-dimensional distribution (right half of Figure 10.9). Every processor that is not on the edge of the board will communicate with eight other processors. With the four “corner” processors only a single item is exchanged.

Exercise 10. What is the amount of data exchanged with the processors left/right and top/bottom? Show that, expressed in terms of M, this formula does not contain the variable P. Show that, again, the work is constant in N and P.

The previous two exercises demonstrate an important point: different parallelization strategies can have different overhead and therefore different efficiencies. The one-dimensional distribution and the two-dimensional distribution both lead to a perfect parallelization of the work. On the other hand, with the two-dimensional distribution the communication cost is constant, while with the one-dimensional distribution the communication cost goes up with the number of processors, so the algorithm becomes less and less efficient.

### 10.3.2 COMBINING WORK, MINIMIZING COMMUNICATION

In most of the above discussion we considered the parallel update of the Life board as one bulk operation that is executed in sequence: you do all communication for one update step, and then the communication for the next, etc.

Now, the time for a communication between two processes has two components: there is a start-up time (known as “latency”), and then there is a time per item communicated. This is usually rendered as

$T(n) = \alpha + \beta \cdot n$.

where the $\alpha$ is the start-up time and $\beta$ the per-item time.

Exercise 11. Show that sending two messages of length n takes longer than sending one message of length 2n, in other words T(2n) < 2T(n). For what value of n is the overhead 50%? For what value of n is the overhead 10%?

If the ratio between $\alpha$ and $\beta$ is large, there is clearly an incentive to combine messages. For the naive parallelization strategies considered above, there is no easy way to do this. However, there is a way to communicate only once every two updates. The communication cost will be larger, but there will be savings in the start-up cost.

First we must observe that to update a single Life cell by one time step we need the eight cells around it. So to update a cell by two time steps we need those eight cells plus the cells around them. This is illustrated in Figure 10.10. If a processor
