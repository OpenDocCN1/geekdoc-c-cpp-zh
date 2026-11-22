Service processing phase. After a transport endpoint has been connected and the associated service handler has been initialized, the service processing phase begins. In this phase an application-level communication protocol such as TELNET, FTP, HTTP or CORBA IIOP can be used to exchange data between the peer service handlers via their connected transport endpoints. When all exchanges are complete, the transport endpoints, transport handles, and service handlers can be shut down and their resources released.

![](bbox=[0.055, 0.265, 0.945, 0.675])

A connector can initialize its service handler using two general strategies: synchronous and asynchronous. Synchronous service initialization is useful:

+   - If connection establishment latency is very low, for example establishing a connection with a server on the same host via a 'loopback network' device
+   - If multiple threads of control are available and it is efficient to use a thread-per-connection model [Sch97] to connect each service handler synchronously or
+   - If the services must be initialized in a fixed order and the client cannot perform useful work until all connections are established.