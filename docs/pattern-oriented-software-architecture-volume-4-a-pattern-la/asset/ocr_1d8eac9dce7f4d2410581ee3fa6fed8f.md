+   • Starvation. The entire ORB server process can block indefinitely while waiting for flow control on a connection to clear when sending a reply to a client, thereby starving other clients from having their requests processed.

Conversely, however, multithreading all ORB processing may also be inefficient for short-duration processing, because threads can incur significant concurrency control overhead in terms of synchronization, context switching, and data movement [PSC+01].

How can an ORB manage concurrent processing efficiently, so that long-running requests can execute simultaneously on one or more CPUs without impeding the progress of other requests, while short-duration processing is handled efficiently without incurring unnecessary concurrency control overhead?

Use a Half-Sync/Half-Async (359) concurrency model to separate the short- and long-duration processing in the ORB, thereby enhancing scalability without incurring excessive concurrency control overhead.

The Half-Sync/Half-Async concurrency model for our CCM-based ORB uses a pool of RequestHandlers to process long-duration client requests and replies concurrently in separate threads of control. Conversely, short-duration Acceptor connection establishment and Request event handling is processed reactively in ConnectionHandlers by borrowing the Reactor’s thread of control.

The following figure illustrates the Half-Sync/Half-Async-based design of our ORB. It shows how Acceptor connection establishment is driven entirely by the Reactor when it dispatches the Acceptor’s handle_event method. REQUEST event handling is driven partially by the Reactor, which dispatches the ConnectionHandler’s handle_event method to read the request message into a buffer. This buffer is then placed on a synchronized RequestQueue, which is used to pass requests to a pool of RequestHandlers that process the requests concurrently in separate threads of control.