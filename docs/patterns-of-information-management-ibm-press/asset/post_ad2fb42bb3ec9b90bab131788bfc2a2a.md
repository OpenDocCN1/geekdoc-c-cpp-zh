
![](img/4013b3e9f3f8563c7d49ac3f7af736a1_264_0.png)

Figure 4.30 Peer Exchange Information Supply Chain solution.

### Consequences

### Benefits:
- No centrally funded hub is required.
- Each source system has its own copy of the information and so can continue operating even if the network or one of the peer systems is unavailable.

### Liabilities:
- As the number of peers increases, the number of information exchanges increases. This can become expensive as the formats and information standards are likely to be different, too.
- The peers in the exchange need to operate in total trust that all information is being shared and that it is only being used for the intended purposes.
- Any change to information—particularly creates and updates—are made independently by each peer and then replicated to the other peers. This process creates possibilities that changes are made (creates, updates, and deletes) simultaneously in different peers that need to be reconciled. If the peers are operating with different scopes of instances, then the reconciliation process is more complex because a create operation or delete operation in one peer may need to be translated to an update operation in another.

### Example Resolved

The MCHS Trading stores each have a local information node where they can maintain information about the local store. When this information is changed, it is broadcast to the other stores.

### Known Uses

This type of information supply chain occurs where there is clear ownership of resources so that incompatible simultaneous updates in different peers do not occur.

An example of this is in the synchronization of domain name system (DNS) servers for the Internet. There are few examples of this pattern in business systems.

### Related Patterns

PEER PROVISIONING defines how to exchange information between peer information nodes.

### Summary of Information Supply Chains

The information supply chain patterns describe different schemes for synchronizing the same kind of information between systems in an orderly manner so that ownership and content are clear. They are useful when:

- Trying to understand the way systems have been integrated in the past. This can seem a daunting task, and the information supply chain patterns help to tease apart the different information flows and how they work together.
- Extending an existing distribution of information to incorporate new systems.
- Designing new integration flows between systems to provision new information processes.

### Summary

The patterns in this chapter focus on documenting the information architecture for an organization. A key part of this is classification. The information element patterns provide a classification scheme that describes the life cycle of common kinds of information. From these patterns, it is possible to select appropriate information management patterns. The information identification patterns describe approaches to describing the meaning, structure, content, and location of these kinds of information in the organization's systems. The information provisioning patterns describe how an information process might be supplied with information and the information supply chains describe the possible lineage of this information.

A detailed, accurate, up-to-date architecture of all of an organization's information is hard to achieve because an organization is complex and dynamic. On the other hand, without some form of architecture to guide the development of new capability, it is unlikely that there will be any coherence to an organization's information. It is important to take a pragmatic approach when it comes to information architecture:

- Focus on the information that is of high importance to the organization.
- Involve people from both the business and IT in the review and maintenance of the information architecture.
- Automate the collection of descriptive information about the organization's use of information.
- Review and refine the architecture at regular intervals with key stakeholders.
- Report improvements and breaches through the INFORMATION GOVERNANCE PROGRAM.

In many respects, the success of the information architecture and the information governance program are linked. The information architecture provides the blueprint of the intended information use and how it flows through the systems. The information governance program ensures this is the case and provides the evidence that drives improvement and investment where appropriate.

## Information at Rest

The information at rest patterns describe how information is accessed and stored. There are four levels to this:

- At the top are the INFORMATION SERVICES. They provide information processes with a well-defined interface to access stored information. The information services call information collections.
- INFORMATION COLLECTIONS are stored collections of related information.
- This information is typically organized into well-defined structures that are represented by the INFORMATION ENTRY patterns. These structures could hold all types of information, including numeric binary, text, documents, and media such as video and audio and so covers both what has traditionally been called structured data and unstructured data.
- Finally, there are the servers that host the information processes, information services, and information collections. These are described by the INFORMATION NODE patterns.

Collectively, the information at rest patterns describe the conditions under which your organization’s information is managed. They appear in the information management components part of the pattern language, as shown in Figure 5.1.

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_269_0.png)

Figure 5.1 Information at rest patterns in the context of the pattern language.

### Information Service Patterns

The information service patterns describe the mechanisms to connect an information process with the actual information stored in one or more information collections. The information service is the information processes' interface to the information and controls what information is returned, where it came from, how the attributes are named, and its structure. See Figure 5.2.

![](img/4013b3e9f3f8563c7d49ac3f7af736a1_269_1.png)

Figure 5.2 Information services access information collections when called by an information process.

You may be wondering why we introduce a layer in between the information process and the information collection. The reasons are both for consumability and governance.

The software developer of an information process is focused on supporting a specific part of the business. The temptation is to create a new information collection just for this process because the information is then just what is needed. This is the start of another information silo. There is no issue if the information it stores is unique to this information process. However, many information processes need information about the key elements of the business—customers, products, accounts, contracts and orders, employees, partners, and many more. Creating new information silos in these subject areas creates fragmented, inconsistent, and duplicated information.

In an attempt to avoid this, an extreme approach could be to say that such shared information should be centralized and accessed through a single canonical interface. This canonical interface quickly becomes complicated and it has to handle every variation and special case that exists in an organization.

The information service is a compromise between these two extremes by providing an abstraction layer that separates how information is consumed from how it is stored.

The information services deliver information in a form that is convenient for the software developer of an information process to consume—both in terms of the structure and the naming of the attributes. This reduces the chances that the developer of an information process will mistakenly use information incorrectly. The information services map that interface onto the best sources of the information. Because the relationship from information services to information collection is many-to-many, the information services increase the sharing of information and contain valuable knowledge about how canonically structured stored information is consumed by the information processes.

The top-level INFORMATION SERVICE pattern shown in Table 5.1 describes the general mechanism of an information service. This is followed by the other patterns in the group that cover different implementation approaches for an information service.

### Table 5.1 Information Service Pattern Summary

| Icon | Pattern Name | Problem | Solution |
|---|---|---|---|
| [Shield Icon] | INFORMATION SERVICE | Some information processes need the same information, but may require it to be formatted differently. | Establish well-defined interfaces to the information that meets the needs of particular consuming information processes to enable them to create, retrieve, and maintain just the information they need. |
