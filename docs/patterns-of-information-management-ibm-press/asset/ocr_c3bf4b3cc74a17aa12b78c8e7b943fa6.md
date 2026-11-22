A publish/subscribe mechanism has three parts to it:

+   1. The ability to define a set of topics that information can be published to. These topics can be thought of as letterboxes where INFORMATION PAYLOADS can be posted.

+   2. The ability for an information node to subscribe to one or more topics and nominate an information process to call when an information payload is posted to it.

+   3. The ability for an information process to post an information payload to a topic by calling an INFORMATION SERVICE.

# Consequences

# Benefits:

+   • Using topics means another information node could subscribe and receive the information payloads without updating the source or other destination information nodes.

# Liabilities:

+   • Similar to the information queuing process, the information broadcast process offers no opportunity to provide the payloads in different formats for different consumers. This is why, for information supply chains that make heavy use of this type of information integration, there are canonical payload formats that are used throughout the information supply chain. This means every information node has to understand the canonical payloads, but a payload can be distributed to multiple destinations and be understood.

# Example Resolved

In Figure 7.15, the information queuing process shown in Figure 7.14 is replaced with an information broadcasting process. The Shipping application is updated to listen for the payloads on the “New Order” topic rather than the “New Order” queue. The information process that transfers new orders to the operational snapshot store also listens on the “New Order” topic.