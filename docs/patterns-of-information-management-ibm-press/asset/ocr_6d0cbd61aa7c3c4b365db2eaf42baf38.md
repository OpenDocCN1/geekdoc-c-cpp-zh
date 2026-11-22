use in the distribution of information. Its function is covered in greater detail in works on information integration technologies.

# Related Patterns

The INFORMATION BROKER is a complementary capability. It is able to extract information, transform it, and deliver it to the recipients. It does not have native capability to reliably store information for later delivery. However, the queue manager and information broker working together enable INFORMATION PAYLOADS to be reliably transformed and delivered when the source and destinations are not always available.

# Staging Area

![](bbox=[0.24, 0.34, 0.3, 0.38])

# Context

Information needs to flow between information nodes.

# Problem

An information node needs a temporary store to hold information that is in the process of being provisioned into a different information collection.

# Example

Product details need to be distributed from MCHS Trading's Product Hub to the order-taking applications.

# Forces

+   - Different formats—There are differences in the way information is stored in each information node.
+   - Insufficient quality—Information from one information node may be of such poor quality that it needs a lot of work to bring it up to standards before it can be distributed to other information nodes. As such, it may be necessary to introduce information collections with transient scope to store intermediate results.
+   - Different processing needs—The processing required on some INFORMATION PAYLOADS might be different from others. As such, they may need to take a different route in an INFORMATION FLOW.

# Solution

Create a dedicated information store to hold one or more information collections that have TRANSIENT USAGE by the provisioning information processes.