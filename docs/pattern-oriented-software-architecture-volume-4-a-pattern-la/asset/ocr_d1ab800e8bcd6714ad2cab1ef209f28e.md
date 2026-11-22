Despite their detailed differences, middleware technologies typically follow one or more of three different communication styles: messaging, publish/subscribe, and remote method invocation, which are reflected by the following three entry-point patterns in this chapter:

The Messaging pattern [221] [HoWo03] structures distributed software systems whose services interact by exchanging messages. A set of interconnected message channels and message routers manages the exchange of message between services across the network, including passing request and reply messages that contain information, metadata, and error information.

The PUBLISHER-SUBSCRIBER pattern (234) structures distributed software systems whose services or components interact by exchanging events asynchronously in a one-to-many configuration. Publishers and subscribers of events are generally unaware of one another. Subscribers are interested in consuming events, not in knowing their publishers. Similarly, publishers just supply events, and are not interested in who subscribes to them.

The BROKER pattern [237] [POSA1] [VKZ04] structures distributed software systems whose components interact by remote method invocations. A federation of brokers manages key aspects of interprocess communication between components, ranging from forwarding requests to transmitting results and exceptions.

Several criteria distinguish these patterns from one another, including their communication models—such as many-to-one versus one-to-many—and the degree of coupling between an application’s components. In particular:

+   • In BROKER, many clients can make remote method invocations on specific remote component objects hosted by a server. Clients thus communicate with the server objects in a many-to-one fashion, and their functional interfaces are often statically typed. The remote method invocation style of communication provided by BROKER is best suited for systems that try to hide the presence of the network.

+   • Messaging relaxes this coupling and typing: clients send dynamically typed messages to specific remote services that reside at communication endpoints, not (necessarily) to specific methods. Messaging thus enables many-to-one communication without statically pre-defining the interface dependencies of clients to services.