The gateway from our example may require integration with a directory service that runs over the TP4 or SPX transport protocols rather than TCP. Ideally, this integration should have little or no effect on the implementation of the gateway services themselves.

+   In general, connection establishment and service initialization strategies change less frequently than the communication protocols and services implemented by an application.

FTP, TELNET, HTTP and CORBA IIOP services all use different application-level communication protocols. However, they can all be configured using the same connection and initialization mechanisms.

+   For large-scale networked systems it should be possible to reduce connection establishment latency by using advanced operating system features, such as asynchronous connection mechanisms.

Applications with a large number of peers may need to establish many connections asynchronously and concurrently. Efficient and scalable connection establishment is particularly important for applications, such as our gateway example, that communicate over long-latency wide area networks.

# Solution

Decouple the connection and initialization of peer services in a networked application from the processing these peer services perform after they are connected and initialized.

In detail, encapsulate application services within peer service handlers. Each service handler implements one half of an end-to-end service in a networked application. Connect and initialize peer service handlers using two factories: acceptor and connector. Both factories cooperate to create a full association [Ste93] between two peer service handlers and their two connected transport endpoints, each encapsulated by a transport handle.

The acceptor factory establishes connections passively on behalf of an associated peer service handler upon the arrival of connection request events12 issued by remote peer service handlers. Likewise,

12. Henceforth, we refer to connection request events and data request events as simply connection requests and data requests.