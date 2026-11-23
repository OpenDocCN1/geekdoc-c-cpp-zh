# OVERVIEW

System.Messaging is a namespace that includes classes for reading and writing messages with the Message Queuing facility of the Windows operating system. You can use messaging in a disconnected scenario in which the client and server don't need to run at the same time.

This chapter gives you information about the architecture and usage scenarios of Message Queuing, and then you dive into the classes from the System.Messaging namespace to create queues, and send and receive messages. You see how to deal with getting answers from the server with acknowledgment and response queues, and also how to use message queuing with a WCF message queuing binding.

Before diving into programming Message Queuing, this section discusses the basic concepts of messaging and compares it to synchronous and asynchronous programming. With synchronous programming, when a method is invoked, the caller must wait until the method completes. With asynchronous programming, the calling thread starts the method that runs concurrently. Asynchronous programming can be done with delegates, class libraries that already support asynchronous methods (for example, web service proxies, System.Net, and System.IO classes), or by using custom threads and tasks (see Chapter 21, “Tasks, Threads, and Synchronization”). With both synchronous and asynchronous programming, the client and the server must run at the same time.

Although Message Queuing operates asynchronously, because the client (sender) does not wait for the server (receiver) to read the data sent to it, there is a crucial difference between Message Queuing and asynchronous programming: Message Queuing can be done in a disconnected environment. At the time data is sent, the receiver can be offline. Later, when the receiver goes online, it receives the data without intervention from the sending application.

You can compare connected and disconnected programming with talking to someone on the phone and sending an e-mail. When talking to someone on the phone, both participants must be connected at the same time, the communication is synchronous. With an e-mail, the sender isn’t sure when the e-mail will be dealt with. People using this technology work in a disconnected mode. Of course the e-mail may never be dealt with; it may be ignored. That’s in the nature of disconnected communication. To avoid this problem, you can ask for a delivery receipt to verify that the e-mail was read.

You may be required to deal with this “exception.” This is also possible with Message Queuing.

You can think of Message Queuing as e-mail for application-to-application communication, instead of person-to-person communication. Message Queuing offers a lot of features not available with mailing services, such as guaranteed delivery, transactions, continuations, express mode using memory, and so on. As you see in the next section, Message Queuing has a lot of features useful for communication between applications.

With Message Queuing, you can send, receive, and route messages in a connected or disconnected environment. Figure 47-1 shows a simple way to use messages. The sender sends messages to the message queue, and the receiver receives messages from the queue.

![](bbox=[0.08, 0.7, 0.65, 0.88])

FIGURE 47-1