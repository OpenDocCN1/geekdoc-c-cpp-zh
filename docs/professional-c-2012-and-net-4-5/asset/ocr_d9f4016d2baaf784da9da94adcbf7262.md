# When to Use Message Queuing

One case in which Message Queuing is useful is when the client application is often disconnected from the network, for example, when a salesperson visits a customer onsite. The salesperson can enter order data directly at the customer's site. The application sends a message for each order to the message queue located on the client's system (see Figure 47-2). As soon as the salesperson is back in the office, the order is automatically transferred from the message queue of the client system to the message queue of the target system, where the message is processed.

![](bbox=[0.11, 0.22, 0.92, 0.43])

In addition to using a laptop, the salesperson could use a smaller device where Message Queuing is available.

Message Queuing can also be useful in a connected environment. Imagine an e-commerce site (see Figure 47-3) where the server is fully loaded with order transactions at certain times, for example, early evening and weekends, but the load is low at nighttime. A solution would be to buy a faster server or to add additional servers to the system so that the peaks can be handled. But there's a cheaper solution. Flatten the peak loads by moving transactions from the times with higher loads to the times with lower loads. In this case, the application sends the message to a message queue residing on the same system as the one that is useful for the database system. The load of the system is now flattened over time so that the rates that are dealing with the transactions can be less expensive than an upgrade of the database server(s).

![](bbox=[0.11, 0.63, 0.92, 0.85])