The answer is to deploy a new information node called Customer Hub. This information node is an INFORMATION ASSET HUB and it will be commissioned as described by the NEW INFORMATION NODE solution pattern. The following patterns cover different configurations of the Customer Hub and illustrate how that affects the way the information is managed and controlled.

# Shared Master

![](bbox=[0.26, 0.26, 0.39, 0.33])

# Context

An information centric organization is concerned with the efficient and accurate use of information. It is focused on the management of shared information—in particular, its INFORMATION ASSETS. It believes it needs Master Data Management (MDM) but are not sure how to use it.

# Problem

Information processes distributed across a number of information nodes need access to the same up-to-date information.

# Example

MCHS Trading needs a consolidated view of its customers’ details for operational use. At the moment, customer details are stored in E-Shop (for customers who use the Internet shopping service), Stores (for customers who have a Store card), and they are entered into each order in Mail-Shop. There is a consolidated list of customers in the Reporting Hub, but that information node is not suitable for an operational load.

MCHS Trading decides to introduce an INFORMATION ASSET HUB called Customer Hub to host the consolidated customer details information collection. How should the Customer Hub integrate with the other information nodes?

# Forces

+   - Repetitive work—Even with the best will in the world, people are not good at making the same edits to multiple copies of information.
+   - Remote access to information adds latency to an information service—An information request takes a finite amount of time to execute.
+   - Copied data needs to be synchronized—Mirroring information that is changing rapidly can create a lot of network traffic and it may be that the copies never truly reflect the most up-to-date values.
+   - Many information nodes are implemented with local information collections—Changing this to enable the information node to use remote information services would require extensive alteration to the information node and could be very expensive.