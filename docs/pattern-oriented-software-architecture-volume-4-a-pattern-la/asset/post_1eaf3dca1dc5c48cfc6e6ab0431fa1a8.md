
## Message Translator

When developing a MESSAGING (221) infrastructure ... ... we often must transform messages from the format delivered by the client to the format understood by the service that receives them.

Messages enable a loosely coupled style of communication between an application's clients and services. As a consequence of this decoupling, however, the client that sends a message cannot assume that the services that receive it understand the same message format.

In complex integration scenarios in which existing and independently developed components are composed into new applications, it is likely that many services will require a specific message format. Resolving such a "Tower of Babel" confusion of "languages" inside the services would introduce explicit and mutual dependencies between them, which contradicts the idea of loose coupling and degrades the benefits of message-based communication. Unifying the message formats across all services is often infeasible, however, because it can degrade their usability in other applications and integration scenarios.

Therefore:

Introduce message translators between clients and services of an application that convert messages from one format into another.

![](img/34f1b36dbdd6c1f2eb856ee2d00e15c7_264_0.png)

A message translator provides a bidirectional translation of message formats. In a specific collaboration, clients can send messages in any format they use. The message translator ensures that services get these messages in the formats they understand.

A Message Translator maintains the loosely coupled style of communication introduced by Messaging even if the clients and services of an application do not share a common message format. In addition, all message transformation code is localized within a dedicated entity. This design supports evolution that is independent of, and transparent to, the clients and services that exchange messages via the translator.

In many integration scenarios, message exchange can be supported by placing specific requirements on the format and contents of a message header. An Envelope Wrapper [HoWo03] helps encapsulate the message payload so that it complies with the format required by the messaging infrastructure. When the message arrives at its destination the payload can be unwrapped. A Content Enricher [HoWo03] is needed if the target service requires data fields in a message that the originating client cannot supply: it has the ability to locate or compute the missing information from the available data. The opposite action—removing unneeded data from a message—is supported by a Content Filter [HoWo03]. A Claim Check [HoWo03] is similar to a Content Filter, but stores the removed data for later retrieval. A Normalizer [HoWo03] helps convert multiple different message format into one common format, and a Canonical Data Format [HoWo03] that is independent of any specific service can be used inside the messaging middleware to minimize the message transformations within an application.

## Message Router

When developing a MESSAGING (221) infrastructure ...

... we must select a route to propagate messages through a system from their source to their destination.

Messages exchanged between collaborating clients and services must be routed through the messaging infrastructure. None of these entities, however, should have knowledge about the routing path to choose.

Making application clients and services responsible for determining the paths that messages should take through the system is not an effective solution to the routing problem, nor should they have to redesign messages they receive that were not intended for them. Such designs would tightly couple application code with infrastructure code, with clients and services depending on the internal structure and configuration of the messaging infrastructure, thereby causing maintenance problems when changes occurred. Similarly, making messages responsible for their own routing introduces the same problems for the data exchanged between collaborating components.

Therefore:

Provide message routers that consume messages from one message channel and reinsert them into different message channels, depending on a set of conditions.

![](img/34f1b36dbdd6c1f2eb856ee2d00e15c7_266_0.png)

A message router connects a set of message channels to a message channel network. Messages it reads from one channel are routed to a different channel that directs them to their intended receiver.

The key benefit of a Message Router is that it maintains the decision criteria for the destination of messages in a designated location, separate from application clients, services, and the data they exchange. If new message types are defined, the routing criteria within the message router can be modified easily and locally. If necessary, new message routers can be inserted into the messaging middleware. A message router thus increases the options developers have to send messages between application clients and services, as well as to change routing strategies independently of, and transparently to, applications.

The downside of Message Router is that it adds extra processing steps to an application, which may degrade its performance. A message router also must know all the message channels it connects, which may become a maintenance problem if configurations change frequently. Moreover, the more message routers a system contains, the harder it is to analyze and understand the overall flow of messages through the system without additional tools.

Developers must therefore plan and configure the number and types of message routers carefully to meet quality of service requirements in a given system deployment. The more message routers a system contains, the more flexibly messages can be routed between the components of the application, but the less efficient the message exchange becomes. In general, therefore, select the minimal set of message routers that meet application requirements to balance the needs for simplicity, flexibility, and quality of service.

There are many types of message routers. A Context-Based ROUTER [HoWo03] bases its routing decisions on environmental conditions, such as system load, failover scenarios, or the need for a system monitoring DETOUR [HoWo03]. A CONTENT-BASED ROUTER [HoWo03], in contrast, determines a message’s destination using specific message properties such as their type or content. A MESSAGE FILTER [HoWo03] assists a Context-Based Router by discarding messages that do not match the routing criteria, and a RECIPIENT LIST [HoWo03] determines a list of recipients from the messages it receives. A PROCESS MANAGER [HoWo03] routes messages based on intermediate results it receives in response to previously routed messages. A MESSAGE BROKER [HoWo03] provides a central hub-and-spoke architecture for routing messages throughout an application.

Additional message routers help in managing messages exchanged between components. A Splitter [HoWo03] converts a single large message into several smaller messages that can be routed individually. An Aggregator [HoWo03] provides the opposite functionality, by integrating multiple messages into a single message. A Resequencer [HoWo03] helps to collect and reorder out-of-sequence messages so that they can be republished in the correct order. A Routing Slip [HoWo03] adds explicit routing information to a message before it is sent to its recipient. A Composed Message Processor [HoWo03] splits a message into multiple parts using Splitter, performs some processing on each message part, and reassembles the parts into a single message via Aggregator before directing it to an output channel. Finally, a Scatter-Gather [HoWo03] broadcasts a message to multiple recipients and creates a single aggregated response message from the individual responses of each recipient.

There are two general options for implementing the control logic of a message router: it may be either statically or dynamically configurable. Statically configured message routers have less run-time overhead but are less flexible; dynamically configured message routers have the inverse properties. Dynamic configuration can be realized with help of a central Control Bus [HoWo03], or by implementing the router as a Dynamic Router [HoWo03] that configures itself based on control messages from potential message recipients.

A message router that receives messages from multiple input channels must be synchronized. A Thread-Safe Interface (384) enforces synchronization at the router's interface, while realization as a Monitor Object (368) supports cooperative concurrency control of all message channels, enabling the router to receive messages simultaneously.
