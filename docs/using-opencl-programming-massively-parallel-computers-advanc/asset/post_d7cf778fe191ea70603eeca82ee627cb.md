
```c
1 cl_command_queue queue;
2 cl_device_id devices [1];
3 clGetContextInfo(context, CL_CONTEXT_DEVICES, sizeof(cl_device_id), devices, NULL);
4 queue = clCreateCommandQueue(context, devices [0],
5 CL_QUEUE_OUT_OF_ORDER_EXEC_MODE_ENABLE, NULL);
```

### Listing 2.25: Out-of-order command queue initialization – C programming language

```c
1 cl::CommandQueue queue;
2 queue = cl::CommandQueue(context, context.getInfo<CL_CONTEXT_DEVICES>() [0],
3 CL_QUEUE_OUT_OF_ORDER_EXEC_MODE_ENABLE);
```

### Listing 2.26: Out-of-order command queue initialization – C++ programming language

```c
1 cl_event event [5];
2 cl_event eventsWait [5] [2];
3
4 clEnqueueTask(queue, kernel [0], 0, NULL, &event [0]);
5
6 eventsWait [0] [0] = event [0];
7 clEnqueueTask(queue, kernel [1], 1, eventsWait [0], &event [1]);
8 clEnqueueTask(queue, kernel [2], 1, eventsWait [0], &event [2]);
9
10 eventsWait [1] [0] = event [1];
11 eventsWait [1] [1] = event [2];
12 clEnqueueTask(queue, kernel [3], 2, eventsWait [1], &event [3]);
13
14 eventsWait [2] [0] = event [2];
15 clEnqueueTask(queue, kernel [4], 1, eventsWait [2], &event [4]);
```

### Listing 2.27: Out-of-order command queue usage – C programming language

The last parameter is a pointer to the event object that will store any event associated with this kernel execution (command).

In the C++ version, the queue object provides methods to enqueue commands on it. The method `cl::CommandQueue::enqueueTask` enqueues a task. The second parameter contains the list of events that have to finish before the kernel being enqueued can start. The last parameter points to an event that will be set to the event object associated with this kernel command.

There is no guarantee for the execution order in an out-of-order command queue, except to explicitly set using events. Note that OpenCL implementation can also execute these commands sequentially.

Detailed examples for executing kernels are in section 2.11.

```cpp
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

### Listing 2.28: Out-of-order command queue usage – C++ programming language

## 2.8.3. Command Queue Control

The commands enqueued into the command queue do not need to be executed instantly. OpenCL provides the function to order command queue to start execution. The function allowing this is clFlush for C and cl::CommandQueue::flush for C++. The flush operation issues all previously queued OpenCL commands in a command queue to the device associated with it. The commands on the command queue do not need to finish before the flush call returns.

> cl_int clFlush ( cl_command_queue command_queue );
> Issues all previously queued OpenCL commands in a command-queue to the device associated with the command-queue.

> cl_int cl::CommandQueue::flush ( void );
> Issues all previously queued OpenCL commands in a command-queue to the device associated with the command-queue.

It is sometimes a good practice to issue a flush after a block of commands. This forces OpenCL implementation to start execution “now”. Not using a flush is also possible, but in some implementations it can provide inferior performance.

The functions clFinish for C and cl::CommandQueue::finish for C++ allow waiting for all commands on the command queue to finish. This can be used as a synchronization point.

Note that using the clFinish or cl::CommandQueue::finish command can be harmful to performance. The advised way of synchronization is by using events

```
cl_int clFinish ( cl_command_queue command_queue );
```

Blocks until all previously queued OpenCL commands in a command-queue are issued to the associated device and have completed.

```
cl_int cl::CommandQueue::finish ( void );
```

Blocks until all previously queued OpenCL commands in a command-queue are issued to the associated device and have completed.

or the blocking version of buffer operations. A good place to use the finish command is during application shutdown, when resources are released.

## 2.8.4. Profiling Basics

OpenCL allows for measurement of times for command execution stages. There are four stages of command execution:

- 1. Putting a command into a command queue.
- 2. Submission of a command to the device for execution. This stage is managed by the command queue.
- 3. Execution start.
- 4. Execution finish.

OpenCL stores the start times of each stage. The times are stored in nanoseconds. Time is expressed in device time. Each stage of command execution has an associated constant with it of type cl_profiling_info. The constants are:

- 1. CL_PROFILING_COMMAND_QUEUED – the moment of putting the command into the command queue.
- 2. CL_PROFILING_COMMAND_SUBMIT – the time of submission of the command to be executed in the device.
- 3. CL_PROFILING_COMMAND_START – the execution start.
- 4. CL_PROFILING_COMMAND_END – the execution finish time.

Profiling is a very powerful tool for finding hot spots in the OpenCL program. This allows for better application optimization without any additional tools. There are of course external profiling tools, but profiling in command queues is given 'for free' with the OpenCL standard.

## 2.8.5. Profiling Using Events – C example

An example of command queue initialization that allows for profiling can be seen in listing 2.29. This is also an out-of-order command queue.

An example of one command profiling is shown in listing 2.30. The command in the example is also a task. This could be of course any available command, like ordinary kernel execution or memory transfer.

```c
cl_command_queue queue;
cl_device_id devices [1];
clGetContextInfo(context, CL_CONTEXT_DEVICES, sizeof(cl_device_id), devices, NULL);
queue = clCreateCommandQueue(context, devices [0],
CL_QUEUE_OUT_OF_ORDER_EXEC_MODE_ENABLE | CL_QUEUE_PROFILING_ENABLE, NULL);
```

### Listing 2.29: The C code of command queue initialization with profiling enabled.

```c
cl_event event;
cl_ulong queued;
cl_ulong submit;
cl_ulong start;
cl_ulong end;

clEnqueueTask(queue, kernel, 0, NULL, &event);
clFlush(queue);
clWaitForEvents(1, &event);
// get the moment in time of enqueuing command
clGetEventProfilingInfo(event, CL_PROFILING_COMMAND_QUEUED,
sizeof(cl_ulong), &queued, NULL);
// get the submission time - from queue to execution
clGetEventProfilingInfo(event, CL_PROFILING_COMMAND_SUBMIT,
sizeof(cl_ulong), &submit, NULL);
// get the start time of execution
clGetEventProfilingInfo(event, CL_PROFILING_COMMAND_START,
sizeof(cl_ulong), &start, NULL);
// get the time of execution finish
clGetEventProfilingInfo(event, CL_PROFILING_COMMAND_END,
sizeof(cl_ulong), &end, NULL);

printf("%u dt-q\n", (unsigned)(queued));
printf("%u dt-s\n", (unsigned)(submit - queued));
printf("%u dt-e\n", (unsigned)(end - start));
```

### Listing 2.30: The profiling example – C code.

> clGetEventProfilingInfo
> cl_int clGetEventProfilingInfo ( cl_event event, cl_profiling_info param_name,
> size_t param_value_size, void *param_value, size_t *param_value_size_ret );
> Returns profiling information for the command associated with event if profiling
> is enabled.

In order to enable profiling, the command queue must be created with the flag CL_QUEUE_PROFILING_ENABLE set. The event object associated with a command is necessary for profiling. The profiling information can be retrieved using clGetEventProfilingInfo. This function gets the cl_profiling_info for selecting which time to retrieve. The result is stored in a value pointed by the fourth parameter. For the times that are listed in this section, the value is always of type cl_ulong. The computation of time between differ-
