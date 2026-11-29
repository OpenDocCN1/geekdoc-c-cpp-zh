# Other types of collectives

# Vocabulary:

Collective operation—communication routines than involve all processes.

A barrier is called a collective operation because all processes, rather than a single send-receive pair, participate. Many other types of collective operations exist as well. Broadcast (one to all), Gather (get data from all other processes), Reduce (combines values from all processes) into a single value, e.g., an addition), and All-to-all (every process broadcasts). Figure 6.4 shows examples of collective operations.

Consider the earlier example of the “telephone game,” in which a value originating from one process is transmitted to all the other processes. The Broadcast collective can be used to do this transmission through a single call, as shown below:

```
int my_rank;
int num_ranks;
int magic_number;
comm my_communicator;

init(&my_rank, &num_ranks, my_communicator);

if (my_rank == 0)
    magic_number = rand();

broadcast(&magic_number, 0, my_communicator);

printf("Rank %d received magic number %d.\n", my_rank,
       magic_number);

finalize();
```

The arguments to the call specify the data and the process from which the value originates, process 0 in this case. In contrast to the earlier example using explicit send and receive calls, this program’s use of the Broadcast collective is more concise and places the burden of orchestrating the message passing to accomplish the Broadcast on the message passing implementation rather than the programmer. A common implementation of the Broadcast collective is a tree-based transmission of the Broadcast data, and the implementation may be optimized and tuned for the underlying communication system architecture and the size of the data.

Now consider the problem of summing a large set of numbers stored in several files. Suppose each process sums the numbers contained in one of the files. Finally, the total sum can be calculated by combining the local sums from all processes. The following example shows an implementation of this strategy using the Gather collective: