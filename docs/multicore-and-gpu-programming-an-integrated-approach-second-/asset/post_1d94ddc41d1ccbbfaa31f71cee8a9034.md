
```cpp
unique_ptr<MandelResult[]> r = make_unique<MandelResult[]>
(2*numCores); // preallocated result items
for(int i=0; i<2*numCores; i++)
r[i].init(0,0);
// populate the two queues with the preallocated objects
shared_ptr< QueueMonitor<MandelWorkItem > > inque =
make_shared< QueueMonitor<MandelWorkItem > > (2*numCores)
.get();
shared_ptr< QueueMonitor<MandelResult > > outque =
make_shared< QueueMonitor<MandelResult > > (2*numCores)
.get();
unique_ptr< thread > thr[numCores];
unique_ptr< WorkerThread > workFunc[numCores];
for(int i=0; i<numCores; i++)
{
workFunc[i] = make_unique< WorkerThread >(i, inque, outque
);
thr[i] = make_unique< thread >(ref(*workFunc[i]));
}
// one loop for sending and recv messages
bool endOfWork=false;
int numWorkerThreads = numCores;
int assigned=0;
while (1)
{
// receiving part
if( !endOfWork && assigned != numCores )
{
MandelWorkItem *w = inque->reserve();
MPI_Recv( w, 1, MandelWorkItem::type, 0, MPI_ANY_TAG, MPI_COMM_WORLD, &status); // get a new work item
int tag = status.MPI_TAG;
if (tag == ENDTAG)
{
for(int i=0; i<numCores; i++)
inque->enqueue(NULL);
endOfWork=true;
}
else
{
inque->enqueue(w);
assigned++;
}
// sending part
MandelResult *res;
if(outque->availableItems() > 0)
{
    res = outque->dequeue();
    if(res == NULL)
    {
        numWorkerThreads--;
    }
    else
    {
        MPI_Request r;
        MPI_Status s;

        MPI_Isend (res->imgPart.get(), res->getResultSize(), MandelResult::type, 0, RESULTTAG, MPI_COMM_WORLD, &r); // return the results
        MPI_Wait(&r, &s);

        outque->release(res);
        assigned--;
    }
}

if(numWorkerThreads) // terminate the loop
    break;
}

for(int i=0;i<numCores;i++)
    thr[i]->join();
}

MPI_Finalize ();
return 0;
}
```

The code shown above can be easily modified to serve other scenarios. The core changes would mostly affect classes MandelWorkItem, MandelResult, and MandelCompute and the lines that modify or initialize their instances.

## Exercises

- 1. Write an MPMD version of the “Hello World” program of Fig. 5.2, in effect eliminating the if/else structure around which the program is built. You may use the C or C++ bindings.

- 2. Write a SPMD version of the two programs shown in Listing 5.5.

- 3. Modify the program shown in Listing 5.5 so that the master node prints out a list of the processes IDs for which the message has not been read yet. Your output should be similar to:

    ```
    $ mpirun -np 1 master -np 3 worker
    Node 2 says Hi. Awaiting nodes : 1 3
    Node 3 says HI. Awaiting nodes : 1
    Node 1 says HI. Awaiting nodes :
    ```

- 4. Create a model of the characteristics of the communication link joining two processes running on two different machines, i.e., calculate the startup latency and communication rate, by implementing and testing a ping-pong benchmark program. A ping-pong program measures the time elapsed between sending a message, having it bounce at its destination and receiving it back at its origin. By varying the message size, you can use statistical methods (least-squares) to estimate the startup latency and rate as the intercept and slope, respectively, of the line fitted to the experimental data.

- 5. How would we need to modify the broadcasting program of Listing 5.9 if the source of the message was an arbitrary process and not the one with rank 0?

- 6. Assuming that the execution platform of your program consists of four machines with identical architecture but different CPU clocks: one with 4 GHz, one with 3 GHz, and two with 2 GHz. How should you split matrix A used in the example of Section 5.11.1 in order to solve the matrix-vector product problem in the smallest possible time?

- 7. Write a program that performs gathering as efficiently as possible using point-to-point communications, i.e., the equivalent of MPI_Gather. What is the time complexity of your algorithm?

- 8. Write a program that performs scattering as efficiently as possible using point-to-point communications, i.e., the equivalent of MPI_Scatter. What is the volume of data collectively communicated if each process is to receive K number of items? Express this number as a function of K and the number of processes N.

- 9. The amount of data exchanged during every step of the butterfly pattern in Fig. 5.9 doubles in relation to the previous step. If initially every process had data of size K bytes to exchange, what is the total time required for the operation to complete if we assume that each message exchange takes time t_i + t_v * V, where t_i is the link's startup latency, V is the volume of data to be sent, and t_v is the inverse of the communication speed?

- 10. An alternative parallel bucket sort algorithm would have the root process of an N-process run, scan the input data, and split them into N buckets before scattering the buckets to the corresponding processes. Implement this alternative design and compare its performance with the version presented in Section 5.11.5.

- 11. Write a function that could be used for providing multicasting capabilities to a program, i.e., to be able to send a message to a subset of the processes of a communicator. Use an appropriate collective operation for the task.

- 12. Write the equivalent of the ping-pong program using RMA functions and measure the communication speed achieved versus the size of the message used. Compare your results with the data rates accomplished with point-to-point communications.

- 13. Modify the program of Listing 5.7 so that the partitioning of the range depends on the relative speed of the participating nodes. One easy approach is to make the ranges proportional to the CPU operating frequency, or the calculated bogomips. Both numbers are available in the /proc/cpuinfo pseudofile on a Linux machine. The master can collect the numbers and reply back to the worker nodes with the calculated ranges. If we represent as \(m_i\) the \(i\) node's bogomips, the percent of the range \(\alpha_i\) that should be assigned to node \(i\) can be calculated as \(\alpha_i = \frac{m_i}{\sum_{j=0}^{p-1} m_j}\).

- 14. The butterfly communication scheme that is outlined in Section 5.11.4 is only one of the possible strategies for an all-to-all or all-reduce data exchange. A different approach would be mandated if the underlying communication infrastructure did not provide the required links, making the procedure inefficient. An example of such an architecture is the ring, where each node is directly connected to just two others.
  - (a) Write an MPI program that would implement an efficient all-to-all exchange of data on a ring of machines.
  - (b) How many steps would be required in comparison to a butterfly scheme if the number of nodes/processes were \(N = 2^k\)?
  - (c) If we assume that the time taken to send \(V\) bytes over a communication link is given by \(I \cdot V\), where \(I\) is the (inverse of the) link speed in sec/byte, how does your algorithm compare against the butterfly scheme in terms of overall communication time?

- 15. The case study on Diffusion-Limited Aggregation in Section 5.23 decomposes the problem's data on a particle-wise basis. Explore the alternative of partitioning the 2D grid and assigning it to the processes involved. What are the benefits and drawbacks of this approach? Is the communication pattern involved different in this case? Does this approach produce similar results to the sequential program and alternative parallel programs?

- 16. Implement a 3D-space Diffusion-Limited Aggregation simulation by extending the solutions provided in Section 5.23.

- 17. It is not unusual in NoWs setups to have machines with different capabilities. Create an MPI program that would have each process read from a file a number of integers that is proportional to its CPU speed as indicated by the operating frequency (its "clock"). Use appropriate fftypes and views to perform the data distribution in a cyclic-block manner.

- 18. The details of the trapezoidal rule for computing a function integral are discussed in Section 3.7.2. Implement an MPI-based version of the trapezoidal rule using: (a) dynamic partitioning and (b) static partitioning. For part (a) you can base your solution on master-worker implementation of Section 5.25.1.

- 19. Use the master-worker code provided in Section 5.25 as a basis for the creation of a hierarchical master-worker configuration, where nodes are organized in a three-level (or higher) tree instead of the two-level tree of the simple setup. The secondary master nodes of the middle tree layer(s) should be responsible for managing the load distribution in their subtrees, while the primary master at the root of the tree should be responsible for the overall workload distribution.

- 20. Modify the multi-threaded master-worker code of Section 5.25.2 so that there are two separate threads in each worker process for communication: one for
