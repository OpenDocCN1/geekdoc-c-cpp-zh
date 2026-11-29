```
cl_command_queue queue;
cl_device_id devices [1];
clGetContextInfo(context, CL_CONTEXT_DEVICES, sizeof(cl_device_id), devices, NULL);
queue = clCreateCommandQueue(context, devices [0],
CL_QUEUE_OUT_OF_ORDER_EXEC_MODE_ENABLE | CL_QUEUE_PROFILING_ENABLE, NULL);
```

Listing 2.29: The C code of command queue initialization with profiling enabled.

```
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

Listing 2.30: The profiling example – C code.

> clGetEventProfilingInfo
> cl_int clGetEventProfilingInfo ( cl_event event, cl_profiling_info param_name,
> size_t param_value_size, void *param_value, size_t *param_value_size_ret );
> Returns profiling information for the command associated with event if profiling
> is enabled.

In order to enable profiling, the command queue must be created with the flag
CL_QUEUE_PROFILING_ENABLE set.
The event object associated with a command is necessary for profiling. The pro-
filing information can be retrieved using clGetEventProfilingInfo. This function
gets the cl_profiling_info for selecting which time to retrieve. The result is stored
in a value pointed by the fourth parameter. For the times that are listed in this sec-
tion, the value is always of type cl_ulong. The computation of time between differ-