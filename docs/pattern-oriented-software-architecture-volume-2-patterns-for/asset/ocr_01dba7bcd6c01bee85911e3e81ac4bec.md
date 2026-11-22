# Solution

Apply the Proactor pattern (215) to make efficient use of asynchronous I/O. This architectural pattern structures event-driven concurrent server applications that receive and process requests from multiple clients asynchronously. Application services are split into two parts:

+   - Operations that execute asynchronously, for example to accept connections and receive client HTTP GET requests
+   - The corresponding completion handlers that process the asynchronous operation results, for example to transmit a file back to a client after an asynchronous connection operation completes

As with the Reactor pattern, the Proactor pattern decouples the event demultiplexing and event-handler dispatching logic of server applications from the service(s) performed in response to events. The primary difference is that the Proactor handles completion events resulting from asynchronous operations, whereas the Reactor handles indication events that trigger synchronous operations.

# Use in JAWS

JAWS can use the Proactor pattern to perform its Protocol Handler processing, such as parsing the headers of an HTTP GET request, while processing other connection- and I/O-related events asynchronously. JAWS can thus implement its Event Dispatcher and Protocol Handler components efficiently on Windows NT:

![](bbox=[0.07, 0.58, 0.93, 0.92])