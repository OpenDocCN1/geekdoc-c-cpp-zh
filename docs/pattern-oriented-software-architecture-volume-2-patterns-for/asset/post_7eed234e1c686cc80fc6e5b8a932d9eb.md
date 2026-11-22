
subsequent connection and file transfer completion event responses. To simplify and optimize the demultiplexing and processing of completion handlers, the management application passes a pointer ACT to a Management_Completion_Handler when it subscribes to a management agent proxy. Generalizing this example to work with multiple management agents and other types of completion events is straightforward.

```
int main () {
}
```

The application starts by creating a single instance of the Callback_Handler class defined in implementation activity 6 (271):

```
Callback_Handler callback_handler;
```

This Callback_Handler is shared by all asynchronous subscription operations and is used to demultiplex all types of incoming completion events.

The application next creates an instance of the Management_Agent proxy described above:

```
Management_Agent_Proxy agent_proxy = // ...
```

This agent will call back to the callback_handler when connection and file transfer completion events occur.

The application then creates several objects to handle logging and display completion processing:

```
Logger database_logger (DATABASE);
Logger console_logger (CONSOLE);
Window main_window (200, 200);
Window topology_window (100, 20);
```

Some completion events will be logged to a database, whereas others will be written to a console window. Depending on the event type, different graphical displays may need to be updated. For example, a topology window might show an iconic view of the system.

The main() function creates two Management_Completion_Handler objects that uniquely identify the concrete completion handlers that process connection establishment and file transfer completion events, respectively:

```
Management_Completion_Handler connection_act
(topology_window, &database_logger);
Management_Completion_Handler file_transfer_act
(&main_window, &console_logger);
```

The Management_Completion_Handler objects are initialized with pointers to the appropriate Window and Logger objects. Pointer ACTs to these two Management_Completion_Handler objects are passed explicitly when the management application asynchronously subscribes the callback_handler with Management_Agent_Proxy for each type of event:

```
agent_proxy.subscribe (
    callback_handler,
    Management_Agent_Proxy::NEW_CONNECTIONS,
    &connection_act);
agent_proxy.subscribe (
    callback_handler,
    Management_Agent_Proxy::FILE_TRANSFERS,
    &file_transfer_act);
```

Note that the Management_Completion_Handlers are held 'implicitly' in the address space of the initiator, as described in implementation activity 2 (269).

Once these subscriptions are complete the application enters its event loop, in which all subsequent processing is driven by callbacks from completion events.

```
}
run_event_loop ();
```

Whenever a management agent detects a new connection or file transfer, it sends the associated completion event to the Management_Agent_Proxy. This proxy then extracts the Management_Completion_Handler ACT from the completion event and uses the Callback_Handler's completion_event () method to dispatch the Management_Completion_Handler's handle_events () hook method, which processes each completion event. For example, file transfer events can be displayed on a GUI window and logged to the console, whereas new connection establishment events could be displayed on a system topology window and logged to a database.

The following sequence diagram illustrates the key collaborations between components in the management application. For simplicity we omit the creation of the agent, callback handler, window, and logging handlers, and focus on using only one window and one logging handler.

![](img/684ff3675353cc8b1d0fe86cb788627a_309_0.png)

## Variations

Chain of Service ACTs. A chain of services can occur when intermediate services also play the role of initiators that invoke asynchronous operations on other services to process the original initiator's operation.

- For example, consider a management application that invokes operation requests on an agent, which in turn invokes other requests on a timer mechanism. In this scenario the management application initiator uses a chain of services. All intermediate services in the chain—except the two ends—are both initiators and services, because they both receive and initiate asynchronous operations.

A chain of services must decide which service ultimately responds to the initiator. Moreover, if each service in a chain uses the Asynchronous Completion Token pattern, four issues related to passing, storing, and returning ACTs must be considered:

- If no service in the chain created new ACTs, then the last service in the chain can simply notify the initiator. This design can optimize ACT processing because it makes it unnecessary to 'unwind' the chain of services.

![](img/684ff3675353cc8b1d0fe86cb788627a_310_0.png)

- If an intermediate service does not associate any completion processing with the asynchronous operation(s) it initiates, it can simply forward the original ACT it received from its previous initiator.

![](img/684ff3675353cc8b1d0fe86cb788627a_310_1.png)

- When completion processing must be associated with an asynchronous operation and an intermediate service can be sure that its initiators' ACT values are unique, the service can use initiator ACT values to index into a data structure that maps each ACT to completion processing actions and state:

| | Initiator ACT1 | Initiator ACT2 | ... |
|---|---|---|---|
| state1 | state2 | ... | |
| actions1 | ... | ... | |

- If an intermediate service cannot assume uniqueness of initiator ACTs, the original ACT cannot be reused to reference intermediate completion actions and state. In this case an intermediate service must create a new ACT and maintain a table that stores these ACTs so they can be mapped back to their original ACTs when the chain 'unwinds'.

![](img/684ff3675353cc8b1d0fe86cb788627a_311_0.png)

Non-opaque ACTs. In some implementations of the Asynchronous Completion Token pattern, services do not treat the ACT as purely opaque. For example, Win32 OVERLAPPED structures are non-opaque ACTs, because certain fields can be modified by the operating system kernel. One solution to this problem is to pass subclasses of the OVERLAPPED structure that contain additional ACT state, as shown in implementation activity 1.1 in the Proactor pattern [215].

Synchronous ACTs. ACTs can also be used for operations that result in synchronous callbacks. In this case the ACT is not really an asynchronous completion token but rather a synchronous one. Using ACTs for synchronous callback operations provides a well-structured means of passing state related to an operation through to a service. In addition this approach decouples concurrency policies, so that the code receiving an ACT can be used for either synchronous or asynchronous operations.

## Known Uses

HTTP-Cookies. Web servers can use the Asynchronous Completion Token pattern if they expect responses from Web browsers. For example, a Web server may expect a user to transmit data they filled into a form that was downloaded from the server to the browser in response to a previous HTTP GET request. Due to the 'sessionless' design of the HTTP protocol, and because users need not complete forms immediately, the Web server, acting in the role of an 'initiator', transmits a cookie (the ACT) to the Web browser along with the form. This cookie allows the server to associate the user's response with his or her original request for the form. Web browsers need not interpret the cookie, but simply return it unchanged to the Web server along with the completed form.

Operating system asynchronous I/O mechanisms. The Asynchronous Completion Token pattern is used by operating systems that support asynchronous I/O. For instance, the following techniques are used by Windows NT and POSIX:

- Windows NT. ACTs are used in conjunction with handles, Overlapped I/O, Win32 I/O completion ports on Windows NT [Sol98]. When Win32 handles are created they can be associated with completion ports using the CreateIoCompletionPort() function. Completion ports provide a location for kernel-level services to queue completion events. These events can be dequeued and processed subsequently by initiators that invoked the asynchronous operations originally.

For example, when initiators initiate asynchronous reads and writes via ReadFile() or WriteFile(), they can specify OVERLAPPED struct ACTs that will be queued at a completion port when the operations finish. Initiators can then use the GetQueuedCompletionStatus() function to dequeue completion events that return the original OVERLAPPED struct as an ACT. Implementation activity 5.5 in the Proactor pattern (215) illustrates this design in more detail.

- POSIX. The POSIX Asynchronous I/O API [POSIX95] can be programmed to pass ACTs to its asynchronous I/O operations. This can be accomplished by subclassing the ACT from the aiocb struct, which then can be passed to aio_read() or aio_write(). These ACTs can be retrieved subsequently via the aio_suspend() asynchronous event demultiplexing function and downcast to the appropriate completion handlers. In addition, initiators can specify that completion events for asynchronous I/O operations be returned via asynchronous UNIX real-time signals or synchronously via the sigtimedwait() or sigwaitinfo() functions.

CORBA demultiplexing. The TAO CORBA Object Request Broker [SC99] uses the Asynchronous Completion Token pattern to demultiplex various types of GIOP requests and responses efficiently, scalably, and predictably in both the client initiator and server.
