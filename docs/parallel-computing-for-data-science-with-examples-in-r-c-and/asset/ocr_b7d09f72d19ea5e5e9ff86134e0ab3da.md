| msgsize | 2 workers | 3 workers | 4 workers |
|---|---|---|---|
| 1000 | 59.487 | 58.175 | 47.248 |
| 5000 | 22.855 | 17.541 | 15.454 |
| 10000 | 19.230 | 14.734 | 12.522 |
| 15000 | 19.198 | 14.874 | 12.689 |
| 25000 | 22.516 | 18.057 | 15.591 |
| 50000 | 23.029 | 18.573 | 16.114 |

Table 8.1: Timings, Prime Number Finding

# ## 8.5.4 Latency, Bandwdith and Parallelism

Another salient aspect here is that **msgsize** matters. Recall Section 2.5, especially Equation (2.1). Let's see how they affect things here.

In our timings above, setting the **msgsize** parameter to the lower value, 1000, results in having more chunks, thus more times that we incur the network latency. On the other hand, a value of 50000 yields less parallelism— there would be no parallelism at all with a chunk size of 100000000/2—and thus impedes are ability to engage in latency hiding (Section 2.5), in which we try to overlap computation and communication; this reduces speed.

# ## 8.5.5 Possible Improvements

There are a number of ways in which the code could be improved algorithmically. Notably, we have a serious load balance problem (Section 2.1). Here's why:

Suppose for simplicity that each process handles only one element of **divisors**. Process 0 then first removes all multiples of 2, leaving n/2 numbers. Process 1 then removes all multiples of 3 from the latter, leaving n/3 numbers. It can be seen from this that Process 2 has much less work to do that Process 1, and Process 3 has a much lighter load than process 2, etc.

One possible solution might be to have the code do its partitioning of the vector **divisors** in an uneven way, assigning larger chunks of the vector to the later processes.

Note that the code sends data messages via the functions `mpi.send.Robj()`