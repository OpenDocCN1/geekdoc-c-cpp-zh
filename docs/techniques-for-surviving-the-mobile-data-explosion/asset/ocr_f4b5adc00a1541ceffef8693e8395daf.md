the same goal at a higher level and provides a scheme to bridge the benefits of packet compression with the efficiency of object caching.

A flow in the network is a stream of packets flowing between two devices. The basic idea in flow sharing is to identify two or more flows that are carrying the same content and transmit the content only on one of those. The basic concept in flow sharing is illustrated in Figure 3.5 and Figure 3.6, respectively. Figure 3.5 shows the original configuration with a single sender talking to multiple receivers. There are many copies of the same content flowing over the bottleneck link over the different flows.

Figure 3.6 shows the same set of senders and receivers when flow sharing is used within the system. In this situation, two boxes are located on each side of the bottleneck link, much like the situation in the case of packet compression. The box located on the sender end takes the flows that have the same content and puts them into a single flow. The corresponding box on the receiver side takes the single flow and divides them into multiple flows, one per receiver.

In IP-based networks, flows can typically be identified using five fields in the header of each IP packets, its source and destination address, the upper level protocol whose data it is carrying, and the source and destination ports the upper layer protocol is using. These five fields are also called the

![](bbox=[0.105, 0.525, 0.885, 0.655])

# FIGURE 3.5 Multiple flows in the simplified network model.

![](bbox=[0.105, 0.725, 0.885, 0.855])

# FIGURE 3.6 Flow sharing in the simplified network model.