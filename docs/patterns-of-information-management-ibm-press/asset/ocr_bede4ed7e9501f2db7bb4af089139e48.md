uniform resource locator (URL) and Open Services for Lifecycle and Collaboration (OSLC). These standards have best practices and specialized technology to manage them. Finally, consider the INFORMATION PAYLOAD. To Enterprise Application Integration (EAI) practitioners, this is called a message, and it is supported using message-oriented technologies such as queues and publish-subscribe services.

# Related Patterns

A SUBJECT AREA DEFINITION describes the subject area for an information element. An INFORMATION MODEL describes the logical structure of the attributes within an information element and the relationships between information elements. The INFORMATION SCHEMA describes an implementation structure for an information element.

The sections that follow give more detail on the different kinds of information element identified above. Different kinds of information can be stored in the same repository (information collection) and are often linked together—despite the fact that they typically have different life cycles. We need to recognize the occurrences of each kind of information within an information collection to manage them appropriately.

# Entity-Level Information Elements

The patterns in Table 4.2 describe particular kinds of information elements that represent the attributes of an entity that the organization wants to manage (such as details of a person, place, object, event, activity, and more). We call them entity-level information elements. They are found in INFORMATION NODES. They are typically stored as an INFORMATION ENTRY in an INFORMATION COLLECTION. Each kind of entity-level information element has a different pattern in their life cycle that requires a different approach to managing and synchronizing it.

# Table 4.2 Entity-Level Information Elements

| Icon | Pattern Name | Problem | Solution |
| :--- | :--- | :--- | :--- |
| [Icon: Diamond with Circle] | INFORMATION ASSET | An organization needs to retain information it knows about the goods and services it offers, the assets it has, and the relationships it maintains with other parties (people and organizations). | Centrally manage this information and synchronize changes with other copies. |
| [Icon: Diamond with Square] | INFORMATION ACTIVITY | An organization must track its activities to ensure it keeps its promises to deliver value and, as a consequence, receives appropriate recognition. | Manage this information close to the information processes that are supporting the activity and distribute read-only copies once the activity is complete. |