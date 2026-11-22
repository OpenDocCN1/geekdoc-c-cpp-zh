event demultiplexers can be distinguished by the types of semantics they support, which include one of the following:

+   • **FIFO demultiplexing.** This type of asynchronous event demultiplexer function waits for completion events corresponding to any asynchronous operations that are associated with its completion event queue. The events are removed from the queue in the order in which they are inserted.
+   
+   The Win32 `GetQueuedCompletionStatus()` function allows event-driven proactive applications to wait up to an application-specified amount of time for any completion events to occur on a completion port. Events are removed in FIFO order [Soi98].

+   • **Selective demultiplexing.** This type of asynchronous event demultiplexer function waits selectively for a particular subset of completion events that must be passed explicitly when the function is called.
+   
+   The POSIX `aio_suspend()` function [POSIX95] and the Win32 `WaitForMultipleObjects()` function [Soi98] are passed an array parameter designating asynchronous operations explicitly. They suspend their callers for an application-specified amount of time until at least one of these asynchronous operations has completed.

The completion event queue and asynchronous event demultiplexer are often existing operating system mechanisms that need not be developed by Proactor pattern implementers.

The primary difference between `GetQueuedCompletionStatus()`, `aio_suspend()`, and `WaitForMultipleObjects()` is that the latter two functions can wait selectively for completion events specified via an array parameter. Conversely, `GetQueuedCompletionStatus()` just waits for the next completion event enqueued on its completion port. Moreover, the POSIX `aio_*()` functions can only demultiplex asynchronously I/O operations, such as `aio_read()` or `aio_write()`, whereas `GetQueuedCompletionStatus()` and `WaitForMultipleObjects()` can demultiplex other Win32 asynchronous operations, such as timers and synchronization objects.