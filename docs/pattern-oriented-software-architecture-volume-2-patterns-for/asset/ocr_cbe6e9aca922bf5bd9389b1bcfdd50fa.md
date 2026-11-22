TCP connection events and coordinates the socket handles and threads used to receive and process HTTP GET request events.

+   4 Each HTTP GET request event is processed by a request handler, which parses and logs the request, fetches file status information, updates the file cache, transmits the file back to the HTTP client, and cleans up any resources it allocated.

+   5 When a requested file is returned to the client it is parsed by an HTML parser, which interprets and renders the file. At this point, the requester may issue other requests on behalf of the client, such as updating a client-side cache or downloading embedded images.

Developers must avoid common problems when creating and optimizing Web servers. These problems include wrestling with low-level programming details and portability constraints, committing to a particular server configuration prematurely, and being overwhelmed by the breadth of design alternatives, including:

+   Concurrency models, such as thread-per-request or thread pool variants

+   Event demultiplexing models, such as synchronous or asynchronous event demultiplexing

+   File caching models, such as least-recently used (LRU) or least-frequently used (LFU)

+   Content delivery protocols, such as HTTP/1.0 [BFF96], HTTP/1.1 [FGMFB97], or HTTP-NG [W3C98]

The reason there are so many alternatives is to help ensure that Web servers can be tailored to different end-user needs and traffic workloads. However, no single set of configuration choices is optimal for all hardware/software platforms and workloads [HPS99] [JMS98]. Moreover, without proper guidance it is time-consuming and error-prone to navigate through all these design alternatives.

The remainder of this section illustrates how eight patterns in this book have been applied to produce a flexible and efficient Web server called JAWS [HPS99]. JAWS is both a Web server and a framework from which other types of servers can be built [HS98].