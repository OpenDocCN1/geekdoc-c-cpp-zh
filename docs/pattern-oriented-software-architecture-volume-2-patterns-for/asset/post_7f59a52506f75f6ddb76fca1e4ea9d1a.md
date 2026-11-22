
## Acceptor-Connector

The Acceptor-Connector design pattern decouples the connection and initialization of cooperating peer services in a networked system from the processing performed by the peer services after they are connected and initialized.

### Example

Consider a large-scale distributed system management application consisting that monitors and controls a satellite constellation [Sch96]. Such a management application typically consists of a multi-service, application-level gateway that routes data between transport endpoints connecting remote peer hosts.

![](img/684ff3675353cc8b1d0fe86cb788627a_317_0.png)

Each service in the peer hosts uses the gateway to send and receive several types of data, including status information, bulk data, and commands, that control the satellites. The peer hosts can be distributed throughout local area and wide-area networks.

The gateway transmits data between its peer hosts using the connection-oriented TCP/IP protocol [Ste93]. Each service in the system is bound to a particular transport address, which is designated by a tuple consisting of an IP host address and a TCP port number. Different port numbers uniquely identify different types of service.

Unlike the binding of services to specific TCP/IP host/port tuples, which can be selected early in the distributed system's lifecycle, it may be premature to designate the connection establishment and service initialization roles a priori. Instead, the services in the gateway and peer hosts should be able to change their connection roles flexibly to support the following run-time behavior:

- Services in a gateway may actively initiate connection requests to services located in remote peer hosts, then route data to them.
- Services in a gateway may passively accept connection requests from services within the peer hosts, which then route data through the gateway to a service on another peer host.
- Services residing in peer hosts may be active connection initiators in one situation and passive connection acceptors in another.
- Hybrid configurations that combine passive and active connection behavior in the same gateway or peer host may also occur.

In general, the inherent flexibility required to support such a run-time behavior demands communication software that allows the connection establishment, initialization, and processing of peer services to evolve gracefully and to vary independently.

## Context

A networked system or application in which connection-oriented protocols are used to communicate between peer services connected via transport endpoints.

## Problem

Applications in connection-oriented networked systems often contain a significant amount of configuration code that establishes connections and initializes services. This configuration code is largely independent of the processing that services perform on data exchanged between their connected transport endpoints. Tightly coupling the configuration code with the service processing code is therefore undesirable, because it fails to resolve four forces:

- It should be easy to change connection roles to support different application behavior, as discussed in the Example section. Connection roles determine whether an application actively initiates or passively accepts a connection. In contrast, communication roles determine whether an application plays the role of a client, a server, or both client and server in a peer-to-peer configuration.
- It should be easy to add new types of services, service implementations, and communication protocols without affecting existing connection establishment and service initialization configuration code.

The gateway from our example may require integration with a directory service that runs over the TP4 or SPX transport protocols rather than TCP. Ideally, this integration should have little or no effect on the implementation of the gateway services themselves.

- In general, connection establishment and service initialization strategies change less frequently than the communication protocols and services implemented by an application.

FTP, TELNET, HTTP and CORBA IIOP services all use different application-level communication protocols. However, they can all be configured using the same connection and initialization mechanisms.

- For large-scale networked systems it should be possible to reduce connection establishment latency by using advanced operating system features, such as asynchronous connection mechanisms.

Applications with a large number of peers may need to establish many connections asynchronously and concurrently. Efficient and scalable connection establishment is particularly important for applications, such as our gateway example, that communicate over long-latency wide area networks.

## Solution

Decouple the connection and initialization of peer services in a networked application from the processing these peer services perform after they are connected and initialized.

In detail, encapsulate application services within peer service handlers. Each service handler implements one half of an end-to-end service in a networked application. Connect and initialize peer service handlers using two factories: acceptor and connector. Both factories cooperate to create a full association [Ste93] between two peer service handlers and their two connected transport endpoints, each encapsulated by a transport handle.

The acceptor factory establishes connections passively on behalf of an associated peer service handler upon the arrival of connection request events 12 issued by remote peer service handlers. Likewise,

12. Henceforth, we refer to connection request events and data request events as simply connection requests and data requests.

the connector factory establishes connections actively to designated remote peer service handlers on behalf of peer service handlers.

After a connection is established, the acceptor and connector factories initialize their associated peer service handlers and pass them their respective transport handlers. The peer service handlers then perform application-specific processing, using their transport handlers to exchange data via their connected transport endpoints. In general, service handlers do not interact with the acceptor and connector factories after they are connected and initialized.

## Structure

There are six key participants in the Acceptor-Connector pattern: A passive-mode transport endpoint is a factory that listens for connection requests to arrive, accepts those connection requests, and creates transport handles that encapsulate the newly connected transport endpoints. Data can be exchanged via connected transport endpoints by reading and writing to their associated transport handles.

| Class | Collaborator |
| :--- | :--- |
| Transport Endpoint | |
| Responsibility | • Handle Service Initiation<br>• Handle data exchange requests and data reception over a network |

| Class | Collaborator |
| :--- | :--- |
| Transport Handle | Transport Endpoint |
| Responsibility | • Encapsulates a Transport Endpoint |

In the gateway example, we use socket handles to encapsulate transport endpoints. In this case, a passive-mode transport endpoint is a passive-mode socket handle [Ste98] that is bound to a TCP port number and IP address. It creates connected transport endpoints that are encapsulated by data-mode socket handles. Standard Socket API operations, such as recv() and send(), can use these connected data-mode socket handles to read and write data.

A service handler defines one half of an end-to-end service in a networked system. A concrete service handler often plays either the client role or server role in this end-to-end service. In peer-to-peer use cases it can even play both roles simultaneously. A service handler provides an activation hook method that is used to initialize it after it is connected to its peer service handler. In addition, the service handler contains a transport handle, such as a data-mode socket handle, that encapsulates a transport endpoint. Once connected, this transport handle can be used by a service handler to exchange data with its peer service handler via their connected transport endpoints.

| Class | Collaborator |
| :--- | :--- |
| Service Handler | Dispatcher <br> Transport Endpoint |
| Responsibility | Implements a half of an end-to-end service in a networked application |

In our example the service handlers are both cooperating components within the gateway and peer hosts that communicate over TCP/IP via their connected socket handles. Service handlers are responsible for processing status information, bulk data, and commands that monitor and control a satellite constellation.

An acceptor is a factory that implements a strategy for passively establishing a connected transport endpoint, and creating and initializing its associated transport handle and service handler. An acceptor provides two methods, connection initialization and connection completion, that perform these steps with the help of a passive-mode transport endpoint.

When its initialization method is called, an acceptor binds its passive-mode transport endpoint to a particular transport address, such as a TCP port number and IP host address, that listens passively for the arrival of connection requests.

When a connection request arrives, the acceptor's connection completion method performs three steps:

- Firstly, it uses its passive-mode transport endpoint to create a connected transport endpoint and encapsulate the endpoint with a transport handle.
- Secondly, it creates a service handler that will process data requests emanating from its peer service handler via their connected transport endpoints.
