Canonical data formats are introduced to reduce the data transformation complexity. Figure 6-2 shows an example of a hub-and-spoke topology.

![](bbox=[0.265, 0.14, 0.74, 0.59])

Figure 6-2 Hub-and-spoke topology

Hub-and-spoke topologies have been established successfully by many customers to solve the issue of integrating many different EIS systems. The software stack for the hub is often provided by WebSphere Business Integration Message Broker. Message Broker facilitates the implementation of a hub or broker infrastructure by providing a comprehensive framework for routing, transforming, and enriching messages that are exchanged between EIS systems and applications.

# 6.3 The EIS integration building block using JMS

This section describes in more detail the characteristics of messaging-based EIS integration. It first discusses the main drivers that can lead to selecting integration using JMS. Then, it describes the system architecture and its