event queue is a Win32 completion port [Sol98], which is a queue of completion events maintained by the Windows NT kernel on behalf of an application. When an asynchronous operation finishes the Windows NT kernel queues the completion event on the completion port associated with the handle on which the synchronous operation was originally invoked.

An asynchronous event demultiplexer is a function that waits for completion events to be inserted into a completion event queue when an asynchronous operation has finished executing. The asynchronous event demultiplexer function then removes one or more completion event results from the queue and returns to its caller.

+   One asynchronous event demultiplexer in Windows NT is GetQueuedCompletionStatus(). This Win32 function allows event-driven proactive applications to wait up to an application-specified amount of time to retrieve the next available completion event.

A proactor provides an event loop for an application process or thread. In this event loop, a proactor calls an asynchronous event demultiplexer to wait for completion events to occur. When an event arrives the asynchronous event demultiplexer returns. The proactor then demultiplexes the event to its associated completion handler and dispatches the appropriate hook method on the handler to process the results of the completion event.

| Class | Collaborator | Class | Collaborator |
|---|---|---|---|
| Asynchronous Event Demultiplexer | Completion Event Queue | Proactor | Completion Handler |
| Responsibility | | Responsibility | |
| • Can block waiting for completion events to complete a completion queue.
• Removes a completion event and returns it to its caller | | • Calls the asynchronous event demultiplexer to dequeue a completion event
• Demultiplexes and dispatches completion events to completion handler hook methods | Completion Event Queue |

Our Web server application calls the proactor's event loop method. This method calls the GetQueuedCompletionStatus() Win32 function, which is an asynchronous event demultiplexer that