object can be configured with the properties editor to define transactional queues, journal queues, the type of the formatter, the base priority, and so on.

> Installers are discussed in Chapter 17, “Deployment.”

# SUMMARY

In this chapter, you’ve seen how Message Queuing can be used. Message Queuing is an important technology that offers not only asynchronous, but also disconnected communication. The sender and receiver can be running at different times, which makes Message Queuing an option for smart clients and also useful to distribute the load on the server over time.

The most important classes with Message Queuing are Message and MessageQueue. The MessageQueue class allows sending, receiving, and peeking at messages, and the Message class defines the content that is sent.

WCF offers an abstraction to Message Queuing. You can use the concepts offered by WCF to send messages by calling methods of a proxy and to receive messages by implementing a service.

The next chapter dives into Directory Services, how and when to use these hierarchical data stores, and different ways to connect to this service.