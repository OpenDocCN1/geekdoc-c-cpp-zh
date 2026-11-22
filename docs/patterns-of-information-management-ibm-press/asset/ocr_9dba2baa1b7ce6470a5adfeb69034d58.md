# Known Uses

Information queuing processes are implemented by message-oriented middleware. This style of information passing is used extensively in Enterprise Application Integration (EAI).

# Related Patterns

The information queuing process runs on a QUEUE MANAGER. The information queuing process may be used to support INDEPENDENT CONSOLIDATION or INDEPENDENT DISTRIBUTION INFORMATION FLOWS. If the format or structure of the information must be changed to meet the needs of the target destination, an INFORMATION DEPLOYMENT PROCESS may be placed ahead of or after the information queuing process. It does not interact with any information users.

# Information Broadcasting Process

# Context

An organization requires an information process to support the provisioning of information along an INFORMATION SUPPLY CHAIN.

# Problem

*Information must be broadcast to a varying group of information nodes.*

This information must be sent to all information nodes that are registered to receive it. The list of registered information nodes will vary over time.

# Example

The MCHS Trading order-taking applications exchange order records with the Shipping application using an information queuing process. This works well until the new orders need to also be distributed to the Reporting Hub via an INFORMATION ACTIVITY NODE.

If the queuing mechanism is retained, new order records will either go to Shipping or to the information activity node but never both.

# Forces

+   * Interest in certain types of information varies—The number of information processes interested in information payloads passing through a certain point in the information supply chain may vary over time.

# Solution

Use a recoverable publish/subscribe mechanism to provide a topic that source information nodes can post to and other information nodes can subscribe to.