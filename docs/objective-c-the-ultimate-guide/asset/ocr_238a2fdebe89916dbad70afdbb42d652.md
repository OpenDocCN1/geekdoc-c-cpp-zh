effectively. We will also learn how to identify services on the network and establish your services and make their information accessible in the same way.

Probably most significantly, we will discover the reasoning behind the following network-centric programming fundamentals on the Mac and iOS:

+   - The main thread should never visit the network.
+   - When feasible, use asynchronous network primitives.
+   - Use streams for all data processing.
+   - Ensure that data processing and transport handling are ignorant of one other.

# BASIC PRINCIPLES

While the data access APIs on the Mac and iOS are typically storage-agnostic, there might be significant differences between loading a file from a disc and reading it through the network. To reinforce the teachings of this section, we’ll take a few moments to clarify these distinctions and provide a solid foundation for whatever we may learn about networking in the future.

With both network and local file access, several issues might affect the performance of our program. These fall into two major categories:

Latency in Objective-C refers to the length of time required to reach the desired resource. This often refers to the seek-time of the underlying storage media when discussing local drives. This refers to the round-trip time of a network command packet.

Throughput is the rate at which data may be sent to or retrieved from a resource. Typically, local drives have a fast throughput and may transfer hundreds of megabytes per second. This might range from tens of gigabytes per second to a few kilobytes per second on a network.

Bandwidth availability is also related to these two categories. For local storage, reads and writes often pass across a hardware bus, which offers a much greater throughput than hard drives. Therefore, unless many discs are used concurrently, the total throughput is likely to equal that of the physical media utilized by a specific process. This indicates that if we read or write to numerous devices simultaneously, we will likely not see a significant increase in the throughput of each device compared to if we handled each device individually.