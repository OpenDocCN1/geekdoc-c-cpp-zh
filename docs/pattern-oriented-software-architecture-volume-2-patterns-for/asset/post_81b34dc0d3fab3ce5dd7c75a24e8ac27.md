
event demultiplexers can be distinguished by the types of semantics they support, which include one of the following:

- **FIFO demultiplexing.** This type of asynchronous event demultiplexer function waits for completion events corresponding to any asynchronous operations that are associated with its completion event queue. The events are removed from the queue in the order in which they are inserted.

The Win32 `GetQueuedCompletionStatus()` function allows event-driven proactive applications to wait up to an application-specified amount of time for any completion events to occur on a completion port. Events are removed in FIFO order [Soi98].

- **Selective demultiplexing.** This type of asynchronous event demultiplexer function waits selectively for a particular subset of completion events that must be passed explicitly when the function is called.

The POSIX `aio_suspend()` function [POSIX95] and the Win32 `WaitForMultipleObjects()` function [Soi98] are passed an array parameter designating asynchronous operations explicitly. They suspend their callers for an application-specified amount of time until at least one of these asynchronous operations has completed.

The completion event queue and asynchronous event demultiplexer are often existing operating system mechanisms that need not be developed by Proactor pattern implementers.

The primary difference between `GetQueuedCompletionStatus()`, `aio_suspend()`, and `WaitForMultipleObjects()` is that the latter two functions can wait selectively for completion events specified via an array parameter. Conversely, `GetQueuedCompletionStatus()` just waits for the next completion event enqueued on its completion port. Moreover, the POSIX `aio_*()` functions can only demultiplex asynchronously I/O operations, such as `aio_read()` or `aio_write()`, whereas `GetQueuedCompletionStatus()` and `WaitForMultipleObjects()` can demultiplex other Win32 asynchronous operations, such as timers and synchronization objects.

Our Web server uses a Win32 completion port as the completion event queue and the GetQueuedCompletionStatus() function as its asynchronous event demultiplexer:

```
BOOL GetQueuedCompletionStatus
(
    HANDLE CompletionPort,
    LPDWORD lpNumberOfBytesTransferred,
    LPDWORD lpCompletionKey,
    LPOVERLAPPED *lpOverlapped,
    DWORD dwMilliseconds
);
```

As shown in implementation activity 5.5 (240), our proactor implementation's handle_events() method uses this function to dequeue a completion event from the specified CompletionPort. The number of bytes transferred is returned as an 'out' parameter. The lpOverlapped parameter points to the ACT passed by the original asynchronous operation, such as the ReadFile() call in the Async_Stream::async_read() method shown in implementation activity 3.1 (232).

If there are no completion event results queued on the port, the function blocks the calling thread, waiting for asynchronous operations associated with the completion port to finish. The GetQueuedCompletionStatus() function returns when it is able to dequeue a completion event result or when the dwMilliseconds timeout expires.

## 5.3 Determine how to demultiplex completion events to completion handlers.

An efficient and concise strategy for demultiplexing completion events to completion handlers is to use the Asynchronous Completion Token pattern [261], as described in implementation activity 3.1 (232). In this strategy, when an asynchronous operation is invoked by an initiator the asynchronous operation processor is passed information used to guide subsequent completion processing. For example, a handle can be passed to identify a particular socket endpoint and completion event queue, and an ACT can be passed to identify a particular completion handler.

When the asynchronous operation completes, the asynchronous operation processor generates the corresponding completion event, associates it with its ACT and inserts the updated completion event into the appropriate completion event queue. After an asynchronous event demultiplexer removes the completion event from its completion event queue, the proactor implementation can use the completion event's ACT to demultiplex to the designated completion handler in constant O(1) time.

- As shown in implementation activity 3.1 (232), when an async_read() or async_write() method is invoked on an Async_Stream, they create a new Async_Stream_Read_Result or Async_Stream_Write_Result ACT, respectively and pass it to the corresponding Win32 asynchronous operation. When this asynchronous operation finishes, the Windows NT kernel queues the completion event on the completion port designated by the handle that was passed during the original asynchronous operation invocation. The ACT is used by the proactor to demultiplex the completion event to the completion handler designated in the original call.

## 5.4 Determine how to dispatch the hook method on the designated completion handler.

After the proactor's handle_events() method demultiplexes to the completion handler it must dispatch the appropriate hook method on the completion handler. An efficient strategy for performing this dispatching operation is to combine the Adapter pattern [GoF95] with the Asynchronous Completion Token pattern [261], as shown at the end of implementation activity 3.1 (232).

- An Async_Stream_Read_Result is an adapter, whose complete() method can dispatch the appropriate hook method on the completion handler that it has cached in the state of its ACT:

```
void Async_Stream_Read_Result::complete ()
{
    completion_handler ->handle_event
    (completion_handler ->get_handle (),
     READ_EVENT, *this);
}
```

Note how the handle_event() dispatch hook method is passed a reference to the Async_Stream_Read_Result object that invoked it. This double-dispatching interaction [GoF95] allows the completion handler to access the asynchronous operation results, such as the number of bytes transferred and its success or failure status.

## 5.5 Define the concrete proactor implementation.

The proactor interface holds a pointer to a concrete proactor implementation and forwards all method calls to it, as shown in implementation activity 4 (235).

Our concrete proactor implementation overrides the pure virtual methods it inherits from class Proactor_Implementation:

```
class Win32_Proactor_Implementation :
    public Proactor_Implementation {
    public:
```

The Win32_Proactor_Implementation constructor creates the completion port and caches it in the completion_port_ data member:

```
Win32_Proactor_Implementation:: () {
    completion_port_ = CreateIoCompletionPort
        (INVALID_HANDLE, 0, 0, 0);
}
```

The register_handle() method associates a HANDLE with the completion port:

```
void Win32_Proactor_Implementation::register_handle
    (HANDLE h) {
    CreateIoCompletionPort (h, completion_port_,0,0);
}
```

All subsequent completion events that result from asynchronous operations invoked via the HANDLE will be inserted into this proactor's completion port by the Windows NT operating system.

The next code fragment shows how to implement the handle_events() method:

```
void Win32_Proactor_Implementation::handle_events
    (Time_Value *wait_time = 0) {
    u_long num_bytes;
    OVERLAPPED *act;
}
```

This method first calls the GetQueuedCompletionStatus() asynchronous event demultiplexing function to dequeue the next completion event from the completion port:

```
BOOL status = GetQueuedCompletionStatus
    (completion_port_, &num_bytes,
    0, &act,
    wait_time == 0 ? 0 : wait_time->msec ());
```

When this function returns, the ACT received from the Windows NT operating system is downcast to become an Async_Result *:

```
Async_Result *async_result =
    static_cast <Async_Result *> (act);
```

The completion event that GetQueuedCompletionStatus() returned updates the completion result data members in async_result:

```
async_result->status (status);
if (!status)
    async_result->error (GetLastError ());
else
    async_result->bytes_transferred (num_bytes);
```

The proactor implementation's handle_events () method then invokes the complete () method on the async_result adapter:

```
async_result->complete ();
```

Implementation activity 5.4 (240) illustrates how the complete () method in the Async_Stream_Read_Result adapter dispatches to the concrete completion handler's handle_event () hook method.

Finally, the proactor deletes the async_result pointer, which was allocated dynamically by an asynchronous operation interface method, as shown in implementation activity 3.1 (232).

```
} delete async_result;
```

The private portion of our proactor implementation caches the handle to its Windows NT completion port:

```
private:
// Store a HANDLE to a Windows NT completion port.
HANDLE completion_port_;
```

- 6 Determine the number of proactors in an application. Many applications can be structured using just one instance of the Proactor pattern. In this case the proactor can be implemented using the Singleton pattern (GoF95), as shown in implementation activity 4 (235). This design is useful for centralizing event demultiplexing and dispatching of completion events to a single location in an application.

It can be useful to run multiple proactors simultaneously within the same application process, however. For example, different proactors can be associated with threads running at different priorities. This design provides different quality of service levels to process completion handlers for asynchronous operations.

Note that completion handlers are only serialized per thread within an instance of the proactor. Multiple completion handlers in multiple threads can therefore run in parallel. This configuration may
