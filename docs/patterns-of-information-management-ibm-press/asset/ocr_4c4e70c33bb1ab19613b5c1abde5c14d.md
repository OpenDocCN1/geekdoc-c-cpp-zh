# Related Patterns

This is an information access implementation pattern for an INFORMATION SERVICE.
DAISY CHAIN PROVISIONING uses a REMOTE INFORMATION SERVICE that calls a triggered information service to pass context information to the next information process and to start it running.

A VIRTUAL INFORMATION COLLECTION uses triggered information services to federate information from multiple information collections.

# Summary of Information Services

The information service pattern group describes a set of patterns for providing an abstraction layer for information that is distributed across multiple information nodes.

# Information Collection Patterns

This section focuses on how information is stored within an INFORMATION NODE. The primary pattern is called the INFORMATION COLLECTION.

The information collection pattern shown in Table 5.3 is a logical collection of related information that is managed together as a group. Often, the information collection consists of instances of information of the same type, but not always. It may be information relating to a single event, or collected from the same location over a period of time. The important point is that there is a simple, documented explanation as to why this information is considered a related collection because it is used to determine which information processes should work with it.

# Table 5.3 Information Collection Pattern Summary

| Icon | Pattern Name | Problem | Solution |
| :--- | :--- | :--- | :--- |
| [Icon] | INFORMATION COLLECTION | Information must be organized so it can be located, accessed, protected, and maintained at a level that is consistent with its value to the organization. | Group related information together into a logical collection and implement information services to access and maintain this information. |

Although the concept of an information collection is simple, it is the source of much of the complication in managing information within an organization. First, there are many ways to implement it and, within a single organization, many of these options will already be deployed