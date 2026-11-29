# The TIBCO Product Suite

The TIBCO product suite is very broad and comprehensive (Figure 7-1). As such, it is impossible to cover the entire product suite in any practically sized volume. So where do you start when it comes to TIBCO and architecture?

The answer to this question begins with the realization that most solutions built with TIBCO products are distributed systems. These systems involve many different types of components, only some of which are TIBCO products.

By their very nature, distributed systems require components to interact with one another—to connect, interact, and coordinate. Interaction and coordination provide the conceptual focus for TIBCO Architecture Fundamentals. They determine the products and design patterns that will be discussed in this book.

Interaction requires communications, and the two most prevalent communications mechanisms being employed today are the Hypertext Transport Protocol (HTTP) and the Java Messaging Service (JMS). Components using HTTP talk directly to one another over the network, and this protocol is amply documented elsewhere. On the other hand, components using JMS for communications require a messaging server. This book discusses the TIBCO Enterprise Messaging Service (EMS), which provides JMS capabilities and much more besides.