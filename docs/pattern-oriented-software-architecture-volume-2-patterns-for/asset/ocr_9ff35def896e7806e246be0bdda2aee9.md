The first scenario depicts the sequence of steps performed when a client connects to the logging server:

![](bbox=[0.18, 0.15, 0.92, 0.36])

+   - The logging server first registers the logging acceptor with the reactor (1) to handle indication events corresponding to client connection requests. The logging server next invokes the event loop method of the reactor singleton (2).
+   - The reactor singleton invokes the synchronous event demultiplexing select() operation to wait for connection indication events or logging data indication events to arrive (3). At this point, all further processing on the server is driven by the reactive demultiplexing and dispatching of event handlers.
+   - A client sends a connection request to the logging server (4), which causes the reactor singleton to dispatch the logging acceptor's handle_event() hook method (5) to notify it that a new connection indication event has arrived.
+   - The logging acceptor accepts the new connection (6) and creates a logging handler to service the new client (7).
+   - The logging handler registers its socket handle with the reactor singleton (8) and instructs the reactor to notify it when the reactor receives an indication event signaling that the Socket is now 'ready for reading'.

After the client is connected, it can send logging records to the server using the socket handle that was connected in step 6.