# Message Channel **

When developing a Messaging (221) infrastructure or a Client Request Handler (246) and Server Request Handler (249) in a Broker (237) arrangement ... ... we must provide a means to connect a set of clients and services that communicate by sending and receiving messages.

Message-based communication supports loose coupling between services in a distributed system. Messages only contain the data to be exchanged between a set of clients and services, however, so they do not know who is interested in them.

Loose coupling makes it easier to integrate diverse information systems, but somehow the loose ends must tie back together. It is not sufficient for a client to send messages randomly while other services randomly receive whatever messages they come across. A client that sends out messages knows what sort of information these messages contain and often also knows who it wants to receive the messages. Similarly, services that receive messages look for particular messages they can process, and often for messages from specific senders. In other words, clients and services need to exchange messages in predictable and reliable ways.

Therefore: Connect the collaborating clients and services using a message channel that allows them to exchange messages.

![](bbox=[0.235, 0.67, 0.865, 0.73])

When a client has a message to communicate, it writes that message to the message channel. Services interested in the message can pick it up from there and process it.