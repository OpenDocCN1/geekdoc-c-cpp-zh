

## 数据传输对象

When realizing a Model-View-Controller (188), Presentation-Abstraction-Control (191), Microkernel (194), Reflection (197), Shared Repository (202), Blackboard (205), Explicit Interface (281), Introspective Interface (286), Combined Method (296), Whole-Part (317), Master-Slave (321), Transform View (347), Observer (405), or Table Data Gateway (544) configuration ...

... we must make calls to query and update data in remote component objects.

Many stateful component objects need an interface that supports querying and optionally updating of their attributes. Remote communication can incur significant overhead on each call, however, so individual methods for getting and setting each attribute are inefficient.

Accessing individual attributes of remote objects via correspondingly fine-grained calls is expensive. In addition, such an interface introduces coherence problems, because if a client needs to query more than a single attribute at a time, another client may change the state between the individual calls, even though each individual query was synchronized. Similarly, locking the remote object for the duration of a client's attribute queries is inefficient. A Combined Method (296) would make sense if only a single method were involved, but if the same data items appear in the argument lists of multiple methods, duplication and interface instability may occur if argument lists change. Moreover, not all languages support the concept of out parameters to support queries simply and directly.

Therefore:

**Bundle all data items that might be needed into a single data transfer object used for querying or updating attributes together.**

![](img/34f1b36dbdd6c1f2eb856ee2d00e15c7_453_0.png)

A DATA TRANSFER OBJECT has little behavior of its own, containing only the data corresponding to the attributes, queries to access them, and a way of initializing and optionally setting the data values.

The resulting DATA TRANSFER OBJECT is more network-friendly, since only a single remote call is needed to query or update a set of attributes. If the set of attributes changes, moreover, the call interface of the remote object remains stable, even though the data transfer object changes. DATA TRANSFER OBJECTs are also useful in non-distributed systems, where they help to avoid many fine-grained data access calls to component objects, and also dependencies of clients on concrete data representations used within component objects.

Even if not all the attributes are needed from a query, the cost of a single call to copy the transfer object across the network is still often lower than the repeated cost of querying each attribute individually. If only a few attributes need to be updated, the caller must either resupply the existing values—which could require an additional call to query them and the additional risk of overwriting another update—or indicate that some attributes are not updated. This can either be expressed in the data transfer object or in the method signature.

A data transfer object needs some way of indicating that a value has not been set, which for certain data types can be indicated using nulls. For primitive types, however, additional flags may be needed. Alternatively, a simple set of flags indicating which values have been set can be passed along with the data transfer object, though this solution can be brittle and awkward to use. A more loosely typed approach can use a data transfer object made up of name-value pairs.

## Message

When implementing a Layers (185) or PIPES AND FILTERS (200) architecture, or when realizing a Messaging (221), Broker (237), Requestor (242), Invoker (244), Client Request Handler (246), Server Request Handler (249), Publisher-Subscriber (234), Half-Object plus Protocol (324), or Replicated Component Group (326) configuration ...

... we must provide a means of exchanging pieces of information across the network without introducing dependencies on concrete component types and their interfaces.

Distributed components collaborate like collocated components, invoking services on one another and exchanging data. However, on-the-wire protocols such as HTTP only support byte streams, the most basic form of data transmission, but not the notions of service invocations and data types.

We however need a means to transmit service requests, invocation parameters, service results, and other information such as errors across the network in a typed and structured manner. Otherwise, sending and receiving components have no clue about the semantics of the byte streams they receive.

Therefore:

Encapsulate method requests and data structures to be sent across the network into messages: byte streams that include a header specifying the type of information being transmitted, its origin, destination, size, and other structural information, and a payload that contains the actual information.

![](img/34f1b36dbdd6c1f2eb856ee2d00e15c7_455_0.png)

On the sender's side, method requests on remote components, or data exchanged with them, are marshaled into a message that is sent across the network. When arriving at the receiver's side, the message is unmarshaled into its original form.

![](img/34f1b36dbdd6c1f2eb856ee2d00e15c7_456_0.png)

The key benefit of a MESSAGE is that it allows the structure of the information it carries to be preserved in a 'flat' format, so that the structure can be recreated by the message receiver. In addition, Messages support loose coupling: senders and can be independent of concrete receiver interfaces as long as both parties agree on a common message format.

Although all messages should follow a common Canonical Data Model [HoWo03], a whole range of different message types can be distinguished. A Command Message [HoWo03] represents a request for invoking a specific method or procedure on the message receiver, a Document Message [HoWo03] allows a set of data to be passed to it, and an Event Message [HoWo03] supports notification of the message receiver about a change in the state of the message sender.

If the receiver component is expected to respond to a message it receives, the message header should contain a Return Address [HoWo03]. The specific response is also encapsulated in an appropriate message, which leads to a Request-Reply [HoWo03] scenario. A Correlation Identifier [HoWo03] in the message header—which is basically an Asynchronous Completion Token (268)—indicates to the receiver of the reply message to which concrete request message the reply corresponds.

If the size of the information to transmit exceeds the maximum message length, break it into multiple smaller messages that are transmitted to the receiver as a Message Sequence [HoWo03]. If the data encapsulated in a message is only useful or valid for a limited time, specify a corresponding Message Expiration [HoWo03] in the message header.

A separate Command Processor (343) helps to transform a specific message (sequence) into a concrete method invocation on the message receiver, and can provide additional request-handling support, such as for multiple undo/redo, scheduling, and logging.

## 18 Adaptation and Extension

![](img/34f1b36dbdd6c1f2eb856ee2d00e15c7_458_0.png)

A set of pluggable adapters © Frank Buschmann

The only constant in life is change! This wisdom from the 17th century French author François de la Rochefoucauld seems particularly true of software. Software is a living thing. The ability of applications and components to adapt to specific environments, extend to meet customer-specific requirements, and evolve over their lifetime, can be a deciding factor for their long-term use and success. This chapter presents thirteen patterns that support developers in building software that is open to adaptation, extension, and evolution.

No single profile covers either the types of modern applications developed or the range of customers for which they are developed. Some applications are specifically developed for a single customer, whereas others are developed as products with a mass market in mind. Although some applications are targeted at a single customer, repeat business for the customer—or for similar applications sought by other customers—can motivate and justify the definition of a common base for the applications to built upon. Even if multiple customers can benefit from a particular software system or infrastructure, each often has unique and specific requirements not yet supported by default.

- **Out-of-band extensions.** Customers sometimes request additional algorithms or services that should be interwoven into the control flow of the system and its components. Examples include the system's integration with existing applications, or with specific monitoring or security services. These out-of-band extensions, however, are often highly customer-specific.

- **Specialized algorithms.** Customers often demand specialized or tailored algorithms for key system services, even if all customers require the same set of services. For example, business information systems must consider relevant tax and accounting regulations, which often change over time. These regulations also vary depending on country or region, as well as on the legal status of companies using the system.

- **Service extensions and restrictions.** Customers often ask for particular extensions or restrictions to specific services of a system. For example, some customers could require specific pre-processing before executing the services of a particular component, or specific post-processing after their execution. Other customers may require restriction of the full services of a component to the strict subset that they need. By contrast, other customers may wish to extend some components with additional services.

