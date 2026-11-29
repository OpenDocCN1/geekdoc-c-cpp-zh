```
cl::Event event [5];
std::vector<cl::Event> eventsWait [5];

queue.enqueueTask(Kernel [0], NULL, &event [0]);

eventsWait [0].push_back(event [0]);
queue.enqueueTask(Kernel [1], eventsWait [0], &event [1]);
queue.enqueueTask(Kernel [2], eventsWait [0], &event [2]);

eventsWait [1].push_back(event [1]);
eventsWait [1].push_back(event [2]);
queue.enqueueTask(Kernel [3], eventsWait [0], &event [3]);

eventsWait [2].push_back(event [2]);
queue.enqueueTask(Kernel [4], eventsWait [0], &event [4]);
```

Listing 2.28: Out-of-order command queue usage – C++ programming language

# 2.8.3. Command Queue Control

The commands enqueued into the command queue do not need to be executed instantly. OpenCL provides the function to order command queue to start execution. The function allowing this is clFlush for C and cl::CommandQueue::flush for C++. The flush operation issues all previously queued OpenCL commands in a command queue to the device associated with it. The commands on the command queue do not need to finish before the flush call returns.

> cl_int clFlush ( cl_command_queue command_queue );
> Issues all previously queued OpenCL commands in a command-queue to the device associated with the command-queue.

> cl_int cl::CommandQueue::flush ( void );
> Issues all previously queued OpenCL commands in a command-queue to the device associated with the command-queue.

It is sometimes a good practice to issue a flush after a block of commands. This forces OpenCL implementation to start execution “now”. Not using a flush is also possible, but in some implementations it can provide inferior performance.

The functions clFinish for C and cl::CommandQueue::finish for C++ allow waiting for all commands on the command queue to finish. This can be used as a synchronization point.

Note that using the clFinish or cl::CommandQueue::finish command can be harmful to performance. The advised way of synchronization is by using events