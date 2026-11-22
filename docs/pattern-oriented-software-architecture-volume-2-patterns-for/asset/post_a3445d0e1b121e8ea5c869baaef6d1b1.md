
- After an initiator invokes an operation on the asynchronous operation processor, the initiator and the asynchronous operation processor can run independently. In particular, the initiator can invoke new asynchronous operations while others continue to execute concurrently.4 If the asynchronous operation is intended to receive a service request from a remote application, the asynchronous operation processor defers the operation until this request arrives. When the event corresponding to the expected request arrives, the asynchronous operation will finish executing.

- When an asynchronous operation finishes executing, the asynchronous operation processor generates a completion event. This event contains the results of the asynchronous operation. The asynchronous operation processor then inserts this event into the completion event queue associated with the handle upon which the asynchronous operation was originally invoked.

If an HTTP handler invoked an asynchronous ReadFile() operation to read an HTTP GET request, the Windows NT operating system will report the completion status in the completion event, such as its success or failure and the number of bytes read.

- When an application is ready to process the completion events resulting from its asynchronous operations, it invokes the proactor's event loop entry-point method, which we call handle_events(). This method calls an asynchronous event demultiplexer5 to wait on its completion event queue for completion events to be inserted by the asynchronous operation processor. After removing a completion event from the queue the proactor's handle_events() method demultiplexes the event to its associated completion handler. It then dispatches the appropriate hook method on the completion handler, passing it the results of the asynchronous operation.

The proactor in our Web server example uses a Win32 completion port as its completion event queue. Similarly, it uses the Win32 `GetQueuedCompletionStatus()` function [Sol98] as its asynchronous event demultiplexer to remove completion events from a completion port.

- The concrete completion handler then processes the completion results it receives. If the completion handler returns a result to its caller, two situations are possible. First, the completion handler that processes the results of the asynchronous operations also can be the initiator that invoked the operation originally. In this case the completion handler need not perform additional work to return the result to its caller, because it is the caller.

Second, a remote application or an application internal component may have requested the asynchronous operation. In this case, the completion handler can invoke an asynchronous write operation on its transport handle to return results to the remote application.

In response to an HTTP GET request from a remote Web browser, an HTTP handler might instruct the Windows NT operating system to transmit a large file across a network by calling `WriteFile()` asynchronously. After the operating system completes the asynchronous operation successfully the resulting completion event indicates the number of bytes transferred to the HTTP handler. The entire file may not be transferred in one `WriteFile()` operation due to transport-layer flow control. In this case the HTTP handler can invoke another asynchronous `WriteFile()` operation at the appropriate file offset.

- After the completion handler finishes its processing it can invoke other asynchronous operations, in which case the whole cycle outlined in this section begins again.

![](img/684ff3675353cc8b1d0fe86cb788627a_258_0.png)

## Implementation

The participants in the Proactor pattern can be decomposed into two layers:

- Demultiplexing/dispatching infrastructure layer components. This layer performs generic, application-independent strategies for executing asynchronous operations. It also demultiplexes and dispatches completion events from these asynchronous operations to their associated completion handlers.

- Application layer components. This layer defines asynchronous operations and concrete completion handlers that perform application-specific service processing.

The implementation activities in this section start with the generic demultiplexing/dispatching infrastructure components and then cover the application components. We focus on a proactor implementation that is designed to invoke asynchronous operations and dispatch hook methods on their associated completion handlers using a single thread of control. The Variants section describes the activities associated with developing multi-threaded proactor implementations.

- 1 Separate application services into asynchronous operations and completion handlers. To implement the Proactor pattern, application services must be designed to separate the initiation of asynchronous operations via a handle from the processing of these operations' results. Asynchronous operations are often long-duration and/or concerned with I/O, such as reading and writing data via a socket handle or communicating with a database. The results of asynchronous operations are processed by completion handlers. In addition to processing results, completion handlers can play the role of initiators, that is, they invoke asynchronous operations themselves.

The products of this activity are a set of asynchronous operations, a set of completion handlers, and a set of associations between each asynchronous operation and its completion handler.

- 2 Define the completion handler interface. Completion handlers specify an interface consisting of one or more hook methods [Pree95]. These hook methods represent the completion handling for application-specific completion events generated when asynchronous operations finish executing. The implementation of completion handlers consists of three sub-activities:

- 2.1 Define a type to convey the results of asynchronous operation. When an asynchronous operation completes or is canceled its completion event results must be conveyed to its completion handler. These results indicate its success or failure and the number of bytes that were transmitted successfully. The Adapter pattern [GoF95] is often used to convert information stored in a completion event into a form used to dispatch to its associated concrete completion handler.

The following C++ class conveys the results of an asynchronous Win32 operation back to a concrete completion handler:

```cpp
class Async_Result : public OVERLAPPED {
// The Win32 OVERLAPPED struct stores the file offset
// returned when an asynchronous operation completes.
public:
// Dispatch to completion handler hook method.
virtual void complete() = 0;

// Set/get number of bytes transferred by an
// asynchronous operation.
void bytes_transferred(u_long);
u_long bytes_transferred() const;

// Set/get the status of the asynchronous operation,
// i.e., whether it succeeded or failed.
void status(u_long);
u_long status() const;

// Set/get error value if the asynchronous operation
// failed or was canceled by the initiator.
void error(u_long);
u_long error() const;

private:
// ... data members omitted for brevity ...
};
```

Deriving Async_Result from the OVERLAPPED struct allows applications to add custom state and methods to the results of asynchronous operations. C++ inheritance is used because the Win32 API does not provide a more direct way to pass a per-operation result object to the operating system when an asynchronous operation is invoked.

### 2.2 Determine the type of the dispatching target.

Two types of completion handlers can be associated with a handle to serve as the target of a proactor's dispatching mechanism, objects and pointers to functions. Implementations of the Proactor pattern can choose the type of dispatching target based on the same criteria described in implementation activity 1.1 of the Reactor (179) pattern.

### 2.3 Define the completion handler dispatch interface strategy.

We next define the type of interface supported by the completion handler to process completion events. As with the Reactor pattern (179), assuming that we use completion handler objects rather than pointers to functions, two general strategies exist:

- Single-method dispatch interface strategy. The class diagram in the Structure section illustrates an implementation of the Completion_Handler interface that contains a single event handling method, which we call handle_event(). A proactor uses this method to dispatch completion events to their associated completion handlers. In this case the type of completion event that has occurred is passed as a parameter to the method. The second parameter is the base class for all asynchronous results, which,
