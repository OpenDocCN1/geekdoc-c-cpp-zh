# 2.10.4. Memory Transfers – the Host Code

OpenCL provides multiple functions for transferring data. The first method is by copying an array of the host memory during OpenCL buffer initialization. This method is shown in examples 2.42 and 2.43 on the lines marked (3). This is actually a very convenient method because it joins memory initialization and transfer into one command. This operation is blocking, and the source array after this operation can be reused.

```
cl_int clEnqueueReadBuffer ( cl_command_queue command_queue,
cl_mem buffer, cl_bool blocking_read, size_t offset, size_t size,
void *ptr, cl_uint num_events_in_wait_list, const cl_event
*event_wait_list, cl_event *event);
```

Enqueue commands to read from a buffer object to the host memory.

```
cl_int clEnqueueWriteBuffer ( cl_command_queue command_queue,
cl_mem buffer, cl_bool blocking_write, size_t offset, size_t size,
const void *ptr, cl_uint num_events_in_wait_list, const cl_event
*event_wait_list, cl_event *event);
```

Enqueue commands to write to a buffer object from the host memory.

```
cl_int clEnqueueCopyBuffer ( cl_command_queue command_queue,
cl_mem src_buffer, cl_mem dst_buffer, size_t src_offset,
size_t dst_offset, size_t cb, cl_uint num_events_in_wait_list,
const cl_event *event_wait_list, cl_event *event );
```

Enqueues a command to copy from one buffer object to another.

```
cl_int cl::CommandQueue::enqueueReadBuffer ( const Buffer& buffer,
cl_bool blocking_read, ::size_t offset, ::size_t size, const void * ptr,
const vector_class<Event>* events = NULL, Event *event = NULL );
```

This method enqueues a command to read from a buffer object to the host memory.

```
cl_int cl::CommandQueue::enqueueWriteBuffer ( const Buffer& buffer,
cl_bool blocking_write, ::size_t offset, ::size_t size, const void * ptr,
const vector_class<Event>* events = NULL, Event *event = NULL );
```

This method enqueues a command to write to a buffer object from the host memory.