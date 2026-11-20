# 6.3.2 System architecture

Figure 6-3 illustrates the logical system architecture of the building block that uses JMS. The main components of the building block are:

+   - The J2EE application server that runs the application and includes the JMS connector to send and receive messages.
+   - The JMS provider and the message oriented middleware that is installed on the application host, the EIS host, and optionally on multiple other hosts in the network.
+   - The EIS system and the JMS connector that enables the EIS system to receive and send messages.

A typical use case is that the application invokes a function at the EIS by sending a message including the input data. The EIS system replies by sending the reply message that refers to initial request. The interaction pattern between the components is as follows:

+   1. The application initiates the interaction by generating and sending the message using JMS APIs.
+   2. The JMS connector that implements the API creates the message and forwards it to the JMS provider. The message is put on the queue
+   3. The JMS provider and the underlying messaging infrastructure accepts the message and transports the message to its destination, either directly to the receiving host or indirectly by routing the message through other servers

![](bbox=[0.16, 0.562, 0.85, 0.825])

+   4. The JMS provider at the EIS host receives the message and triggers the JMS connector.