# Liabilities:

+   - The queue manager must be configured for as close to continuous availability as possible. This is typically achieved by having a cluster of queue managers supporting the information supply chain so the service continues even if one of the queue managers is unavailable.
+   - Neither the information queuing process nor the information broadcasting process can perform transformation on the information payloads that pass through the queue manager. Because most information nodes implement their own private information format, the queue manager often needs to be used in conjunction with an INFORMATION BROKER.

# Example Resolved

As seen in Figure 5.49, a queue manager is installed “in front” of the Shipping information node. Orders are passed in information payloads from the order-taking information nodes to an information broker that is responsible for transforming the information payloads to the format understood by Shipping. The information broker then passes the transformed information payload to the queue manager. The queue manager delivers the order information payload to Shipping when it is next available.

![](bbox=[0.12, 0.54, 0.81, 0.73])

Figure 5.49 Implementation of a queue manager to buffer orders when Shipping is unavailable.

The queue manager is able to buffer new orders whether Shipping is unavailable due to a planned outage or an unexpected failure. It can also throttle back the delivery of new orders during peak demand so Shipping does not get overloaded.

# Known Uses

The queue manager is a common component of message-oriented middleware. It is capable of supporting many more patterns than we have described here. However, we have focused on its